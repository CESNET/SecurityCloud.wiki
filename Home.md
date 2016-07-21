## Annotation
SecurityCloud project aims at developing innovative solution for distributed IP flow storage and its query engine. Moreover, the SecurityCloud collector offers high-availability features, that is, there is no single point of failure, and the distributed collector is able to recover in case of failure of a single component. The SecurityCloud collector is scalable and introduces very low overhead in comparison to solutions based on big data platforms. SecurityCloud project is a joint effort of CESNET, Flowmon Networks and Masaryk University.

## Architecture overview
SecurityCloud collector is a distributed flow-based processing software based on master, slaves and proxy architecture. Proxy serves to receive flow records and distributes (round-robin) these flow records to the slaves while master serves as a central point to query the stored flow records. Please note that a node may serve as master, proxy or slave at the same time.


[[https://github.com/CESNET/SecurityCloud/blob/master/doc/images/proxy.png|alt=octocat|width=600px]]
[[https://github.com/CESNET/SecurityCloud/blob/master/doc/images/mapreduce.png|alt=mapreduce|width=600px]]


SecurityCloud collector consists of two core tools - IPFIXcol and fdistdump. IPFIXcol receives, distributes and stores flow data while fdistdump executes ad hoc user queries upon stored data. IPFIXcol must be instantiated as proxy at proxy node and as collector at slave nodes. Fdistdump is a command line tool that utilizes MPI to communicate with slaves during query execution and utilizes libnf library to read flow data.

## Acknowledgement
The SecurityCloud project is supported by the Technology Agency of the Czech Republic under No. TA04010062 Technology for processing and analysis of network data in big data concept.

# Installation instructions
1. Get a computer cluster with at least two nodes
   * commodity off the shelf hardware is welcome
   * clean CentOS or Debian installation is recommended
   * node-local storage suitable for your flow files
   * at least Gigabit Ethernet is recomended
2. [[Install|SW prerequisites installation]]  all the prerequisites on all nodes.
3. [[Setup|Cluster setup]] your cluster environment.
4. ...