-- read Pokemons.csv file:
`head -n 3 Pokemons.csv`

-- cat/read/print the Pokemons.csv file: 
`cat pokemons.csv | awk -F, '{print}'`

-- show the top of the Pokemons.csv file:
`head -n 2 Pokemons.csv`

-- print data in column 2, 10, and 4 and show maximum 10 rows:
`awk -F, 'NR<10 {print $2, $10, $4}' Pokemons.csv` 

-- seperate data with tab instead of commas for more visibility:
`awk -F, 'NR<10 {print $2"," $10 "," $4}' Pokemons.csv | column -t -s,`

-- print/transfer the above results and formatting in a new file: 
`awk -F, 'NR<10 {print $2"," $10 "," $4}' Pokemons.csv | column -t -s, > first_9_pokemons.txt`

-- print/transfer the above results and formatting in a new file, filtering on ID ($1), not rows:
`awk -F, '$1<=151 {print $1"," $2 "," $10 "," $4}' Pokemons.csv | column -t -s, > pokemons_gen1.txt`

-- pattern without action -> prints all rows where the pattern is true:
`awk -F, '$10=="Fire"' pokemons.csv`

-- pattern and regex matching ($2 = the column where the match is happening): 
`awk -F, '$2~/[Pp]ik/ {print $1, $2, $10}' Pokemons.csv` 

-- variable that separates data with tab (-v OFS='\t') and print the data in upper cases:
`awk -F, -v OFS='\t' '{ $2=toupper($2) }; 1' Pokemons.csv`

-- match data with digits in column 2:
`awk -F, '$2~/[0-9]/' Pokemons.csv` or `awk -F, '$2~/[0-9]/ {print $1, $2, $10}' Pokemons.csv`

-- regex pattern matching script structure:
```bash
[BEGIN block] - used for prep, field separator, write header
[NORMAL block] - runs for each line
[END block] - type out reports or messages when script is done
```

![regex pattern matxhing script](regex_pattern_matching_script.PNG)


-- add new user and password:
`useradd -m <username>` or `sudo useradd -m <username>`

![add user and password](add_user_and_password.PNG)


-- show password:
`cat passwd | awk -F: '{print $1, $6, $7}' | column -t`   

-- show new user and hash:
`sudo tail -n 1 shadow | awk -F: '{print $1, $2}' | column -t`

-- change password life length:
```bash
sudo tail -n 1 shadow | awk -F: '{print $1, $2}' | column -t
sudo change -l <username>
```

![change password lifelength](change_password_lifelength.PNG)


-- login as another user with ssh, you need to change password authentication from 'no' to 'yes':
`sudo vim /etc/ssh/sshd_config`

-- after changing password authentication, type this command in the terminal:
`sudo systemctl restart sshd`

-- delete user:
`sudo userdel <username>`

-- view users:
```bash
tail -n 2 shadow 
sudo !!
```