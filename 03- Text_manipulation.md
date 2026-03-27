# 03 — Text Manipulation: Drills

## Part 1 — Reading Files

Display last 25 lines of /var/log/auth.log  
Shows recent authentication activity (mostly CRON sessions and system events).

Display first 10 lines of /etc/passwd  
Lists system accounts and their details (username, UID, home, shell).

Open auth.log in live view mode  
Command: tail -f /var/log/auth.log  
Used for real-time monitoring.

Count lines in /var/log/auth.log  
276

Count lines in /var/log/syslog  
4199

---

## Part 2 — grep Basics

Find lines containing "Failed"  
No results found

Find lines containing "Accepted"  
No results found

Find non-comment lines in sshd_config  
Used: grep -v "^#"  
Returned active configuration lines.

Search for "error" (case-insensitive)  
Multiple system and kernel error messages found.

Count lines containing "sudo"  
24

---

## Part 3 — grep with Context

Find "Failed" with 2 lines after  
No results found

Find "Accepted" with 1 line before  
No results found

Find "CRON" with context  
Displayed surrounding system activity and scheduled jobs.

---

## Part 4 — Regex

Lines starting with lowercase letter  
All standard user entries matched.

Users ending with /bash  
1 user

Usernames starting with "a" and ending with "t"  
No results found

Find IPv4 addresses in auth.log  
No results found

Find "error" OR "warning" (case-insensitive)  
Multiple error logs found

---

## Part 5 — cut

Extract usernames  
Displayed all system users

Extract username + home directory  
Mapped users to directories

Extract username + shell  
Mapped users to login shells

Users with /bin/bash  
1 user

Service accounts (/bin/false or nologin)  
Many system/service accounts identified

Extract IPs from Apache log  
No results found

---

## Part 6 — sort and uniq

Sort usernames alphabetically  
Sorted list of all users

Sort + uniq  
Same result (already unique)

Fruit count  
3 apple  
2 banana  
1 cherry  

Sort by frequency  
3 apple  
2 banana  
1 cherry  

Show values > 1  
3 apple  
2 banana  

---

## Part 7 — wc

Count lines in auth.log  
276

Count words in /etc/hostname  
1

Failed SSH attempts  
0

Successful SSH logins  
0

---

## Part 8 — sed

Redact passwords  
username=admin password=REDACTED  
username=bob password=REDACTED  

Display lines 5–10  
Displayed selected log entries

Remove comments and count lines  
32

Replace "root" with REDACTED  
Output displayed modified lines

Remove blank lines  
Successfully cleaned config output

---

## Part 9 — awk Field Extraction

Extract IPs from Apache log  
No results found

Extract usernames  
Displayed first 5 users

Extract username + UID  
Mapped users to numeric IDs

Users with /bin/bash  
postgres

Users with UID > 1000  
nobody (special system account)

---

## Part 10 — awk Pattern Matching

Extract failed login IPs  
No results found

Find 404 requests  
No results found

Count "error" in syslog  
25

---

## Part 11 — awk Aggregation

Count IP occurrences  
192.168.1.100 3  
192.168.1.101 1  
192.168.1.102 1  

Top attacking IPs  
No results found

Sum numbers  
60

---

## Part 12 — Complex Pipelines

Full attack pipeline  
No results found

Users with bash shell  
postgres

Unique attacking IPs  
0

Attack report file  
File created but empty (no attacks)

---

## Part 13 — diff

Compare identical files  
No difference

Conclusion  
System configuration unchanged

---

## Part 14 — Security Insights

No failed login attempts detected  
System shows no brute-force activity

No SSH keys found  
No key-based authentication present

.bash_history  
Contains command history and may expose sensitive data

Minimal active users  
Only postgres has bash shell


- Real-world security pipelines  

The system analyzed appears clean, with no signs of intrusion or suspicious activity.
