## Single Node Cluster with Blueprint

WARNING - DO NOT USE THIS YET!!! WORK IN PROGRESS...

### Preparation

#### Ambari Server

- Installation

  ```
  sudo yum install -y ambari-server
  ```

- Setup

  Choose the defaults to install Java 7 as well as Postgres server.

  ```
  sudo ambari-server setup
  ```

- Service Start

  Once set up, start the Ambari Server.

  ```
  sudo ambari-server start
  ```

#### Ambari Agent

- Installation

  ```
  sudo yum install -y ambari-agent
  ```

- Configuration

  ```
  vi /etc/ambari-agent/conf/ambari-agent.ini
  hostname=<your_ambari_server_hostname>
  ```

- Service Start

  Once set up, start the Ambari Agent.

  ```
  ambari-agent start
  ```

  Confirm that your host is registered with the Ambari Server

  ```
  http://your_ambari_server_hostname:8080/api/v1/hosts
  ```

#### Blueprint and Host Group Mapping

```
sudo -s
cd /root
wget https://raw.githubusercontent.com/michaelzhou999/ambari-blueprints/master/sandbox-hdp-2.3.1.json
```
