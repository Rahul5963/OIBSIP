# Task 5
# Research Report: Social Engineering Attacks


> Note: This report is a concise, original GitHub-ready report covering the required topics.

## Introduction
Social engineering is the manipulation of people into revealing confidential information or performing actions that compromise security. Rather than exploiting software flaws, attackers exploit trust, fear, urgency, curiosity, and authority. According to Verizon's Data Breach Investigations Report (DBIR), the human element is involved in a large proportion of breaches, making social engineering one of the most effective attack vectors.

## Phishing
### Definition
Phishing is a fraudulent attempt to steal credentials or sensitive data by pretending to be a trusted entity.

### Types
- **Spear phishing** – Targeted attacks against specific individuals.
- **Whaling** – Targets executives and senior leaders.
- **Vishing** – Voice-call phishing.
- **Smishing** – SMS/text-message phishing.

### How it works
1. Attacker impersonates a trusted source.
2. Victim receives email/SMS/call.
3. Victim clicks a malicious link or opens an attachment.
4. Credentials or sensitive data are stolen.

### Case Study: RSA SecurID (2011)
Attackers sent a spear-phishing email titled "2011 Recruitment Plan" containing a malicious Excel attachment. Malware installed after the attachment was opened, leading to theft of information related to RSA SecurID and subsequent attacks on defense contractors.

### Prevention
1. Verify sender addresses.
2. Enable MFA.
3. Avoid unknown links/attachments.
4. Conduct regular phishing awareness training.

## Pretexting
Pretexting is an attack where the attacker creates a believable false identity or scenario to convince victims to reveal information.

### How attackers build a false scenario
- Gather background information.
- Impersonate a trusted role.
- Build credibility.
- Request confidential information.

### Case Study: Twitter Hack (2020)
Attackers socially engineered Twitter employees, obtained internal access, and hijacked high-profile accounts to promote a cryptocurrency scam.

### Prevention
1. Verify identities.
2. Follow identity verification procedures.
3. Apply least-privilege access.

## Baiting
Baiting tricks victims by offering something attractive.

### Physical baiting
- Infected USB drives.
- Malicious storage devices.

### Digital baiting
- Fake downloads.
- Pirated software.
- Fake antivirus tools.

### Case Study
Security awareness experiments repeatedly show that many employees plug unknown USB drives into workplace computers, demonstrating the effectiveness of curiosity-based attacks.

### Prevention
1. Never use unknown USB devices.
2. Download software only from trusted sources.
3. Use endpoint protection and disable AutoRun.

## Quid Pro Quo
Attackers offer a benefit (such as fake IT support) in exchange for sensitive information.

### Prevention
- Verify support personnel.
- Never share passwords.
- Report suspicious requests.

## Comparison Table

| Attack | Primary Target | Psychological Lever | Best Countermeasure |
|---|---|---|---|
| Phishing | Email users | Trust, urgency | MFA + awareness |
| Spear Phishing | Employees | Personalization | Security training |
| Whaling | Executives | Authority | Executive awareness |
| Vishing | Phone users | Fear | Identity verification |
| Smishing | Mobile users | Urgency | Avoid suspicious links |
| Pretexting | Employees | Trust | Verify identity |
| Baiting | Curious users | Curiosity | Avoid unknown media |
| Quid Pro Quo | Employees | Reciprocity | Never share credentials |

## Organizational Recommendations
1. Conduct regular security awareness training.
2. Run simulated phishing campaigns.
3. Enforce MFA.
4. Create a simple incident reporting process.
5. Review access permissions regularly.

## Conclusion
Social engineering exploits human behavior rather than technical weaknesses. Employee awareness, strong authentication, verification procedures, and a security-focused culture significantly reduce the risk of phishing, pretexting, baiting, and related attacks.

## References
1. CISA – Social Engineering Guidance.
2. SANS Reading Room – Social Engineering papers.
3. Verizon Data Breach Investigations Report (DBIR).
4. Wired – Twitter 2020 Hack coverage.
5. Dark Reading – Social engineering case studies.
