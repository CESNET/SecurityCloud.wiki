This one is easy, because you've already installed `fdistdump` as a prerequisite. Now you need to run `install.sh` script to install `fdistdump-ha`, which is a wrapper bringing support for high-availability using Corosync/Pacemaker stack.

### Run the installation script
On an arbitrary node run:
```Shell
./install.sh fdistdump
```

### Verify the installation
```Shell
$ whereis fdistdump-ha
fdistdump-ha: /usr/bin/fdistdump-ha
```
<!--
Tohle nefunguje, protoze jeste neexistuje atribut "flow-primary-brick" a dalsi.

```Shell
$ fdistdump-ha 2016/08/10
launching command: mpiexec -wdir /tmp/ -host proxy1.securitycloud.com,sub1.securitycloud.com,sub2.securitycloud.com,sub3.securitycloud.com fdistdump /data/glusterfs/flow/brick1/%h/2016/08/10/

summary: 0 flows, 0 packets, 0 bytes
         0.005325 seconds, 0.0 flows/second
Warning on 1/3, sub1.securitycloud.com caused by path: No such file or directory "/data/glusterfs/flow/brick1/sub1.securitycloud.com/2016/08/10/"
Warning on 2/3, sub2.securitycloud.com caused by path: No such file or directory "/data/glusterfs/flow/brick1/sub2.securitycloud.com/2016/08/10/"
Warning on 3/3, sub3.securitycloud.com caused by path: No such file or directory "/data/glusterfs/flow/brick1/sub1.securitycloud.com/2016/08/10/"
```
The warnings above are expected, because we don't have any flow records from 10. 08. 2016 yet.
-->