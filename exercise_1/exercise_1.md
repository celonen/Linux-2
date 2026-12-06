# Exercise 1 - Sysadmin
This exercise practises system administration, such as user management, password management, processes and logging.


## 0. User management
Basic user management in linux.

a) Create 3 users Anna, Bob and Carin:

```bash
sudo useradd -m anna
sudo useradd -m bob
sudo useradd -m carin
```

b) Give Anna and Bob a password:

```bash
# anna:
sudo tail -n 1 shadow
sudo passwd anna

# bob:
sudo tail -n 2 shadow
sudo passwd bob
```

c) Check `/etc/shadow` file on all 3 users password informations. What do each field mean?

`sudo tail -n 3 shadow | awk -F: '{print $1, $2, $3}' | column -t`

```bash
# Example:
anna:   $y$j9T$cs02VjJQ8DTYQGfxcTXkC0$azdyZyly5HjjphqqzgGqJ5x0MJ61/ygzK1mjWmtQJ17  20789
```

Structure: `user: $ hash algorithm $ parameter $ salt $ hash`

Explanation:

1. Type password
2. PAM (auth framework) calls pam_unix and checks the user in /etc/shadow
3. Reads the field $ y $ j9T $ salt $ hash and knows it is yescript with parameter j9T with certain salt and hash.
4. Uses this information in 3 and hashes what we typed then checks it against stored hash. Hashing is one-way so the actual password is not decrypted.

![password hash explanation](password_hash.webp)

d) Check all of the users in `/etc/passwd`, what do each field mean?

`tail /etc/passwd` or `cat passwd`

Example: bob:x:1001:1001::/home/bob:/bin/bash

``` bash
# Explanation: 
user:password placeholder (stored in /etc/shdow):UID (0 = root, 1-999 = system services,>=1000 = human users):GID::users primary group id (details in /etc/group):GECOS/userinfo - commaseparated:home directory:login shell (path to bob)
```

e) SSH with Anna's user into the Linux VM machine and change Anna's password:

```bash
# 1. Find and copy ip address:
ip a
ssh anna@<inet address>

# 2. If the ip address doesn't work you need to change password authentication from 'no' to 'yes':
sudo vim sshd_config  -- or --
sudo vim /etc/ssh/sshd_config

# 3. After changing password authentication, type this command in the terminal:
sudo systemctl reload sshd -- or --
sudo systemctl restart sshd

# 4. Login with ip address
ssh anna@<inet address>

# 5. Change password
passwd
```

f) Anna has forgotten her password and asks the system administrator (you) to help reset it:

```bash
# 1. Change another users password: 
`sudo passwd anna` or `sudo -u anna passwd`

# 2. Type in password for system administrator and then the new password for the other user.
```

g) Make Bob's account expire. Try login with Bob. Make the account active again and login with Bob:

```bash
# 1. check current password settings:
sudo chage -l bob

# 2. Change account expiration date:
sudo chage -E 2026-12-05 bob

# 3. Log out and login again with ssh and ip address:
exit
ssh bob@<inet address>
sudo tail -n 1 /etc/shadow
```

h) Give Bob sudo privileges. Try to view a file that requires root privileges with Bob:

```bash
# 1. Sudo access command:
sudo usermod -aG wheel bob 

# 2. Check if bob has sudo privileges:
cat /etc/sudoers

# 3. Enforce sudo:
sudo !!

# 4. View group (if bob has group 'wheel' that means he has sudo priviliges):
cat /etc/group
id bob

# 5. Log out and login again in a new terminal/session with ssh and ip address:
exit
ssh bob@<inet address>
sudo tail -n 2 /etc/shadow
```

i) Now use your account to logout Bob from his session and then delete Anna, Bob and Carin:

```bash
# 1. Check which accounts are active:
w

# 2. Logout Bob:
sudo loginctl terminate-user bob

# 3. Delete accounts:
sudo userdel <username>

# 4. Check if account still exist:
id <username> -- or --
tail /etc/passwd
```


## 1. Processes

a) Use the ping command to ping duckduckgo.com. Is this process in the foreground or background?

`ping duckduckgo.com`

This process is in the foreground.

b) Interrupt this process:

`ctrl + z`

c) Run the ping in the foreground first, then stop it with ctrl+z, and lastly run in the background:

```bash
# 1. Check all processes (extended info, including daemons):
ps aux

# 2. Ping duckduckgo.com in the foreground:
ping duckduckgo.com

# 3. Stop the ping command:
ctrl + z

# 4. Check all processes:
jobs

# 4. Resume the ping command in the background:
bg %1
```

d) Kill the job by `kill %n`:

`kill <PID>` (To get PID, type `ps` in the terminal)


d) Start 3 pings in the background:

```bash
# 1st ping:
ping brave.com &

# 2nd ping:
ping qwant.com &

# 3rd ping:
ping startpage.com &
```

or `ping -c 3 duckduckgo.com &`

e) Kill all pings by using `pkill ping`:

`pkill -9 <process name>` or `pkill -u myuser <process name>` 

cd /

## 2. Log files
We'll firstly investigate `/var/log`.

a) Go to /var/log - list and filter for `boot.log` and `dnf.log`. Which of these can your regular user read?

```bash
# 1. Navigate to the root: 
cd /

# 2. Navigate to var directory, followed by the log directory:
cd var/log

# 3. View boot.log:
cat boot.log

# 4. See which users have reading permissions:
ls -l | grep boot.log
```

P.S. It is the same commands for `dnf.log`, just switch <boot.log> to <dnf.log>.

Only the root user has reading permissions because the root is the owner of boot.log. However, you can temporarily give regular users reading permissions with sudo.

b) Print both of these files to the terminal:

`sudo cat boot.log` 

Sudo is not needed for dnf.log as all users have reading permissions.

c) Use less with -R flag to open boot.log with correct color coding. If the file is empty, it means that it has just logrotated, so then you could pick a logrotated boot.log instead. Then inside of less and try these to navigate

`sudo less -R boot.log-20261123` <- This needs to be an actual log date

| **Command** | **Explanation** |
| :--- | :--- |
| j or ? | down 1 line |
| k or ?	 | up 1 line |
| f or ctrl+f or space | forward one window |
| g | to top |
| G | to end |
| 30g |	jump to line 30 |
| 5j | 5 lines down |
| /error | forward search for error |
| ?error | backward search |
| n | go next match |
| N | previous match |
| &error + enter | filter only lines containing error, press &+enter to clear filter |
| -N | toggle line number |
| -S | toggle line wrapping |
| -i | toggle case-insensitive searching |

You may not have any errors, so search for something else like boot:

`sudo grep -i boot boot.log-20261123`

d) Use `less -R` to open `dnf.log`. Filter out all critical errors:

`sudo less -R critical dnf.log` or `grep -i critical dnf.log`

e) Same as d, but filter out different log levels one by one. Here are the log levels and their meaning:

| **Level** | **Severity** | **Meaning** |
| :--- | :--- | ---: |
| `**DEBUG**` | Lowest | Detailed diagnostic info for troubleshooting |
| `**INFO**` | Normal | Routine events confirming normal operation |
| `**WARNING**` | Low/Medium | Unexpected issue, but the program continues |
| `**ERROR**` | High | A specific task or command failed |
| `**CRITICAL**` | Highest | Fatal failure; program must stop |

f) Search for all logrotated files in `/var/log`:

`ls -l | grep /var/log`

ls

## 3. Logging with journalctl

a) Check in `/run/log` and `/var/log` to see if the journal logs are volatile or persistent:

```bash
# 1. Navigate to /run/log:
cd run/log/journal

# 2. copy journal name and enter it:
cd <13d05f74529c480a8c587e24e515797f>
ls

# 3. View system journal: 
cat system.journal

# 4. Make the syntax readable:
journalctl   
```

P.S. It is the same commands for `/var/log`, just switch <run/log> to <var/log>.

b) Go find the journal directory and run `head -n 5` on system.journal. As you can see the format is in binaries and head is basically trying to translate it to text, which gives out gibberish. This is because system.journal encodes raw numbers, offsets, and compressed data rather than text characters:



d) Find out who opened a sudo session the last hour:

e) Check `gdm` or `sshd` since today:

`journalctl -u gdm since "24 hours ago"` and `journalctl -u sshd since "today"`

f) View the newest 20 journal entries in reverse chronological order (newest at the top):

`journalctl -r 20`

g) journald forwards the messages to rsyslog that writes them to these log files:

- /var/log/messages
- /var/log/secure
- /var/log/cron

Cross check to see if you can find the logs in `journalctl` and in the various log files.


## Glossary
Fill in this table by either copying this into your own markdown file, or paste it into a spreadsheet if you feel that is easier to work with.

| **Terminology** | **Explanation** |
| :--- | :--- |
| log | the log directory is a centralized location where the operating system and applications store log files |	
| process | a running program tracked by the Linux kernel with its own Process ID [PID] |	
| nohup | (short for no hang up) command in Linux allows a process to continue running even after the user has logged out or the terminal is closed |	
| thread | a single sequence stream within a process and is called a lightweight process because it is smaller and faster |	
| jobs | a unit of work tracked by your shell and given a local job number [1] |	
| ctrl+z | pauses a running process and sends it to the background, it can be resumed at a later pooint |	
| ctrl+c | terminates a running process in the terminal |	
| foreground process | the fg command is used to bring a background job to the foreground. It allows you to interact with the process directly |	
| background process | the bg command is used to resume a suspended job and run it in the background |	
| /proc | the /proc file system is a virtual file system in Linux that provides an interface to kernel data structures |	
| ps | the ps command is used to display information about currently running processes |
| pstree | the pstree command displays running processes as a tree structure |	
| kill | the kill command is used to send signals to processes in order to control their execution |
| journald | is the built-in logging service in systemd that collects, indexes, and stores log messages from the Linux kernel, system services, and applications in a structured binary format |
| journalctl | a Linux command used to view and manage system logs maintained by the systemd-journald service |
| lsof | the lsof command stands for List Open Files. It lists files that are currently opened and the processes that are using them |	
| nice |  the nice and renice commands are used to manage process priorities, controlling how much CPU time each process receives |	
| signals | a message or notification issued to your program by the operating system or another application |	
| SIGTERM | the default signal sent by the kill command. It’s designed to be a gentle request asking the process to terminate gracefully |	
| SIGKILL | the nuclear option for terminating a process. SIGKILL is used as a last resort when a process is unresponsive to SIGTERM or when you need to stop a process immediately without any delay |	
| SIGINT | SIGINT is the signal sent when we press Ctrl+C. The default action is to terminate the process |	
| SIGHUP | SIGHUP "signal hang up" is a signal sent to a process when its controlling terminal is closed. It was originally designed for modem-based terminals — when the phone line dropped (hung up). |	
| fork() | a system call that creates a new process by duplicating the calling process. The new process is referred to as the child process |	
| exec() | the exec command is a shell built-in used to replace the current shell with another command |	
| wait() | the wait command is a shell builtin that pauses script execution until a specific background process, or all running child processes, have finished |	
| exit() | the 'exit' command is used to exit the current shell session |	
| zombie process | a zombie process is when a child process terminates but remains in the process table because its parent has not picked up its exit status |
| log level | labels that indicate the severity or urgency of a log entry with numerical values [0-7] |
