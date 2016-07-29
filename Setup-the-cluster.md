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
127.0.0.1 sub1.securitycloud.com sub1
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
SecurityCloud collector is flexible and is up to you to choose the node configuration. As you already know, SC uses two logical types of nodes: proxy and subcollector. Ideally, each proxy and subcollector has its own dedicated computer, but when there is not enough resources, both logical nodes can share one computer.

You have to define your configuration in node definition section of the `install.conf` (keys `node_proxy` and `node_subcollector`) file before you run `install.sh` configuration script. Lets take a closer look at the possible configurations.

#### No dedicated proxy
Proxy set is a subset of the subcollector set. This is the worst option, because one node will always have to work as an active proxy and a subcollector at the same time. This can cause a performance issue and possible data loss. Use this configuration only if you have no other option and make sure that the shared computer is powerful enough.

![No dedicated proxy](https://cdn.rawgit.com/CESNET/SecurityCloud/master/doc/fig/node_conf_1.svg)

As you can see in the example configuration below, there isn't defined any `node_proxy`. Installation script will therefore choose the first and a the second subcollector and use them also as a active and a passive proxy, respectively.
```
node_subcollector=sub1.securitycloud.com
node_subcollector=sub2.securitycloud.com
node_subcollector=sub3.securitycloud.com
```

#### One dedicated proxy
This configuration provides the best utilization of the computers, because active proxy doesn't have to be shared with a subcollector (if the computer dedicated for a proxy is up and running, of course). Passive proxy doesn't consume much power so its fine to share it with a a subcollector.

![One dedicated proxy](https://cdn.rawgit.com/CESNET/SecurityCloud/master/doc/fig/node_conf_2.svg)

You can see one `node_proxy` and three `node_subcollector` keys in the example below. Active proxy will prefer the dedicated proxy node and passive proxy will run on one of the subcollectors.
```
node_proxy=proxy1.securitycloud.com
node_subcollector=sub1.securitycloud.com
node_subcollector=sub2.securitycloud.com
node_subcollector=sub3.securitycloud.com
```

#### Multiple dedicated proxies
Proxy set and the subcollector set are disjoint. This configuration is the best one if you have enough nodes. Both the active and passive proxies have its own dedicated computer and even in case of failure of the active one, the new active (former passive) proxy will still run on a dedicated computer.

![Multiple dedicated proxies](https://cdn.rawgit.com/CESNET/SecurityCloud/master/doc/fig/node_conf_3.svg)

In the configuration below, active proxy will prefer the first `node_proxy`, all the other proxies will be passive.
```
node_proxy=proxy1.securitycloud.com
node_proxy=proxy2.securitycloud.com
node_subcollector=sub1.securitycloud.com
node_subcollector=sub2.securitycloud.com
node_subcollector=sub3.securitycloud.com
```

### Check node configuration
Once you have your cluster ready and node section of the `setup.conf` filled, you can run some tests that should verify correct cluster setup.
```
./install.sh check
```
If this script reports any error, it will give you enough information about the problem it found. Fix those and make sure there are no errors before you will continue to the next step.