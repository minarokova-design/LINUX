# 02 — Finding Files: Drills

## Part 1 — locate vs find

**Create a file and run locate before updatedb. What happens?**  
locate did not return any result because the database was not initialized.

**After running updatedb, does locate find the file?**  
Yes — /home/kali/secret-audit-2024.txt

**Does find locate the file immediately?**  
Yes — /home/kali/secret-audit-2024.txt

**Why does locate not find new files immediately, but find does?**  
locate uses a database that is only updated periodically, while find searches the filesystem in real time.

---

## Part 2 — Find by Name

**Search for all .conf files. How many?**  
Many configuration files were found across the system.

**Files in /etc (top-level) containing "ssh"?**  
/etc/ssh

**.log files in /var/log starting with "a"?**  
/var/log/alternatives.log  
/var/log/nginx/access.log  
/var/log/apache2/access.log  
/var/log/auth.log  

**Search for README / README.md files**  
Multiple results in system and tool directories (e.g., metasploit, davtest, spike).

**Files containing "2024"**  
/home/kali/secret-audit-2024.txt  
Various exploitdb files  

---

## Part 3 — File Types

**Directories named .ssh**  
No results found

**Symbolic links in /usr/bin**  
740

**Regular files in /etc ending with .d**  
No results found

**Named pipes (FIFOs)**  
Examples found in /run and system directories

**Sockets on the system**  
Examples found in /tmp, /run, and system services

---

## Part 4 — Permission Auditing

**SUID binaries (first 10)**  
Examples include pkexec, passwd, sudo, mount

**Identify the "s" in permissions**  
rws indicates SUID — the file runs with the owner's privileges (root)

**Number of SGID binaries**  
24

**World-writable files (excluding /proc and /sys)**  
No results found

**Files with permission 777**  
No results found

**Files in /tmp with 777 permissions**  
No results found

**Root-owned SUID files**  
Examples: /usr/bin/pkexec, /usr/bin/passwd, /usr/bin/sudo

**World-writable files in /home**  
No results found

**Security risk explanation**  
World-writable files allow any user to modify content, which can lead to privilege escalation or malicious code injection.

---

## Part 5 — Ownership

**Files in home not owned by you**  
No results found

**Files not owned by root, nobody, or daemon**  
Mostly process-related files in /proc

**Orphaned files**  
No results found

**Files owned by user kali**  
37487

---

## Part 6 — Time-Based Searching

**Files in /var/log modified in last 1 day**  
Examples: apt logs, syslog, dpkg.log

**Files in /tmp modified in last 60 minutes**  
No results found

**Files in /home older than 30 days**  
Various configuration files in ~/.config

**Files newer than a reference file**  
Mostly dynamic files in /dev and /proc

**Files modified in last 24h and larger than 1 MB**  
System journal logs and apt cache files

---

## Part 7 — Using -exec

**Detailed info for .conf files in /etc**  
Displayed with ls -l

**Count lines in .sh files**  
/home/kali/lab/scan.sh → 1 line

**.tmp files in /tmp**  
No results found

**.log files in /var/log (last 24h) with line counts**  
Various logs with different sizes

---

## Part 8 — Complex Searches

**Files in /etc not world-readable**  
Includes sensitive files like /etc/shadow-

**Recent SUID binaries in /usr/bin**  
No results found

**World-writable files in /tmp modified recently**  
No results found

**Files in /home not ending in .txt or .pdf**  
Mostly hidden config and cache files

**Symbolic links in /usr/bin pointing outside /usr**  
/opt/microsoft/powershell/7/pwsh

---

## Part 9 — Real-World Scenarios

**Executable files in /tmp modified in last 4 hours**  
No results found

**World-writable file audit**  
No results found — system appears secure

**SSH private keys on system**  
No results found

**Password-related files permissions**  
/etc/passwd is world-readable (normal), sensitive data is in /etc/shadow

**.bash_history files**  
/home/kali/.bash_history

**What can attackers extract from .bash_history?**  
Command history, credentials, system usage patterns, and sensitive operations.

---

## Part 10 — Challenge Questions

**Find files in /tmp modified in last 2 hours**
```bash
find /tmp -type f -mmin -120 2>/dev/null
