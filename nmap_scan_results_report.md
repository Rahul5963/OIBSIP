# Task 1 – Basic Network Scanning with Nmap

## Objective
Perform a basic network scan using Nmap to identify open ports and services.

## Tools Used
- Nmap 7.99
- Windows PowerShell
- Windows 10

## Installation
1. Install Nmap.
2. Verify with `nmap --version`.

## Target
IP: **192.168.100.56**

Commands:
- `nmap 192.168.100.56`
- `nmap -sV 192.168.100.56`

**Note:** The OS detection screenshot used `-0` instead of the correct `-O`, so OS detection was not completed.

## Open Ports
- 135/tcp – MSRPC
- 139/tcp – NetBIOS-SSN
- 445/tcp – Microsoft-DS (SMB)
- 554/tcp – RTSP
- 1024/tcp – RPC
- 2869/tcp – HTTPAPI/SSDP
- 5357/tcp – HTTPAPI/WSDAPI
- 10243/tcp – HTTPAPI

992 ports were closed.

## Security Analysis
**135:** Windows RPC; required by Windows but should not be exposed externally.

**139:** NetBIOS file sharing; disable if unused.

**445:** SMB service; high-value target if unpatched. Keep Windows updated.

**554:** RTSP streaming; disable if unnecessary.

**1024:** Dynamic Windows RPC port.

**2869, 5357, 10243:** Windows HTTPAPI/UPnP services; restrict if not needed.

## Recommendations
- Enable Windows Firewall.
- Install security patches.
- Disable unused services.
- Disable SMBv1.
- Scan systems regularly.

## Conclusion
The scan identified common Windows networking services. Proper firewall rules, patch management, and service hardening reduce the risk of exploitation.
