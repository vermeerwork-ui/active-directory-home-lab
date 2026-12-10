# Phase 02 - Organizational Units and Identity Management

## Project Objective

Expand the existing Active Directory environment into an enterprise-style organizational structure by creating department-based Organizational Units, employee accounts, and Global Security Groups.

This phase focuses on centralized identity administration, employee organization, security group management, workstation organization, and domain authentication validation.

## Lab Environment

| Component | Configuration |
|---|---|
| Server OS | Windows Server 2022 Standard Evaluation |
| Client OS | Windows 11 Pro |
| Virtualization | Oracle VirtualBox |
| Domain Controller | DC01 |
| Client Workstation | WIN11-01 |
| Domain | corp.example.test |
| Forest | corp.example.test |
| NetBIOS Domain | CORP |
| Network Address | 192.168.56.0/24 |
| Server IP | 192.168.56.10 |
| Client IP | 192.168.56.100 |
| DHCP Server | 192.168.56.10 |
| DHCP Scope | 192.168.56.100 - 192.168.56.200 |
| DNS Server | 192.168.56.10 |

---

## 01. Organizational Unit Structure

Created department-based Organizational Units (OUs) in Active Directory Users and Computers to organize employee accounts, computer objects, and security groups.

### Organizational Units Created

| Organizational Unit | Purpose |
|---|---|
| IT Department | Information Technology employees |
| HR Department | Human Resources employees |
| FINANCE Department | Finance department employees |
| HELPDESK Department | Help Desk technicians |
| Workstations | Domain-joined computer objects |
| Security Groups | Departmental security groups |

Enabled the option **Protect container from accidental deletion** when creating the Organizational Units.

### Screenshot

![Active Directory Organizational Unit Structure](screenshots/01-organizational-unit-structure.png)

### Result

Successfully created and verified six Organizational Units under the `corp.example.test` domain.

---

## 02. Employee Account Creation

Created sample employee accounts through Active Directory Users and Computers (ADUC) and organized them according to their respective departments.

### Employee Directory

| Display Name | Username | Department |
|---|---|---|
| John Smith | JohnSmith | IT |
| Alex Morgan | it.user01 | IT |
| James Wilson | it.user02 | IT |
| Sarah Miller | hr.user01 | HR |
| Emily Davis | hr.user02 | HR |
| Michael Brown | finance.user01 | Finance |
| Daniel Clark | finance.user02 | Finance |
| Helpdesk Technician 01 | helpdesk01 | Helpdesk |
| Helpdesk Technician 02 | helpdesk02 | Helpdesk |

### User Account Configuration

New employee accounts were configured with the following account settings:

- Initial temporary password
- User must change password at next logon
- Standard domain user account
- Appropriate departmental Organizational Unit

No employee account was assigned Domain Administrator privileges as part of this phase.

### Screenshot

![Employee Account Creation](screenshots/02-employee-account-creation.png)

### Result

Successfully created and organized sample employee accounts across the IT, HR, Finance, and Helpdesk departments.

---

## 03. Employee Directory Information

Configured employee directory information through the Organization tab in Active Directory user properties.

The available fields include:

| Attribute | Example |
|---|---|
| Job Title | IT Support Associate |
| Department | Information Technology |
| Company | Corp Corporation |

This information supports centralized employee directory management and provides additional organizational context for user accounts.

### Screenshot

![Employee Organization Properties](screenshots/03-employee-organization-properties.png)

### Result

Configured organizational information for the employee account and verified the details through Active Directory Users and Computers.

---

## 04. Departmental Security Group Creation

Created Global Security Groups to organize employee membership according to department responsibilities.

### Security Groups Created

| Group Name | Group Scope | Group Type |
|---|---|---|
| GG-IT-Users | Global | Security |
| GG-HR-Users | Global | Security |
| GG-Finance-Users | Global | Security |
| GG-Helpdesk | Global | Security |
| GG-RemoteDesktop-Users | Global | Security |

### Configuration

Selected the following settings when creating the groups:

- Group Scope: Global
- Group Type: Security

Global Security Groups provide a centralized way to organize domain users and prepare the environment for future resource access management.

### Remote Desktop Security Group – Future Implementation

Created `GG-RemoteDesktop-Users` as a Global Security Group under the Security Groups OU.

This group establishes a centralized access-management structure for future remote workstation administration.

User assignments and Remote Desktop access permissions are intentionally deferred to **Day 06 – Remote Administration and Recovery**, where access configuration, Windows Firewall rules, and RDP connectivity will be implemented and validated.

### Screenshot

![Active Directory Security Group Creation](screenshots/04-security-group-creation.png)

### Result

Successfully created five Global Security Groups under the Security Groups OU.

---

## 05. Security Group Membership Assignment

Assigned employee accounts to their respective departmental Global Security Groups.

### Departmental Membership

| Security Group | Assigned Members |
|---|---|
| GG-IT-Users | John Smith, Alex Morgan, James Wilson |
| GG-HR-Users | Sarah Miller, Emily Davis |
| GG-Finance-Users | Michael Brown, Daniel Clark |
| GG-Helpdesk | Helpdesk Technician 01, Helpdesk Technician 02 |
| GG-RemoteDesktop-Users | Reserved for future authorized remote access configuration |

### Configuration

Opened the security group's Properties window and used the Members tab to assign the appropriate employee accounts.

Verified group membership through Active Directory Users and Computers and PowerShell.

### Screenshot

![IT Security Group Membership](screenshots/05a-it-security-group-membership.png)

![HR Security Group Membership](screenshots/05b-hr-security-group-membership.png)

### Result

Configured departmental group memberships to establish a foundation for centralized resource permissions and role-based access management.

---

## 06. Helpdesk Account Organization

Created dedicated Helpdesk technician accounts and organized them under the HELPDESK Department Organizational Unit.

### Helpdesk Accounts

| Display Name | Username | Organizational Unit |
|---|---|---|
| Helpdesk Technician 01 | helpdesk01 | HELPDESK Department |
| Helpdesk Technician 02 | helpdesk02 | HELPDESK Department |

These accounts represent employees responsible for providing technical support within the simulated organization.

The GG-Helpdesk security group provides a centralized membership structure for the Helpdesk personnel.

Delegated administrative permissions will be configured and validated in the next implementation phase.

### Screenshot

![Helpdesk Department Accounts](screenshots/06-helpdesk-department-accounts.png)

### Result

Successfully organized Helpdesk technician accounts within the dedicated Helpdesk Organizational Unit.

---

## 07. Workstation Organizational Unit Assignment

Organized the domain-joined Windows 11 workstation under the Workstations Organizational Unit.

### Workstation Information

| Setting | Value |
|---|---|
| Computer Name | WIN11-01 |
| Operating System | Windows 11 Pro |
| Domain | corp.example.test |
| Domain Controller | DC01 |
| Organizational Unit | Workstations |

### Configuration

Used Active Directory Users and Computers to locate the Windows 11 computer object and move it into the Workstations OU.

This establishes a dedicated location for managing domain-joined endpoint computers and preparing for future computer-level Group Policy configurations.

### Screenshot

![Workstation Organizational Unit](screenshots/07-workstation-ou-assignment.png)

### Result

Successfully located and organized the WIN11-01 computer object under the Workstations OU.

---

## 08. Windows 11 Domain Authentication

Tested domain authentication using a newly created standard employee account on the Windows 11 Pro workstation.

### Test Account

| Setting | Value |
|---|---|
| Domain | CORP |
| Employee | Alex Morgan |
| Username | it.user01 |
| Workstation | WIN11-01 |

### Validation Commands

```cmd
whoami
hostname
whoami /groups
```

### Observed Results

| Command | Result |
|---|---|
| whoami | corp\it.user01 |
| hostname | WIN11-01 |
| whoami /groups | Included CORP\GG-IT-Users |

### Screenshot

![Windows 11 Domain User Authentication](screenshots/08-domain-user-authentication.png)

### Result

Successfully authenticated the Windows 11 workstation using the domain account CORP\it.user01.

Verified the logged-in identity, workstation hostname, and departmental security group membership.

---

## 09. Active Directory PowerShell Validation

Used the Active Directory PowerShell module to inspect and validate the directory structure, employee accounts, and security groups.

### 09a. Organizational Unit Enumeration

```powershell
Get-ADOrganizationalUnit -Filter * |
Select-Object Name, DistinguishedName
```

### 09b. Employee Account Enumeration

```powershell
Get-ADUser -Filter * -Properties Department |
Select-Object Name, SamAccountName, Department, Enabled |
Format-Table -AutoSize
```

### 09c. Security Group Enumeration

```powershell
Get-ADGroup -Filter 'Name -like "GG-*"' |
Select-Object Name, GroupScope, GroupCategory
```

### 09d. Security Group Membership Validation

```powershell
Get-ADGroupMember -Identity "GG-IT-Users" |
Select-Object Name, SamAccountName
```

```powershell
Get-ADPrincipalGroupMembership -Identity "it.user01" |
Select-Object Name
```

### Screenshot

![Active Directory PowerShell Validation](screenshots/09-active-directory-powershell-validation.png)

### Results

Successfully enumerated:

- Organizational Units
- Domain user accounts
- Global Security Groups
- Security group membership
- Employee account status

PowerShell provided an additional method of validating directory configurations outside the graphical administration interface.

---

## 10. Employee Directory CSV Export

Generated an employee directory report using PowerShell and exported the results into CSV format.

### PowerShell Command

```powershell
New-Item -ItemType Directory -Path C:\LabReports -Force

Get-ADUser -Filter * -Properties Department, Title |
Select-Object Name, SamAccountName, Department, Title, Enabled |
Export-Csv -Path C:\LabReports\AD-Users.csv -NoTypeInformation
```

### Report Information

The exported directory report contains the following attributes:

- Employee Name
- Active Directory Username
- Department
- Job Title
- Account Enabled Status

The report includes built-in Active Directory accounts as well as the sample employee accounts.

### Screenshot

![Active Directory Employee CSV Report](screenshots/10-employee-directory-csv-report.png)

### Result

Successfully generated and opened the Active Directory employee directory CSV report for administrative review.

---

## Final Validation Checklist

| Validation | Status |
|---|---|
| Organizational Unit Creation | Passed |
| Employee Account Creation | Passed |
| Employee Directory Configuration | Passed |
| Global Security Group Creation | Passed |
| Departmental Group Membership | Passed |
| Helpdesk Account Organization | Passed |
| Workstation OU Assignment | Passed |
| Windows 11 Domain Authentication | Passed |
| User Security Group Verification | Passed |
| PowerShell Active Directory Enumeration | Passed |
| Employee Directory CSV Export | Passed |

## Technical Skills Demonstrated

- Active Directory Users and Computers administration
- Organizational Unit management
- Employee account provisioning
- Department-based user organization
- Global Security Group management
- Security group membership administration
- Windows 11 domain authentication
- Workstation object management
- PowerShell Active Directory administration
- CSV data extraction and reporting
- Technical documentation

## Conclusion

Successfully expanded the existing Active Directory infrastructure into a department-based enterprise directory environment.

Configured six Organizational Units, employee accounts, and five Global Security Groups to support centralized identity organization and future access management.

Validated domain authentication from the Windows 11 workstation and used PowerShell to inspect Active Directory objects, group membership, and employee directory information.

This implementation establishes the foundation for delegated Helpdesk administration, account recovery, and centralized resource access management.

## Project Status

- **Phase 01:** Infrastructure Deployment and Baseline Validation - Completed
- **Phase 02:** Organizational Units and Identity Management - Completed
- **Next Phase:** Helpdesk Delegation and Account Administration

---

[Return to Main Project](../README.md)
