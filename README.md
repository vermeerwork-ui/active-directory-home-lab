# Active Directory Enterprise Home Lab

![Windows Server](https://img.shields.io/badge/Windows_Server-2022-0078D4)
![Windows 11](https://img.shields.io/badge/Windows_11-Pro-0078D4)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Lab-183A61)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## Project Overview

I developed a virtualized Windows domain environment using Windows Server 2022, Windows 11 Pro, and Oracle VirtualBox to simulate enterprise IT infrastructure.

The project focuses on centralized identity management, network services, workstation administration, security configuration, and technical troubleshooting.

The seven implementation phases document the deployment, administration, access management, endpoint configuration, troubleshooting, recovery, and final portfolio review of the lab environment.

## Infrastructure Environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| Domain Controller | DC01 |
| Workstation | WIN11-01 |
| Active Directory Domain | corp.example.test |
| NetBIOS Domain | CORP |
| Network Type | Host-only |
| Network Address | 192.168.56.0/24 |
| Domain Controller IP | 192.168.56.10 |
| DNS Server | 192.168.56.10 |
| DHCP Server | 192.168.56.10 |

## Infrastructure Architecture

```mermaid
flowchart TD
    A["Physical Host - Oracle VirtualBox"]
    B["Host-only Network - 192.168.56.0/24"]
    C["DC01 - Windows Server 2022 - 192.168.56.10"]
    D["WIN11-01 - Windows 11 Pro"]
    A --> B
    B --> C
    B --> D
    C --> E["Active Directory Domain Services"]
    C --> F["DNS Server"]
    C --> G["DHCP Server"]
    D -. Domain Authentication .-> C
```

## Implementation Phases

| Phase | Implementation | Status |
|---|---|---|
| 01 | [Active Directory Infrastructure Deployment](01-infrastructure-deployment/README.md) | Completed |
| 02 | [Organizational Units and Identity Management](02-organizational-units-identity-management/README.md) | Completed |
| 03 | [Help Desk Delegation and Account Administration](03-helpdesk-delegation-account-administration/README.md) | Completed |
| 04 | [File Sharing and Access Control](04-file-sharing-access-control/README.md) | Completed |
| 05 | [Group Policy and Endpoint Configuration](05-group-policy-endpoint-configuration/README.md) | Completed |
| 06 | [Helpdesk Incident Simulation and Recovery](06-helpdesk-incident-simulation-recovery/README.md) | Completed |
| 07 | [Final Validation and Documentation](07-final-validation-documentation/README.md) | Completed |

## Technical Implementation

### Active Directory and Windows Administration

- Active Directory domain and forest deployment
- Domain controller configuration
- Domain user account provisioning
- Windows workstation domain integration
- Computer account and security group verification
- Domain authentication and secure channel validation
- Default Domain Policy baseline validation and Group Policy processing verification

### Network Services

- Virtual network configuration
- Static IPv4 addressing
- DNS forward and reverse resolution
- LDAP SRV record validation
- DHCP scope configuration
- Centralized client IP address assignment
- DHCP lease renewal and verification
- Domain time synchronization

### Group Policy and Endpoint Configuration

- Workstation firewall configuration through Group Policy
- Centralized departmental network drive mapping
- Group Policy Preferences configuration
- Security-group item-level targeting
- User and computer Group Policy application validation

### Administration, Troubleshooting, and Recovery

- Windows PowerShell network diagnostics
- Controlled DNS failure testing and resolution validation
- Remote administration using Computer Management
- WinRM connectivity validation
- Windows Server Backup feature installation and configuration
- Backup storage volume validation
- Backup version verification
- File restoration and recovery integrity validation

### Administration and Diagnostic Tools

- Active Directory Users and Computers
- Windows Server Manager
- DNS Manager
- DHCP Manager
- Group Policy Management
- Computer Management
- Windows Server Backup
- Windows PowerShell
- Windows Command Prompt
- Oracle VirtualBox

## Technical Documentation

### Infrastructure Deployment and Baseline Validation

The initial implementation established and validated a functional Windows domain environment supporting centralized authentication, DNS, DHCP, and Group Policy processing.

[View Technical Documentation and Implementation Evidence](01-infrastructure-deployment/README.md)

### Organizational Units and Identity Management

Expanded the Active Directory environment by creating departmental Organizational Units, provisioning employee accounts, and configuring Global Security Groups. Organized Helpdesk accounts and domain workstations, validated employee domain authentication, and performed Active Directory administration and employee directory reporting using PowerShell.

[View Day 02 Documentation and Implementation Evidence](02-organizational-units-identity-management/README.md)

### Help Desk Delegation and Account Administration

Configured delegated Active Directory permissions for Help Desk technicians, including employee password resets, account unlocking, and privileged group membership restrictions.

[View Day 03 Documentation and Implementation Evidence](03-helpdesk-delegation-account-administration/README.md)

### File Sharing and Access Control

Established departmental file-sharing resources using Active Directory security groups, AGDLP group nesting, NTFS permissions, and SMB network shares. Validated departmental access restrictions, network drive mapping, and SMB connectivity through Windows 11 and PowerShell.

[View Day 04 Documentation and Implementation Evidence](04-file-sharing-access-control/README.md)

### Group Policy and Endpoint Configuration

Implemented centralized workstation firewall configuration and automated departmental network drive mapping through Group Policy. Used Group Policy Preferences with security-group item-level targeting and validated policy application across IT, HR, and Finance users.

[View Day 05 Documentation and Implementation Evidence](05-group-policy-endpoint-configuration/README.md)

### Helpdesk Incident Simulation and Recovery

Performed Windows workstation and domain service troubleshooting, including DNS forward and reverse lookup validation, controlled DNS failure testing, DHCP lease renewal, and DHCP scope and lease verification. Validated Group Policy application and departmental drive mapping, tested remote administration and WinRM connectivity, and configured Windows Server Backup. Completed backup verification and file restoration testing to demonstrate recovery procedures.

[View Day 06 Documentation and Implementation Evidence](06-helpdesk-incident-simulation-recovery/README.md)

### Final Validation and Documentation

Reviewed and consolidated the seven-phase project documentation, confirmed the repository structure, and organized the completed implementation records into a GitHub portfolio. Existing technical evidence from Days 01–06 was retained in its respective phase folders without duplicating screenshots.

[View Day 07 Final Documentation and Portfolio Review](07-final-validation-documentation/README.md)

## Key Skills and Technologies

| Category | Skills and Technologies |
|---|---|
| Identity and Access Management | Active Directory, Organizational Units (OUs), User Account Provisioning, Global and Domain Local Security Groups, Delegated Administration |
| Windows Server Administration | Windows Server 2022, Active Directory Domain Services (AD DS), DNS, DHCP, SMB File Sharing |
| Access Control and Security | AGDLP Group Nesting, NTFS Permissions, SMB Share Permissions, Departmental Access Control, Group Policy |
| Windows Client Administration | Windows 11 Pro, Domain Joining, Domain Authentication, Network Drive Mapping |
| Scripting and Troubleshooting | Windows PowerShell, DNS Diagnostics, DHCP Lease Verification, WinRM, Network Connectivity Testing |
| Backup and Recovery | Windows Server Backup, Backup Version Verification, File Restoration, Recovery Validation |
| Remote Administration | Computer Management, Remote Services Administration, Windows Remote Management (WinRM) |
| Virtualization and Networking | Oracle VirtualBox, Host-only Networking, IPv4 Configuration, Virtual Machine Administration |

## Project Scope and Limitations

This infrastructure operates within an isolated virtual lab environment.

The implementation consists of a single domain controller and one domain-joined workstation. Production-scale redundancy, enterprise monitoring, and advanced security controls are outside the scope of this lab.

The backup destination is a separate virtual disk within the lab environment. It demonstrates backup and recovery procedures but does not provide offsite or independent disaster-recovery protection.

## Disclaimer

This project is a personal technical lab developed for practical experience in Windows infrastructure administration and IT support. All accounts, configurations, and network services operate within a simulated environment.
