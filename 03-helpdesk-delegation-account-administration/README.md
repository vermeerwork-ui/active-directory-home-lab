# Day 03 – Help Desk Delegation and Account Administration

## Project Objective

Configure delegated Active Directory permissions to allow Help Desk technicians to perform routine employee account administration without requiring Domain Administrator privileges.

This phase builds on the Windows Server 2022 and Windows 11 Pro enterprise environment established during Day 01 and Day 02.

The implementation focuses on:

- Help Desk administrative delegation
- Employee password resets
- Account unlocking and recovery
- Domain password and account lockout policies
- Active Directory security group management
- Least-privilege access control
- PowerShell account administration and validation

## Lab Environment

| Component | Configuration |
|---|---|
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| Hypervisor | Oracle VirtualBox |
| Domain Controller | DC01 |
| Client Workstation | WIN11-01 |
| Forest Name | corp.example.test |
| Domain Name | corp.example.test |
| NetBIOS Domain | CORP |
| Server IP Address | 192.168.56.10 |
| DNS Server | 192.168.56.10 |
| DHCP Scope | 192.168.56.100 – 192.168.56.200 |
| Primary IT Employee | John Smith |
| Employee Username | JohnSmith |
| Help Desk Technician | Helpdesk Technician 01 |
| Help Desk Account | helpdesk01 |
| Help Desk Security Group | GG-Helpdesk |
| Test Employee | James Wilson |
| Test Employee Username | it.user02 |

## 01. Domain and Forest Configuration Verification

Verified the existing Active Directory domain and forest configuration using the Active Directory PowerShell module.

### PowerShell Commands

```powershell
Import-Module ActiveDirectory

Get-ADDomain

Get-ADForest
```

### Verified Configuration

| Property | Result |
|---|---|
| Domain | corp.example.test |
| Forest | corp.example.test |
| NetBIOS Name | CORP |
| Domain Controller | DC01.corp.example.test |
| Forest Mode | Windows2016Forest |
| Domain Mode | Windows2016Domain |

### Screenshot

![Domain Configuration Verification](screenshots/01-domain-configuration-verification.png)

### Result

Successfully verified the existing Active Directory domain and forest configuration before implementing delegated Help Desk administration.

---

## 02. Forest and Employee Account Verification

Verified the forest information and confirmed that the primary IT employee account was available for the password reset exercise.

### PowerShell Commands

```powershell
Get-ADForest

Get-ADUser -Identity "JohnSmith" |
Select-Object Name, SamAccountName, Enabled
```

### Employee Account Information

| Property | Value |
|---|---|
| Employee Name | John Smith |
| Username | JohnSmith |
| Domain | corp.example.test |
| Account Status | Enabled |

### Screenshot

![Forest and Employee Account Verification](screenshots/02-forest-and-employee-account-verification.webp)

### Result

Successfully verified the Active Directory forest and John Smith's enabled domain account.

---

## 03. Help Desk Account and Security Group Verification

Verified the dedicated Help Desk technician account and its associated Global Security Group.

The Help Desk account was previously created and organized under the HELPDESK Department Organizational Unit during Day 02.

### PowerShell Commands

```powershell
Get-ADUser -Identity "helpdesk01" |
Select-Object Name, SamAccountName, Enabled

Get-ADGroup -Identity "GG-Helpdesk" |
Select-Object Name, GroupScope, GroupCategory

Get-ADPrincipalGroupMembership "helpdesk01" |
Select-Object Name
```

### Verified Configuration

| Property | Result |
|---|---|
| Display Name | Helpdesk Technician 01 |
| Username | helpdesk01 |
| Account Status | Enabled |
| Security Group | GG-Helpdesk |
| Group Scope | Global |
| Group Category | Security |
| Group Membership | Domain Users, GG-Helpdesk |

### Screenshot

![Help Desk Account and Group Verification](screenshots/03-helpdesk-account-and-group-verification.webp)

### Result

Successfully verified the Help Desk account and confirmed its membership in GG-Helpdesk.

The security group was used as the delegation target rather than assigning administrative permissions directly to individual technicians.

---

## 04. Organizational Unit and Employee Placement

Reviewed the existing departmental Organizational Unit structure to determine the appropriate scope for Help Desk delegation.

The enterprise environment uses a parent Organizational Unit called Company Departments.

### Organizational Unit Structure

```text
corp.example.test
│
├── Company Departments
│   │
│   ├── IT Department
│   ├── HR Department
│   ├── FINANCE Department
│   └── HELPDESK Department
│
├── Domain Controllers
│
├── Workstations
│
└── Security Groups
```

### Employee Directory

| Employee | Username | Department |
|---|---|---|
| John Smith | JohnSmith | IT |
| Alex Morgan | it.user01 | IT |
| James Wilson | it.user02 | IT |
| Sarah Miller | hr.user01 | HR |
| Emily Davis | hr.user02 | HR |
| Michael Brown | finance.user01 | Finance |
| Daniel Clark | finance.user02 | Finance |

### John Smith's Distinguished Name

```text
CN=John Smith,
OU=IT Department,
OU=Company Departments,
DC=corp,
DC=example,
DC=test
```

### PowerShell Commands

```powershell
Get-ADOrganizationalUnit -Filter * |
Select-Object Name, DistinguishedName

Get-ADUser -Identity "JohnSmith" -Properties * |
Format-List Name, SamAccountName,
DistinguishedName, CanonicalName, ObjectGUID
```

### Screenshot

![Organizational Unit Structure](screenshots/04-organizational-unit-structure.png)

### Result

Successfully reviewed the departmental OU structure and confirmed that John Smith and James Wilson are located within the IT Department OU.

The IT, HR, and Finance departments were selected as the scope for Help Desk account administration.

---

## 05. Help Desk Delegation – Password Reset Permissions

Configured delegated administrative permissions using the Active Directory Delegation of Control Wizard.

The objective was to allow authorized Help Desk technicians to reset employee passwords without receiving unrestricted administrative privileges.

### Delegation Configuration

| Setting | Configuration |
|---|---|
| Delegation Target | GG-Helpdesk |
| Permission Type | Common delegated task |
| Delegated Task | Reset user passwords and force password change at next logon |
| Scope | IT Department OU, HR Department OU, FINANCE Department OU |

### Implementation Procedure

1. Opened Active Directory Users and Computers.
2. Selected the departmental Organizational Unit.
3. Opened the Delegation of Control Wizard.
4. Added GG-Helpdesk as the delegated security group.
5. Selected Reset user passwords and force password change at next logon.
6. Completed the delegation wizard.
7. Repeated the configuration for the IT, HR, and Finance departments.

### Screenshot Evidence

The original Delegation Wizard completion screens were not retained. Successful password reset testing and the resulting account changes are documented in the following sections.

### Result

Configured password-reset delegation for the GG-Helpdesk security group across the three departmental OUs.

---

## 06. Help Desk Delegation – Account Unlocking Permissions

Configured additional delegated permissions to allow Help Desk technicians to unlock employee accounts.

Unlike the common password-reset task, this required a custom delegation task using property-specific permissions.

### Delegation Configuration

| Setting | Configuration |
|---|---|
| Delegation Target | GG-Helpdesk |
| Task Type | Custom task to delegate |
| Object Scope | Only the following objects in the folder |
| Object Type | User objects |
| Permission Category | Property-specific |
| Read Permission | Read lockoutTime |
| Write Permission | Write lockoutTime |
| Scope | IT, HR, and Finance departmental OUs |

### Implementation Procedure

1. Opened the Delegation of Control Wizard.
2. Added GG-Helpdesk.
3. Selected Create a custom task to delegate.
4. Selected Only the following objects in the folder.
5. Selected User objects.
6. Enabled Property-specific permissions.
7. Selected Read lockoutTime.
8. Selected Write lockoutTime.
9. Completed the delegation wizard.

### Technical Explanation

The lockoutTime attribute stores information associated with an Active Directory account lockout.

The delegated read and write permissions allow Help Desk technicians to inspect and clear account lockout status on the user objects within the delegated scope.

### Screenshot Evidence

The original custom delegation wizard screenshots were not retained. The successful account unlocking operation and PowerShell verification are provided in the following sections.

### Result

Configured custom account-unlocking permissions for GG-Helpdesk across the IT, HR, and Finance departmental OUs.

---

## 07. Password Reset – John Smith

Tested the delegated password-reset permission using the Help Desk technician account.

### Test Scenario

An employee requires password assistance after being unable to access their corporate workstation.

### Authentication Context

Used the following command to launch Active Directory Users and Computers with Help Desk credentials for outgoing network authentication:

```cmd
runas /netonly /user:CORP\helpdesk01 "mmc.exe dsa.msc"
```

### Implementation Procedure

1. Opened Command Prompt on DC01.
2. Executed the runas command.
3. Entered the helpdesk01 password.
4. Opened Active Directory Users and Computers.
5. Navigated to Company Departments > IT Department.
6. Located John Smith.
7. Right-clicked the employee account and selected Reset Password.
8. Entered a temporary password.
9. Selected User must change password at next logon.
10. Confirmed the password reset.

### Screenshot

![John Smith Password Reset Success](screenshots/05-password-reset-success.webp)

### Result

Active Directory displayed the following confirmation:

"The password for John Smith has been changed."

This demonstrated successful password-reset execution through the Help Desk authenticated management session.

---

## 08. Mandatory Password Change at Next Logon

Validated the mandatory password-change setting applied during the password reset procedure.

### Implementation

After the password reset, attempted to sign in to the Windows 11 Pro client using the John Smith domain account.

The Windows login screen displayed the following message:

"The user's password must be changed before signing in."

John Smith completed the password-change process successfully.

### Screenshot

![John Smith Password Change](screenshots/06-johnsmith-password-change.webp)

### Result

Successfully demonstrated the employee password-change requirement after an administrator-assisted password reset.

---

## 09. Windows 11 Domain Authentication Validation

After changing the temporary password, verified that John Smith could successfully authenticate to the Windows 11 Pro domain-joined workstation.

### Validation Commands

```cmd
whoami

hostname

echo %LOGONSERVER%
```

### Observed Results

| Command | Actual Result |
|---|---|
| whoami | corp\johnsmith |
| hostname | WIN11-01 |
| echo %LOGONSERVER% | \\DC01 |

### Screenshot

![John Smith Domain Login Validation](screenshots/07-johnsmith-domain-login-validation.webp)

### Result

Successfully authenticated John Smith to the Windows 11 Pro workstation using the updated domain password.

Verified the logged-in identity, workstation hostname, and domain controller responsible for the logon session.

---

## 10. Domain Account Lockout Policy Configuration

Reviewed the existing domain password policy before implementing the account-unlocking exercise.

### Initial Configuration

The initial domain policy showed:

| Policy | Initial Value |
|---|---|
| Lockout Threshold | 0 – Disabled |
| Lockout Duration | 30 minutes |
| Lockout Observation Window | 30 minutes |
| Minimum Password Length | 7 characters |
| Password History Count | 24 passwords |

A LockoutThreshold value of 0 means automatic account lockout was disabled.

### PowerShell Command – Review Existing Policy

```powershell
Get-ADDefaultDomainPasswordPolicy |
Format-List LockoutThreshold,
            LockoutDuration,
            LockoutObservationWindow,
            MinPasswordLength,
            PasswordHistoryCount
```

### Fine-Grained Password Policy Verification

Checked for Fine-Grained Password Policies and verified the resultant policy for the test employee.

```powershell
Get-ADFineGrainedPasswordPolicy -Filter *

Get-ADUserResultantPasswordPolicy -Identity "it.user02"
```

No applicable Fine-Grained Password Policy was returned for the test account.

### Updated Account Lockout Policy

Configured the following settings for the lab:

| Policy | Updated Value |
|---|---|
| Lockout Threshold | 10 unsuccessful attempts |
| Lockout Duration | 15 minutes |
| Lockout Observation Window | 15 minutes |

### PowerShell Configuration

```powershell
Set-ADDefaultDomainPasswordPolicy `
-Identity "corp.example.test" `
-LockoutThreshold 10 `
-LockoutDuration "00:15:00" `
-LockoutObservationWindow "00:15:00"
```

### Policy Validation

```powershell
Get-ADDefaultDomainPasswordPolicy |
Format-List LockoutThreshold,
            LockoutDuration,
            LockoutObservationWindow
```

### Screenshot

![Domain Account Lockout Policy](screenshots/08-domain-account-lockout-policy.webp)

### Result

Successfully configured and verified the domain account lockout policy.

**Security consideration:** The Default Domain Password Policy affects all accounts governed by that policy across the domain. The new lockout settings were not limited to James Wilson.

---

## 11. Account Lockout Simulation – James Wilson

Simulated a common Help Desk incident involving an employee who cannot access their domain account after repeated unsuccessful sign-in attempts.

### Test Employee

| Property | Value |
|---|---|
| Employee | James Wilson |
| Username | it.user02 |
| Department | IT |
| Workstation | WIN11-01 |
| Account Status Before Test | Enabled |
| Account Lockout Status Before Test | Unlocked |

### Initial Account Verification

Before beginning the exercise, verified that the test account was enabled and not locked.

```powershell
Get-ADUser -Identity "it.user02" `
-Properties Enabled,LockedOut,badPwdCount,lockoutTime |
Format-List Name,SamAccountName,Enabled,
            LockedOut,badPwdCount,lockoutTime
```

### Simulation Procedure

1. Switched to the Windows 11 Pro login screen.
2. Selected Other User.
3. Entered CORP\it.user02.
4. Submitted incorrect passwords until the configured account lockout threshold was reached.
5. Observed the Windows sign-in error.
6. Returned to DC01 to verify the account status.

### Client-Side Result

Windows 11 displayed the message:

"The referenced account is currently locked out and may not be logged on to."

### PowerShell Verification

```powershell
Get-ADUser -Identity "it.user02" `
-Properties LockedOut,badPwdCount,lockoutTime |
Format-List Name,Enabled,LockedOut,badPwdCount,lockoutTime
```

### Observed Results

| Property | Result |
|---|---|
| Employee | James Wilson |
| Username | it.user02 |
| Enabled | True |
| LockedOut | True |
| badPwdCount | 10 |
| lockoutTime | Populated |

### Screenshots

![James Wilson Account Lockout](screenshots/09-james-wilson-account-lockout.webp)

![James Wilson Lockout PowerShell Validation](screenshots/10-james-wilson-lockout-powershell-validation.webp)

### Result

Successfully simulated and verified an Active Directory account lockout using the configured domain password policy.

---

## 12. Help Desk Account Unlocking – James Wilson

Used the delegated Help Desk permissions to unlock James Wilson's account.

### Implementation Procedure

1. Opened Command Prompt on DC01.
2. Launched Active Directory Users and Computers using the Help Desk network credentials.
3. Navigated to Company Departments > IT Department.
4. Opened James Wilson's account properties.
5. Selected the Account tab.
6. Checked Unlock account.
7. Applied the changes.
8. Verified the employee account status through PowerShell.

### Authentication Command

```cmd
runas /netonly /user:CORP\helpdesk01 "mmc.exe dsa.msc"
```

### PowerShell Validation

```powershell
Get-ADUser -Identity "it.user02" `
-Properties Enabled,LockedOut,badPwdCount,lockoutTime |
Format-List Name,SamAccountName,Enabled,
            LockedOut,badPwdCount,lockoutTime
```

### Final Verification

| Property | Result |
|---|---|
| Employee | James Wilson |
| Username | it.user02 |
| Enabled | True |
| LockedOut | False |
| badPwdCount | 0 |
| lockoutTime | 0 |

### Screenshots

![James Wilson Account Unlock](screenshots/11-james-wilson-account-unlock.webp)

![James Wilson Unlock PowerShell Validation](screenshots/12-james-wilson-unlock-powershell-validation.webp)

### Result

Successfully unlocked James Wilson's Active Directory account using the Help Desk authenticated management session.

PowerShell confirmed that the account was no longer locked and that the bad-password counter had reset.

---

## 13. Domain Administrator Membership Restriction

Verified that the Help Desk technician could not manage membership of the Domain Admins security group.

This test demonstrates the use of least-privilege access control.

### Implementation Procedure

1. Opened Active Directory Users and Computers using the Help Desk network credentials.
2. Navigated to the built-in Users container.
3. Opened Domain Admins Properties.
4. Selected the Members tab.
5. Inspected the existing membership and available management controls.

### Observed Results

- The only direct Domain Admins member displayed was Administrator.
- The Add and Remove buttons were disabled in the Help Desk authenticated management session.
- No membership changes were made.

### Screenshot

![Domain Admins Membership Restriction](screenshots/13-domain-admins-membership-restriction.webp)

### Result

The Help Desk management session did not provide the controls needed to modify Domain Admins membership.

No privileged group membership changes were performed.

---

## 14. Help Desk Privileged Group Membership Validation

Used PowerShell from the authorized administrative session on DC01 to verify the direct membership of Domain Admins and the Help Desk technician's group memberships.

### PowerShell Commands

**Check Domain Admins membership**

```powershell
Get-ADGroupMember -Identity "Domain Admins" |
Select-Object Name, SamAccountName
```

**Check Help Desk technician group membership**

```powershell
Get-ADPrincipalGroupMembership -Identity "helpdesk01" |
Select-Object Name
```

### Observed Results

**Domain Admins**

| Member | Username |
|---|---|
| Administrator | Administrator |

**Help Desk Technician**

| Group | Membership |
|---|---|
| Domain Users | Yes |
| GG-Helpdesk | Yes |
| Domain Admins | No |
| Account Operators | No |

### Screenshot

![Help Desk Privileged Group Membership Check](screenshots/14-helpdesk-privileged-group-membership-check.webp)

### Result

Successfully verified that helpdesk01 belonged to the intended Help Desk security group and was not a member of Domain Admins or Account Operators.

This supports the least-privilege design of the enterprise environment.

---

## Troubleshooting and Observations

| Issue | Investigation / Action | Result |
|---|---|---|
| RSAT installation failed on Windows 11 | Attempted installation using Add-WindowsCapability | Installation returned error 0x8024402C; continued using the management tools on DC01 |
| MMC could not open the ADUC console | Corrected the console command from dsm.msc to dsa.msc | Active Directory Users and Computers opened successfully |
| Account lockout was initially disabled | Reviewed the Default Domain Password Policy | Configured a threshold of 10 attempts |
| Employee account was locked | Inspected account status through PowerShell and Windows 11 | Confirmed James Wilson was locked |
| Employee could not sign in | Used delegated account-unlocking permissions | Successfully unlocked the account |

### Technical Lessons Learned

- A Help Desk technician should receive only the permissions required for assigned support duties.
- Active Directory delegation should be scoped to appropriate Organizational Units.
- Password reset and account unlocking are separate administrative tasks.
- Account lockout policies help control repeated unsuccessful sign-in attempts.
- PowerShell can be used to inspect user account status and verify administrative changes.
- A successful administrative operation should be followed by validation from the affected user or workstation.
- Privileged administrative groups should be protected from unauthorized membership changes.

### Evidence Limitation

The original Delegation of Control Wizard completion screenshots were not retained. The configuration is documented based on the completed wizard procedures and subsequent successful account administration tests.

The Event Viewer query for Event ID 4740 returned no matching event in the specified time window. The account lockout was therefore validated using the Windows 11 lockout message and Active Directory PowerShell properties rather than an Event Viewer record.

---

## Final Validation Checklist

| Implementation | Status |
|---|---|
| Active Directory domain verification | Passed |
| Forest verification | Passed |
| Help Desk account verification | Passed |
| GG-Helpdesk security group verification | Passed |
| Departmental OU verification | Passed |
| John Smith password reset | Passed |
| Mandatory password change at next logon | Passed |
| John Smith domain authentication | Passed |
| Domain account lockout policy configuration | Passed |
| James Wilson account lockout simulation | Passed |
| James Wilson account unlocking | Passed |
| Domain Admins membership restriction inspection | Passed |
| Help Desk privileged group membership verification | Passed |
| HR delegation configuration | Configured; functional test pending |
| Finance delegation configuration | Configured; functional test pending |

## Technical Skills Demonstrated

- Windows Server 2022 administration
- Active Directory Users and Computers
- Active Directory delegated administration
- Organizational Unit management
- Global Security Group administration
- Help Desk identity and access management
- User password reset
- Account lockout and recovery
- Domain password policy configuration
- PowerShell Active Directory administration
- Domain authentication troubleshooting
- Least-privilege access control
- Technical documentation and incident investigation

## Conclusion

Successfully implemented Help Desk delegation and account administration within a virtualized Windows enterprise environment using Windows Server 2022 and Windows 11 Pro.

Configured the GG-Helpdesk Global Security Group with delegated password-reset and account-unlocking permissions across the IT, HR, and Finance departmental Organizational Units.

Functionally validated the IT Department delegation by resetting John Smith's password, verifying the mandatory password change, simulating James Wilson's account lockout, and successfully unlocking his account.

Also reviewed Domain Admins membership restrictions and confirmed that the Help Desk technician was not a member of privileged administrative groups.

This phase demonstrates practical experience with Active Directory administration, user account recovery, delegated access control, and least-privilege security practices relevant to Help Desk Level 1 and Level 2 support roles.

## Seven-Day Implementation Progress

| Day | Implementation | Status |
|---|---|---|
| Day 01 | Infrastructure Deployment and Baseline Validation | Completed |
| Day 02 | Organizational Units and Identity Management | Completed |
| Day 03 | Help Desk Delegation and Account Administration | Completed |
| Day 04 | File Sharing and Access Control | Planned |
| Day 05 | Group Policy and Endpoint Configuration | Planned |
| Day 06 | Help Desk Incident Simulation and Recovery | Planned |
| Day 07 | Final Validation and Documentation | Planned |

---

[Return to Main Project](../README.md)

[View Day 01 – Infrastructure Deployment](../01-infrastructure-deployment/README.md)

[View Day 02 – Organizational Units and Identity Management](../02-organizational-units-identity-management/README.md)

