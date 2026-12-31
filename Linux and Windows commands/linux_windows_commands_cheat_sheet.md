# 🐧🪟 Linux & Windows Commands Cheat Sheet

> **Offensive Security, CTF & VAPT Quick-Reference**
>
> A structured cheat sheet of essential **Linux**, **Windows CMD**, and **PowerShell** commands commonly used during enumeration, penetration testing, privilege escalation, and CTF labs.

---

## 📑 Table of Contents
- [🐧 Linux Commands](#-linux-commands)
- [🪟 Windows CMD Commands](#-windows-cmd-commands)
- [⚡ PowerShell Commands](#-powershell-commands)
- [🔄 Quick Side-by-Side Comparison](#-quick-side-by-side-comparison)

---

## 🐧 Linux Commands

### 📁 File & Directory Navigation

| # | Command | Description |
| :- | :--- | :--- |
| 1 | `pwd` | Show current working directory (file & user path) |
| 2 | `ls -la` | List all files and folders, including hidden files |
| 3 | `cd /path` | Change directory |
| 4 | `cat <file.txt>` | View the contents of a file |
| 5 | `less <file.txt>` | Read a large file page by page |
| 6 | `cp <source> <dest>` | Copy files or directories |
| 7 | `mv <source> <dest>` | Move or rename files and directories |
| 8 | `mkdir <dir_name>` | Create a new directory |
| 9 | `rm <file_name>` | Delete a file |
| 10 | `rm -rf <dir_name>` | Recursively force-remove an entire directory |
| 11 | `find / -name "<filename*>" 2>/dev/null` | Search for files across all directories from `/` (hiding permission errors) |
| 12 | `grep "password" file.txt` | Search for text inside a file |
| 13 | `cat hello.txt \| grep "pass"` | Pipe command output into `grep` to filter text |

### 👤 Users, Permissions & System Enumeration

| # | Command | Description |
| :- | :--- | :--- |
| 14 | `whoami` | Show the current user on the shell |
| 15 | `id` | Display current user ID (UID), group ID (GID), and groups |
| 16 | `sudo -l` | Check commands the current user is permitted to run with `sudo` |
| 17 | `hostname` | Display the machine's computer name |
| 18 | `uname -a` | Show OS, kernel version, and system architecture |
| 19 | `ps aux` | List all running processes |
| 20 | `chmod 600 <file>` | Change file/group permissions (`600` = owner read & write only) |

### 🌐 Networking & Remote Access

| # | Command | Description |
| :- | :--- | :--- |
| 21 | `ss -tulpn` / `netstat -tulpn` | Show active listening ports (`-t` TCP, `-u` UDP, `-l` listening, `-p` process, `-n` numeric) |
| 22 | `ip addr` / `ip a` / `ifconfig` | Display network interfaces & IP addresses (`ip addr` / `ip a` is modern) |
| 23 | `ip route` / `ip r` | View network routing table information |
| 24 | `curl <url>` | Make HTTP requests or download content |
| 25 | `ssh user@<ip>` | Connect to a remote host via SSH (e.g., `ssh user@10.0.0.5`) |

---

## 🪟 Windows CMD Commands

### 🖥️ System, Users & Processes

| # | Command | Description |
| :- | :--- | :--- |
| 1 | `hostname` | Display the system/computer name |
| 2 | `systeminfo` | Show detailed OS and system configuration information |
| 3 | `net user` | List local user accounts |
| 4 | `net localgroup` | Display local user groups |
| 5 | `tasklist` | List running processes and their PIDs |
| 6 | `taskkill /pid 2800` | Terminate a running process by its PID (e.g., `2800`) |
| 7 | `<command> /?` | Show help menu and documentation for a command |

### 🌐 Networking

| # | Command | Description |
| :- | :--- | :--- |
| 8 | `ipconfig` | Display basic IP address information |
| 9 | `ipconfig /all` | Show full network configuration (DNS, MAC, DHCP, etc.) |
| 10 | `netstat -ano` | Display active connections and listening ports with PIDs |
| 11 | `nslookup <ip or domain.com>` | Perform DNS lookups to resolve domain names or IP addresses |

### 📁 File & Directory Management

| # | Command | Description |
| :- | :--- | :--- |
| 12 | `dir` | List files and folders (equivalent to `ls` on Linux) |
| 13 | `dir /a` | List all files and folders, including hidden ones |
| 14 | `cd` | Change directory |
| 15 | `type <file.txt>` | Read and print the contents of a file |
| 16 | `where <python>` | Locate an executable or file in `PATH` (e.g., `python`) |
| 17 | `where /R D:\ "artex*"` | Recursively (`/R`) search drive `D:\` for all files matching `"artex*"` |
| 18 | `mkdir <dir_name>` | Create a new directory |
| 19 | `rmdir <dir_name>` | Remove a directory |

---

## ⚡ PowerShell Commands

| # | Command | Description |
| :- | :--- | :--- |
| 1 | `Get-Location` | Get the current working directory path |
| 2 | `Get-ChildItem` | List files and directories (equivalent to `ls` / `dir`) |
| 3 | `Get-Content <filename>` | Read the contents of a file |
| 4 | `Get-Process` | View all currently running processes |
| 5 | `Get-Service` | View all services and their running status |
| 6 | `Get-NetIPAddress` | Display IP address and network interface configurations |

---

## 🔄 Quick Side-by-Side Comparison

| Action | Linux | Windows CMD | PowerShell |
| :--- | :--- | :--- | :--- |
| Current directory | `pwd` | `cd` | `Get-Location` |
| List files | `ls -la` | `dir /a` | `Get-ChildItem` |
| Read file | `cat file.txt` | `type file.txt` | `Get-Content file.txt` |
| Find files | `find / -name file*` | `where /R C:\ "file*"` | `Get-ChildItem -Recurse` |
| Running processes | `ps aux` | `tasklist` | `Get-Process` |
| IP configuration | `ip addr` | `ipconfig /all` | `Get-NetIPAddress` |
| Listening ports | `ss -tulpn` | `netstat -ano` | `Get-NetTCPConnection` |

---

*Built for authorized security assessments, CTF competitions, and educational research only.*