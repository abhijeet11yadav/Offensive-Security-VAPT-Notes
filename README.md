<div align="center">

<!-- HTB-Style Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:141D2B,100:1A2332&height=180&section=header&text=OFFENSIVE%20SECURITY%20%26%20VAPT&fontSize=36&fontColor=9FEF00&fontAlignY=38&desc=Methodology%20%7C%20Vulnerabilities%20%7C%20PrivEsc%20%7C%20Exploits%20%7C%20CTF%20Notes&descAlignY=62&descColor=A4B1CD" width="100%"/>

[![Status](https://img.shields.io/badge/STATUS-ACTIVE-9FEF00?style=for-the-badge&labelColor=141D2B)](./)
[![Focus](https://img.shields.io/badge/FOCUS-VAPT%20%7C%20CTF%20%7C%20RED%20TEAM-9FEF00?style=for-the-badge&labelColor=141D2B)](./)
[![Labs](https://img.shields.io/badge/LABS-HTB%20%26%20THM-9FEF00?style=for-the-badge&labelColor=141D2B)](./)
[![Maintainer](https://img.shields.io/badge/MAINTAINER-abhijeet11yadav-A4B1CD?style=for-the-badge&labelColor=141D2B)](https://github.com/abhijeet11yadav)

</div>

```bash
┌──(root㉿kali)-[~/offensive-security-notes]
└─# cat README.md
```

> **A personal offensive security knowledge base** documenting real-world **VAPT methodologies**, **vulnerability exploitation techniques**, **privilege escalation checklists**, **reverse shells**, and **CTF notes** collected during labs and assessments.

---

## `[+]` Repository Structure

```text
offensive-security-notes/
├── README.md
├── vapt-methodology/
│   ├── web-app-vapt.md
│   ├── api-testing.md
│   └── network-vapt.md
├── privilege-escalation/
│   ├── linux-privesc.md
│   └── windows-privesc.md
├── vulnerabilities/
│   ├── sqli.md
│   └── ssrf.md
├── exploits-and-payloads/
│   └── reverse-shells.md
└── tips-and-tricks/
    └── (cheatsheets & one-liners)
```

---

## `[+]` Module Index

### 01. VAPT Methodology
Structured, repeatable testing workflows for web applications, APIs, and internal/external networks.

| Module | File | Coverage |
| :--- | :--- | :--- |
| **Web Application VAPT** | [`web-app-vapt.md`](./vapt-methodology/web-app-vapt.md) | Recon, mapping, authentication, session, access control & OWASP Top 10 checks |
| **API Testing** | [`api-testing.md`](./vapt-methodology/api-testing.md) | REST/JSON enumeration, BOLA/IDOR, auth bypass, rate limits & Postman workflows |
| **Network VAPT** | [`network-vapt.md`](./vapt-methodology/network-vapt.md) | Host discovery, port scanning, service enumeration & vulnerability verification |

📂 **Browse Directory:** [`./vapt-methodology/`](./vapt-methodology/)

---

### 02. Privilege Escalation
Post-exploitation checklists for escalating from low-privileged user shells to `root` or `SYSTEM`.

| Platform | File | Key Vectors |
| :--- | :--- | :--- |
| **Linux PrivEsc** | [`linux-privesc.md`](./privilege-escalation/linux-privesc.md) | `sudo -l`, SUID/SGID binaries, cron jobs, capabilities, writable scripts & kernel exploits |
| **Windows PrivEsc** | [`windows-privesc.md`](./privilege-escalation/windows-privesc.md) | Token impersonation, unquoted service paths, weak permissions, registry & credential harvesting |

📂 **Browse Directory:** [`./privilege-escalation/`](./privilege-escalation/)

---

### 03. Vulnerabilities & Exploitation
Deep-dive notes covering detection, exploitation payloads, bypass tricks, and remediation guidance.

| Vulnerability | File | Notes |
| :--- | :--- | :--- |
| **SQL Injection (SQLi)** | [`sqli.md`](./vulnerabilities/sqli.md) | Error-based, UNION, Blind/Time-based payloads, filter bypasses & `sqlmap` usage |
| **Server-Side Request Forgery (SSRF)** | [`ssrf.md`](./vulnerabilities/ssrf.md) | Internal port scanning, cloud metadata access, IP bypasses & blind SSRF callbacks |

📂 **Browse Directory:** [`./vulnerabilities/`](./vulnerabilities/)

---

### 04. Exploits, Payloads & Tips
Quick-reference shells, one-liners, and time-saving tool tricks used during engagements and CTFs.

| Resource | File | Description |
| :--- | :--- | :--- |
| **Reverse Shells** | [`reverse-shells.md`](./exploits-and-payloads/reverse-shells.md) | Bash, Python, PHP, PowerShell, Netcat & TTY shell stabilization one-liners |
| **Tips & Tricks** | [`./tips-and-tricks/`](./tips-and-tricks/) | Burp Suite tricks, Nmap shortcuts, recon one-liners & CTF workflow notes |

---

## `[+]` Quick Workflow Reference

```text
[1] RECON ──▶ [2] ENUMERATION ──▶ [3] VULN DISCOVERY ──▶ [4] EXPLOITATION ──▶ [5] PRIVESC ──▶ [6] REPORT
```

| Stage | Primary Tools |
| :--- | :--- |
| **Recon & Scanning** | `nmap` · `gobuster` · `ffuf` · `whatweb` |
| **Web & API Testing** | `Burp Suite` · `Postman` · `curl` · `sqlmap` |
| **Exploitation & Access** | `Metasploit` · `cadaver` · `netcat` · `python3` |
| **Password Attacks** | `John the Ripper` · `Hashcat` · `hydra` |
| **Packet & Traffic Analysis** | `Wireshark` · `tcpdump` |

---

## `[+]` Legal Disclaimer

> **For educational and authorized testing purposes only.**  
> All methodologies, commands, and payloads documented in this repository are strictly intended for **authorized penetration testing**, **VAPT engagements**, and **controlled lab environments** (such as Hack The Box and TryHackMe). Unauthorized testing against systems without explicit written permission is illegal.

---

<div align="center">

![Footer](https://img.shields.io/badge/HAPPY%20HACKING-9FEF00?style=flat-square&labelColor=141D2B)
![Platform](https://img.shields.io/badge/TRYHACKME-abhijeetrashi46-A4B1CD?style=flat-square&labelColor=141D2B)
![GitHub](https://img.shields.io/badge/GITHUB-abhijeet11yadav-A4B1CD?style=flat-square&labelColor=141D2B)

</div>
