# Lab 01 — Active Directory Domain Services
**Windows Server 2025 · Azure Free Account · Identity & Access Management**

---

## Overview

| Field | Value |
|---|---|
| **Certification alignment** | CompTIA Network+ · Security+ · Azure Administrator |
| **Tools used** | Windows Server 2025 Evaluation (180-day) · Azure Free Account |
| **Estimated time** | 3–5 hours across multiple sessions |
| **Estimated cost** | $0 — free tier + evaluation licences |
| **Career relevance** | IT Support · Sysadmin · Cloud Engineer · Security Analyst |

Active Directory is the identity backbone of nearly every enterprise Windows environment. This lab builds a fully functional AD domain from scratch — covering domain promotion, OU design, user and group management, Group Policy enforcement, and common help desk operations.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Azure Free Tier                      │
│                                                         │
│   ┌─────────────────────────────────────────────────┐   │
│   │   Domain Controller — Windows Server 2025       │   │
│   │   Standard_B2s · lab.local forest · DNS auth    │   │
│   └─────────────────────────────────────────────────┘   │
│                          │                              │
│              ┌───────────▼────────────┐                 │
│              │     lab.local domain   │                 │
│              │  ┌──────────────────┐  │                 │
│              │  │  IT OU           │  │                 │
│              │  │  alice.chen      │  │                 │
│              │  │  IT_Admins group │  │                 │
│              │  ├──────────────────┤  │                 │
│              │  │  Finance OU      │  │                 │
│              │  │  bob.patel       │  │                 │
│              │  │  Finance_Users   │  │                 │
│              │  ├──────────────────┤  │                 │
│              │  │  HR OU           │  │                 │
│              │  │  carol.jones     │  │                 │
│              │  │  HR_Users group  │  │                 │
│              │  ├──────────────────┤  │                 │
│              │  │  Sales OU        │  │                 │
│              │  │  david.smith     │  │                 │
│              │  │  Sales_Users     │  │                 │
│              │  ├──────────────────┤  │                 │
│              │  │  Computers OU    │  │                 │
│              │  ├──────────────────┤  │                 │
│              │  │  GPO: IT Security│  │                 │
│              │  │  Policy (linked) │  │                 │
│              │  └──────────────────┘  │                 │
│              └────────────────────────┘                 │
└─────────────────────────────────────────────────────────┘
              ▲
              │ RDP :3389
              │
     ┌────────┴────────┐
     │  Local Machine  │
     │  RDP Client     │
     └─────────────────┘
```

---

## What This Lab Builds

| Skill | Real-world application |
|---|---|
| Promote a server to Domain Controller | First step in every enterprise Windows environment |
| Create Organisational Units (OUs) | Department-level policy boundaries |
| Create users, groups, and memberships | Role-based access control at scale |
| Configure Group Policy Objects (GPOs) | Centralised enforcement of password, lock, and USB policies |
| Domain-join a workstation | Managed, policy-enforced endpoint |
| Help desk operations | Password resets, account unlocks, offboarding, audit queries |

---

## Prerequisites

- Azure free account — [azure.microsoft.com/free](https://azure.microsoft.com/free)
- Windows Remote Desktop client installed locally
- Basic familiarity with Windows Server (helpful but not required)

---

## Infrastructure Setup

### Option A — Azure (Recommended)

Create a Windows Server 2025 VM in Azure using the settings below.

| Setting | Value |
|---|---|
| Region | East US |
| Image | Windows Server 2025 Datacenter — Gen2 |
| Size | Standard_B2s (2 vCPU, 4 GB RAM) |
| Authentication | Password |
| Public inbound ports | RDP (3389) |
| OS disk | Standard SSD |

> **Cost tip:** Stop the VM (do not delete) at the end of every session. A B2s VM costs ~$0.05/hr. Stopping it pauses compute billing and makes your $200 free credit last much longer.

**Fix clipboard before connecting:**
1. Open the Remote Desktop client → enter the VM's public IP
2. Click **Show Options** → **Local Resources** tab
3. Ensure **Clipboard** is checked
4. Click **Connect**

Alternatively, download the `.rdp` file from the Azure portal (`Connect → Download RDP File`) and open it with the native Remote Desktop app. This is the recommended approach for all lab work.

### Option B — VirtualBox (Local)

| Requirement | Minimum |
|---|---|
| Host RAM | 8 GB (4 GB allocated to VM) |
| Disk | 60 GB free |
| CPU | Quad-core with virtualisation enabled in BIOS |

Download [VirtualBox](https://virtualbox.org) and the [Windows Server 2025 Evaluation ISO](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2025). Select **Datacenter with Desktop Experience** during setup.

---

## Lab Steps

### Step 1 — Install Active Directory Domain Services

In Server Manager: **Manage → Add Roles and Features → Server Roles → Active Directory Domain Services**

```powershell
# Install AD DS role + management tools
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Install Group Policy Management Console (required for Step 5)
Install-WindowsFeature -Name GPMC
```

> Install GPMC immediately after AD DS. Without it, the Group Policy Management option will not appear in Server Manager and you will hit a wall in Step 5.

---

### Step 2 — Promote to Domain Controller

In Server Manager, click the **yellow warning flag → Promote this server to a domain controller**

- Select **Add a new forest**
- Set root domain name to `lab.local`
- Set a DSRM password (write it down — recovery only)
- Accept DNS and NetBIOS defaults
- Click **Install** — server restarts automatically

```powershell
# Promote via PowerShell
Import-Module ADDSDeployment
Install-ADDSForest `
  -DomainName 'lab.local' `
  -DomainNetBiosName 'LAB' `
  -InstallDns:$true `
  -SafeModeAdministratorPassword (ConvertTo-SecureString 'YourDSRMPassword!' -AsPlainText -Force) `
  -Force:$true
```

> After promotion, this server is the root domain controller. It runs DNS for `lab.local` and is the authoritative source for all authentication decisions within the domain.

---

### Step 3 — Build the Organisational Structure

Open **Active Directory Users and Computers** from the Tools menu in Server Manager.

#### Create Organisational Units

```powershell
New-ADOrganizationalUnit -Name "IT"        -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Finance"   -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "HR"        -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Sales"     -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Computers" -Path "DC=lab,DC=local"
```

#### Create Security Groups

```powershell
New-ADGroup -Name "IT_Admins"     -GroupScope Global -GroupCategory Security -Path "OU=IT,DC=lab,DC=local"
New-ADGroup -Name "Finance_Users" -GroupScope Global -GroupCategory Security -Path "OU=Finance,DC=lab,DC=local"
New-ADGroup -Name "HR_Users"      -GroupScope Global -GroupCategory Security -Path "OU=HR,DC=lab,DC=local"
New-ADGroup -Name "Sales_Users"   -GroupScope Global -GroupCategory Security -Path "OU=Sales,DC=lab,DC=local"
```

#### Create User Accounts

> **Important:** Run the entire block below at once — do not execute it line by line. The `$password` variable must be defined before the `New-ADUser` commands or PowerShell will prompt for a `Name` and the script will fail.

```powershell
# Run this entire block together

$password = ConvertTo-SecureString "Welcome@2026!" -AsPlainText -Force

New-ADUser -Name "alice.chen" -GivenName "Alice" -Surname "Chen" `
  -SamAccountName "alice.chen" -UserPrincipalName "alice.chen@lab.local" `
  -Path "OU=IT,DC=lab,DC=local" -AccountPassword $password -Enabled $true

New-ADUser -Name "bob.patel" -GivenName "Bob" -Surname "Patel" `
  -SamAccountName "bob.patel" -UserPrincipalName "bob.patel@lab.local" `
  -Path "OU=Finance,DC=lab,DC=local" -AccountPassword $password -Enabled $true

New-ADUser -Name "carol.jones" -GivenName "Carol" -Surname "Jones" `
  -SamAccountName "carol.jones" -UserPrincipalName "carol.jones@lab.local" `
  -Path "OU=HR,DC=lab,DC=local" -AccountPassword $password -Enabled $true

New-ADUser -Name "david.smith" -GivenName "David" -Surname "Smith" `
  -SamAccountName "david.smith" -UserPrincipalName "david.smith@lab.local" `
  -Path "OU=Sales,DC=lab,DC=local" -AccountPassword $password -Enabled $true

Add-ADGroupMember -Identity "IT_Admins"     -Members "alice.chen"
Add-ADGroupMember -Identity "Finance_Users" -Members "bob.patel"
Add-ADGroupMember -Identity "HR_Users"      -Members "carol.jones"
Add-ADGroupMember -Identity "Sales_Users"   -Members "david.smith"
```

---

### Step 4 — Configure Group Policy

Open **Group Policy Management** from the Tools menu in Server Manager.

Right-click the **IT OU → Create a GPO in this domain and link it here**. Name it `IT Security Policy`. Right-click → **Edit** and configure the settings below.

| Policy path | Setting | Value |
|---|---|---|
| Computer Config → Windows Settings → Security → Account Policies → Password Policy | Minimum password length | 12 |
| Computer Config → Windows Settings → Security → Account Policies → Password Policy | Password must meet complexity requirements | Enabled |
| Computer Config → Windows Settings → Security → Local Policies → Security Options | Interactive logon: Machine inactivity limit | 900 seconds |
| Computer Config → Administrative Templates → System → Removable Storage Access | All removable storage classes: Deny all access | Enabled |

> **Test the GPO:** Join a second VM to `lab.local`, move its computer account into the IT OU, run `gpupdate /force`, log in as `alice.chen`, and verify the screen lock policy takes effect.

---

### Step 5 — Common Help Desk Operations

#### Reset a password

```powershell
Set-ADAccountPassword -Identity "bob.patel" -Reset `
  -NewPassword (ConvertTo-SecureString "NewPass@2026!" -AsPlainText -Force)
Set-ADUser -Identity "bob.patel" -ChangePasswordAtLogon $true
```

#### Unlock a locked account

```powershell
Unlock-ADAccount -Identity "carol.jones"
```

#### Disable an account (offboarding)

```powershell
# Disable — preserves account history and group memberships for audit
Disable-ADAccount -Identity "david.smith"

# List all currently disabled accounts
Search-ADAccount -AccountDisabled | Select-Object Name, SamAccountName
```

#### Audit — inactive accounts

```powershell
# Find accounts not logged in for 90 days
$cutoff = (Get-Date).AddDays(-90)
Get-ADUser -Filter {LastLogonDate -lt $cutoff -and Enabled -eq $true} `
  -Properties LastLogonDate | Select-Object Name, LastLogonDate

# Check group membership for a user
Get-ADPrincipalGroupMembership -Identity "alice.chen" | Select-Object Name
```

---

## Verification

Run these commands on the Domain Controller to confirm the lab is fully operational.

| Check | Command | Expected result |
|---|---|---|
| Domain controller is running | `Get-ADDomainController` | Returns DC info including forest `lab.local` |
| OUs exist | `Get-ADOrganizationalUnit -Filter *` | Lists all 5 OUs |
| Users exist and are enabled | `Get-ADUser -Filter {Enabled -eq $true}` | Lists 4 test accounts |
| Group membership correct | `Get-ADGroupMember -Identity IT_Admins` | Returns `alice.chen` |
| GPO is linked | `Get-GPInheritance -Target 'OU=IT,DC=lab,DC=local'` | Shows `IT Security Policy` as linked |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| PowerShell prompts for `Name:` when creating users | The `$password` variable was not defined first. Run the entire script block at once from Step 3. |
| Cannot copy/paste into the VM | In the RDP client → Show Options → Local Resources → check Clipboard. Or download the `.rdp` file from the Azure portal and use the native client. |
| Promotion fails — DNS conflict | Set the NIC's preferred DNS to `127.0.0.1` before promoting, or use the static IP of the VM. |
| Cannot RDP after domain join | Log in as `LAB\Administrator`, not just `Administrator`. |
| GPO not applying | Run `gpupdate /force` on the target machine, then `gpresult /r` to see applied policies. |
| User cannot log in after creation | Confirm the account is Enabled and `ChangePasswordAtLogon` is not blocking the first login. |
| AD Users and Computers not showing | Run `dsa.msc` from the Run dialog, or run `Add-WindowsFeature RSAT-ADDS`. |

---

## Key Concepts

**Domain Controller** — The server that runs Active Directory. All authentication decisions in the domain flow through it. Every user login on a domain-joined machine is validated here.

**Forest and Domain** — A Forest is the top-level container for the entire AD structure. A Domain (`lab.local`) is the administrative boundary within the forest. Most organisations run one domain per forest.

**Organisational Unit (OU)** — A container inside Active Directory used to organise users, computers, and groups by department or function. The key value of an OU is that Group Policy can be linked to it — every object inside the OU automatically inherits the policy.

**Security Group** — A container for user accounts. Access to resources is granted to the group, not to individuals. Adding a user to a group instantly grants all associated access. Removing them instantly revokes it.

**Group Policy Object (GPO)** — A rulebook applied automatically to every user or computer inside a linked OU. Password requirements, screen lock timers, USB access restrictions — all enforced centrally without touching each machine.

---

## Security Relevance

Active Directory is the most targeted system in enterprise ransomware and lateral movement attacks. Understanding how it works — how users authenticate, how groups control access, how GPOs enforce policy — is foundational to both defending and attacking Windows environments.

| Role | How this lab applies |
|---|---|
| IT Support | Password resets, account unlocks, group membership changes — the top three help desk ticket types |
| Sysadmin | OU design, GPO deployment, domain-joined machine management at scale |
| Cloud Engineer | Microsoft Entra ID uses the same concepts: users, groups, roles, conditional access |
| Security Analyst | AD is the most targeted system in ransomware attacks — knowing how it works is the foundation of defending it |

---

## Lab Environment

- **Platform:** Microsoft Azure (Free Tier) or Oracle VirtualBox
- **OS:** Windows Server 2025 Datacenter — Gen2
- **Domain:** `lab.local`
- **VM size:** Standard_B2s (2 vCPU, 4 GB RAM)
- **Estimated cost:** $0

---

*Part of a hands-on home lab series focused on building real-world IT and cloud security skills.*
