# Security career path

## Learning order (each step builds on the last)

1. **Computer and networking fundamentals**: OSI/TCP-IP, DNS, HTTP(S), TLS, subnets, ports,
   routing; Wireshark basics. (Professor Messer's free Network+ videos; "Computer Networking: A
   Top-Down Approach" by Kurose & Ross.)
2. **Linux and Windows administration**: shell, permissions, processes, services, logs; Active
   Directory basics for Windows environments. (OverTheWire *Bandit* for Linux.)
3. **Scripting**: Python and Bash (automation, parsing logs, small tools); PowerShell for Windows.
4. **Web fundamentals and web security**: how browsers, cookies, sessions and APIs work; then the
   OWASP Top 10. **PortSwigger Web Security Academy** (free, the best structured web-security
   course and labs).
5. **Cryptography concepts**: hashing vs encryption vs signing, symmetric/asymmetric, PKI,
   common misuses (not the maths in depth initially).
6. **Cloud**: IAM, networking, logging in one major cloud (AWS/Azure/GCP); shared-responsibility model.
7. **Defensive operations**: logging, SIEM queries, detection engineering, incident response,
   MITRE ATT&CK mapping.
8. **Specialise** (below).

## Legal practice platforms

PortSwigger Web Security Academy · TryHackMe (guided, beginner-friendly paths) · Hack The Box
(Academy + labs; harder) · OverTheWire · picoCTF (beginner CTF from Carnegie Mellon) · CyberDefenders
and LetsDefend (blue team / SOC) · Blue Team Labs Online · OWASP Juice Shop and DVWA (intentionally
vulnerable apps to run **locally**) · SANS Holiday Hack Challenge (free annually).

**Ethics and law**: only test systems you own or that explicitly authorise testing in writing
(a bug-bounty programme's scope, a CTF, a lab). Scanning or probing a real company's site
"to learn" is unauthorised access in the UAE (Federal Decree-Law No. 34 of 2021) and most
countries. Report found issues through the organisation's vulnerability disclosure policy or
`/.well-known/security.txt`.

## Career paths

| Path | Day to day | Typical entry route |
|---|---|---|
| SOC analyst (blue team) | Triage alerts, investigate, escalate incidents | Security+/CC + SIEM labs; most common entry job |
| Incident response / DFIR | Investigate breaches, forensics | From SOC; GIAC GCIH/GCFA later |
| Application security | Secure code review, threat modelling, developer enablement | From software development — a strong path for developers |
| Penetration testing / red team | Authorised attacks on clients' systems, reports | Labs + OSCP/PNPT/CPTS; portfolio of write-ups |
| Cloud security | IAM, posture management, secure architecture | Cloud certs + security fundamentals |
| GRC (governance, risk, compliance) | Policies, audits, ISO 27001, risk assessments | Less technical entry; ISO 27001 lead implementer/auditor |
| Security engineering | Build security tooling and controls | Strong engineering background |
| AI security | LLM app security, red-teaming models, AI governance | Emerging; app-security + ML knowledge; OWASP GenAI resources |

The US NIST **NICE Framework** (SP 800-181r1, with updated components) catalogues work roles,
tasks and skills — useful for planning which skills a target role needs.

## Certifications (prices approximate, 2026 — check vendor sites)

| Cert | Level | For | Notes |
|---|---|---|---|
| ISC2 Certified in Cybersecurity (CC) | Entry | Anyone | ISC2 has offered free training and exam vouchers in many periods |
| CompTIA Security+ (SY0-701) | Entry | SOC, general | Widely requested in job ads; ~US$400 exam |
| CompTIA CySA+ | Intermediate | SOC / analyst | |
| Blue Team Level 1 (Security Blue Team) | Entry-intermediate | SOC, hands-on | Practical exam |
| PortSwigger Burp Suite Certified Practitioner (BSCP) | Intermediate | Web app security | Hands-on, inexpensive |
| OSCP+ (OffSec PEN-200) | Intermediate | Pentesting | The benchmark pentest cert; 24-h practical exam; "OSCP+" since Nov 2024 expires after 3 years; ~US$1,700+ with course |
| PNPT (TCM Security) | Intermediate | Pentesting | Practical with report and debrief; cheaper |
| HTB CPTS / CDSA | Intermediate | Pentest / defensive | Practical, well regarded |
| AWS Certified Security – Specialty; Microsoft SC-200/AZ-500; Google Professional Cloud Security Engineer | Intermediate | Cloud | |
| GIAC (GSEC, GCIH, GCFA…) | Intermediate-advanced | Various | Highly respected; expensive (SANS courses) |
| CISSP | Advanced | Management/architecture | Needs 5 years' paid experience (or becomes Associate of ISC2) |
| ISO/IEC 27001 Lead Implementer/Auditor | Intermediate | GRC | Common in Gulf GRC roles |

Honest value: practical skills and demonstrable work beat a stack of entry certs. One
recognised entry cert (Security+ or CC) helps get past HR filters; after that, choose certs that
match the target role.

## Building evidence of skill

- Write-ups of retired labs/CTF boxes (respect platform rules on active content).
- A homelab: SIEM (Wazuh/Elastic), Active Directory lab, detection rules mapped to ATT&CK.
- For developers: secure your own projects publicly — threat model in the README, CI with secret
  scanning, dependency review and SAST, a `SECURITY.md` disclosure policy. This is
  application-security portfolio work.
- Bug bounty (HackerOne, Bugcrowd, Intigriti, YesWeHack): read scope and rules carefully; start
  with VDPs and wide-scope programmes; quality reports > volume.
- Contribute to open-source security tools or OWASP projects; give talks at local meetups
  (OWASP chapters exist in the UAE).

## UAE / GCC market notes

- Bodies: **UAE Cybersecurity Council** (national strategy), **Dubai Electronic Security Center
  (DESC)** (Dubai government security standards, e.g. ISR), TDRA's **aeCERT**, Abu Dhabi's
  **ADDA**. Saudi's **NCA** standards matter for regional roles.
- Demand for SOC, GRC (ISO 27001, NESA/IAS — the UAE Information Assurance Standards), cloud
  security and OT/ICS security (energy, utilities). Arabic + English is an advantage.
- Events: GISEC Global (Dubai, annual), Black Hat MEA (Riyadh), OWASP UAE chapter meetups.
