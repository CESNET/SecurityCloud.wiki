# Installation
CentOS 7, Debian 8

* GCC
* automake
* autoconf
* libtool
* flex
* bison
* python3

Paths:
LIBDIR:
CentOS /usr/lib64/
Debian [Multiarch](https://wiki.debian.org/Multiarch/): /usr/lib/<triplet> (for instance /usr/lib/x86_64-linux-gnu/)

## libnf
[GitHub page](https://github.com/VUTBR/nf-tools)

CentOS:
```sh
patch bzip2-devel
```
Debian:
```sh
libbz2-dev
```
Installation from the source:
```sh
$ git clone https://github.com/VUTBR/nf-tools.git
$ cd nf-tools/libnf/c/
$ ./prepare-nfdump.sh
$ autoreconf -i
$ ./configure --prefix=/usr/ --libdir=$LIBDIR
$ make
$ make install
```

Test:
```sh
$ libnf-info
$ lnf_ex01_writer -f out.flow -n 1000
$ lnf_ex02_reader -f out.flow
```

## IPFIXcol
[GitHub page](https://github.com/CESNET/ipfixcol)

CentOS:
```sh
gcc-c++ libxml2-devel openssl-devel lksctp-tools-devel docbook-style-xsl doxygen corosync-devel
```
Debian:
```sh
pkg-config libxml2-dev libssl-dev libsctp-dev xsltproc docbook-xsl doxygen libcpg-dev corosync-dev
```
Installation from the source:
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
```

## fdistdump
[GitHub page](https://github.com/CESNET/fdistdump)

CentOS:
```sh
mpich-devel mpich-autoload
```
Debian:
```sh
libmpich-dev
```
Installation from the source:
```sh
$ git clone --branch develop https://github.com/CESNET/fdistdump.git
$ cd fdistdump/
$ autoreconf -i
$ ./configure --prefix=/usr/
$ make
$ make install
```

## Corosync Cluster Engine
[Official website](http://corosync.github.io/corosync/), [GitHub page](https://github.com/corosync/corosync)

Installation from the official repositories:
CentOS and Debian:
```sh
corosync
```

## Pacemaker
[Official website](http://clusterlabs.org/), [GitHub page](https://github.com/ClusterLabs/pacemaker)

Installation from the official repositories:
CentOS:
```sh
pacemaker
```
Debian Jessie doesn't contain the Pacemaker packages, we will use jessie-backports:
```sh
$ echo "deb http://http.debian.net/debian jessie-backports main" > /etc/apt/sources.list.d/jessie-backports.list
$ apt-get update
$ apt-get install -t jessie-backports pacemaker
```