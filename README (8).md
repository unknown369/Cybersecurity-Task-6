# Task 6 — Full Penetration Testing & Red Team Simulation

**Maincrafts Technology — Cybersecurity & Ethical Hacking Internship (MT8870)**
**Author:** Surya Prakash M U | Reg. No: 23BTCE174

## Overview

This project simulates a complete, authorised penetration test against **DVWA (Damn Vulnerable Web Application)**, running inside an isolated Kali Linux lab (NAT + Host-Only network). It walks the full attack lifecycle — reconnaissance, scanning, exploitation, privilege escalation, post-exploitation, and professional reporting — and maps each phase back to the industry-standard Cyber Kill Chain.

> ⚠️ All testing was performed only against an authorised, isolated lab target. No external or production systems were touched.

## Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Port scanning, service/version detection |
| Dirsearch | Hidden directory/file discovery |
| Nikto | Web server vulnerability scanning |
| Burp Suite | Intercepting/manipulating web requests |
| DVWA | Exploitation target |
| GTFOBins | Linux privilege escalation reference |

## Methodology

1. **Reconnaissance** — identified the target IP and confirmed the web service was reachable.
2. **Scanning** — Nmap, Dirsearch, and Nikto used to enumerate open ports, services, and hidden content.
3. **Exploitation** — demonstrated SQL Injection, Reflected XSS, and an unrestricted file upload flaw.
4. **Privilege Escalation** — enumerated SUID binaries, sudo rights, and cron jobs via an uploaded web shell.
5. **Post-Exploitation** — extracted `/etc/passwd` and enumerated local system accounts.
6. **Reporting** — findings compiled into a professional report with risk ratings and remediation steps.

## Key Findings

| Finding | Risk | Status |
|---|---|---|
| SQL Injection (DVWA SQLi module) | Critical | Exploited — full user table disclosed |
| Reflected XSS (DVWA XSS module) | High | Exploited — arbitrary script execution confirmed |
| Unrestricted File Upload | Critical | Exploited — PHP web shell uploaded and executed, RCE as `www-data` |
| Privilege Escalation (OS level) | Low / Informational | Attempted, not achieved — no exploitable SUID/sudo/cron vector found |

## Remediation Highlights

- Use parameterised queries / prepared statements to prevent SQL Injection.
- Sanitise and encode all user input before rendering it (XSS); apply a Content Security Policy.
- Enforce server-side file-type/content validation on uploads; store uploads outside the web root with execution disabled.
- Maintain least-privilege configuration and keep software patched to resist privilege escalation attempts.

## Deliverables

- Full penetration testing report (`Task6_Pentest_Report.docx`) — attack lifecycle writeup, lab setup, execution evidence, and a professional report with executive summary, risk ratings, impact analysis, and remediation.
- Evidence folder (`Task6_Evidence/`) — screenshots for every phase above.

## Disclaimer

This work was conducted strictly within an authorised internship lab environment for educational purposes. None of the techniques described here should be used against systems without explicit, written authorisation.
