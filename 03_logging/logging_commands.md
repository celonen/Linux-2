### List VM's:

`VBoxManage list vms`

### Run/Start VM without touching the GUI:

`VBoxManage startvm oracle_linux_dbad26 --type headless` <- Type this command in the terminal


Search in root directory when using journalctl.

### Search with journalctl and filter on ssh:

`journalctl -u sshd`

### Search with journalctl and filter on gdm:

`journalctl -u gdm`

### Search with journalctl for service crond and filter on today:

`journalctl -u crond --since today`

### Search with journalctl for service crond and filter on 1 hour ago:

`journalctl -u crond --since '1 hour ago'`

### Search with journalctl for service crond and filter on 15 minutes ago:

`journalctl -u crond --since '15 minutes ago'`

### Search with journalctl in boot.log for logrotated logs and filter on systemd:

`sudo cat boot.log-20261204 | grep inE 'systemd'`

### Search with journalctl in dnf.log and filter on error, fail, and critical:

`cat dnf.log | grep -Eni 'error|fail|critial'`

### Search with less in dnf.log:

```bash
less messages
sudo !!
/error
```
type `n` to jump forward and `shift + n` to go backwards in the search result.

### Search with less and filter results only on the below symbols:

`&/error`

### View daemon system services:

`systemctl list-units`

### View currently running daemon system services:

`systemctl list-units --type=service --stat=running`

### View currently running daemon system services, and filter the results so it's more readable:

`systemctl list-units --type=service --state=running --no-pager | awk '{u=$1; $1=$2=$3=$4=""; print u "?" $0}' | column -t -s?`


### Show ip address 1 or more:

`ip a | grep -E 'inet6?'`

### ping command to see if device/website is working:

`ping svt.se`

### svt.se ping statistics:

`nslookup svt.se`

### Download tracerout tool:

`sudo dnf install -y traceroute`

### View the amount of jumps between routers to specific server (svt.se):

`traceroute google.se`