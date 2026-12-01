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

c) Check /etc/shadow file on all 3 users password informations. What do each field mean?

`sudo tail -n 1 shadow | awk -F: '{print $1, $2, $3' | column -t`

![password hash explanation](password_hash.webp)

d) Check all of the users in /etc/passwd, what do each field mean?

e) SSH with Anna's user into the Linux VM machine and change Anna's password:

f) Anna has forgotten her password and asks the system administrator (you) to help reset it:

g) Make Bob's account expire. Try login with Bob. Make the account active again and login with Bob:

h) Give Bob sudo privileges. Try to view a file that requires root privileges with Bob:

i) Now use your account to logout Bob from his session and then delete Anna, Bob and Carin:


## 1. Processes

a) Use the ping command to ping duckduckgo.com. Is this process in the foreground or background?

b) Interrupt this process:

c) Run the ping in the foreground first, then stop it with ctrl+z, and lastly run in the background:

d) Kill the job by kill %n:

d) Start 3 pings in the background:

e) Kill all pings by using pkill ping:


## 3. Theory questions

a)

b)

c)


## Glossary
Fill in this table by either copying this into your own markdown file, or paste it into a spreadsheet if you feel that is easier to work with.

### terminology	| explanation
log	
process	
nohup	
thread	
jobs	
ctrl+z	
ctrl+c	
foreground process	
background process	
/proc	
ps	
pstree	
kill	
lsof	
nice	
signals	
SIGTERM	
SIGKILL	
SIGINT	
SIGHUP	
fork()	
exec()	
wait()	
exit()	
zombie process	