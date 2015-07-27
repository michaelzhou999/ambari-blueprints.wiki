# HDP Cluster Deployment

## Dockerized Multi-Node Cluster

This describes the steps to deploy a multi-node HDP cluster. Upon successful completion, you should be able to log into Ambari Web (port 8080) of the `amb0` container and see multiple hosts, which are all docker containers.

Note that the examples download `Ambari v1.7.0` docker image which can deploy `HDP v2.2`.

### Preparation

First thing first, if you download and import the `centos66-base.ova` image from `P:\_Personal Folders\Michael.Zhou\vagrant-boxes`, you can skip this entire `Preparation` step and move to `Cluster` step. The `ova` image already had `docker v1.5.0` installed/configured and ambari docker image 1.7.0 pulled. The default login credentials are `vagrant:vagrant`, and this user has `sudo` privilege as well (`sudo -s`).

- A Virtual or Physical Linux Machine

  The Linux machine MUST have `docker` installed, and optionally `X11` for convenience if you'd like to work in a GUI environment.

  We will use `CentOS v6.6` for this tutorial, though you are free to choose another Linux distro that supports docker.
  
  Note Docker is only supported on CentOS/RHEL starting from version 6.

- Docker

  Make sure `epel-release` repo is in place, where docker RPM is hosted.
  
  ```
  sudo yum install -y epel-release
  ```
Following output will be displayed:
  ```
  [vagrant@centos66 ~]$ sudo yum install -y epel-release
Loaded plugins: fastestmirror, refresh-packagekit
Setting up Install Process
Loading mirror speeds from cached hostfile
epel/metalink                                            |  13 kB     00:00     
 * base: linux.cc.lehigh.edu
 * epel: fedora-epel.mirror.iweb.com
 * extras: repos.dfw.quadranet.com
 * updates: linux.mirrors.es.net
base                                                     | 3.7 kB     00:00     
extras                                                   | 3.4 kB     00:00     
updates                                                  | 3.4 kB     00:00     
Package epel-release-6-8.noarch already installed and latest version
Nothing to do
```
Install docker

  ```
  sudo yum install -y docker-io
  ```
Following output will be displayed:

```
[vagrant@centos66 ~]$ sudo yum install -y docker-io
Loaded plugins: fastestmirror, refresh-packagekit
Setting up Install Process
Loading mirror speeds from cached hostfile
 * base: linux.cc.lehigh.edu
 * epel: fedora-epel.mirror.iweb.com
 * extras: repos.dfw.quadranet.com
 * updates: linux.mirrors.es.net
Resolving Dependencies
--> Running transaction check
---> Package docker-io.x86_64 0:1.5.0-1.el6 will be updated
---> Package docker-io.x86_64 0:1.6.2-3.el6 will be an update
--> Finished Dependency Resolution

Dependencies Resolved

================================================================================
 Package            Arch            Version                 Repository     Size
================================================================================
Updating:
 docker-io          x86_64          1.6.2-3.el6             epel          5.0 M

Transaction Summary
================================================================================
Upgrade       1 Package(s)

Total download size: 5.0 M
Downloading Packages:
http://fedora-epel.mirror.iweb.com/6/x86_64/docker-io-1.6.2-3.el6.x86_64.rpm: [Errno 14] PYCURL ERROR 22 - "The requested URL returned error: 404 Not Found"
Trying other mirror.
http://mirror.pnl.gov/epel/6/x86_64/docker-io-1.6.2-3.el6.x86_64.rpm: [Errno 14] PYCURL ERROR 22 - "The requested URL returned error: 404 Not Found"
Trying other mirror.
docker-io-1.6.2-3.el6.x86_64.rpm                         | 5.0 MB     00:02     
Running rpm_check_debug
Running Transaction Test
Transaction Test Succeeded
Running Transaction
  Updating   : docker-io-1.6.2-3.el6.x86_64                                 1/2 
  Cleanup    : docker-io-1.5.0-1.el6.x86_64                                 2/2 
  Verifying  : docker-io-1.6.2-3.el6.x86_64                                 1/2 
  Verifying  : docker-io-1.5.0-1.el6.x86_64                                 2/2 

Updated:
  docker-io.x86_64 0:1.6.2-3.el6                                                

Complete!
```
  For successful installation, you should see something like this:

  ```
  [vagrant@centos66 ~]$ rpm -qa | grep docker
  docker-io-1.5.0-1.el6.x86_64
  ```

- User

  To allow non-privileged users, e.g., `vagrant`, to be able to run docker commands, you will want to create a `docker` group if it does not exists yet, add the user(s) to the group and restart the docker service.
  
  ```
  # Create docker group
  sudo groupadd docker

  # Add user vagrant to docker group
  sudo usermod -aG docker vagrant

  # Restart docker service
  sudo service docker restart
  ```

  If successful, you should see the user added into the `docker` group:

  ```
  [vagrant@centos66 ~]$ id vagrant
  uid=500(vagrant) gid=500(vagrant) groups=500(vagrant),491(docker)
  ```

- Ambari Docker Image

  Download Ambari docker image from central repository.

  ```
  docker pull sequenceiq/ambari:1.7.0
  ```
Following output will be displayed on the screen:

```
[vagrant@centos66 ~]$ docker pull sequenceiq/ambari:1.7.0
Pulling repository sequenceiq/ambari
51502f6938f0: Pulling dependent layers 
89b52f216c6c: Download complete 
47fb1b41ad2f: Download complete 
08f25e6d880b: Download complete 
5032be9f808a: Download complete 
189cb885ba89: Download complete 
b7822357f520: Download complete 
b1e58a832efd: Download complete 
5bc3a847e4e4: Download complete 
b7c2fd737a85: Download complete 
39150769ad52: Download complete 
6db61134ec96: Download complete 
62938965066b: Download complete 
0ce3353609e8: Download complete 
9802bdc3707b: Download complete 
a182e5ec9602: Download complete 
8e26b20397c7: Download complete 
409377af96c1: Download complete 
5ba8f8196bf0: Download complete 
5fd865b64a67: Download complete 
69019ae176b4: Download complete 
1e5a57755b72: Download complete 
3653c93b507a: Download complete 
e455a172a1c5: Download complete 
7c8980fc64bf: Download complete 
29ce6b5b5517: Download complete 
26f072559c4c: Download complete 
238c5be9473e: Download complete 
6390a6143932: Download complete 
e2a4065095c4: Download complete 
a6a647c56104: Download complete 
4445aa916f90: Download complete 
79bc12bf4460: Download complete 
51502f6938f0: Download complete 
99db190d93d7: Download complete 
ed6cfebf35ed: Download complete 
fe99048c15ef: Download complete 
07ccca201216: Download complete 
bc9d4248f3d2: Download complete 
1794837897bf: Download complete 
2899e11a2eca: Download complete 
c16213b5c7f3: Download complete 
e28ba5f27bb2: Download complete 
a5a68623d274: Download complete 
c0499a5bd342: Download complete 
e4bd6042a80b: Download complete 
88b11da51b91: Download complete 
3f45d7083183: Download complete 
ea436046a463: Download complete 
dc9595f8378b: Download complete 
9fc1a4387093: Download complete 
a712c9a6a809: Download complete 
ff50c1135a61: Download complete 
16b2c79e2306: Download complete 
56313e991d3a: Download complete 
86548a55c017: Download complete 
Status: Image is up to date for sequenceiq/ambari:1.7.0
```
  You should see the image downloaded locally.

  ```
  [vagrant@centos66 ~]$ docker images
  REPOSITORY          TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
  sequenceiq/ambari   1.7.0               51502f6938f0        4 months ago        4.761 GB
  ```

### Cluster

- Helper Functions

  SequenceIQ created a couple of shell functions that can save a lot of typing of long docker commands therefore they are highly recommended. The following command will download the file and stick it into /etc/profile.d directory.

  ```
  sudo curl -Lo /etc/profile.d/amb.sh j.mp/docker-ambari-170
  . /etc/profile.d/amb.sh
  ```

With all the above preparations, we are now ready to create an HDP cluster that consists of pure docker containers. Depending upon the blueprints you want to use, change the number in the command accordingly.

Note the following command will pull a docker image from central repo if the image is not found in local repository (not the case if you download the aforementioned OVA image), and this can take a while depending on your network connection. Time to get a cup of coffee once you issue this command.

```
amb-start-cluster 3
```

You shall see 3 docker containers created which are pre-configured and have Ambari agents running.

```
[vagrant@centos66 ~]$ docker ps 
CONTAINER ID        IMAGE                     COMMAND                CREATED             STATUS              PORTS                          NAMES
bf32dc30d861        sequenceiq/ambari:1.7.0   "/usr/local/serf/bin   6 seconds ago       Up 5 seconds        7373/tcp, 7946/tcp, 8080/tcp   amb2                
99f5956324b4        sequenceiq/ambari:1.7.0   "/usr/local/serf/bin   7 seconds ago       Up 6 seconds        7373/tcp, 7946/tcp, 8080/tcp   amb1                
bd8c5f0f7099        sequenceiq/ambari:1.7.0   "/usr/local/serf/bin   7 seconds ago       Up 6 seconds        8080/tcp, 7373/tcp, 7946/tcp   amb0
```

### Blueprint

We will use Blueprint to deploy the 3-node cluster.

Start Ambari Shell

```
amb-shell
```

You should see the ambari-shell prompt if successful.

```
    _                _                   _  ____   _            _  _
   / \    _ __ ___  | |__    __ _  _ __ (_)/ ___| | |__    ___ | || |
  / _ \  | '_ ` _ \ | '_ \  / _` || '__|| |\___ \ | '_ \  / _ \| || |
 / ___ \ | | | | | || |_) || (_| || |   | | ___) || | | ||  __/| || |
/_/   \_\|_| |_| |_||_.__/  \__,_||_|   |_||____/ |_| |_| \___||_||_|

Welcome to Ambari Shell. For command and param completion press TAB, for assistance type 'hint'.
ambari-shell>
```

Type the following command to add a blueprint, and automatically map the cluster to the blueprint's hostgroups.

```
blueprint add --url https://raw.githubusercontent.com/michaelzhou999/ambari-blueprints/master/multi-node-hdfs-yarn.json
cluster build --blueprint multi-node-hdfs-yarn
cluster autoAssign
```
Following output will be displayed on the screen:

```
ambari-shell>blueprint add --url https://raw.githubusercontent.com/michaelzhou999/ambari-blueprints/master/multi-node-hdfs-yarn.json
Blueprint: 'multi-node-hdfs-yarn' has been added
ambari-shell>cluster build --blueprint multi-node-hdfs-yarn
  HOSTNAME         STATE
  ---------------  ---------------
  amb2.mycorp.kom  amb2.mycorp.kom
  amb1.mycorp.kom  amb1.mycorp.kom
  amb0.mycorp.kom  amb0.mycorp.kom

  HOSTGROUP  COMPONENT
  ---------  -------------------
  slave_1    YARN_CLIENT
  slave_1    NODEMANAGER
  slave_1    HDFS_CLIENT
  slave_1    SLIDER
  slave_1    KAFKA_BROKER
  slave_1    ZOOKEEPER_CLIENT
  slave_1    GANGLIA_MONITOR
  slave_1    DATANODE
  slave_1    MAPREDUCE2_CLIENT
  master     NAMENODE
  master     GANGLIA_SERVER
  master     APP_TIMELINE_SERVER
  master     HISTORYSERVER
  master     ZOOKEEPER_SERVER
  master     RESOURCEMANAGER
  master     SECONDARY_NAMENODE
  master     NAGIOS_SERVER
  master     HDFS_CLIENT
  master     MAPREDUCE2_CLIENT
  master     YARN_CLIENT
  master     GANGLIA_MONITOR

CLUSTER_BUILD:multi-node-hdfs-yarn>cluster autoAssign
  HOSTGROUP  HOST
  ---------  ---------------
  master     amb0.mycorp.kom
  slave_1    amb1.mycorp.kom
  slave_1    amb2.mycorp.kom
```
For verifications, type these in Ambari Shell.

```
ambari-shell>blueprint list
  BLUEPRINT             STACK
  --------------------  -------
  multi-node-hdfs-yarn  HDP:2.2
```

Here is the sample output.

```
ambari-shell>cluster build --blueprint multi-node-hdfs-yarn
  HOSTNAME         STATE
  ---------------  ---------------
  amb2.mycorp.kom  amb2.mycorp.kom
  amb1.mycorp.kom  amb1.mycorp.kom
  amb0.mycorp.kom  amb0.mycorp.kom

  HOSTGROUP  COMPONENT
  ---------  -------------------
  slave_1    YARN_CLIENT
  slave_1    NODEMANAGER
  slave_1    HDFS_CLIENT
  slave_1    SLIDER
  slave_1    KAFKA_BROKER
  slave_1    ZOOKEEPER_CLIENT
  slave_1    GANGLIA_MONITOR
  slave_1    DATANODE
  slave_1    MAPREDUCE2_CLIENT
  master     NAMENODE
  master     GANGLIA_SERVER
  master     APP_TIMELINE_SERVER
  master     HISTORYSERVER
  master     ZOOKEEPER_SERVER
  master     RESOURCEMANAGER
  master     SECONDARY_NAMENODE
  master     NAGIOS_SERVER
  master     HDFS_CLIENT
  master     MAPREDUCE2_CLIENT
  master     YARN_CLIENT
  master     GANGLIA_MONITOR

  CLUSTER_BUILD:multi-node-hdfs-yarn>cluster autoAssign
  HOSTGROUP  HOST
  ---------  ---------------
  master     amb0.mycorp.kom
  slave_1    amb1.mycorp.kom
  slave_1    amb2.mycorp.kom
```

### Deployment

Type this command in Ambari Shell to deploy the cluster!

```
cluster create --exitOnFinish true
```

At this moment, the progress should show in the top right corner of the terminal. Or you can log into Ambari Server to check installation progress.

There are multiple ways to get the IP address of Ambari server. Here is one (where bd8c5f0f7099 is the container ID of amb0):

```
docker exec -it bd8c5f0f7099 bash
```

Once you are in the container, issue normal Linux command like `ifconfig` to find out.

```
bash-4.1# ifconfig
eth0      Link encap:Ethernet  HWaddr 02:42:AC:11:00:02  
          inet addr:172.17.0.2  Bcast:0.0.0.0  Mask:255.255.0.0
```

Now you can connect to `http://172.17.0.2:8080` in your browser, using `admin:admin` to log into Ambari.
