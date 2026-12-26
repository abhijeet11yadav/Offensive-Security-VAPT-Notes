<div align="center">

```text
 ██████╗ ███████╗███████╗███████╗███╗   ██╗███████╗██╗██╗   ██╗███████╗
██╔═══██╗██╔════╝██╔════╝██╔════╝████╗  ██║██╔════╝██║██║   ██║██╔════╝
██║   ██║█████╗  █████╗  █████╗  ██╔██╗ ██║███████╗██║██║   ██║█████╗  
██║   ██║██╔══╝  ██╔══╝  ██╔══╝  ██║╚██╗██║╚════██║██║╚██╗ ██╔╝██╔══╝  
╚██████╔╝██║     ██║     ███████╗██║ ╚████║███████║██║ ╚████╔╝ ███████╗
 ╚═════╝ ╚═╝     ╚═╝     ╚══════╝╚═╝  ╚═══╝╚══════╝╚═╝  ╚═══╝  ╚══════╝
                 ███████╗███████╗ ██████╗    ██╗   ██╗ █████╗ ██████╗ ████████╗
                 ██╔════╝██╔════╝██╔════╝    ██║   ██║██╔══██╗██╔══██╗╚══██╔══╝
                 ███████╗█████╗  ██║         ██║   ██║███████║██████╔╝   ██║   
                 ╚════██║██╔══╝  ██║         ╚██╗ ██╔╝██╔══██║██╔═══╝    ██║   
                 ███████║███████╗╚██████╗     ╚████╔╝ ██║  ██║██║        ██║   
                 ╚══════╝╚══════╝ ╚═════╝      ╚═══╝  ╚═╝  ╚═╝╚═╝        ╚═╝   
```

### **[ ⚡ OFFENSIVE SECURITY & VAPT KNOWLEDGE BASE ⚡ ]**

[![Status](https://img.shields.io/badge/STATUS-ACTIVE-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=white&labelColor=141D2B)](./)
[![Focus](https://img.shields.io/badge/FOCUS-VAPT_%7C_CTF-9FEF00?style=for-the-badge&logo=kalilinux&logoColor=white&labelColor=141D2B)](./)
[![Labs](https://img.shields.io/badge/LABS-HTB_%7C_THM-1A2332?style=for-the-badge&logo=tryhackme&logoColor=9FEF00&labelColor=141D2B)](./)
[![Shell](https://img.shields.io/badge/STYLE-TERMINAL-A4B1CD?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=141D2B)](./)
[![License](https://img.shields.io/badge/LICENSE-MIT-9FEF00?style=for-the-badge&labelColor=141D2B)](./)

*A structured, methodology-driven offensive security workspace for Penetration Testers, Red Teamers, and CTF Players.*

</div>

---

```bash
┌──(root㉿kali)-[~/offensive-security-notes]
└─# tree -L 2 --dirsfirst
```

```text
offensive-security-notes/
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
├── tips-and-tricks/
│   └── (cheatsheets & one-liners)
└── README.md
```

---

## `[+]` Navigation Matrix

### `01` · VAPT Methodology
> *Structured, repeatable testing workflows for web applications, APIs, and internal/external networks.*

| Module | File | Focus Areas |
| :--- | :--- | :--- |
| **Web Application VAPT** | [`web-app-vapt.md`](./vapt-methodology/web-app-vapt.md) | Recon, mapping, auth, session, access control & OWASP Top 10 |
| **API Testing** | [`api-testing.md`](./vapt-methodology/api-testing.md) | REST/JSON enumeration, BOLA/IDOR, auth bypass & rate limits |
| **Network VAPT** | [`network-vapt.md`](./vapt-methodology/network-vapt.md) | Host discovery, port scanning, service enum & vuln verification |

📂 **Directory:** [`./vapt-methodology/`](./vapt-methodology/)

---

### `02` · Privilege Escalation
> *Post-exploitation checklists for escalating from low-privileged shells to `root` or `SYSTEM`.*

| Platform | File | Key Vectors |
| :--- | :--- | :--- |
| **Linux PrivEsc** | [`linux-privesc.md`](./privilege-escalation/linux-privesc.md) | `sudo -l`, SUID/SGID, cron jobs, capabilities & kernel exploits |
| **Windows PrivEsc** | [`windows-privesc.md`](./privilege-escalation/windows-privesc.md) | Token impersonation, unquoted paths, weak perms & cred harvesting |

📂 **Directory:** [`./privilege-escalation/`](./privilege-escalation/)

---

### `03` · Vulnerabilities & Exploitation
> *Deep-dive notes covering detection, exploitation payloads, filter bypasses, and remediation.*

| Vulnerability | File | Coverage |
| :--- | :--- | :--- |
| **SQL Injection (SQLi)** | [`sqli.md`](./vulnerabilities/sqli.md) | Error, UNION, Blind/Time-based payloads, bypasses & `sqlmap` |
| **Server-Side Request Forgery (SSRF)** | [`ssrf.md`](./vulnerabilities/ssrf.md) | Internal scans, cloud metadata, IP bypasses & blind callbacks |

📂 **Directory:** [`./vulnerabilities/`](./vulnerabilities/)

---

### `04` · Exploits, Payloads & Tips
> *Quick-reference shells, one-liners, and time-saving tricks for live engagements and CTFs.*

| Resource | File | Description |
| :--- | :--- | :--- |
| **Reverse Shells** | [`reverse-shells.md`](./exploits-and-payloads/reverse-shells.md) | Bash, Python, PHP, PowerShell, Netcat & TTY stabilization |
| **Tips & Tricks** | [`./tips-and-tricks/`](./tips-and-tricks/) | Burp Suite tricks, Nmap shortcuts, one-liners & CTF notes |

---

## `[+]` Attack Lifecycle

```text
  [01] RECON ──▶ [02] ENUM ──▶ [03] DISCOVERY ──▶ [04] EXPLOIT ──▶ [05] PRIVESC ──▶ [06] REPORT
```

| Stage | Primary Arsenal |
| :--- | :--- |
| **Recon & Scanning** | `nmap` · `gobuster` · `ffuf` · `whatweb` |
| **Web & API Testing** | `Burp Suite` · `Postman` · `curl` · `sqlmap` |
| **Exploitation & Access** | `Metasploit` · `cadaver` · `netcat` · `python3` |
| **Password Attacks** | `John the Ripper` · `Hashcat` · `hydra` |
| **Traffic Analysis** | `Wireshark` · `tcpdump` |

---

## `[!]` Legal Disclaimer

> **For educational and authorized testing purposes only.**  
> All methodologies, commands, and payloads documented in this repository are strictly intended for **authorized penetration testing**, **VAPT engagements**, and **controlled lab environments** (such as Hack The Box and TryHackMe). Unauthorized access to systems without explicit written permission is illegal.

---

<div align="center">

![Happy Hacking](https://img.shields.io/badge/HAPPY_HACKING-9FEF00?style=flat-square&labelColor=141D2B)
![GitHub](https://img.shields.io/badge/GITHUB-abhijeet11yadav-A4B1CD?style=flat-square&logo=github&logoColor=white&labelColor=141D2B)
![TryHackMe](https://img.shields.io/badge/TRYHACKME-abhijeetrashi46-9FEF00?style=flat-square&logo=tryhackme&logoColor=white&labelColor=141D2B)

</div>
