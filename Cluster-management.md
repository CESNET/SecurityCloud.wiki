## Additional documentation
If you you've done it all the way here, maybe you want to know more about the HA stack and the tools you've deployed.
We are basically using the Red Hat **high availability add-on**, so good start to understand what is going on here is reading this [overview](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/High_Availability_Add-On_Overview/). There is also a [administration guide](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/High_Availability_Add-On_Administration/) and more importantly a [reference guide](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/High_Availability_Add-On_Reference/) with thorough description of the `pcs` command line interface, cluster creation and administration, fencing, resources, constraints and many more.

There is also a separate [documentation](http://clusterlabs.org/doc/) for the **Pacemaker**. Interesting pages for you may be a [clusters from scratch](http://clusterlabs.org/doc/en-US/Pacemaker/1.1-pcs/html-single/Clusters_from_Scratch/index.html), which is a step-by-step guide for building a high-availability cluster, or a more advanced [configuration explained](http://clusterlabs.org/doc/en-US/Pacemaker/1.1-pcs/html-single/Pacemaker_Explained/index.html), which is an A-Z guide to Pacemaker's configuration options.

## Cluster configuration and management
Main tool you should use for cluster configuration and management is the `pcs`. Documentation for the `pcs` is available as a man page or in the high availability add-on reference guide mentioned above. Although its just a wrapper for Pacemaker command line tools like `cibadmin`, `crm_attribute`, `crm_failcount`, `crm_mon`, `crm_node`, `crm_resource` and others, working with `pcs` is much more comfortable and less error prone than working directly with Pacemaker command line tools.

### PCS example
We will try to stop and then start again some services managed by the Pacemaker - all the instances of the IPFIXcol subcollector. This is needed for example when you change the configuration file `startup-subcollector.xml`.

#### Situation before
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

#### Stop resources

#### Situation between actions

#### Start resources

#### Situation after