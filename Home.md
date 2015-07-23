# HDP Cluster Deployment

## Dockerized Multi-Node Cluster

### Preparation

First thing first, if you choose to download and import `centos66-gui.ova` we already created, everything should be in place and you can skip the entire preparation step and move onto next (Blueprint).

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

- User


- Ambari Image

  Pull the latest 2.1.0 image from docker's central repository.

  ```
  docker pull sequenceiq/ambari:2.1.0-consul
  ```

### Blueprint

### Cluster

### Deployment

