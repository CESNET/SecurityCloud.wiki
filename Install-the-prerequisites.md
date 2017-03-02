## Introduction
HA flow collector has several software prerequisites you have to install on each node before you can continue.
Some of these are programs are available as precompiled packages, therefore installation is easy (you can use package manager). The other programs are less common and are available only in the form of a source code.
You can use any OS/distribution you like, but this instructions are limited to two GNU/Linux distributions: CentOS 7 and Debian 8.

## Fedora Copr repositories
Fedora Copr is an easy-to-use automatic build system providing a package repository as its output.
If you are using an RPM-based Linux distribution (like CentOS, RHEL or Fedora), you can use RPM packages from CESNET repositories and make the prerequisites installation step much easier.

### How to enable a repository
Substitute "project" with a desired project (IPFIXcol, fdistdump, ...).

#### If you are using a DNF:
```Shell
dnf copr enable @CESNET/project
```
#### If you are using Yum with a `yum-plugin-copr` plugin:
```Shell
yum copr enable @CESNET/project
```
#### Otherwise:
You have to download a repo file and place it to the `/etc/yum.repos.d/`:  
1. Select a project in [@CESNET Copr group](https://copr.fedorainfracloud.org/groups/g/CESNET/coprs/)  
2. Select a release (e.g. Epel for CentOS 7, Fedora, ...)  
3. Download a repo file to the `/etc/yum.repos.d/` directory, for example
```Shell
curl https://copr.fedorainfracloud.org/coprs/g/CESNET/fdistdump/repo/epel-7/group_CESNET-fdistdump-epel-7.repo > /etc/yum.repos.d/_copr_@CESNET-fdistdump.repo
```

### Necessary repositories
Enable following repositories on your system:
* [@CESNET/NEMEA](https://copr.fedorainfracloud.org/coprs/g/CESNET/NEMEA/) for libnf
* [@CESNET/IPFIXcol](https://copr.fedorainfracloud.org/coprs/g/CESNET/IPFIXcol/) for IPFIXcol
* [@CESNET/fdistdump](https://copr.fedorainfracloud.org/coprs/g/CESNET/fdistdump/) for fdistdump
Verify by `yum repolist` or `dnf repolist`.

### List of prerequisites
#### Common SW
* GCC
* automake
* autoconf
* libtool
* flex
* bison
* python3
* xmllint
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
C interface for processing nfdump files. More on project [GitHub page](https://github.com/VUTBR/libnf).

### Installation from the repository
You don't have to install libnf separately, because it will be installed automatically as a dependency.
```Shell
yum install libnf
```

### Installation from the source
Dependencies:  
CentOS: `patch bzip2-devel`  
Debian: `libbz2-dev`

Installation:
```Shell
$ git clone --recursive https://github.com/VUTBR/libnf.git
$ cd libnf/
$ ./prepare-nfdump.sh
$ autoreconf -i
$ ./configure --prefix=/usr/ --libdir=$LIBDIR
$ make
$ make install
```

### Test
```Shell
$ libnf-info
$ lnf_ex01_writer -f out.flow -n 1000
$ lnf_ex02_reader -f out.flow
```

## IPFIXcol
IPFIXcol framework is a set of **collector** for capturing IPFIX NetFlow data, input, intermediate and storage **plugins** for collector and **tools** for data processing. More on project [GitHub page](https://github.com/CESNET/ipfixcol).

### Installation from the repository
```Shell
yum install ipfixcol ipfixcol-lnfstore-output ipfixcol-udp-cpg-input
```

### Installation from the source
Dependencies:
CentOS: `gcc-c++ libxml2-devel openssl-devel lksctp-tools-devel docbook-style-xsl doxygen corosynclib-devel`  
Debian: `pkg-config libxml2-dev libssl-dev libsctp-dev xsltproc docbook-xsl doxygen libcpg-dev corosync-dev`

Installation:
```Shell
$ git clone https://github.com/CESNET/ipfixcol.git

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

### Installation from the repository
```Shell
yum install fdistdump-mpich
```

### Installation from the source
Dependencies:
CentOS: `mpich-devel mpich-autoload`  
Debian: `libmpich-dev`

Installation:
```Shell
$ git clone https://github.com/CESNET/fdistdump.git
$ cd fdistdump/
$ autoreconf -i
$ ./configure --prefix=/usr/
$ make
$ make install
```

## Corosync Cluster Engine
The Corosync Cluster Engine is a Group Communication System with additional features for implementing high availability within applications. The project provides several C Application Programming Interface features. More on the [official website](http://corosync.github.io/corosync/) or project [GitHub page](https://github.com/corosync/corosync).

### Installation from the repository
CentOS and Debian: `corosync`

## Pacemaker
Pacemaker is an advanced, scalable High-Availability cluster resource manager for Linux-HA (Heartbeat) and/or Corosync. It supports "n-node" clusters with significant capabilities for managing resources and dependencies. It will run scripts at initialization, when machines go up or down, when related resources fail and can be configured to periodically check resource health. More on the [official website](http://clusterlabs.org/) or project [GitHub page](https://github.com/ClusterLabs/pacemaker).

### Installation from the repository
CentOS: `pacemaker`  
Debian Jessie doesn't contain the Pacemaker packages, we will use `jessie-backports`:
```Shell
$ echo "deb http://http.debian.net/debian jessie-backports main" > /etc/apt/sources.list.d/jessie-backports.list
$ apt-get update
$ apt-get install -y -t jessie-backports pacemaker
```

## PCS
PCS is a Pacemaker/Corosync configuration system. It makes configuration and management of the whole cluster much more easier. It consists of command-line program **pcs** and a graphical user interface **pcs-gui**. More information on the project [GitHub page](https://github.com/ClusterLabs/pcs).

### Installation from the repository (CentOS)
Precompiled package `pcs` is unfortunately only available for CentOS. For Debian the default configuration shell is `crmsh`, but we need PCS for configuration consistency.

### Installation form the source
```Shell
$ apt-get install -y python-setuptools python-lxml
$ git clone https://github.com/ClusterLabs/pcs.git
$ cd pcs/
$ make install
```

## GlusterFS
GlusterFS is a scalable network filesystem. Using common off-the-shelf hardware, you can create large, distributed storage solutions for media streaming, data analysis, and other data- and bandwidth-intensive tasks. More on the [official website](https://www.gluster.org/) or the project [GitHub page](https://github.com/gluster/glusterfs).

### Installation from the repository
On Centos, we have to install an additional repository:
```Shell
$ yum install -y centos-release-gluster38
$ yum update
$ yum install -y glusterfs-server glusterfs-resource-agents
```
Debian:
```Shell
$ apt-get install -y glusterfs-server
```
