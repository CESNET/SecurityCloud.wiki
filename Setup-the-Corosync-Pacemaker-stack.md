### Configuration
There are three configuration option in `install.conf` for this step: `vip_address`, `vip_prefix`, and `vip_interface`. `vip_address` is an IP address that will be assigned to the interface `vip_interface` and configured with a `vip_prefix` network prefix length. This is the primary IP address you should use to access the cluster, because it ensures transparency of the active proxy failure. This virtual (also called floating or cluster) IP is assigned to one of the the computers where proxy is running (thus making it **active**, the other proxies are **passive**). In case of failure, it is transparently migrated to one of the passive proxies (activating it).

`vip_address` is mandatory and has to be an IPv4 address specified in a dotted quad format. `vip_prefix` is optional and has to be a decimal number which encodes the network prefix length (e.g., 24 and not 255.255.255.0). If unspecified, the script will try to determine this from the routing table. `vip_interface` is optional and it is the name of the device to add the address to. Do NOT specify an alias interface in the form eth0:1 or anything here; rather, specify the base interface only. If unspecified, the script will try to determine this from the routing table (if vip_address belongs to some interface's subnet, then virtual_ip is assigned to that interface).

### Run the installation script
On an arbitrary node run:
```Shell
./install.sh stack
```

### Verify the installation
Configuration file for Corosync `corosync.conf` was automatically generated, check if everything is according to your needs:
```Shell
$ cat /etc/corosync/corosync.conf
```

Check if Corosync and Pacemaker **daemons** are up and running:
```Shell
$ systemctl status corosync.service
$ systemctl status pacemaker.service
```

Output of the `corosync-cpgtool` should be similar to the output below. Groups `crmd`, `attrd`, `stonith-ng`, `cib` and `pacemakerd` are created by Pacemaker and every node should belong to all of them. Group `ipfixcol` is created by IPFIXcol proxy and both the active and passive instances of the proxy should belong the this group.
```Shell
$ corosync-cpgtool
Group Name             PID         Node ID
ipfixcol
                     15935               1 (10.4.0.29)
                     15403               2 (10.4.0.31)
crmd
                     15935               1 (10.4.0.29)
                     15092               4 (10.4.0.33)
                     15074               3 (10.4.0.37)
                     15403               2 (10.4.0.31)
attrd
                     15933               1 (10.4.0.29)
                     15090               4 (10.4.0.33)
                     15072               3 (10.4.0.37)
                     15401               2 (10.4.0.31)
stonith-ng
                     15931               1 (10.4.0.29)
                     15088               4 (10.4.0.33)
                     15070               3 (10.4.0.37)
                     15399               2 (10.4.0.31)
cib
                     15930               1 (10.4.0.29)
                     15087               4 (10.4.0.33)
                     15069               3 (10.4.0.37)
                     15398               2 (10.4.0.31)
pacemakerd
                     15910               1 (10.4.0.29)
                     15067               4 (10.4.0.33)
                     15048               3 (10.4.0.37)
                     15378               2 (10.4.0.31)

```

Installation script also set some **properties** (attributes) for you. Important properties are `flow-primary-brick` and `flow-backup-brick` which should be set to the values of `gfs_flow_primary_brick` and `gfs_flow_backup_brick` options from `install.conf`, respectively. Property `stonith-enabled` is set to false, you should enable STONITH if you have any fencing device. As you can see in the Node Attributes section of the output, each subcollector has assigned a `successor`.
```Shell
$ pcs property show
Cluster Properties:
 cluster-infrastructure: corosync
 cluster-name: security_cloud
 dc-version: 1.1.13-10.el7_2.2-44eb2dd
 flow-backup-brick: /data/glusterfs/flow/brick2/
 flow-primary-brick: /data/glusterfs/flow/brick1/
 have-watchdog: false
 stonith-enabled: false
Node Attributes:
 sub1.example.org: successor=2
 sub2.example.org: successor=3
 sub3.example.org: successor=1
```

During installation were created several **resources** - primitives and clones. `gluster-daemon` manages GlusterFS service, `gluster-conf-mount` and `gluster-flow-mount` ensures that both GlusterFS volumes are mounted. `ipfixcol-proxy` manages proxy instances of the IPFIXcol and `ipfixcol-subcollector` manages subcollector instances. As you can see, proxy is started on the dedicated proxy node (proxy1.example.org) and on a subcollector (sub1.example.org). Active instance is on the dedicated node, because `virtual-ip` resource is also started on the dedicated node. Subcollector is started on all the subcollector nodes. All resources except `virtual-ip` are cloned (started on multiple nodes).
```Shell
$ pcs resource show
 Clone Set: gluster-daemon-clone [gluster-daemon]
     Started: [ proxy1.example.org sub1.example.org sub2.example.org sub3.example.org ]
 Clone Set: gluster-conf-mount-clone [gluster-conf-mount]
     Started: [ proxy1.example.org sub1.example.org sub2.example.org sub3.example.org ]
 Clone Set: gluster-flow-mount-clone [gluster-flow-mount]
     Started: [ proxy1.example.org sub1.example.org sub2.example.org sub3.example.org ]
 Clone Set: ipfixcol-proxy-clone [ipfixcol-proxy]
     Started: [ proxy1.example.org sub1.example.org ]
 Clone Set: ipfixcol-subcollector-clone [ipfixcol-subcollector]
     Started: [ sub1.example.org sub2.example.org sub3.example.org ]
     Stopped: [ proxy1.example.org ]
 virtual-ip     (ocf::heartbeat:IPaddr2):       Started proxy1.example.org
```

The last thing installation script set was **constraints**. Your output should be the same as output below.
```Shell
$ pcs constraint show
Location Constraints:
  Resource: ipfixcol-proxy-clone
    Constraint: location-ipfixcol-proxy-clone
      Rule: score=100
        Expression: not_defined successor
  Resource: ipfixcol-subcollector-clone
    Constraint: location-ipfixcol-subcollector-clone
      Rule: score=-INFINITY
        Expression: not_defined successor
Ordering Constraints:
  start gluster-daemon-clone then start gluster-conf-mount-clone (kind:Mandatory)
  start gluster-daemon-clone then start gluster-flow-mount-clone (kind:Mandatory)
  start gluster-conf-mount-clone then start ipfixcol-proxy-clone (kind:Optional)
  start gluster-conf-mount-clone then start ipfixcol-subcollector-clone (kind:Optional)
  start gluster-flow-mount-clone then start ipfixcol-subcollector-clone (kind:Mandatory)
Colocation Constraints:
  virtual-ip with ipfixcol-proxy-clone (score:INFINITY)
```

### Verify the operation
#### Reception and storage
Together with IPFIXcol, several other tools are installed. One of them, the `ipfixsend`, can replay IPFIX file.  This is very useful for us now, because we've got all the programs running and we want to see if everything is working. In the SecurityCloud repository, there is a IPFIX file prepared for this purpose. Lets replay it and simulate the IPFIX exporter (let the `ipfixsend` running for few minutes):
```Shell
# change the VIRTUAL_IP according to what you set in the `install.conf`
$ ipfixsend -i SecurityCloud/ipfixcol/examples/01_QuickStartGuide/example_flows.ipfix -d $VIRTUAL_IP -R 1.0
```

Each subcollector received its portion of the data and stored it to the `flow` shared volume in the directory named after the node's hostname:
```Shell
$ ls -l /data/flow/
total 32
drwxr-x--x 3 root root 4096 Jul 29 11:45 sub1.example.org
drwxr-x--x 3 root root 4096 Jul 29 11:45 sub2.example.org
drwxr-x--x 3 root root 4096 Jul 29 11:45 sub3.example.org
```

#### Querying
Now we got some flow data on each node that we can query, hooray! In a subdirectory named after the node's hostname, there is a directory structure in the form of a `year/month/day/` (e.g. /data/flow/sub1.example.org/2016/08/10/) where all your flow data are stored. Path parameter to the `fdistdump-ha` is either absolute path or a path relative to the subdirectory named after the node's hostname (e.g. year/ or year/month/ or year/month/day/, ...). For more information run `fdistdump-ha -h`.
```Shell
$ fdistdump-ha -f "-s srcport" 2016
launching command: mpiexec -wdir /tmp/ -host proxy1.example.org,sub1.example.org,sub2.example.org,sub3.example.org fdistdump -s srcport /data/glusterfs/flow/brick1/%h/2016

first                       last                        bytes       pkts        flows     srcport     duration         bps         pps       bpp
2015-08-03 12:08:14.029     2015-08-03 12:11:32.474     424.5 M     360.9 k     8.6 k     443         00:03:18.445     17.1 M      1.8 k     1.2 k
2015-08-03 12:11:09.523     2015-08-03 12:11:38.594     833.4 k     5.0 k       4.7 k     53          00:00:29.071     229.3 k     171.6     167.0
2015-08-03 12:08:19.116     2015-08-03 12:11:32.534     50.4 M      50.6 k      4.4 k     80          00:03:13.418     2.1 M       261.8     996.0
2015-08-03 12:09:15.578     2015-08-03 12:11:31.967     116.7 k     970         600       0           00:02:16.389     6.8 k       7.1       120.0
2015-08-03 12:11:12.771     2015-08-03 12:11:31.565     28.0 k      450         350       5228        00:00:18.794     11.9 k      23.9      62.0
2015-08-03 12:11:07.743     2015-08-03 12:11:30.909     31.9 k      250         220       3544        00:00:23.166     11.0 k      10.8      127.0
2015-08-03 12:11:21.091     2015-08-03 12:11:32.021     37.1 k      270         220       6881        00:00:10.930     27.2 k      24.7      137.0
2015-08-03 12:11:02.444     2015-08-03 12:11:32.486     41.5 k      750         190       5222        00:00:30.042     11.1 k      25.0      55.0
2015-08-03 12:11:23.204     2015-08-03 12:11:32.159     12.9 k      170         170       123         00:00:08.955     11.5 k      19.0      76.0
2015-08-03 12:11:22.359     2015-08-03 12:11:31.821     72.2 k      930         160       2703        00:00:09.462     61.0 k      98.3      77.0

processed records summary:
        39.8 k flows, 567.0 k packets, 490.0 M bytes
        0.068097 seconds, 584.3 k flows/second
```
On the first line of the output you can see the actual command we are running (`fdistdump-ha` is just a wrapper for `fdistdump`). The command is suited for the current state of the cluster (if node is down, use its successor). Following lines are results of your query.
