If you don't have any experience with the IPFIXcol, please read at least the [collecting flow records](Collecting flow records) section on this wiki. If you've already worked with IPFIXcol before, read it anyway :smile:.

### Run the installation script
```Shell
./install.sh ipfixcol
```

### Verify the installation
OCF resource agent and its metadata file should be present:
```Shell
$ ls -l /usr/lib/ocf/resource.d/cesnet/
total 16
-rw-r--r-- 1 root root  3704 Jul 28 13:16 ipfixcol.metadata
-rwxr-xr-x 1 root root 12046 Jul 28 13:16 ipfixcol.sh
```

Automaticly generated IPFIXcol configuration files should be present:
```Shell
$ ls -l /data/conf/ipfixcol/
total 3
-rw-r--r-- 1 root root 1568 Jul 28 13:16 startup-proxy.xml
-rw-r--r-- 1 root root  979 Jul 28 13:16 startup-subcollector.xml
```

### Configuration
In the previous step we created a shared GlusterFS volume `conf`, now we are using to use it as a storage for the startup configuration files for the IPFIXcol. Shared volume brings a big benefit: configuration files are always consistent across all the nodes and we can create/modify/remove them from any node.

Both proxy and subcollector configuration files were gerenated during installation according to `install.conf`, but you should verify that all the options are correct. Feel free to modify it as you want or need!

#### Proxy
Proxy startup configuration file is stored on path `ipfixcol/startup-proxy.xml` relative to your `conf` volume mount point (`/data/conf/ipfixcol/startup-proxy.xml` according to the example configuration).
```xml
<collectingProcess>
  <name>UDP-CPG collector</name>
  <udp-cpgCollector>
    <name>Listening port 4739</name>
    <localPort>4739</localPort>
    <templateLifeTime>1800</templateLifeTime>
    <optionsTemplateLifeTime>1800</optionsTemplateLifeTime>
    <CPGName>ipfixcol</CPGName>
  </udp-cpgCollector>
  <exportingProcess>Forward UDP</exportingProcess>
</collectingProcess>
```
```xml
<exportingProcess>
  <name>Forward UDP</name>
  <destination>
    <name>Forward flows to collectors</name>
    <fileWriter>
      <fileFormat>forwarding</fileFormat>
      <distribution>RoundRobin</distribution>
      <defaultPort>4741</defaultPort>
      <destination>
        <ip>sub1.securitycloud.com</ip>
      </destination>
      <destination>
        <ip>sub2.securitycloud.com</ip>
      </destination>
      <destination>
        <ip>sub3.securitycloud.com</ip>
      </destination>
    </fileWriter>
  </destination>
  <singleManager>yes</singleManager>
</exportingProcess>
```

#### Subcollector
Subcollector startup configuration file is stored on path `ipfixcol/startup-subcollector.xml` relative to your `conf` volume mount point (`/data/conf/ipfixcol/startup-subcollector.xml` according to the example configuration).
```xml
<collectingProcess>
  <name>TCP collector</name>
  <tcpCollector>
    <name>Listening port 4741</name>
    <localPort>4741</localPort>
  </tcpCollector>
  <exportingProcess>Store flows</exportingProcess>
</collectingProcess>
```
```xml
<exportingProcess>
  <name>Store flows</name>
  <destination>
    <name>Storage</name>
    <fileWriter>
      <fileFormat>lnfstore</fileFormat>
      <profiles>no</profiles>
      <storagePath>/data/flow//%h/</storagePath>
      <prefix>nfcapd.</prefix>
      <suffixMask>%Y%m%d%H%M%S</suffixMask>
      <identificatorField>securitycloud</identificatorField>
      <compress>yes</compress>
      <dumpInterval>
        <timeWindow>300</timeWindow>
        <align>yes</align>
      </dumpInterval>
    </fileWriter>
  </destination>
  <singleManager>yes</singleManager>
</exportingProcess>
```