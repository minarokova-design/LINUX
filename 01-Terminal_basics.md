# 01 — Terminal Basics: Drills

## Part 1 — The System

**What kernel version is running on your machine?**  
Linux kali 5.16.0-kali7-amd64 x86_64 GNU/Linux

**What distribution are you running? What version?**  
Kali GNU/Linux Rolling (Version 2022.2)

**What is the architecture of your system?**  
x86_64

**What is the hostname of your machine?**  
kali

**What is the uptime of your system?**  
up 2:43

---

## Part 2 — Users

**What is your current username?**  
kali

**What groups does your user belong to?**  
kali adm dialout cdrom floppy sudo audio dip video plugdev netdev wireshark bluetooth scanner vboxsf kaboxer

**How many user accounts exist on this system?**  
53

**Which users have /bin/bash as their default shell?**  
postgres

**What is the UID and GID of the root account?**  
UID: 0, GID: 0

**What is the difference between UID and GID?**  
UID identifies the user, GID identifies the user's primary group.

**What does sudo whoami return, and why?**  
root — because sudo runs commands with root privileges.

---

## Part 3 — Navigation

**Explain what cd - does.**  
It switches between the current and previous directory.

**What is the difference between cd /tmp and cd tmp?**  
cd /tmp is an absolute path, cd tmp is a relative path and may fail if the directory does not exist in the current location.

---

## Part 4 — File Operations

**What did you write in note1.txt?**  
Suspicious IP: 10.0.0.55  
Port: 4444

**What happened when you copied note1.txt to network/?**  
The file was successfully copied into the network directory.

**What happened when you renamed note2.txt?**  
It was renamed to discarded.txt.

**What happened when you deleted discarded.txt?**  
The file was removed from the directory.

**What happened when you deleted the evidence directory?**  
The entire directory and all its contents were deleted.

**How did you recreate the evidence directory?**  
Using mkdir -p.

---

## Part 5 — Permissions

**What are the default permissions of a new file?**  
rw-r--r--

**What is the numeric form of these permissions?**  
644

**What does chmod 600 do?**  
It allows only the owner to read and write the file.

**What happened when you tried to run scan.sh before adding execute permission?**  
Permission denied.

**What changed after adding execute permission?**  
The script executed successfully.

**What happened after changing ownership of secret.txt to root?**  
Permission denied when trying to read it.

**What happened after changing ownership back to kali?**  
Access to the file was restored.

**What is the difference between chmod 644 and 600?**  
644 allows others to read the file, 600 restricts access to the owner only.

**What does chmod 777 mean and why is it dangerous?**  
It gives full access to everyone, which is a security risk.

**What are SUID binaries?**  
Files that run with the permissions of their owner, often root.

**Why are world-writable files dangerous?**  
Any user can modify them, which can lead to security issues.

---

## Part 6 — Package Manager

**What happened when you installed nmap and net-tools?**  
They were already installed.

**Where is nmap located?**  
/ usr / bin / nmap

**What version of nmap is installed?**  
7.92

**Is tcpdump installed?**  
Yes.

**What happened after removing net-tools?**  
ifconfig was no longer available.

---

## Part 7 — Manual and Help

**What flag sorts files by modification time?**  
-t

**What flag shows human-readable sizes?**  
-h

**How do you add execute permission to a group?**  
chmod g+x

**What letter represents a regular file in find?**  
f

**What flag makes grep case-insensitive?**  
-i

---

## Part 8 — Putting It Together

**What was the result of the one-line command?**  
Audit started

**What does && do in a command chain?**  
It runs the next command only if the previous one succeeds.
