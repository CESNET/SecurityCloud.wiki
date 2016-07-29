### Configuration
Only one configuration option in `install.conf` is mandatory for this step: the `virtual_ip`. This is the only IP address you should use to access your cluster, because it ensures transparency of the active proxy failure. This virtual IP is assigned to one of the the computers, where proxy is running (thus making it **active**, the other proxies are **passive**). In case of failure, it is transparently migrated to one of the passive proxies (activating it).

### Run the installation script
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

Installation script also set some **properties** (attributes) for you. Important properties are `flow-primary-brick` and `flow-backup-brick` which should be set to the values of `gfs_flow_primary_brick` and `gfs_flow_backup_brick` options from `setup.conf`, respectively. Property `stonith-enabled` is set to false, you should enable STONITH if you have any fencing device. As you can see in the Node Attributes section of the output, each subcollector has assigned a `successor`. 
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
 sub1.securitycloud.com: successor=2
 sub2.securitycloud.com: successor=3
 sub3.securitycloud.com: successor=1
```

During installation were created several **resources** - primitives and clones. `gluster-daemon` manages GlusterFS service, `gluster-conf-mount` and `gluster-flow-mount` ensures that both GlusterFS volumes are mounted. `ipfixcol-proxy` manages proxy instances of the IPFIXcol and `ipfixcol-subcollector` manages subcollector instances. As you can see, proxy is started on the dedicated proxy node (proxy1.securitycloud.com) and on a subcollector (sub1.securitycloud.com). Active instance is on the dedicated node, because `virtual-ip` resource is also started on the dedicated node. Subcollector is started on all the subcollector nodes. All resources except `virtual-ip` are cloned (started on multiple nodes).
```Shell
$ pcs resource show
 Clone Set: gluster-daemon-clone [gluster-daemon]
     Started: [ proxy1.securitycloud.com sub1.securitycloud.com sub2.securitycloud.com sub3.securitycloud.com ]
 Clone Set: gluster-conf-mount-clone [gluster-conf-mount]
     Started: [ proxy1.securitycloud.com sub1.securitycloud.com sub2.securitycloud.com sub3.securitycloud.com ]
 Clone Set: gluster-flow-mount-clone [gluster-flow-mount]
     Started: [ proxy1.securitycloud.com sub1.securitycloud.com sub2.securitycloud.com sub3.securitycloud.com ]
 Clone Set: ipfixcol-proxy-clone [ipfixcol-proxy]
     Started: [ proxy1.securitycloud.com sub1.securitycloud.com ]
 Clone Set: ipfixcol-subcollector-clone [ipfixcol-subcollector]
     Started: [ sub1.securitycloud.com sub2.securitycloud.com sub3.securitycloud.com ]
     Stopped: [ proxy1.securitycloud.com ]
 virtual-ip     (ocf::heartbeat:IPaddr2):       Started proxy1.securitycloud.com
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