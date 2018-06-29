# Integrating Calico with Mesos

Calico introduces IP-per-container & fine-grained security policies to Mesos while maintaining speed and scalability and rendering port-forwarding obsolete. The instructions provided you with the steps to integrate Calico with Mesos on Linux on IBM Z for following distribution:

*    RHEL (7.3, 7.4, 7.5)
*    Ubuntu (16.04, 18.04)
*    SLES 12 SP3

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Prerequisites

  * Mesos  -- Instructions for building Mesos  can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Mesos)
  * Marathon -- Instructions for building Marathon  can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Marathon)
### 1. Build Calico basic components

Instructions for building the basic Calico components that include `calicoctl` and `calico/node` can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-v2.6.x)




### 2. Run Calico with Mesos


1. Run Mesos and Marathon

Refer to the Mesos [document](http://mesos.apache.org/getting-started/)  and  Marathon [document](https://mesosphere.github.io/marathon/docs/)
for details of starting `Mesos master`, `Mesos agent` and `Marathon`

Here are samples to start `Mesos` and `Marathon`:

Start `Zookeeper`:  ("mesos" is the home directory of `Mesos`)
```shell
cd  /<source_root>/mesos/build/3rdparty/zookeeper-3.4.8
cp conf/zoo_sample.cfg conf/zoo.cfg
bin/zkServer.sh start
```
Start `Mesos master`:
```shell
mesos-master --zk=zk://<run_zookeeper_host>:2181/mesos --port=5050 --log_dir=/tmp/master --hostname=<host_run_master> --ip=<host_ip_of_master> --quorum=1 --work_dir=/var/lib/mesos
```
Start `Mesos agent` on each node:
```shell
mesos-slave --master=zk://<zookeeper_host>:2181/mesos --log_dir=/tmp/slave --containerizers=mesos,docker --hostname=<host> --image_providers=docker --ip=<host_IP> --isolation=filesystem/linux,docker/runtime  --work_dir=/var/lib/mesos
```
Start `Marathon` on each node:
```shell
marathon --master zk://<zookeeper_host>:2181,<zookeeper_host>:2181/mesos --zk zk://<zookeeper_host>:2181,<zookeeper_host>:2181/marathon
```

  2. WebUI:

Open "http://\<ip_mesos_master\>:5050"  and  "http://\<ip_marathon\>:8080" in your browser respectively

  3. Requirements for Calico with Mesos [check here](https://docs.projectcalico.org/v2.6/getting-started/mesos/installation/prerequisites)

  4. Start `calico/node` by following the [instruction](http://docs.projectcalico.org/v2.6/getting-started/mesos/installation/integration)


### 3. Usage samples
The sample usage of calico with Mesos on docker container can be found at

* [Launching Tasks(Docker Containerizer)](http://docs.projectcalico.org/v2.6/getting-started/mesos/tutorials/launching-tasks)
* [Network Policy (Docker Containerizer)](http://docs.projectcalico.org/v2.6/getting-started/mesos/tutorials/policy/docker-containerizer)

These have been verified on s390x with `Mesos v1.5.0`.  Also note that all images (e.g., nginx, busybox) used in the demo should be s390x compatible. Images pulled directly from the Internet could be applicable for x86 only, using them on Linux on IBM Z will lead to errors.