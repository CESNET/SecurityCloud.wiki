## Firewall
No communication between nodes in the cluster should be blocked. You can disable the firewall, put the nodes in the trusted zone or whatever will ensure working communication between all the nodes.

## DNS (optional)
Use your DNS server or `/ets/hosts` file to map addresses to hostnames.

## NTP (optional)
Setup you NTP and keep physical clock synchronized on all the nodes.

## SSH keys
Passwordless SSH access from all nodes to all nodes is mandatory. You can either use existing SSH keys with empty passphrase or generate new ones by `ssh-keygen`. Both public and private keys have to be present on all the nodes. Also the `.ssh/known_host` file has to be filled with correct records on all cluster nodes. You can easy do this by connecting from one node to all the cluster nodes (including the node itself) and copying the `.ssh/known_hosts` to all the other nodes.