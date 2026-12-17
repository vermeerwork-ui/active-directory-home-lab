# Day 06 – Helpdesk Incident Simulation and Recovery

## 1. Project Overview

The objective of Day 06 was to validate essential Windows Server services, investigate common Help Desk issues, perform remote administration, and demonstrate backup and recovery procedures within the existing Active Directory environment.

This phase focused on:

- DNS troubleshooting and name resolution validation.
- DHCP lease renewal and configuration verification.
- Group Policy application and departmental drive mapping validation.
- Remote administration through Computer Management (MMC).
- Windows Server Backup configuration.
- Backup version verification and file recovery.

The implementation used Windows Server 2022, Windows 11 Pro, Oracle VirtualBox, and PowerShell for administrative diagnostics and validation.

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
| Client IP | 192.168.56.100 |
| DNS Server | 192.168.56.10 |
| DHCP Server | 192.168.56.10 |
| Backup Volume | F: |
| Backup Volume Label | AD-Backup |

---

## 3. DNS Troubleshooting and Resolution Validation

Performed DNS diagnostic checks from the Windows 11 domain-joined workstation to verify name resolution between WIN11-01 and DC01.

### DNS Client Configuration

Verified the workstation's network configuration and confirmed that the client was using the domain controller as its DNS server.

| Setting | Observed Value |
|---|---|
| Computer Name | WIN11-01 |
| Domain DNS Suffix | corp.example.test |
| IPv4 Address | 192.168.56.100 |
| Subnet Mask | 255.255.255.0 |
| DHCP Server | 192.168.56.10 |
| DNS Server | 192.168.56.10 |

### DNS Resolution Testing

Validated forward DNS resolution for the domain and domain controller.

```powershell
Resolve-DnsName corp.example.test -Server 192.168.56.10 -Type A -DnsOnly

Resolve-DnsName DC01.corp.example.test -Server 192.168.56.10 -Type A -DnsOnly
```

Reverse DNS resolution was also checked to confirm that the domain controller's IP address resolved to its fully qualified domain name.

```powershell
Resolve-DnsName 192.168.56.10 -Server 192.168.56.10 -Type PTR -DnsOnly
```

### Controlled DNS Failure Simulation

Performed a controlled DNS query using an incorrect DNS server address to demonstrate a common name-resolution failure.

```powershell
Resolve-DnsName DC01.corp.example.test -Server 192.168.56.250
```

The query returned a timeout because the specified DNS server was not providing the requested DNS response.

The workstation's actual DNS configuration remained unchanged.

### DNS Recovery Validation

Repeated the DNS query using the correct DNS server.

```powershell
Resolve-DnsName DC01.corp.example.test -Server 192.168.56.10
```

### Observed Results

| Validation | Result |
|---|---|
| Client DNS Configuration | 192.168.56.10 |
| Domain Forward Lookup | Successful |
| Domain Controller A Record | Successful |
| Reverse DNS Lookup | Successful |
| Controlled Incorrect DNS Query | Timeout reproduced |
| Query Using Correct DNS Server | Successful |

### Screenshot

**Controlled DNS Failure Simulation**

![Controlled DNS Failure Simulation](screenshots/01-controlled-dns-failure-simulation.png)

**DNS Recovery Validation**

![DNS Recovery Validation](screenshots/02-dns-recovery-validation.png)

### Result

Successfully validated forward and reverse DNS resolution and demonstrated the effect of querying an incorrect DNS server.

The successful lookup against the configured DNS server confirmed that the domain controller remained reachable through DNS.

---

## 4. DHCP Lease and Configuration Validation

Validated DHCP client configuration, lease renewal, and server-side lease information.

### DHCP Client Verification

Reviewed the Windows 11 workstation's network configuration and confirmed that DHCP was enabled.

The DHCP lease was renewed using:

```cmd
ipconfig /renew
```

The client configuration was subsequently inspected using:

```cmd
ipconfig /all
```

### Observed Client Configuration

| Setting | Result |
|---|---|
| DHCP Enabled | Yes |
| IPv4 Address | 192.168.56.100 |
| Subnet Mask | 255.255.255.0 |
| DHCP Server | 192.168.56.10 |
| DNS Server | 192.168.56.10 |
| DNS Suffix | corp.example.test |

The DHCP lease expiration time was updated following the renewal operation.

### DHCP Server Lease Verification

On DC01, verified the active lease assigned to WIN11-01.

```powershell
Get-DhcpServerv4Lease -ComputerName DC01 -ScopeId 192.168.56.0 |
Where-Object { $_.IPAddress -eq "192.168.56.100" } |
Format-List IPAddress,HostName,AddressState,LeaseExpiryTime
```

### DHCP Scope Configuration

Reviewed the active DHCP scope.

| Setting | Value |
|---|---|
| Scope Name | CORP-LAN |
| Scope ID | 192.168.56.0 |
| Start Range | 192.168.56.100 |
| End Range | 192.168.56.200 |
| Subnet Mask | 255.255.255.0 |
| Scope Status | Active |

### DHCP Scope Options

Verified the configured scope options for DNS and domain name distribution.

| Option ID | Setting | Configured Value |
|---|---|---|
| 51 | Lease Duration | 691200 seconds |
| 15 | DNS Domain Name | corp.example.test |
| 6 | DNS Servers | 192.168.56.10 |

### DHCP Service Validation

The DHCP Server service was verified as running on DC01.

```powershell
Get-Service DHCPServer
```

### Observed Results

- DHCP lease renewal completed.
- WIN11-01 retained its valid IPv4 configuration.
- The DHCP server recognized the workstation lease as Active.
- The configured DHCP scope was Active.
- DNS server and domain name options matched the lab configuration.
- DHCP Server service was Running.

### Screenshot

**DHCP Server Lease Verification**

![DHCP Server Lease Verification](screenshots/03-dhcp-server-lease-verification.png)

### Result

Successfully validated DHCP lease renewal, server-side lease assignment, DHCP scope configuration, and DNS distribution options.

---

## 5. Group Policy Application and Departmental Drive Mapping Validation

Reviewed the existing workstation and departmental Group Policy configurations implemented during Day 05.

The validation focused on confirming that the expected Group Policy Objects were applied to the domain-joined workstation and logged-in user.

### Computer Group Policy Validation

Verified the computer-side Group Policy application on WIN11-01.

```cmd
gpresult /r /scope computer
```

### Observed Results

| Setting | Result |
|---|---|
| Computer Name | WIN11-01 |
| Domain | corp.example.test |
| Group Policy Server | DC01.corp.example.test |
| Workstation Baseline GPO | Applied |
| Default Domain Policy | Applied |

### User Group Policy Validation

Signed in using the John Smith domain account and verified the departmental user policy.

```cmd
gpresult /r /scope user
```

The results confirmed that the following GPO was applied:

`GPO-Department-Drive-Mapping`

The user was identified as John Smith under the IT Department OU, with membership in the `GG-IT-Users` security group.

### Departmental Drive Mapping Validation

Verified the network drive assigned to the IT department user.

```powershell
Get-PSDrive -Name L

Test-Path L:\
```

### Observed Results

| Validation | Result |
|---|---|
| User | CORP\JohnSmith |
| Drive Letter | L: |
| Network Path | \\DC01\IT-Share |
| Drive Availability Test | True |

### Screenshot

**User Group Policy Results**

![User Group Policy Validation](screenshots/04-Departmental-share-access-validation.png)

**Departmental Drive Mapping Validation**

![Departmental Drive Mapping Validation](screenshots/05-departmental-drive-mapping-validation.png)

### Result

Successfully verified the application of the existing workstation baseline GPO and departmental drive-mapping GPO.

The IT user's L: network drive was accessible through the departmental SMB share.

---

## 6. Remote Administration Using Computer Management

Demonstrated remote administration of the domain controller through Microsoft Management Console (MMC).

### Remote Computer Management Configuration

Used Computer Management on WIN11-01 to establish a remote connection to DC01.

### Implementation Procedure

1. Opened Computer Management on the Windows 11 workstation.
2. Selected Connect to another computer.
3. Entered DC01 as the remote computer.
4. Authenticated using an authorized domain administrator account.
5. Expanded Services and Applications.
6. Opened the remote Services console.
7. Inspected the status of core domain services.

### Remote Service Validation

The remote Services console was used to inspect the following services on DC01.

| Service | Observed Status |
|---|---|
| Active Directory Domain Services | Running |
| Active Directory Web Services | Running |
| DNS Server | Running |
| DHCP Server | Running |
| DNS Client | Running |
| Windows Remote Management | Running |

### Validation Result

Successfully connected to the domain controller through Computer Management and opened its remote Services console.

The exercise demonstrated GUI-based remote server administration and inspection of critical Windows Server services.

### Additional WinRM Connectivity Checks

The Windows 11 client also completed the following connectivity checks:

```powershell
Test-NetConnection DC01 -Port 5985

Test-WSMan DC01
```

The TCP connection to port 5985 succeeded, and DC01 returned a WS-Management response.

Actual remote PowerShell command execution was not validated during this phase. The documented remote administration result is based on the successful Computer Management GUI connection.

### Screenshot

**Remote Computer Management Connection**

![Remote Computer Management](screenshots/06-remote-computer-management-dc01.png)

**Remote DNS and DHCP Service Validation**

![Remote DNS and DHCP Services](screenshots/07-remote-dns-dhcp-services-validation.png)

### Result

Successfully established remote Computer Management access to DC01 and inspected the status of its core Active Directory, DNS, and DHCP services.

---

## 7. Windows Server Backup Installation and Storage Configuration

Installed Windows Server Backup on DC01 and prepared a dedicated virtual disk for backup storage.

### Windows Server Backup Feature Installation

Installed the Windows Server Backup feature and its management tools.

```powershell
Install-WindowsFeature -Name Windows-Server-Backup -IncludeManagementTools

Get-WindowsFeature -Name Windows-Server-Backup
```

### Backup Storage Preparation

Created and attached a separate 25 GB dynamically allocated VirtualBox virtual disk.

The new disk was identified as Disk 1.

### Backup Disk Configuration

| Setting | Configuration |
|---|---|
| Disk Number | Disk 1 |
| Virtual Disk Capacity | 25 GB |
| Operational Status | Online |
| Partition Style | GPT |
| Drive Letter | F: |
| Volume Label | AD-Backup |
| File System | NTFS |
| Health Status | Healthy |

Initialized and prepared the new disk using PowerShell.

```powershell
Initialize-Disk -Number 1 -PartitionStyle GPT

New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter F |
Format-Volume -FileSystem NTFS -NewFileSystemLabel "AD-Backup" -Confirm:$false
```

### Storage Protection

The existing D: volume was preserved because it contains the departmental file-sharing structure.

The separate F: volume was used as the backup destination.

### Screenshot

**Backup Storage Volume Validation**

![Backup Storage Volume Validation](screenshots/08-backup-storage-volume-validation.png)

### Result

Successfully installed Windows Server Backup and prepared a separate NTFS backup volume without modifying the existing departmental storage volume.

---

## 8. Windows Server Backup Operation

Performed a Windows Server backup using the dedicated AD-Backup volume.

### Backup Configuration

The backup operation included the following volumes:

- System Reserved
- C: Windows Server system volume
- D: Departmental data volume
- Critical system volumes required for recovery

### Backup Command

```powershell
wbadmin start backup -backupTarget:F: -include:C:,D: -allCritical -quiet
```

### Backup Results

Windows Server Backup reported successful completion for the included volumes.

The backup operation completed successfully, and the Windows Server Backup log was generated.

### Backup Version Verification

Reviewed registered backup versions using:

```powershell
wbadmin get versions -backupTarget:F:
```

Two backup versions were registered:

| Backup Version | Version Identifier |
|---|---|
| Initial Backup | 12/17/2026-13:27 |
| Recovery Test Backup | 12/17/2026-13:46 |

The second backup was created after the recovery test file was added to D:.

### Backup Content Verification

Inspected the registered backup version using:

```powershell
wbadmin get items -version:12/17/2026-13:46 -backupTarget:F:
```

The command identified the backed-up volumes and recoverable components, including:

- System Reserved
- C: Windows Server volume
- D: Backup volume
- Active Directory application component
- Registry application component
- File Server Resource Manager application component

The backup version reported support for volume, file, application, System State, and Bare Metal Recovery.

### Screenshot

**Windows Server Backup Completion**

![Windows Server Backup Completed](screenshots/09-windows-server-backup-completed.png)

### Result

Successfully completed the Windows Server backup operation and verified that Windows Server Backup registered the backup versions on the separate AD-Backup volume.

---

## 9. File Recovery and Integrity Validation

Performed a controlled recovery exercise using a temporary test file.

The objective was to verify that a file included in the backup could be restored to a separate destination without overwriting existing departmental data.

### Recovery Test File

Created a temporary folder on the D: volume:

`D:\Recovery-Test`

Created a sample text file:

`Helpdesk-Recovery-Test.txt`

The test file contained:

```text
Active Directory Lab - Backup and Recovery Validation - December 17, 2026
```

A second backup was performed after the test file was created to ensure that it was included in the recovery version.

### File Recovery Procedure

Prepared a separate recovery destination:

`D:\Recovery-Restore-Test`

Restored the file from the second registered backup version.

```powershell
wbadmin start recovery -version:12/17/2026-13:46 -backupTarget:F: -itemType:File -items:D:\Recovery-Test\Helpdesk-Recovery-Test.txt -recoveryTarget:D:\Recovery-Restore-Test -quiet
```

### Recovery Results

| Recovery Item | Observed Result |
|---|---|
| Backup Version | 12/17/2026-13:46 |
| Original File | Helpdesk-Recovery-Test.txt |
| Recovery Destination | D:\Recovery-Restore-Test |
| Files Recovered | 1 |
| Bytes Recovered | 75 |
| Failed Files | 0 |

Windows Server Backup reported that the recovery operation completed successfully.

### File Integrity Validation

Verified the restored file and its contents.

```powershell
Get-Content "D:\Recovery-Restore-Test\Helpdesk-Recovery-Test.txt"
```

Compared the original and restored file contents.

```powershell
Compare-Object `
(Get-Content "D:\Recovery-Test\Helpdesk-Recovery-Test.txt") `
(Get-Content "D:\Recovery-Restore-Test\Helpdesk-Recovery-Test.txt")
```

The comparison returned no differences, confirming that the restored text matched the original file.

### Cleanup

After successful recovery validation, removed the temporary recovery test folders.

The WindowsImageBackup directory was retained, and the registered backup versions remained available.

### Screenshot

**Successful File Recovery and Integrity Validation**

![File Recovery and Integrity Validation](screenshots/10-file-recovery-integrity-validation.png)

### Result

Successfully restored a test file from the registered Windows Server backup to a separate recovery destination.

Verified that the recovered file existed and that its contents matched the original file.

---

## 10. Final Validation Summary

| Implementation | Validation Result |
|---|---|
| DNS Client Configuration | Passed |
| Forward DNS Resolution | Passed |
| Reverse DNS Resolution | Passed |
| Controlled DNS Failure Test | Demonstrated |
| DNS Recovery Validation | Passed |
| DHCP Client Lease Renewal | Passed |
| DHCP Server Lease Verification | Passed |
| DHCP Scope Configuration | Passed |
| DHCP Scope Options | Passed |
| DHCP Server Service | Running |
| Computer Group Policy Application | Passed |
| User Group Policy Application | Passed |
| Departmental Drive Mapping | Passed |
| Remote Computer Management | Passed |
| Remote Service Inspection | Passed |
| WinRM Connectivity Test | Passed |
| Windows Server Backup Installation | Passed |
| Backup Storage Preparation | Passed |
| Windows Server Backup Operation | Passed |
| Backup Version Verification | Passed |
| File Recovery | Passed |
| Restored File Integrity | Passed |

---

## 11. Scope and Limitations

The lab focused on DNS, DHCP, Group Policy validation, remote administration, and backup recovery.

Printer troubleshooting was not performed because no physical or network printer was configured in the current lab environment.

Remote PowerShell command execution was not validated. Remote administration was instead demonstrated through the successful Computer Management GUI connection to DC01.

The backup destination was a separate virtual disk attached to the same VirtualBox server environment. This exercise demonstrates local backup and file recovery procedures; it does not represent an off-site or production disaster-recovery solution.

The recovery exercise used a temporary test file rather than deleting or overwriting actual departmental files or Active Directory system data.

---

## 12. Technical Skills Demonstrated

- Windows Server 2022 administration
- DNS troubleshooting and resolution validation
- DHCP lease management and configuration verification
- Group Policy diagnostics
- Active Directory domain administration
- Departmental network drive validation
- Remote administration using Computer Management (MMC)
- Windows service inspection
- Windows Server Backup
- Backup storage preparation
- Backup version verification
- File restoration and integrity validation
- PowerShell diagnostics and administration
- Help Desk incident investigation
- Technical documentation

---

## 13. Conclusion

Successfully completed the Day 06 Helpdesk Incident Simulation and Recovery implementation within the Active Directory Enterprise Home Lab.

Validated DNS resolution, DHCP lease assignment, Group Policy application, and departmental network drive accessibility.

Demonstrated remote administration of the domain controller through Computer Management and verified the running status of critical Active Directory, DNS, and DHCP services.

Installed Windows Server Backup, prepared a separate backup volume, and completed server backup operations. A controlled file recovery exercise was performed using a registered backup version, with successful restoration and file integrity verification.

These activities provided practical experience in Windows Server troubleshooting, remote administration, service validation, and backup recovery procedures.

## 14. Day 06 Completion Status

**Status: Completed**

The planned DNS, DHCP, Group Policy, remote GUI administration, and backup recovery validations were completed. Printer troubleshooting and remote PowerShell command execution were outside the completed implementation scope.

### Seven-Day Implementation Progress

| Day | Implementation | Status |
|---|---|---|
| Day 01 | Infrastructure Deployment and Baseline Validation | Completed |
| Day 02 | Organizational Units and Identity Management | Completed |
| Day 03 | Help Desk Delegation and Account Administration | Completed |
| Day 04 | File Sharing and Access Control | Completed |
| Day 05 | Group Policy and Endpoint Configuration | Completed |
| Day 06 | Helpdesk Incident Simulation and Recovery | Completed |
| Day 07 | Final Validation and Documentation | Planned |

---

## Project Repository

[Return to Main Project](../README.md)

[View Day 01 – Infrastructure Deployment](../01-infrastructure-deployment/README.md)

[View Day 02 – Organizational Units and Identity Management](../02-organizational-units-identity-management/README.md)

[View Day 03 – Help Desk Delegation and Account Administration](../03-helpdesk-delegation-account-administration/README.md)

[View Day 04 – File Sharing and Access Control](../04-file-sharing-access-control/README.md)

[View Day 05 – Group Policy and Endpoint Configuration](../05-group-policy-endpoint-configuration/README.md)

[Active Directory Enterprise Home Lab – GitHub Repository](https://github.com/vermeerwork-ui/active-directory-home-lab)
