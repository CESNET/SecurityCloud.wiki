# GlusterFS
GlusterFS is a scalable network filesystem. Using common off-the-shelf hardware, you can create large, distributed storage solutions for media streaming, data analysis, and other data- and bandwidth-intensive tasks. More on the [official website](https://www.gluster.org/) or the project [GitHub page](https://github.com/gluster/glusterfs).

### Start and enable required services
```sh
#start and enable GlusterFS daemon on CentOS
$ systemctl start glusterd.service
$ systemctl enable glusterd.service

#start and enable GlusterFS daemon on Debian
$ systemctl start glusterfs-server
$ systemctl enable glusterfs-server
```

# DRBD
TODO