# TASK 4 · Research Report: Common Network Security Threats

## Introduction
Modern organizations depend on computer networks to deliver business services, store information, and enable communication. As connectivity grows, attackers continuously develop techniques to exploit network weaknesses. Network security aims to protect the confidentiality, integrity, and availability of data by preventing unauthorized access, disruption, and manipulation. Understanding common network threats helps administrators design stronger defenses and reduce cyber risk.

---

# 1. Denial-of-Service (DoS) and Distributed Denial-of-Service (DDoS)

## Overview
A DoS attack overwhelms a service from a single source, while a DDoS attack uses thousands of compromised devices (a botnet) to generate massive traffic.

## How It Works
1. Attackers compromise devices.
2. Devices form a botnet.
3. The botnet floods the target.
4. Legitimate users cannot access the service.

## Real-World Example
The 2016 Dyn attack used the Mirai botnet to disrupt major websites including Twitter, Netflix, GitHub, and Reddit.

## Impact
- Service outages
- Revenue loss
- Customer dissatisfaction
- Operational disruption

## Mitigation
- DDoS protection services
- Firewalls and rate limiting
- Load balancing and redundant infrastructure

---

# 2. Man-in-the-Middle (MITM) Attacks

## Overview
A MITM attack occurs when an attacker secretly intercepts communication between two parties.

## Example
Attackers on unsecured public Wi-Fi can capture login credentials if traffic is not encrypted.

## Impact
- Credential theft
- Session hijacking
- Data manipulation

## Mitigation
- HTTPS/TLS encryption
- VPN on public networks
- Multi-factor authentication

---

# 3. IP Spoofing

Attackers forge source IP addresses to hide their identity or impersonate trusted systems. IP spoofing is commonly used in reflection and amplification attacks.

## Impact
- Bypass trust relationships
- DDoS amplification
- Difficult forensic analysis

## Mitigation
- Ingress/egress filtering
- Anti-spoofing router rules
- Network monitoring

---

# 4. DNS Poisoning (DNS Spoofing)

Attackers modify DNS responses or poison DNS caches, redirecting users to malicious websites.

## Example
The Kaminsky DNS cache poisoning vulnerability highlighted weaknesses in DNS infrastructure.

## Impact
- Credential theft
- Malware infections
- Fake website redirection

## Mitigation
- DNSSEC
- Patch DNS servers
- Monitor DNS logs

---

# Comparison Table

| Threat | Attack Vector | Who Is at Risk | Difficulty | Best Mitigation |
|---|---|---|---|---|
| DoS/DDoS | Traffic flooding | Online services | Medium | DDoS protection |
| MITM | Intercepted communication | Network users | Medium | TLS + VPN |
| IP Spoofing | Forged packets | Networks | Medium | Filtering |
| DNS Poisoning | DNS manipulation | Internet users | High | DNSSEC |

# Conclusion

### Key Takeaways
1. Use layered security controls.
2. Encrypt communications and patch systems regularly.
3. Monitor networks continuously and educate users.

# References
- NIST Cybersecurity Publications
- CISA Cybersecurity Guidance
- SANS Reading Room
- MITRE ATT&CK
- Krebs on Security
