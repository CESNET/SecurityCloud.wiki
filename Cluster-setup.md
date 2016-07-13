## Firewall
No communication between nodes in the cluster should be blocked. You can disable the firewall completely, you can put the nodes in the trusted zone, anything to ensure working communication between all the nodes.

## SSH keys
Passwordless SSH access from all nodes to all nodes is mandatory. You can either use existing SSH keys with empty passphrase or generate new ones by `ssh-keygen`. Both public and private keys have to be present on all the nodes. Also the `.ssh/known_host` file has to be filled with correct records on all cluster nodes. You can do this by connecting from one node to all the cluster nodes (including the node itself) and copying content of the `.ssh/known_hosts` file to all the other nodes.

## NTP
Setup NTP and keep physical clock synchronized across all the nodes:
```sh
$ yum install -y ntp #CentOS
$ apt-get install -y ntp #Debian
$ systemctl start ntpd
$ systemctl enable ntpd
```

## DNS (optional)
Use your DNS server or `/ets/hosts` file to map addresses to hostnames.

## Storage