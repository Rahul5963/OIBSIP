# 🛡️ Task 1 - Basic Network Scanning with Nmap

## 📌 Objective

The objective of this task is to perform a basic network scan using **Nmap** to identify open ports, detect running services, and analyze potential security risks on a local machine.

---

## 🛠️ Tools Used

- Nmap 7.99
- Windows PowerShell
- Windows 10
- Local Wi-Fi Network

---

## 📋 Commands Executed

### Check Nmap Installation

```powershell
nmap --version
```

### Display Local IP Address

```powershell
ipconfig
```

### Basic Scan

```powershell
nmap 192.168.100.56
```

### Service Version Detection

```powershell
nmap -sV 192.168.100.56
```

### OS Detection

```powershell
nmap -O 192.168.100.56
```

> **Note:** During my initial attempt, I mistakenly used `-0` (zero) instead of `-O` (capital O). The correct command for OS detection is shown above.

---

## 📂 Files Included

- `README.md`
- `nmap_scan_results_report.md`
- `basic_scan.png`
- `service_scan.png`
- `os_detection.png`

---

## 📊 Scan Summary

The scan identified several open TCP ports running Microsoft Windows services.

### Open Ports

| Port | Service |
|------|---------|
| 135 | MSRPC |
| 139 | NetBIOS-SSN |
| 445 | Microsoft-DS (SMB) |
| 554 | RTSP |
| 1024 | Microsoft RPC |
| 2869 | HTTPAPI / SSDP |
| 5357 | WSDAPI |
| 10243 | HTTPAPI |

Most of these services are standard Windows networking services. However, ports related to **SMB (445)** and **NetBIOS (139)** should be secured because they are commonly targeted by attackers.

---

## 🔒 Security Recommendations

- Keep Windows updated with the latest security patches.
- Enable Windows Firewall.
- Disable unused network services.
- Disable SMBv1 if it is enabled.
- Perform regular vulnerability and port scans.
- Restrict unnecessary inbound network access.

---

## 📸 Screenshots

This folder includes screenshots showing:

- Nmap installation verification
- Local IP configuration
- Basic Nmap scan
- Service version detection

---

## ⚖️ Ethical Use

Network scanning should only be performed on systems that you own or for which you have explicit authorization. This project was completed in a controlled environment for educational purposes as part of the **Oasis Infobyte Cyber Security Internship**.

---

## 👨‍💻 Author

**Rahul G**

B.E. CSE (Cyber Security)  
J.N.N. Institute of Engineering
