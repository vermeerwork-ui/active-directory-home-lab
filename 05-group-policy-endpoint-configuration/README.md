# Day 05 – Group Policy and Endpoint Configuration

## 1. Project Overview

The objective of Day 05 was to implement centralized Group Policy management within the existing Active Directory environment.

This phase focused on establishing a workstation security baseline and automating departmental network drive mapping based on Active Directory security group membership.

The implementation used two custom Group Policy Objects (GPOs) configured through Group Policy Management on Windows Server 2022.

The following configurations were implemented:

- Workstation security baseline using Computer Configuration.
- Windows Defender Firewall Domain Profile configuration.
- Departmental network drive mapping using Group Policy Preferences.
- Security-group-based item-level targeting.
- Organizational Unit policy linking.
- Group Policy application and endpoint validation using PowerShell.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| Hypervisor | Oracle VirtualBox |
| Domain Controller | DC01 |
| Client Workstation | WIN11-01 |
| Active Directory Domain | corp.example.test |
| NetBIOS Domain | CORP |
| Network Type | Host-only |
| Network Address | 192.168.56.0/24 |
| Domain Controller IP | 192.168.56.10 |
| DNS Server | 192.168.56.10 |
| DHCP Server | 192.168.56.10 |

## 3. Existing Active Directory Structure and GPO Inventory

Before implementing the custom policies, the existing Active Directory environment was reviewed to confirm the Organizational Unit structure, existing Group Policy Objects, and workstation computer account placement.

The following Organizational Units were identified:

```text
corp.example.test
│
├── Company Departments
│   ├── IT Department
│   ├── HR Department
│   └── FINANCE Department
│
├── HELPDESK Department
├── Domain Controllers
├── Workstations
└── Security Groups
```

The IT, HR, and Finance departmental OUs are located beneath the Company Departments OU.

The WIN11-01 computer account is located in the Workstations OU.

### Initial GPO Inventory

The initial inspection identified the two default Group Policy Objects:

- Default Domain Policy
- Default Domain Controllers Policy

The default policies were retained without modification. Custom workstation and departmental configurations were implemented through separate GPOs.

### PowerShell Commands

```powershell
Get-GPO -All |
Select-Object DisplayName, Id, GpoStatus

Get-GPInheritance -Target "DC=corp,DC=example,DC=test"

Get-ADOrganizationalUnit -Filter * |
Select-Object Name, DistinguishedName

Get-ADComputer "WIN11-01" |
Select-Object Name, DistinguishedName
```

### Screenshot Evidence

![Initial GPO and workstation inventory](screenshots/01-initial-gpo-and-workstation-inventory.png)

![Active Directory OU structure](screenshots/02-active-directory-ou-structure.png)

### Result

Successfully reviewed the existing Group Policy configuration and confirmed that WIN11-01 was correctly located in the Workstations OU.

---

## 4. Workstation Baseline GPO Configuration

Created a custom Group Policy Object named:

`GPO-Workstation-Baseline`

The GPO was linked directly to the existing Workstations OU.

### GPO Configuration

| Setting | Configuration |
|---|---|
| GPO Name | GPO-Workstation-Baseline |
| Configuration Type | Computer Configuration |
| Linked OU | Workstations |
| Link Enabled | Yes |
| Enforced | No |
| Security Filtering | Authenticated Users |
| WMI Filtering | None |

### Configuration Purpose

The workstation baseline GPO was created to provide centralized endpoint security configuration for domain-joined workstations.

The initial setting implemented was Windows Defender Firewall configuration for the Domain Profile.

### Screenshot Evidence

![Workstation baseline GPO linked to Workstations OU](screenshots/03-workstation-baseline-gpo-link.png)

---

## 5. Windows Defender Firewall Configuration

Configured Windows Defender Firewall through the following Group Policy path:

```text
Computer Configuration
└── Policies
    └── Windows Settings
        └── Security Settings
            └── Windows Defender Firewall with Advanced Security
```

### Domain Profile Settings

| Firewall Setting | Configured Value |
|---|---|
| Firewall State | On (recommended) |
| Inbound Connections | Block (default) |
| Outbound Connections | Allow (default) |

The Domain Profile was enabled to provide a basic firewall baseline when the workstation is connected to the corporate domain network.

The Private and Public firewall profiles were left unchanged.

### Screenshot Evidence

![Windows Defender Firewall Domain Profile configuration](screenshots/04-windows-defender-firewall-domain-profile.png)

---

## 6. Workstation GPO Application and Validation

After configuring the firewall settings, Group Policy was refreshed and validated on WIN11-01.

### PowerShell Commands

```powershell
gpupdate /force

gpresult /r /scope computer

Get-NetFirewallProfile -PolicyStore ActiveStore |
Format-Table Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

### Observed Group Policy Results

The computer-side Group Policy Results confirmed:

- Computer policy update completed successfully.
- Policy was applied from DC01.corp.example.test.
- GPO-Workstation-Baseline appeared under Applied Group Policy Objects.
- Default Domain Policy was also applied.

### Firewall Validation Results

| Firewall Profile | Enabled | Inbound | Outbound |
|---|---|---|---|
| Domain | True | Block | Allow |
| Private | False | Block | Allow |
| Public | False | Block | Allow |

The results confirmed that the Domain Profile was enabled and matched the configured firewall settings.

Private and Public profiles remained disabled in the captured validation.

### Screenshot Evidence

![Workstation GPO application and firewall validation](screenshots/05-workstation-gpo-application-validation.png)

### Result

Successfully applied and validated the workstation baseline GPO on WIN11-01.

---

## 7. Departmental Drive Mapping GPO

Created a second custom Group Policy Object named:

`GPO-Department-Drive-Mapping`

The GPO was linked to the Company Departments OU.

This allowed the policy to be inherited by users located in the IT, HR, and Finance departmental child OUs.

### GPO Configuration

| Setting | Configuration |
|---|---|
| GPO Name | GPO-Department-Drive-Mapping |
| Configuration Type | User Configuration |
| Linked OU | Company Departments |
| Link Enabled | Yes |
| GPO Security Filtering | Authenticated Users |
| WMI Filtering | None |

### Configuration Path

The departmental drive mappings were configured through:

```text
User Configuration
└── Preferences
    └── Windows Settings
        └── Drive Maps
```

### Drive Mapping Configuration

Three departmental network drive preference items were created within the same GPO.

| Department | Network Share | Drive Letter | Action |
|---|---|---|---|
| IT | \\DC01\IT-Share | L: | Update |
| HR | \\DC01\HR-Share | L: | Update |
| Finance | \\DC01\Finance-Share | L: | Update |

The Update action was selected, and Reconnect was enabled for each drive mapping.

The same drive letter, L:, was used for all three departments. Each user received the network share associated with their departmental security group.

### Screenshot Evidence

![IT drive mapping preference configuration](screenshots/06-it-drive-mapping-preference.png)

![Departmental drive mapping entries](screenshots/08-departmental-drive-mapping-entries.png)

---

## 8. Group Policy Design Decision and Implementation Rationale

### Why One Departmental GPO Was Used

The implementation used one centralized departmental drive-mapping GPO instead of creating three separate departmental GPOs.

This approach was selected to simplify Group Policy administration and reduce the number of policies that need to be maintained.

The GPO contains three independent drive-mapping preference items, each configured with its own security-group item-level targeting condition.

| Drive Mapping | Target Security Group | Assigned Network Share |
|---|---|---|
| IT | GG-IT-Users | \\DC01\IT-Share |
| HR | GG-HR-Users | \\DC01\HR-Share |
| Finance | GG-Finance-Users | \\DC01\Finance-Share |

### Advantages of the Centralized Approach

- **Centralized administration:** All departmental drive mappings are maintained within one GPO.
- **Reduced policy complexity:** Fewer GPOs need to be created, linked, and maintained.
- **Department-specific configuration:** Each drive-mapping item has its own security-group targeting condition.
- **Maintainability:** New departmental drive mappings can be added to the existing GPO when required.

### GPO Security Filtering vs. Item-Level Targeting

These are two separate Group Policy mechanisms.

| Mechanism | Purpose | Implementation |
|---|---|---|
| GPO Security Filtering | Determines which users or computers are allowed to apply an entire GPO | Authenticated Users |
| Group Policy Preferences Item-Level Targeting | Determines which users receive an individual preference item | Departmental Global Security Groups |

The departmental GPO retained Authenticated Users as its GPO-level security filter.

The individual drive-mapping preference items used item-level targeting to determine which departmental share should be mapped for each user.

This allowed one GPO to manage all three departmental mappings without requiring three separate GPOs.

### Alternative Design Considered

An alternative would have been to create three separate departmental GPOs, with each linked to its corresponding departmental OU and configured with its own security filtering.

However, this was not necessary for the requirements of the current lab.

The centralized approach was retained because it provides the required departmental drive mapping with fewer GPOs to administer.

**Implementation Decision:** One centralized departmental drive-mapping GPO containing three independently targeted preference items.

---

## 9. Security Group Item-Level Targeting

Configured security-group item-level targeting for each departmental drive-mapping preference.

The existing Global Security Groups created during Day 02 were reused.

### Targeting Configuration

| Department | Targeting Security Group | Target Type |
|---|---|---|
| IT | CORP\GG-IT-Users | User in group |
| HR | CORP\GG-HR-Users | User in group |
| Finance | CORP\GG-Finance-Users | User in group |

The targeting condition was configured using:

1. Opened the individual drive-mapping preference.
2. Selected the Common tab.
3. Enabled Item-level targeting.
4. Opened the Targeting Editor.
5. Selected New Item > Security Group.
6. Selected User in group.
7. Entered the corresponding departmental Global Security Group.

### Important Finance Targeting Correction

During the final configuration review, the Finance mapping was initially found to reference `GG-Finance-Share` with Primary group selected.

This was corrected to the existing Global Security Group:

`CORP\GG-Finance-Users`

The Primary group option was unchecked, and User in group was selected.

The Finance mapping was subsequently refreshed and retested using the `finance.user01` account.

### Screenshot Evidence

![IT security group item-level targeting](screenshots/07-it-security-group-item-targeting.png)

The HR and Finance targeting configurations were also reviewed and corrected or confirmed using their respective departmental Global Security Groups.

### Result

Successfully configured the three departmental drive-mapping items with the intended Global Security Group targeting conditions.

---

## 10. Departmental Drive Mapping Validation

The departmental drive mappings were validated using separate domain user accounts on the Windows 11 Pro workstation.

The tests verified that each user received the correct departmental network share.

### 10.1 IT Department – John Smith

**Account:** `JohnSmith`

**Security Group:** `GG-IT-Users`

**Expected Network Share:** `\\DC01\IT-Share`

### PowerShell Commands

```powershell
whoami

gpupdate /force

Get-PSDrive -PSProvider FileSystem

net use

Test-Path "\\DC01\IT-Share"
```

### Observed Results

| Validation | Result |
|---|---|
| Logged-in User | CORP\JohnSmith |
| Drive Letter | L: |
| Network Path | \\DC01\IT-Share |
| Network Connection Status | OK |
| Test-Path | True |

The IT share was successfully mapped to L: and was accessible from John Smith's session.

### Screenshot Evidence

![IT user drive mapping validation](screenshots/09-it-drive-mapping-validation.png)

### 10.2 HR Department – Sarah Miller

**Account:** `hr.user01`

**Security Group:** `GG-HR-Users`

**Expected Network Share:** `\\DC01\HR-Share`

### PowerShell Commands

```powershell
whoami

gpupdate /force

Get-PSDrive -PSProvider FileSystem

net use

Test-Path "\\DC01\HR-Share"
```

### Observed Results

| Validation | Result |
|---|---|
| Logged-in User | CORP\hr.user01 |
| Drive Letter | L: |
| Network Path | \\DC01\HR-Share |
| Network Connection Status | OK |
| Test-Path | True |

The HR share was successfully mapped to L: and was accessible from Sarah Miller's session.

### Screenshot Evidence

![HR user drive mapping validation](screenshots/10-hr-drive-mapping-validation.png)

### 10.3 Finance Department – Michael Brown

**Account:** `finance.user01`

**Security Group:** `GG-Finance-Users`

**Expected Network Share:** `\\DC01\Finance-Share`

### PowerShell Commands

```powershell
whoami

gpupdate /force

Get-PSDrive -PSProvider FileSystem

net use

Test-Path "\\DC01\Finance-Share"
```

### Observed Results

| Validation | Result |
|---|---|
| Logged-in User | CORP\finance.user01 |
| Drive Letter | L: |
| Network Path | \\DC01\Finance-Share |
| Network Connection Status | OK |
| Test-Path | True |

The Finance share was successfully mapped to L: and was accessible from Michael Brown's session.

### Screenshot Evidence

![Finance user drive mapping validation](screenshots/11-finance-drive-mapping-validation.png)

---

## 11. User Group Policy Results Validation

The user-side Group Policy Results were reviewed to confirm that the departmental drive-mapping GPO was processed for each employee account.

### PowerShell Command

```powershell
gpresult /r /scope user
```

### Observed Results

| Employee | Department | Applied GPO | Result |
|---|---|---|---|
| John Smith | IT | GPO-Department-Drive-Mapping | Passed |
| Sarah Miller | HR | GPO-Department-Drive-Mapping | Passed |
| Michael Brown | Finance | GPO-Department-Drive-Mapping | Passed |

The Group Policy Results confirmed:

- The correct departmental user account was signed in.
- The account was located in its corresponding departmental OU.
- Group Policy was applied from DC01.corp.example.test.
- GPO-Department-Drive-Mapping appeared under Applied Group Policy Objects.
- The corresponding departmental Global Security Group appeared in the user's security group membership list.

### Screenshot Evidence

**IT Department – John Smith**

![IT user Group Policy Results](screenshots/12-it-user-gpo-results.png)

**HR Department – Sarah Miller**

![HR user Group Policy Results](screenshots/13-hr-user-gpo-results.png)

**Finance Department – Michael Brown**

![Finance user Group Policy Results](screenshots/14-finance-user-gpo-results.png)

### Result

Successfully verified user-side Group Policy processing for all three departmental accounts.

---

## 12. Final Validation Summary

| Implementation | Validation Result |
|---|---|
| Existing GPO Inventory | Passed |
| Active Directory OU Verification | Passed |
| Workstations OU Verification | Passed |
| Workstation Baseline GPO Creation | Passed |
| Workstation GPO Linking | Passed |
| Domain Firewall Configuration | Passed |
| Computer GPO Application | Passed |
| Departmental Drive Mapping GPO Creation | Passed |
| Departmental GPO Linking | Passed |
| IT Item-Level Targeting | Passed |
| HR Item-Level Targeting | Passed |
| Finance Item-Level Targeting | Passed |
| IT Network Drive Mapping | Passed |
| HR Network Drive Mapping | Passed |
| Finance Network Drive Mapping | Passed |
| IT User GPO Results | Passed |
| HR User GPO Results | Passed |
| Finance User GPO Results | Passed |

---

## 13. PowerShell Commands Used

The following commands were used during Day 05 to inspect Active Directory, refresh Group Policy, and validate endpoint configuration.

### Existing Group Policy Inventory

```powershell
Get-GPO -All |
Select-Object DisplayName, Id, GpoStatus

Get-GPInheritance -Target "DC=corp,DC=example,DC=test"
```

### Organizational Unit and Workstation Verification

```powershell
Get-ADOrganizationalUnit -Filter * |
Select-Object Name, DistinguishedName

Get-ADComputer "WIN11-01" |
Select-Object Name, DistinguishedName
```

### Group Policy Refresh and Computer-Side Results

```powershell
gpupdate /force

gpresult /r /scope computer
```

### Firewall Profile Validation

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
Format-Table Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

### User-Side Group Policy Results

```powershell
gpresult /r /scope user
```

### Network Drive and Share Validation

```powershell
Get-PSDrive -PSProvider FileSystem

net use

Test-Path "\\DC01\IT-Share"

Test-Path "\\DC01\HR-Share"

Test-Path "\\DC01\Finance-Share"
```

---

## 14. Conclusion

Successfully implemented centralized Group Policy management within the Active Directory Enterprise Home Lab.

Created and linked a workstation baseline GPO to configure Windows Defender Firewall on the domain-joined Windows 11 workstation.

Created a separate departmental drive-mapping GPO using Group Policy Preferences and security-group item-level targeting. The implementation automatically mapped the appropriate departmental network share for IT, HR, and Finance users based on their Global Security Group membership.

Validated the configuration using John Smith, Sarah Miller, and Michael Brown. PowerShell commands and Group Policy Results confirmed successful policy processing and access to the respective departmental shares.

The centralized GPO design reduced policy administration overhead while maintaining separate departmental targeting conditions.

This phase established a foundation for centralized endpoint configuration, basic workstation security, and automated access to departmental network resources.

## 15. Day 05 Completion Status

**Status: Completed**

The workstation baseline and departmental drive-mapping configurations were successfully implemented and validated.

### Seven-Day Implementation Progress

| Day | Implementation | Status |
|---|---|---|
| Day 01 | Infrastructure Deployment and Baseline Validation | Completed |
| Day 02 | Organizational Units and Identity Management | Completed |
| Day 03 | Help Desk Delegation and Account Administration | Completed |
| Day 04 | File Sharing and Access Control | Completed |
| Day 05 | Group Policy and Endpoint Configuration | Completed |
| Day 06 | Helpdesk Incident Simulation and Recovery | Planned |
| Day 07 | Final Validation and Documentation | Planned |

---

## Project Repository

[Return to Main Project](../README.md)

[View Day 01 – Infrastructure Deployment](../01-infrastructure-deployment/README.md)

[View Day 02 – Organizational Units and Identity Management](../02-organizational-units-identity-management/README.md)

[View Day 03 – Help Desk Delegation and Account Administration](../03-helpdesk-delegation-account-administration/README.md)

[View Day 04 – File Sharing and Access Control](../04-file-sharing-access-control/README.md)

[Active Directory Enterprise Home Lab – GitHub Repository](https://github.com/vermeerwork-ui/active-directory-home-lab)
