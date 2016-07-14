## Introduction
HA flow collector has several software prerequisites you have to install on each node before you can continue.
Some of these are programs are available as precompiled packages, therefore installation is easy (you can use package manager). The other programs are less common and are available only in the form of a source code.
You can use any OS/distribution you like, but this instructions are limited to two GNU/Linux distributions: CentOS 7 and Debian 8.

### List of prerequisites
#### Common SW
* GCC
* automake
* autoconf
* libtool
* flex
* bison
* python3
* [libnf](#libnf) - interface for processing flow files

#### Collector core
* [IPFIXcol](#ipfixcol) - flow reception and storage framework
* [fdistdump](#fdistdump) - distributed flow query tool

#### HA stack
* [Corosync Cluster Engine](#corosync-cluster-engine) - communication layer
* [Pacemaker](#pacemaker) - cluster resource manager
* [PCS](#pcs) - Pacemaker/Corosync configuration system
* [GlusterFS](#glusterfs) - distributed file system

### Library paths
Each distribution and architecture have different default library paths, so choose LIBDIR accordingly.
CentOS uses `/usr/lib/` or `/usr/lib64/`, Debian uses [multiarch](https://wiki.debian.org/Multiarch/) `/usr/lib/<triplet>` (for instance `/usr/lib/x86_64-linux-gnu/`).

## libnf
C interface for processing nfdump files. More on project [GitHub page](https://github.com/VUTBR/nf-tools).

### Prerequisities
CentOS: `patch bzip2-devel`  
Debian: `libbz2-dev`

### Installation from the source
```sh
$ git clone https://github.com/VUTBR/nf-tools.git
$ cd nf-tools/libnf/c/
$ ./prepare-nfdump.sh
$ autoreconf -i
$ ./configure --prefix=/usr/ --libdir=$LIBDIR
$ make
$ make install
```

### Test
```sh
$ libnf-info
$ lnf_ex01_writer -f out.flow -n 1000
$ lnf_ex02_reader -f out.flow
```

## IPFIXcol
IPFIXcol framework is a set of **collector** for capturing IPFIX NetFlow data, input, intermediate and storage **plugins** for collector and **tools** for data processing. More on project [GitHub page](https://github.com/CESNET/ipfixcol).

### Prerequisities
CentOS: `gcc-c++ libxml2-devel openssl-devel lksctp-tools-devel docbook-style-xsl doxygen corosync-devel`  
Debian: `pkg-config libxml2-dev libssl-dev libsctp-dev xsltproc docbook-xsl doxygen libcpg-dev corosync-dev`

### Installation from the source
```sh
$ git clone --branch devel https://github.com/CESNET/ipfixcol.git

#IPFIXcol base
$ cd ipfixcol/base/
$ autoreconf -i
$ ./configure --prefix=/usr/ --libdir=$LIBDIR --sysconfdir=/etc/
$ make
$ make install

#UDP-CPG input plugin
$ cd ipfixcol/plugins/input/udp_cpg/
$ autoreconf -i
$ ./configure --prefix=/usr/ --libdir=$LIBDIR --sysconfdir=/etc/
$ make
$ make install

#libnf storage plugin
$ cd ipfixcol/plugins/storage/lnfstore/
$ autoreconf -i
$ ./configure --prefix=/usr/ --libdir=$LIBDIR --sysconfdir=/etc/
$ make
$ make install

#JSON storage plugin (optional, for flow streaming in JSON)
$ cd ipfixcol/plugins/storage/json
$ autoreconf -i
$ ./configure --prefix=/usr/ --libdir=$LIBDIR --sysconfdir=/etc/
$ make
$ make install
```

## fdistdump
fdistdump is a fast, scalable and distributed tool to query Internet Protocol flow files. The master/slave communication model allows it to run jobs on unlimited number of nodes, including a single local node. Among other features, fdistdump allows you to list, sort and aggregate records with the possibility to apply powerful record filter. More on project [GitHub page](https://github.com/CESNET/fdistdump).

### Prerequisites
CentOS: `mpich-devel mpich-autoload`  
Debian: `libmpich-dev`

### Installation from the source
```sh
$ git clone --branch develop https://github.com/CESNET/fdistdump.git
$ cd fdistdump/
$ autoreconf -i
$ ./configure --prefix=/usr/
$ make
$ make install
```

## Corosync Cluster Engine
The Corosync Cluster Engine is a Group Communication System with additional features for implementing high availability within applications. The project provides several C Application Programming Interface features. More on the [official website](http://corosync.github.io/corosync/) or project [GitHub page](https://github.com/corosync/corosync).

### Installation from the repositories
CentOS and Debian: `corosync`

## Pacemaker
Pacemaker is an advanced, scalable High-Availability cluster resource manager for Linux-HA (Heartbeat) and/or Corosync. It supports "n-node" clusters with significant capabilities for managing resources and dependencies. It will run scripts at initialization, when machines go up or down, when related resources fail and can be configured to periodically check resource health. More on the [official website](http://clusterlabs.org/) or project [GitHub page](https://github.com/ClusterLabs/pacemaker).

### Installation from the repositories
CentOS: `pacemaker`  
Debian Jessie doesn't contain the Pacemaker packages, we will use `jessie-backports`:
```sh
$ echo "deb http://http.debian.net/debian jessie-backports main" > /etc/apt/sources.list.d/jessie-backports.list
$ apt-get update
$ apt-get install -y -t jessie-backports pacemaker
```

## PCS
PCS is a Pacemaker/Corosync configuration system. It makes configuration and management of the whole cluster much more easier. It consists of command-line program **pcs** and a graphical user interface **pcs-gui**. More information on the project [GitHub page](#https://github.com/ClusterLabs/pcs).

### Installation from the repositories - CentOS
Precompiled package `pcs` is unfortunately only available for CentOS. For Debian the default configuration shell is `crmsh`, but we need PCS for configuration consistency.

### Installation form the source - Debian
```sh
$ apt-get install -y python-setuptools python-lxml
$ git clone https://github.com/ClusterLabs/pcs.git
$ cd pcs/
$ make install
```

## GlusterFS
GlusterFS is a scalable network filesystem. Using common off-the-shelf hardware, you can create large, distributed storage solutions for media streaming, data analysis, and other data- and bandwidth-intensive tasks. More on the [official website](https://www.gluster.org/) or the project [GitHub page](https://github.com/gluster/glusterfs).

### Prerequisites
On Centos, we have to install an additional repository:
```sh
$ yum install -y centos-release-gluster38
$ yum update
$ yum install -y glusterfs-server glusterfs-resource-agents

#start and enable GlusterFS daemon
$ systemctl start glusterd.service
$ systemctl enable glusterd.service
```
Debian:
```sh
$ apt-get install -y glusterfs-server

#start and enable GlusterFS daemon
$ systemctl start glusterfs-server
$ systemctl enable glusterfs-server
```