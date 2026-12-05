
# Day 01 – Active Directory Deployment and Pre-Hardening Validation

## Project Objective

Deploy and validate a functional Windows domain environment using Windows Server 2022, Windows 11 Pro, and Oracle VirtualBox.

This lab establishes a baseline for future security hardening and IT Helpdesk troubleshooting scenarios.

## Lab Environment

| Component | Configuration |
|---|---|
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| Virtualization | Oracle VirtualBox |
| Domain Controller | DC01 |
| Client Workstation | WIN11-01 |
| Domain | corp.example.test |
| NetBIOS Domain | CORP |
| Network Type | Host-only |
| Network Address | 192.168.56.0/24 |
| Server IP | 192.168.56.10 |
| Client IP | 192.168.56.100 |
| DNS Server | 192.168.56.10 |
| DHCP Server | 192.168.56.10 |
| Domain User | CORP\JohnSmith |

## Network Topology

```mermaid
flowchart TD
    A["Physical Host - Oracle VirtualBox"]
    B["Host-only Network - 192.168.56.0/24"]
    C["DC01 - Windows Server 2022 - 192.168.56.10"]
    D["WIN11-01 - Windows 11 Pro - 192.168.56.100"]
    A --> B
    B --> C
    B --> D
    C --> E["Active Directory"]
    C --> F["DNS Server"]
    C --> G["DHCP Server"]
    D --> H["CORP - JohnSmith"]
```

---

## 01. VirtualBox Environment Setup

Created two virtual machines to simulate a corporate domain controller and employee workstation.

### Screenshot

![VirtualBox Environment](screenshots/01-virtualbox-environment.webp)

### Helpdesk Relevance

Virtual machine management and Windows operating system configuration.

---

## 02. Host-Only Network Configuration

Configured both virtual machines to communicate through the same isolated host-only network.

### 02a. Server Network Adapter

![Server Network Adapter](screenshots/02a-server-network-adapter.webp)

### 02b. Client Network Adapter

![Client Network Adapter](screenshots/02b-client-network-adapter.webp)

### 02c. VirtualBox DHCP Disabled

Disabled VirtualBox DHCP to prevent conflicts with the Windows Server DHCP service.

![VirtualBox DHCP Disabled](screenshots/02c-host-only-dhcp-disabled.webp)

### Result

Both virtual machines were configured to communicate within the same network.

### Helpdesk Relevance

Network adapter configuration and DHCP conflict prevention.

---

## 03. Server Static IPv4 Configuration

Configured a static IP address for the domain controller.

| Setting | Value |
|---|---|
| IPv4 Address | 192.168.56.10 |
| Subnet Mask | 255.255.255.0 |
| Preferred DNS | 192.168.56.10 |
| Default Gateway | Not configured |

### Screenshot

![Server Static IP Configuration](screenshots/03-server-ip-configuration.webp)

### Result

The server has a consistent IP address for providing Active Directory, DNS, and DHCP services.

### Helpdesk Relevance

TCP/IP configuration and network connectivity diagnostics.

---

## 04. Active Directory Deployment

Deployed Active Directory Domain Services and promoted DC01 to a domain controller for corp.example.test.

### Validation Commands

```powershell
Get-ADDomain
Get-ADForest
Get-ADDomainController
```

### Screenshot

![Active Directory Deployment](screenshots/04-active-directory-deployment.webp)

### Result

Successfully verified the domain, forest, and domain controller configuration.

### Helpdesk Relevance

Enterprise identity infrastructure and Active Directory administration.

---

## 05. DNS Resolution Validation

Validated DNS services to ensure that domain resources and services could be located correctly.

### Validation Commands

```cmd
nslookup -type=A dc01.corp.example.test. 192.168.56.10
nslookup 192.168.56.10 192.168.56.10
nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.example.test. 192.168.56.10
```

### Screenshot

![DNS Resolution Validation](screenshots/05-dns-resolution-validation.webp)

### Result

- Forward DNS resolution: Successful
- Reverse DNS resolution: Successful
- LDAP SRV record resolution: Successful

### Helpdesk Relevance

DNS troubleshooting, domain join diagnostics, and domain controller discovery.

---

## 06. DHCP Scope Configuration

Configured Windows Server DHCP to provide automatic IP address assignment.

| Setting | Value |
|---|---|
| Start IP Address | 192.168.56.100 |
| End IP Address | 192.168.56.200 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | 192.168.56.10 |
| DNS Domain | corp.example.test |

### Screenshot

![DHCP Scope Configuration](screenshots/06-dhcp-scope-configuration.webp)

### Result

Established a centralized DHCP address pool for client workstations.

### Helpdesk Relevance

DHCP administration and automatic IP address assignment troubleshooting.

---

## 07. Windows 11 DHCP Client Verification

Configured the Windows 11 Pro client to obtain its network configuration automatically.

### Validation Command

```cmd
ipconfig /all
```

### Screenshot

![Windows 11 DHCP Client Verification](screenshots/07-windows11-dhcp-client-verification.webp)

### Observed Results

| Setting | Result |
|---|---|
| DHCP Enabled | Yes |
| IPv4 Address | 192.168.56.100 |
| DHCP Server | 192.168.56.10 |
| DNS Server | 192.168.56.10 |

### Helpdesk Relevance

Client network diagnostics and DHCP lease verification.

---

## 08. Active Directory User Creation

Created a standard domain user through Active Directory Users and Computers (ADUC).

| Setting | Value |
|---|---|
| Display Name | John Smith |
| Username | JohnSmith |
| Domain | CORP |
| Security Group | Domain Users |
| Account Status | Enabled |

### Screenshot

![Active Directory User Creation](screenshots/08-active-directory-user-creation.webp)

### Helpdesk Relevance

Employee account provisioning and Active Directory user management.

---

## 09. Domain Join and User Authentication

Renamed the Windows 11 Pro workstation to WIN11-01 and joined it to corp.example.test.

Authenticated using the domain user account CORP\JohnSmith.

### Validation Commands

```cmd
whoami
hostname
echo %LOGONSERVER%
```

### Screenshot

![Domain User Authentication](screenshots/09-domain-user-authentication.webp)

### Observed Results

| Command | Result |
|---|---|
| whoami | corp\johnsmith |
| hostname | WIN11-01 |
| LOGONSERVER | DC01 |

### Helpdesk Relevance

Workstation domain integration and domain authentication troubleshooting.

---

## 10. Post-Domain Join Validation

Verified the workstation computer account, domain user account, security group membership, and domain time synchronization.

### Active Directory Validation

```powershell
Get-ADComputer -Identity "WIN11-01"
Get-ADUser -Identity "JohnSmith"
Get-ADPrincipalGroupMembership -Identity "JohnSmith"
```

### Time Synchronization Validation

```powershell
w32tm /query /source
w32tm /query /status
```

### Screenshot

![Post-Domain Join Validation](screenshots/10-post-domain-join-validation.webp)

### Results

- WIN11-01 computer account verified.
- John Smith domain account verified.
- Domain Users group membership verified.
- Time synchronization with DC01 verified.

### Helpdesk Relevance

PowerShell administration, account verification, and time synchronization diagnostics.

---

## 11. Computer Secure Channel Validation

Verified the trust relationship between the Windows 11 workstation and the Active Directory domain.

### Validation Commands

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name,Domain,PartOfDomain

Test-ComputerSecureChannel -Verbose
```

### Screenshot

![Computer Secure Channel Validation](screenshots/11-computer-secure-channel-validation.webp)

### Results

| Validation | Result |
|---|---|
| Computer Name | WIN11-01 |
| Domain | corp.example.test |
| PartOfDomain | True |
| Secure Channel | True |

### Helpdesk Relevance

Diagnosing workstation domain trust relationship issues.

---

## 12. Group Policy Application Validation

Verified computer and domain user Group Policy processing.

### 12.1 Computer Group Policy

```cmd
gpupdate /force
gpresult /r /scope computer
```

![Computer Group Policy Application](screenshots/12-group-policy-application-validation.webp)

### Result

- Computer policy update: Successful
- Policy source: DC01.corp.example.test
- Applied GPO: Default Domain Policy

### 12.2 Domain User Group Policy

Signed in as CORP\JohnSmith and executed:

```cmd
whoami
gpupdate /target:user /force
gpresult /r /scope user
```

![Domain User Group Policy Validation](screenshots/12a-user-group-policy-validation.webp)

![Domain User Group Policy Results](screenshots/12b-user-group-policy-results.webp)

### Result

- User policy processing: Successful
- Policy source: DC01.corp.example.test
- Security group: Domain Users
- Applied user-specific GPOs: N/A

No applicable user-specific GPOs were reported during the baseline configuration.

### Helpdesk Relevance

Group Policy diagnostics, policy refresh, and user context verification.

---

## Troubleshooting Experience

| Issue | Action | Result |
|---|---|---|
| Potential DHCP conflict | Disabled VirtualBox DHCP | Windows Server provided client IP configuration |
| Incorrect Group Policy user context | Executed user policy commands as the domain user | Correct domain user results obtained |
| Domain time synchronization | Configured domain hierarchy synchronization | DC01 identified as the time source |

## Final Validation Checklist

| Validation | Status |
|---|---|
| VirtualBox Environment | Passed |
| Host-Only Network Configuration | Passed |
| Static IPv4 Configuration | Passed |
| Active Directory Deployment | Passed |
| Forward DNS Resolution | Passed |
| Reverse DNS Resolution | Passed |
| LDAP SRV Resolution | Passed |
| DHCP Scope Configuration | Passed |
| Client DHCP Verification | Passed |
| Domain User Creation | Passed |
| Workstation Domain Join | Passed |
| Domain User Authentication | Passed |
| AD Computer Account Verification | Passed |
| Security Group Verification | Passed |
| Domain Time Synchronization | Passed |
| Computer Secure Channel | Passed |
| Computer Group Policy | Passed |
| Domain User Policy Processing | Passed |

## Technical Skills Demonstrated

- Windows Server administration
- Windows 11 Pro workstation administration
- Active Directory user and computer management
- DNS and DHCP configuration
- TCP/IP network diagnostics
- Domain authentication
- Computer trust relationship validation
- Group Policy diagnostics
- PowerShell administration
- Technical documentation

## Conclusion

Successfully deployed and validated a functional Active Directory environment using Windows Server 2022 and Windows 11 Pro.

The environment provides a foundation for future security hardening, organizational unit management, access control, and simulated IT Helpdesk troubleshooting scenarios.

## Project Status

Day 01: Completed

Next Phase: Day 02 - Active Directory Security Hardening

---

[Return to Main Project](../README.md)
