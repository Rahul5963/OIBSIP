# TASK 6 · Research Report: The Importance of Patch Management

This report covers patch management, why timely patching is important, the vulnerability lifecycle, real-world examples (WannaCry and Equifax), consequences of delayed patching, the patch management lifecycle, best practices, challenges, and references.

## Introduction
Patch management is the process of identifying, testing, deploying and verifying software updates to reduce security vulnerabilities.

## Why Patches Matter
Vulnerabilities receive CVE identifiers and are prioritized using CVSS scores. Unpatched systems are attractive targets.

### WannaCry (2017)
WannaCry exploited the EternalBlue vulnerability despite Microsoft releasing a patch beforehand.

### Equifax (2017)
Equifax was breached through an unpatched Apache Struts vulnerability (CVE-2017-5638).

## Consequences
- Data breaches
- Ransomware
- Compliance violations
- Financial losses
- Reputation damage

## Patch Management Lifecycle
1. Discovery
2. Assessment
3. Testing
4. Deployment
5. Verification

## Best Practices
1. Inventory assets
2. Prioritize critical patches
3. Test patches
4. Automate deployment
5. Verify installation
6. Monitor continuously
7. Review regularly

## Challenges
Legacy systems, downtime concerns, testing requirements, and limited resources can delay patching. Organizations should use staging environments, maintenance windows, segmentation, and automation.

## References
- NIST SP 800-40
- CISA Patch Guidance
- MITRE CVE
- FIRST CVSS
