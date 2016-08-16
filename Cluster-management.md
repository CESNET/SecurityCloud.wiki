## Additional documentation
If you you've done it all the way here, maybe you want to know more about the HA stack and the tools you've deployed.
We are basically using the Red Hat **high availability add-on**, so good start to understand what is going on here is reading this [overview](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/High_Availability_Add-On_Overview/). There is also a [administration guide](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/High_Availability_Add-On_Administration/) and more importantly a [reference guide](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/High_Availability_Add-On_Reference/) with thorough description of the `pcs` command line interface, cluster creation and administration, fencing, resources, constraints and many more.

There is also a separate [documentation](http://clusterlabs.org/doc/) for the **Pacemaker**. Interesting pages for you may be a [clusters from scratch](http://clusterlabs.org/doc/en-US/Pacemaker/1.1-pcs/html-single/Clusters_from_Scratch/index.html), which is a step-by-step guide for building a high-availability cluster, or a more advanced [configuration explained](http://clusterlabs.org/doc/en-US/Pacemaker/1.1-pcs/html-single/Pacemaker_Explained/index.html), which is an A-Z guide to Pacemaker's configuration options.

## Cluster configuration and management
Main tool you should use for cluster configuration and management is the `pcs`. Documentation for the `pcs` is available as a man page or in the high availability add-on reference guide mentioned above. Although its just a wrapper for Pacemaker command line tools like `cibadmin`, `crm_attribute`, `crm_failcount`, `crm_mon`, `crm_node`, `crm_resource` and others, working with `pcs` is much more comfortable and less error prone than working directly with Pacemaker command line tools.

## Example - resource stop and start
We will try to stop and then start again some services managed by the Pacemaker - all the instances of the IPFIXcol subcollector. This is needed for example when you change the configuration file `startup-subcollector.xml`. (There is a `pcs resource restart` command, which would have the same result, but we want to show you the whole process step-by-step.)

### Situation before
Before any action is taken, all the services should be up and running:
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
You can also use `crm_mon` for this purpose. The output is similar to the one above, but `crm_mon` provides a real-time state monitoring with 1 second update interval (by default) and `pcs resource show` is one-shot only. To terminate it press Control-C.
```Shell
$ crm_mon
Last updated: Tue Aug 16 08:27:04 2016          Last change: Thu Aug 11 08:51:26 2016 by root via cibadmin on proxy1.example.org
Stack: corosync
Current DC: proxy1.example.org (version 1.1.13-10.el7_2.4-44eb2dd) - partition with quorum
4 nodes and 18 resources configured

Online: [ proxy1.example.org sub1.example.org sub2.example.org sub3.example.org ]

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
 virtual-ip     (ocf::heartbeat:IPaddr2):       Started proxy1.example.org
```

### Stop resources
We will use `pcs resource disable` to stop the resource if it is running and forbid the cluster from starting it again. With `--wait` option `pcs` will wait for the resource to stop and then return 0 if the resource is stopped or 1 if the resource has not stopped.
```Shell
$ pcs resource disable ipfixcol-subcollector-clone --wait
Resource 'ipfixcol-subcollector-clone' is not running on any node
```
### Situation between actions
Now we want to verify that resource `ipfixcol-subcollector-clone` is really not running on any node. The output of `pcs resource show` changed from the previous: all the subcollectors are stopped now. `crm_mon` would show similar output. You can also use `ps` command to verify that the subcollector processes are not running.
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
     Stopped: [ proxy1.example.org sub1.example.org sub2.example.org sub3.example.org ]
 virtual-ip     (ocf::heartbeat:IPaddr2):       Started proxy1.example.org
```

### Start resources
We will use `pcs resource enable` to allow  the  cluster  to  start the resource `ipfixcol-subcollector-clone`. Because the resource is clone, it will attempt to start the `ipfixcol-subcollector` resource on all the subcollector nodes.
```Shell
$ pcs resource enable ipfixcol-subcollector-clone --wait
Resource 'ipfixcol-subcollector-clone' is running on nodes sub1.example.org, sub2.example.org, sub3.example.org.
```

### Situation after
After restart, all the services should be up and running. Cluster should be in the same state as is was before we executed `pcs resource disable`.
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