# Firewall
No communication between nodes in the cluster should be blocked. You can disable the firewall completely, you can put the nodes in the trusted zone, anything to ensure working communication between all the nodes on all the ports.

# SSH keys
Passwordless SSH access from all nodes to all nodes is mandatory. You can either use existing SSH keys with empty passphrase or generate new ones by `ssh-keygen`. Both public and private keys have to be present on all the nodes. Also the `.ssh/known_host` file has to be filled everywhere with correct records. You can do this by connecting from one node to all the cluster nodes (including the node itself) and copying content of the `.ssh/known_hosts` file to all the other nodes.

# NTP
Setup NTP and keep physical clock synchronized across all the nodes:
```sh
$ yum install -y ntp #CentOS
$ apt-get install -y ntp #Debian
# now you can edit /etc/ntp.conf, but default values should work too
$ systemctl start ntpd
$ systemctl enable ntpd
```

# DNS
Use your DNS server or `/ets/hosts` file to map addresses to hostnames. Mapping has to be consistent across all the nodes, i.e. local hostname must not map to localhost IP! Following line in `/etc/hosts` will cause problems and records like that have to be avoided:
```
127.0.0.1 securitycloud.example.com securitycloud
```

# SecurityCloud collector
### Git repository
In this repository we keep all the things that are required to glue together the programs and tools to create SecurityCloud collector as a whole. It also contains installation script that will help you setup collector on your cluster and example configuration files which you can use as a base for your specific configuration.

First, clone the repository on arbitrary single node:
```sh
git clone https://github.com/CESNET/SecurityCloud.git
```
Then look into the `SecurityCloud/install/` directory, where you should find `install.sh` installation script and its configuration file `install.conf`. Configuration is simple `key=value`, you can edit supplied example configuration file.

### Node Configuration
#### No dedicated proxy
![No dedicated proxy](https://cdn.rawgit.com/CESNET/SecurityCloud/master/doc/fig/node_conf_1.svg)

#### One dedicated proxy
![One dedicated proxy](https://cdn.rawgit.com/CESNET/SecurityCloud/master/doc/fig/node_conf_2.svg)

#### Multiple dedicated proxies
![Multiple dedicated proxies](https://cdn.rawgit.com/CESNET/SecurityCloud/master/doc/fig/node_conf_3.svg)