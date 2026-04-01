# Module 04 — Piping & Redirection (Answers)

## Part 1

stdout: contents of /home  
stderr: error for /nonexistent  

Errors are suppressed  

2>/dev/null redirects stderr to /dev/null, hiding errors  

---

## Part 2

ps aux | grep ssh  

grep "bash" /etc/passwd  

ls /usr/bin | wc -l  

cat /etc/passwd | sort  

cat /etc/passwd | cut -d: -f1 | wc -l  

cat /etc/hostname | tr a-z A-Z | wc -c  

cat reads file, tr transforms characters, wc counts characters  

---

## Part 3

ls -la /var/log > ~/log_audit.txt  

cat ~/log_audit.txt → redirection worked  

uname -a > system_info.txt  

date > timestamp.txt → file contains current date  

---

## Part 4

whoami >> log_audit.txt  

date >> log_audit.txt  

cat log_audit.txt → contains appended lines  

echo "line 1" > myfile.txt  
echo "line 2" >> myfile.txt  
cat myfile.txt → line 1 / line 2  

---

## Part 5

errors.txt contains permission errors  

Errors are suppressed compared to normal execution  

Screen: valid output  
File: error message  

---

## Part 6

results.txt: normal output  
errors.txt: errors  

all_output.txt contains redirected output  

combined.txt contains both output and errors  

---

## Part 7

1  
2  
5  
8  
9  

5  

---

## Part 8

The pipe only sends stdout. Errors go to stderr and are not piped  

2>&1 redirects stderr to stdout so both are piped  

---

## Part 9

Yes, received "Hello from pipe"  

---

## Part 10

Yes, displayed and saved  

line 1  
line 2  

tee overwrites, tee -a appends  

No output  

---

## Part 11

151  

No output  

_apt  
avahi  
backup  
bin  
colord  

No output  

---

## Part 12

No output  

3 user=  

SSH-related files found  

1  

---

## Part 13

No output  

345  

No output  

---

## Part 14

No output  

19  

53  

Service accounts use /bin/false or /usr/sbin/nologin  

No output  

---

## Part 15

No output  

29  

Many SUID binaries owned by root (sudo, passwd, su, etc.)  

No output  

No recent files found; xargs defaulted to ls  

---

## Part 16

Log files found in /var/log  

No output  

No output  

No output  

Netid State Recv-Q Send-Q Local Address:Port Peer Address:Port Process  

---

## Final Conclusion

No suspicious activity, failed logins, or active listening services detected.
