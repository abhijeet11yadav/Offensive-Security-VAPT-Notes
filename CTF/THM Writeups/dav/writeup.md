# 🚩 TryHackMe: Dav — CTF Writeup

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-9fef00?style=flat-square&labelColor=111111)
![Platform](https://img.shields.io/badge/Platform-TryHackMe-9fef00?style=flat-square&labelColor=111111)
![Type](https://img.shields.io/badge/Category-Boot2Root-9fef00?style=flat-square&labelColor=111111)
![Author](https://img.shields.io/badge/By-abhijeet11yadav-9fef00?style=flat-square&labelColor=111111)

> A boot2root machine for FIT and BSides Guatemala CTF. A great reminder that simple misconfigurations and basic enumeration often beat complex exploits.

---

## 📋 Overview

| Field | Details |
| :--- | :--- |
| **Room** | [Dav (TryHackMe)](https://tryhackme.com/room/bsidesgtthompson) *(replace with Dav room link)* |
| **OS** | Linux |
| **Key Topics** | WebDAV, Default Credentials, File Upload, `cadaver`, `sudo` Misconfiguration |
| **Tools Used** | OpenVPN, Nmap, Gobuster, `cadaver`, Netcat, PHP Reverse Shell |

---

## 🛠️ Step-by-Step Walkthrough

### 1. Connect via OpenVPN
First, connect to the TryHackMe network using your OpenVPN configuration file:

```bash
sudo openvpn <your-profile>.ovpn