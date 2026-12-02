# Exercise 0 - Tools for data processing
This exercise practises regular expressions and awk, so that I can process various files in Linux. I'll focus on the `/etc` directory, which stores system-wide configurations files. These files control the behavior of the operating system, services and installed softwares.

The purpose of this exercise is to learn the neccessary tools to search and process text files in Linux.

## 0. Search /etc/vimrc with grep -E
Start with checking out `/etc/vimrc` to see the system-wide configurations for vim. Note that this differs from the user specific ones in the home directory, i.e. `~/.vimrc`.

  a) Search for all lines starting with set: 

  `grep -En '^set' /etc/vimrc`

  b) Search for all lines starting with set and starting with leading spaces and then set (note that vim ignores leading whitespaces):
  
  `cat vimrc | grep -En '^ *set' /etc/vimrc` or `grep -En '^\s+set'`

  c) Starting with a quote `"` is a comment in vimrc. Search for all comments starting with a quote:

  `cat vimrc | grep -En '^"'` or `grep -En '^"' /etc/vimrc` or `grep -En '^( +)?"' /etc/vimrc`


## 1. Search protocols and services

  a) Search for all protocols with internet in its comments inside of /etc/protocols: 

  `cat protocols | awk '$5~/[iI]nternet/ {print $3 }'` or `cat protocols | grep -Eni '.# internet' | awk '{print $3 }'` or `grep -in internet /etc/protocols` or `grep -in internet /etc/protocols | awk '{print $3}'`

  b) Search for rows with ssh: 

  `cat services | grep -in ssh` or `grep -En 'ssh' /etc/services`

  c) Search for rows starting with ssh: 

  `cat services | grep -inE '^ssh[^a-z\-]'` or `cat services | grep -inE '^ssh'` or `grep -En '^ssh' /etc/services`

  d) Find a service on the port 443: 

  `cat services | grep -E '[^0-9]443[^0-9]' | awk '{print $1}' | uniq` or `grep -Ei '[^0-9]443/' services` or `grep -Ei ' 443/' services`

  e) Find a service on the port 80: 

  `grep -Ei '[^0-9]80/' services` or `grep -Ei ' 80/' services`

  f) Find all services starting with web: 

  `grep -En '^web' /etc/services`


## 2. Parse /etc/group
The structure of each line in /etc/group is

```bash
# structure
groupname:password:GID:members

# example
sudo:x:27:bob,david
```

![awk structure](awk_structure.webp)


  a) Print out all groups with GID at least 1000 and the header: 

  `cat group | awk -F: 'BEGIN{print "groupname password gid member"} $3>=1000 {print $1, $2, $3, $4}' | column -t` or `awk -F, -v OFS='\t' '$3<=1000 {print $0}' /etc/group | head` or `cat passwd | awk -F: '$3>=1000 {print $1, $6}'`

  example output: `cat group | awk -F: 'BEGIN{print "GROUPNAME PASSWD GID"} $3>=1000 {print $1, $2, $3}' | column -t`

```bash
GROUPNAME  PASSWD  GID
nobody     x       65534
kokchun    x       1000
David      x       1001
bib        x       1002
Camille    x       1003
```
 
  b) Print out all groups with GID from 0 to 9 and the header: 

  `awk -F, -v OFS='\t' '$3<=9 { print $0} NR<9' /etc/group | head` or `grep -Ei '[0-9]{1}' group | head`

  example output:

```bash
GROUPNAME  PASSWD  GID
root       x       0
bin        x       1
daemon     x       2
sys        x       3
adm        x       4
tty        x       5
disk       x       6
lp         x       7
mem        x       8
kmem       x       9
```

  c) Count number of rows with that has a password: 

  `cat group | awk -F: '$2=="x" {print}' | wc -l` or `grep -Ec 'x' /etc/group`


## 3. Parse /etc/shadow
Password hashes are stored in `/etc/shadow` and I'll neet root access to be able to read this file.

  a) Create a new user and a password for that user:

```bash
sudo useradd -m <username>
sudo passwd <username>

# create another one that has no password
sudo useradd -m <username>
```

  b) Now get only those fields with password and add headers: 

  `sudo awk -F: 'BEGIN{print "USER HASH"} $2~/\$/ {print $1, $2}' shadow | column -t`

Example:

```bash
USER     HASH
Bob      $y$j9T$7Liode2IMq5agwZn8LtflOfi$JctLEwKDmux6NtgcifAEJThXXZ.wQn6OgKkvdZ8WomB
David    $y$j9T$kw901m0uAeUfxTdaeyDHU0$wdPLRsYT4zbSXUPUtdIJZl209rUpm4I0zKCDW8D8pb.
bib      $y$j9T$pbfrLv19BApMmIwSawtCM1$j1ZCmHhLsmSkB0FXXMefQhk/f1v1OO1zfxJlEuJXmt1
```

![password hash](password_hash.webp)

  c) Print out a table of all the users with ! as the second field (! means the account is locked for password login):

  `sudo awk -F: 'BEGIN{print "USER HASH"} $2~/!/ {print $1, $2}' shadow | column -t` 

  d) Print out a table of all users with _ as the sencond field (_ means the account never had a password and isn't meant to. This is used for system/service accounts).

  `sudo awk -F: 'BEGIN{print "USER HASH"} $2~/_/ {print $1, $2}' shadow | column -t` 

  e) Print users with * and ! in the same table:
  
  `sudo awk -F: 'BEGIN{print "USER HASH"} $2~/!\*/ {print $1, $2}' shadow | column -t`


## 4. Theory questions

  a) What is the purpose of using regular expression with grep?

  b) What are some advantages of using awk compared to bash for processing data?

  c) Why is there no password information in /etc/passwd when it is called passwd?

  d) What happens to the /etc/passwd and /etc/shadow when you create a new user?

  e) What is the purpose of the /etc directory in Linux?

  f) The basic structure of awk is `pattern { action }` - what does this mean?

  g) How can you make awk behave as normal cat for a file?


## Glossary
Fill in this table by either copying this into your own markdown file, or paste it into a spreadsheet.

| **Terminology** | **Explanation** |
| :--- | ---: |
| awk |  |	
| gawk |  |	
| pattern { action} |  |	
| regex |  |	
| grep -E |  |	
| /etc |  |	
| /etc/passwd |  |	
| /etc/shadow |  |	
| regex quantifier |  |	
| regex anchor |  |	
| regex character class |  |
| regex grouping |  |	
| regex alternation |  |
| protocol |  |	