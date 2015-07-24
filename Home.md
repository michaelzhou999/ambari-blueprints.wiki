# HDP Cluster Deployment

## Dockerized Multi-Node Cluster

### Preparation

First thing first, if you choose to download and import `centos66-gui.ova` we already created, everything should be in place and you can skip the entire preparation step and move onto next (Cluster).

- A Virtual or Physical Linux Machine

  The Linux machine MUST have `docker` installed, and Ambari docker image ready, optionally `X11` for convenience if you'd like to work in a GUI environment.

  We will use `CentOS v6.6` for this tutorial, though you are free to choose another OS that supports docker.
  
  Note Docker is only supported on CentOS/RHEL starting from version 6.

- Docker

  Make sure `epel-release` repo is in place.
  
  ```
  sudo yum install -y epel-release
  ```

  Install docker

  ```
  sudo yum install -y docker-io
  ```

  For successful installation, you should see something like this:

  ```
  [vagrant@centos66 ~]$ rpm -qa | grep docker
  docker-io-1.5.0-1.el6.x86_64
  ```

- User

  To allow non-privileged users, e.g., `vagrant`, to be able to run docker commands, you will want to create a `docker` group if it does not exists, add the user(s) to the group and restart the docker service.
  
  ```
  sudo groupadd docker
  sudo usermod -aG docker vagrant
  sudo service docker restart
  ```

  If successful, you should see the user added into the `docker` group:

  ```
  [vagrant@centos66 ~]$ id vagrant
  uid=500(vagrant) gid=500(vagrant) groups=500(vagrant),491(docker)
  ```

- Ambari Image

  Pull the 1.7.0 image from docker's central repository.

  ```
  docker pull sequenceiq/ambari:1.7.0
  ```

  If successful, you should see output like this:
  ```
  [vagrant@centos66 ~]$ docker images
  REPOSITORY          TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
  sequenceiq/ambari   1.7.0               51502f6938f0        4 months ago        4.761 GB
  ```

- Helper Functions

  Now that you have the docker image, you can start running containers. However, SequenceIQ created a couple of shell functions that can save a lot of typing of long docker commands therefore are highly recommended. The following command will download the file and stick it into /etc/profile.d directory.

  ```
  sudo curl -Lo /etc/profile.d/amb.sh j.mp/docker-ambari && . /etc/profile.d/amb.sh
  ```

### Cluster

With all the above preparations, we are now ready to create an HDP cluster that consists of pure docker containers. Depending upon the blueprints you want to use, change the number in the command accordingly.

```
amb-start-cluster 3
```

You shall see 3 docker containers created which are preconfigured and have Ambari agents running.

```
[vagrant@centos66 ~]$ docker ps
CONTAINER ID        IMAGE                     COMMAND                CREATED             STATUS              PORTS                          NAMES
4258661946f0        sequenceiq/ambari:1.7.0   "/usr/local/serf/bin   14 seconds ago      Up 13 seconds       7373/tcp, 7946/tcp, 8080/tcp   amb2                
57dab990c614        sequenceiq/ambari:1.7.0   "/usr/local/serf/bin   15 seconds ago      Up 14 seconds       8080/tcp, 7373/tcp, 7946/tcp   amb1                
9137868ee3d2        sequenceiq/ambari:1.7.0   "/usr/local/serf/bin   16 seconds ago      Up 14 seconds       7946/tcp, 8080/tcp, 7373/tcp   amb0        
```

### Blueprint

### Deployment

