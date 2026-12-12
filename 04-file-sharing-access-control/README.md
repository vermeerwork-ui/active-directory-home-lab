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

### Screenshot Evidence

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

### Screenshot Evidence

![Domain Local Security Groups](screenshots/02-domain-local-security-groups.png)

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

### Screenshot Evidence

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

### Screenshot Evidence

![NTFS Permission Configuration](screenshots/04-ntfs-permission-configuration.png)

---

## 6. SMB Departmental Network Shares

The departmental folders were published as SMB network shares on the domain controller.

| Share Name | Local Folder Path | Network Share Path |
|---|---|---|
| `IT-Share` | `D:\Shares\IT` | `\\DC01\IT-Share` |
| `HR-Share` | `D:\Shares\HR` | `\\DC01\HR-Share` |
| `Finance-Share` | `D:\Shares\Finance` | `\\DC01\Finance-Share` |

These shares allow domain-connected Windows clients to access departmental resources over the network.

### Screenshot Evidence

![SMB Departmental Shares](screenshots/05-smb-departmental-shares.png)

---

## 7. SMB Share Permissions

Share-level permissions were configured for the departmental SMB shares.

| Security Principal | Share Permission |
|---|---|
| Authenticated Users | Change and Read |
| Domain Admins | Full Control |

The effective network access is determined by the combination of SMB share permissions and NTFS permissions.

Although Authenticated Users were granted Change and Read permissions at the share level, access to departmental folder contents remained controlled by the NTFS permissions assigned to the corresponding Domain Local Security Groups.

### Screenshot Evidence

![SMB Share Permission Verification](screenshots/06-smb-share-permission-verification.png)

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

**Screenshot Evidence**

![John Smith Departmental Access Control Testing](screenshots/07-departmental-access-control-testing.png)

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

**Screenshot Evidence**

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

**Screenshot Evidence**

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

The IT departmental share was mapped as a network drive
