### Read Pokemons.csv file:

`head -n 3 Pokemons.csv`

### Cat/read/print the Pokemons.csv file: 

`cat pokemons.csv | awk -F, '{print}'`

### Show the top of the Pokemons.csv file:

`head -n 2 Pokemons.csv`

### Print data in column 2, 10, and 4 and show maximum 10 rows:

`awk -F, 'NR<10 {print $2, $10, $4}' Pokemons.csv` 

### Seperate data with <tab> instead of <commas> for more visibility:

`awk -F, 'NR<10 {print $2"," $10 "," $4}' Pokemons.csv | column -t -s,`

### Print/transfer the above results and formatting in a new file: 

`awk -F, 'NR<10 {print $2"," $10 "," $4}' Pokemons.csv | column -t -s, > first_9_pokemons.txt`

### Print/transfer the above results and formatting in a new file, filtering on ID ($1), not rows:

`awk -F, '$1<=151 {print $1"," $2 "," $10 "," $4}' Pokemons.csv | column -t -s, > pokemons_gen1.txt`

### Pattern without action -> prints all rows where the pattern is true:

`awk -F, '$10=="Fire"' pokemons.csv`

### Pattern and regex matching ($2 = the column where the match is happening): 

`awk -F, '$2~/[Pp]ik/ {print $1, $2, $10}' Pokemons.csv` 

### Variable that separates data with tab (-v OFS='\t') and print the data in upper cases:

`awk -F, -v OFS='\t' '{ $2=toupper($2) }; 1' Pokemons.csv`

### Match data with digits in column 2:

`awk -F, '$2~/[0-9]/' Pokemons.csv` or `awk -F, '$2~/[0-9]/ {print $1, $2, $10}' Pokemons.csv`

### Regex pattern matching script structure:

```bash
[BEGIN block] - used for prep, field separator, write header
[NORMAL block] - runs for each line
[END block] - type out reports or messages when script is done
```

![regex pattern matxhing script](regex_pattern_matching_script.PNG)

### Add new user and password:

`useradd -m <username>` or `sudo useradd -m <username>`

![add user and password](add_user_and_password.PNG)

### Show password:

`cat passwd | awk -F: '{print $1, $6, $7}' | column -t`   

### Show new user and hash:

`sudo tail -n 1 shadow | awk -F: '{print $1, $2}' | column -t`

### Change password life length:

```bash
sudo tail -n 1 shadow | awk -F: '{print $1, $2}' | column -t
sudo change -l <username>
```

![change password lifelength](change_password_lifelength.PNG)

### Login as another user with ssh, you need to change password authentication from 'no' to 'yes':

`sudo vim /etc/ssh/sshd_config`

### After changing password authentication, type this command in the terminal:

`sudo systemctl restart sshd`

### Delete user:

`sudo userdel <username>`

### View users:

```bash
tail -n 2 shadow 
sudo !!
```