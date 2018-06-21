# Integrating Calico with Docker

Calico implements a Docker network plugin that can be used to provide routing and advanced network policy for Docker containers.

*    RHEL (7.3, 7.4, 7.5)
*    Ubuntu (16.04, 18.04)
*    SLES 12 SP3

### 1. Build Calico basic components

Instructions for building the basic Calico components, which include  `calicoctl` and `calico/node` can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-v2.6.x)

### 2. Run Calico with docker
After building `calictoctl` and `calico/node`, it is ready to run `Calico with docker`. Please refer the details to [Getting Started with Calico](http://docs.projectcalico.org/v2.6/getting-started/docker/), which contains follows:

- [Start Calico with docker](http://docs.projectcalico.org/v2.6/getting-started/docker/installation/manual)
- [Security using Calico Profiles](http://docs.projectcalico.org/v2.6/getting-started/docker/tutorials/security-using-calico-profiles)
- [Security using Calico Profiles and Policy](http://docs.projectcalico.org/v2.6/getting-started/docker/tutorials/security-using-calico-profiles-and-policy)
-  [Security using Docker Labels and Calico Policy](http://docs.projectcalico.org/v2.6/getting-started/docker/tutorials/security-using-docker-labels-and-calico-policy)

All these have been tested on Linux on IBM Z  for the above distributions.

**Note**: please refer [cross-subnet IP-in-IP](http://docs.projectcalico.org/v2.6/usage/configuration/ip-in-ip) if the hosts are not belong to the same network subnet.