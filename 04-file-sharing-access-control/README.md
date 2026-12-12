# Day 04 – File Sharing and Access Control

## 1. Project Overview

The objective of Day 04 was to implement departmental file-sharing resources within the Active Directory environment and establish access restrictions based on department membership.

The implementation used Active Directory security groups, AGDLP group nesting, NTFS permissions, and Server Message Block (SMB) network shares.

The configuration allows authorized employees to access their respective departmental folders while restricting access to folders belonging to other departments.

### Lab Environment

| Component | Configuration |
|---|---|
| Domain | `corp.example.test` |
| NetBIOS Name | `CORP` |
| Domain Controller | `DC01` |
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 Pro |
| Client Computer | `WIN11-01` |
| File Storage Volume | `D:` |
| Volume Label | `Backup` |
| File System | NTFS |

---

## 2. Storage Volume and Departmental Folder Structure

A dedicated storage volume was used to organize departmental shared folders.

The storage volume was verified using PowerShell.

**Storage Configuration:**

- Drive Letter: `D:`
- Volume Label: `Backup`
- File System: NTFS
- Drive Type: Fixed
- Health Status: Healthy
- Available Space at Validation: 10.36 GB

The following departmental folders were created:

```text
D:\
└── Shares\
    ├── IT\
    ├── HR\
    └── Finance\
```

PowerShell `Test-Path` commands returned `True` for all three departmental folders, confirming that the directories existed.

### Screenshot

**Departmental Folder Structure**

![Departmental Folder Structure](screenshots/01-departmental-folder-structure.png)

**Final Storage and Share Path Validation**

![Final Storage and Share Path Validation](screenshots/11-final-storage-and-share-path-validation.png)

---

## 3. Active Directory Security Groups

Three Domain Local Security Groups were created to manage access to departmental shared folders.

| Domain Local Security Group | Assigned Department |
|---|---|
| `DL-IT-Share-RW` | IT |
| `DL-HR-Share-RW` | HR |
| `DL-Finance-Share-RW` | Finance |

These groups were used to assign departmental NTFS permissions rather than assigning permissions individually to every employee.

### Screenshot

![Domain Local Security Groups](screenshots/02-active-directory-security-groups.png)

---

## 4. AGDLP Group Nesting

The AGDLP model was implemented to organize access permissions.

AGDLP stands for:

- **A** – Accounts
- **G** – Global Groups
- **DL** – Domain Local Groups
- **P** – Permissions

Departmental Global Security Groups were nested into their corresponding Domain Local Security Groups.

| Global Security Group | Domain Local Security Group |
|---|---|
| `GG-IT-Users` | `DL-IT-Share-RW` |
| `GG-HR-Users` | `DL-HR-Share-RW` |
| `GG-Finance-Users` | `DL-Finance-Share-RW` |

This structure separates employee membership from resource permissions and makes departmental access administration easier to maintain.

### Screenshot

![Departmental Group Memberships](screenshots/03-departmental-group-memberships-gui.png)

---

## 5. NTFS Folder Permissions

NTFS permissions were configured on the departmental folders to control access at the file-system level.

The following permissions were applied:

| Security Principal | Permission |
|---|---|
| SYSTEM | Full Control |
| BUILTIN\Administrators | Full Control |
| Corresponding departmental Domain Local Group | Modify |

Each departmental Domain Local Security Group received Modify permissions on its corresponding folder.

Examples:

- `DL-IT-Share-RW` – Modify access to `D:\Shares\IT`
- `DL-HR-Share-RW` – Modify access to `D:\Shares\HR`
- `DL-Finance-Share-RW` – Modify access to `D:\Shares\Finance`

Existing inherited permissions were reviewed during configuration.

### Screenshot

![NTFS Permission Configuration](screenshots/04-ntfs-permissions-configuration.png)

---

## 6. SMB Departmental Network Shares

The departmental folders were published as SMB network shares on the domain controller.

| Share Name | Local Folder Path | Network Share Path |
|---|---|---|
| `IT-Share` | `D:\Shares\IT` | `\\DC01\IT-Share` |
| `HR-Share` | `D:\Shares\HR` | `\\DC01\HR-Share` |
| `Finance-Share` | `D:\Shares\Finance` | `\\DC01\Finance-Share` |

These shares allow domain-connected Windows clients to access departmental resources over the network.

### Screenshot

![SMB Departmental Shares](screenshots/05-server-manager-smb-shares.png)

---

## 7. SMB Share Permissions

Share-level permissions were configured for the departmental SMB shares.

| Security Principal | Share Permission |
|---|---|
| Authenticated Users | Change and Read |
| Domain Admins | Full Control |

The effective network access is determined by the combination of SMB share permissions and NTFS permissions.

Although Authenticated Users were granted Change and Read permissions at the share level, access to departmental folder contents remained controlled by the NTFS permissions assigned to the corresponding Domain Local Security Groups.

### Screenshot

![SMB Share Permission Verification](screenshots/10-smb-share-permissions-validation.png)

---

## 8. Departmental Access Control Testing

Access control was validated using three departmental employee accounts on the Windows 11 client.

The tests confirmed that employees could access their assigned departmental share while receiving an access-denied message when attempting to access other departments' shares.

### 8.1 IT Department – John Smith

**Account:** `JohnSmith`

**Global Security Group:** `GG-IT-Users`

| Departmental Share | Expected Access | Test Result |
|---|---|---|
| IT-Share | Allowed | Successful |
| HR-Share | Denied | Access Denied |
| Finance-Share | Denied | Access Denied |

John Smith successfully accessed the IT departmental share. Attempts to access the HR and Finance shares returned permission-denied messages.

**Screenshot**

**IT Share - Access Allowed**

![John Smith Departmental Access Control Testing](screenshots/07a-unauthorized-hr-share-access.png)

**HR Share – Access Denied**

![John Smith Departmental Access Control Testing](screenshots/07-unauthorized-hr-share-access.png)

**Finance Share – Access Denied**

![John Smith Departmental Access Control Testing](screenshots/07b-unauthorized-hr-share-access.png)

### 8.2 Finance Department – Michael Brown

**Account:** `finance.user01`

**Global Security Group:** `GG-Finance-Users`

| Departmental Share | Expected Access | Test Result |
|---|---|---|
| Finance-Share | Allowed | Successful |
| IT-Share | Denied | Access Denied |
| HR-Share | Denied | Access Denied |

Michael Brown successfully accessed the Finance departmental share and viewed the `Finance-Access-Test.txt` file.

Attempts to access the IT and HR shares returned Windows network permission errors.

**Screenshot**

**Finance Share – Access Allowed**

![Finance Share Access Allowed - Michael Brown](screenshots/12-finance-share-access-allowed-michael-brown.png)

**IT Share – Access Denied**

![IT Share Access Denied - Michael Brown](screenshots/13-it-share-access-denied-michael-brown.png)

**HR Share – Access Denied**

![HR Share Access Denied - Michael Brown](screenshots/14-hr-share-access-denied-michael-brown.png)

### 8.3 HR Department – Sarah Miller

**Account:** `hr.user01`

**Global Security Group:** `GG-HR-Users`

| Departmental Share | Expected Access | Test Result |
|---|---|---|
| HR-Share | Allowed | Successful |
| IT-Share | Denied | Access Denied |
| Finance-Share | Denied | Access Denied |

Sarah Miller successfully accessed the HR departmental share and viewed the `HR-Access-Test.txt` file.

Attempts to access the IT and Finance shares returned Windows network permission errors.

**Screenshot**

**HR Share – Access Allowed**

![HR Share Access Allowed - Sarah Miller](screenshots/15-hr-share-access-allowed-sarah-miller.png)

**IT Share – Access Denied**

![IT Share Access Denied - Sarah Miller](screenshots/16-it-share-access-denied-sarah-miller.png)

**Finance Share – Access Denied**

![Finance Share Access Denied - Sarah Miller](screenshots/17-finance-share-access-denied-sarah-miller.png)

### Access Control Test Summary

| Employee | Department | Authorized Share | Unauthorized Shares |
|---|---|---|---|
| John Smith | IT | IT-Share | HR-Share, Finance-Share |
| Michael Brown | Finance | Finance-Share | IT-Share, HR-Share |
| Sarah Miller | HR | HR-Share | IT-Share, Finance-Share |

**Validation Result:** All three departmental accounts demonstrated the expected access behavior in the documented tests.

---

## 9. Network Drive Mapping

The IT departmental share was mapped as a network drive on the Windows 11 client.

| Drive Letter | Network Share | Configuration |
|---|---|---|
| `L:` | `\\DC01\IT-Share` | Persistent Mapping |

The drive was configured using the following command:

```cmd
net use L: \\DC01\IT-Share /persistent:yes
```

The persistent mapping allows the network drive to remain configured across user sessions.

No additional HR or Finance network drive mappings were configured as part of this implementation.

### Screenshot

![IT Network Drive Mapping](screenshots/09-network-drive-mapping-validation.png)

---

## 10. SMB Network Connectivity Validation

Network connectivity to the SMB service on the domain controller was tested from the Windows 11 client.

The following PowerShell command was executed:

```powershell
Test-NetConnection DC01 -Port 445
```

**Validation Result:**

```text
TcpTestSucceeded : True
```

This confirmed that the Windows 11 client could establish a TCP connection to the SMB service on DC01 through port 445.

### Screenshot

![SMB Network Connectivity Validation](screenshots/13-smb-connectivity-validation.png)

---

## 11. PowerShell Configuration and Validation

PowerShell was used to verify the storage volume, departmental folders, SMB shares, group memberships, NTFS permissions, and network connectivity.

### Verify Storage Volume

```powershell
Get-Volume -DriveLetter D
```

### Verify Departmental Folder Existence

```powershell
Test-Path "D:\Shares\IT"
Test-Path "D:\Shares\HR"
Test-Path "D:\Shares\Finance"
```

### Verify SMB Shares

```powershell
Get-SmbShare | Select-Object Name,Path,Description
```

### Verify SMB Share Permissions

```powershell
Get-SmbShareAccess -Name "IT-Share"
Get-SmbShareAccess -Name "HR-Share"
Get-SmbShareAccess -Name "Finance-Share"
```

### Verify NTFS Permissions

```powershell
Get-Acl "D:\Shares\IT" | Format-List Owner,AccessToString

Get-Acl "D:\Shares\HR" | Format-List Owner,AccessToString

Get-Acl "D:\Shares\Finance" | Format-List Owner,AccessToString
```

### Verify Domain Local Group Memberships

```powershell
Get-ADGroupMember -Identity "DL-IT-Share-RW"

Get-ADGroupMember -Identity "DL-HR-Share-RW"

Get-ADGroupMember -Identity "DL-Finance-Share-RW"
```

### Verify SMB Network Connectivity

```powershell
Test-NetConnection DC01 -Port 445
```

### Screenshot

![PowerShell Departmental Share Validation](screenshots/11-final-storage-and-share-path-validation.png)
![PowerShell Departmental Share Validation](screenshots/10-smb-share-permissions-validation.png)
![PowerShell Departmental Share Validation](screenshots/11-ntfs-permissions-powershell-validation.png)
![PowerShell Departmental Share Validation](screenshots/12-agdlp-membership-powershell-validation.png)
![PowerShell Departmental Share Validation](screenshots/13-smb-connectivity-validation.png)

---

## 12. Implementation Results

The Day 04 implementation established departmental file-sharing resources with access restrictions based on Active Directory security group membership.

The following tasks were completed:

- Configured the `D:` NTFS storage volume for departmental shared folders.
- Created IT, HR, and Finance departmental directories.
- Created three Domain Local Security Groups for departmental resource access.
- Implemented AGDLP group nesting using the existing Global Security Groups.
- Configured NTFS permissions for departmental folders.
- Created three SMB network shares on DC01.
- Configured SMB share-level permissions.
- Tested departmental access using John Smith, Michael Brown, and Sarah Miller.
- Confirmed authorized access and unauthorized access denial for all three tested accounts.
- Configured persistent network drive mapping for the IT share.
- Verified SMB connectivity using PowerShell.

## 13. Skills Demonstrated

This implementation provided practical experience in:

- Windows Server file and folder administration
- NTFS permission management
- SMB file-sharing configuration
- Active Directory security group administration
- AGDLP access management
- Department-based access control
- Windows 11 network share access
- Network drive mapping
- PowerShell validation and troubleshooting
- Basic enterprise file server administration

These tasks reflect common IT support and infrastructure responsibilities involving employee access, shared resources, and departmental permissions.

---

## 14. Day 04 Completion Status

**Status: Completed**

The departmental file-sharing environment was configured and validated using three employee accounts from IT, HR, and Finance.

The successful and denied access tests demonstrated that departmental resource access was being controlled through the configured Active Directory group structure and NTFS permissions.

**Next Implementation Phase:**

Day 05 – Group Policy and Endpoint Configuration

Planned activities include custom user and computer Group Policy Objects, OU policy linking, security filtering, drive mapping, and Group Policy application validation.

---

## Project Repository

[Active Directory Home Lab – GitHub Repository](https://github.com/vermeerwork-ui/active-directory-home-lab)
