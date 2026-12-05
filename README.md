
# Active Directory Enterprise Home Lab

![Windows Server](https://img.shields.io/badge/Windows_Server-2022-0078D4)
![Windows 11](https://img.shields.io/badge/Windows_11-Pro-0078D4)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE)
![Status](https://img.shields.io/badge/Project-In_Progress-orange)

## Project Overview

A hands-on enterprise-style IT home lab built using Windows Server 2022, Windows 11 Pro, and Oracle VirtualBox.

This project simulates a corporate Windows domain environment to develop and demonstrate practical competencies in IT Helpdesk, Desktop Support, Active Directory administration, networking, and technical troubleshooting.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization Platform | Oracle VirtualBox |
| Server OS | Windows Server 2022 Standard Evaluation |
| Client OS | Windows 11 Pro |
| Domain Controller | DC01 |
| Client Workstation | WIN11-01 |
| Active Directory Domain | corp.example.test |
| Network | 192.168.56.0/24 |
| Network Type | Host-only |
| Server IP | 192.168.56.10 |

## Technologies Used

- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Dynamic Host Configuration Protocol (DHCP)
- Group Policy
- Windows PowerShell
- Windows Command Prompt
- TCP/IP Networking
- Oracle VirtualBox

## Project Roadmap

| Phase | Project | Status |
|---|---|---|
| Day 01 | [Active Directory Deployment and Baseline Validation](day-01-pre-hardening/README.md) | Completed |
| Day 02 | Active Directory Security Hardening | Planned |
| Day 03 | IT Helpdesk Troubleshooting Scenarios | Planned |

## Technical Skills Demonstrated

### Windows and Active Directory Administration

- Windows Server and Windows 11 Pro configuration
- Active Directory domain deployment
- Domain user and computer management
- Workstation domain integration
- Domain user authentication
- Computer secure channel validation
- Group Policy processing and verification

### Networking and Troubleshooting

- Static IPv4 configuration
- DNS forward and reverse lookup validation
- LDAP SRV record verification
- DHCP scope configuration
- DHCP client verification
- Domain time synchronization
- PowerShell-based diagnostics

## Project Documentation

### Day 01 – Deployment and Baseline Validation

Established a functional Active Directory environment with centralized identity management, DNS, DHCP, domain authentication, and Group Policy processing.

[View Day 01 Documentation and Screenshots](day-01-pre-hardening/README.md)

## Career Relevance

This project demonstrates technical competencies relevant to the following roles:

- IT Helpdesk Level 1
- IT Helpdesk Level 2
- IT Support Specialist
- Desktop Support Technician
- Technical Support Specialist
- Junior System Administrator

## Disclaimer

All configurations and activities were performed in a controlled virtual lab environment for educational and professional development purposes.
