# Integrating Calico with Kubernetes

Calico enables networking and network policy in Kubernetes clusters across the cloud. The instructions provided you the steps to integrate Calico with Kubernetes on Linux on IBM Z for following distribution:

*    RHEL (7.3, 7.4)
*    Ubuntu (16.04, 17.10, 18.04)
*    SLES (12 SP2, 12 SP3) 

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### 1. Build Calico basic components

Instructions for building the basic Calico components, which includes `calicoctl` and `calico/node` can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico)

### 2. Build Kubernetes Support
#### 2.1. Install Calico CNI plugins
* Create `/opt/cni/bin` on your machine
  ```bash
  sudo mkdir -p /opt/cni/bin
  ```

* Download the source code for cni-plugin
  ```bash
  export GOPATH=/<source_root>/
  git clone https://github.com/projectcalico/cni-plugin.git $GOPATH/src/github.com/projectcalico/cni-plugin
  cd $GOPATH/src/github.com/projectcalico/cni-plugin
  git checkout v2.0.3
  mkdir dist
  ```

* Modify `Makefile` as follows
  ```diff
  @@ -13,6 +13,11 @@ ifeq ($(ARCH),ppc64le)
          GO_BUILD_VER:=latest
   endif
  
  +ifeq ($(ARCH),s390x)
  +        ARCHTAG:=-s390x
  +        GO_BUILD_VER:=latest
  +endif
  +
   # Disable make's implicit rules, which are not useful for golang, and slow down the build
   # considerably.
   .SUFFIXES:
  ```

* Create `Dockerfile-s390x` with following content
  ```bash
  FROM s390x/busybox

  LABEL maintainer "LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)"

  ADD dist/s390x/calico /opt/cni/bin/calico
  ADD dist/s390x/flannel /opt/cni/bin/flannel
  ADD dist/s390x/loopback /opt/cni/bin/loopback
  ADD dist/s390x/host-local /opt/cni/bin/host-local
  ADD dist/s390x/portmap /opt/cni/bin/portmap
  ADD dist/s390x/calico-ipam /opt/cni/bin/calico-ipam
  ADD k8s-install/scripts/install-cni.sh /install-cni.sh
  ADD k8s-install/scripts/calico.conf.default /calico.conf.tmp

  ENV PATH=$PATH:/opt/cni/bin
  VOLUME /opt/cni
  WORKDIR /opt/cni/bin
  CMD ["/opt/cni/bin/calico"]
  ```

* Modify `.dockerignore` as follows
  ```diff
  @@ -13,3 +13,9 @@
   !dist/ppc64le/loopback
   !dist/ppc64le/host-local
   !dist/ppc64le/portmap
  +!dist/s390x/calico
  +!dist/s390x/calico-ipam
  +!dist/s390x/flannel
  +!dist/s390x/loopback
  +!dist/s390x/host-local
  +!dist/s390x/portmap
  ```

* Build CNI plugins binaries and CNI image
  ```bash
  ARCH=s390x make docker-image
  sudo cp dist/s390x/* /opt/cni/bin
  docker tag  calico/cni-s390x:latest quay.io/calico/cni:v2.0.3
  ```

#### 2.2. Build the Calico network policy controller
* Download the source code
  ```bash
  git clone https://github.com/projectcalico/k8s-policy.git $GOPATH/src/github.com/projectcalico/k8s-policy
  cd $GOPATH/src/github.com/projectcalico/k8s-policy
  git checkout v2.0.2
  ```

* Modify `Makefile` as follows
  ```diff
  @@ -13,6 +13,11 @@ ifeq ($(ARCH),ppc64le)
          GO_BUILD_VER?=latest
   endif
  
  +ifeq ($(ARCH),s390x)
  +        ARCHTAG:=-s390x
  +        GO_BUILD_VER?=latest
  +endif
  +
   HYPERKUBE_IMAGE?=gcr.io/google_containers/hyperkube-$(ARCH):v1.8.0-beta.1
   ETCD_IMAGE?=quay.io/coreos/etcd:v3.2.5$(ARCHTAG)
   
  ```

* Create `Dockerfile-s390x` with following content
  ```diff
  # Copyright 2015-2017 Tigera, Inc
  #
  # Licensed under the Apache License, Version 2.0 (the "License");
  # you may not use this file except in compliance with the License.
  # You may obtain a copy of the License at
  #
  #     http://www.apache.org/licenses/LICENSE-2.0
  #
  # Unless required by applicable law or agreed to in writing, software
  # distributed under the License is distributed on an "AS IS" BASIS,
  # WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  # See the License for the specific language governing permissions and
  # limitations under the License.
  FROM s390x/alpine:3.6
  LABEL maintainer "LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)"

  ADD dist/kube-controllers-linux-s390x /usr/bin/kube-controllers
  ENTRYPOINT ["/usr/bin/kube-controllers"]
  ```

* Then build the image
  ```bash
  ARCH=s390x make docker-image
  docker tag calico/kube-controllers-s390x quay.io/calico/kube-controllers:v2.0.2
  ```

### 3. Install Calico in Kubernetes environment
Once you have all necessary components built on z systems, you can

* Run `calico/node` by
  ```
  sudo ETCD_ENDPOINTS=http://<ETCD_IP>:<ETCD_PORT> calicoctl node run --node-image=quay.io/calico/node:v3.0.4
  ```

  This assumes you already have `calicoctl` built from the [basic calico building instruction](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico) and its location is in your `PATH` environment variable.


* Configure and run your Kubernetes following [here](https://docs.projectcalico.org/v3.0/getting-started/kubernetes/installation/hosted/hosted)

* Install the calico policy controller following [here](http://docs.projectcalico.org/v3.0/getting-started/kubernetes/installation/integration#installing-the-calico-network-policy-controller)

### 4. Usage samples
The demos of the simple usage of calico with Kubernetes can be found at

* [Simple policy demo](http://docs.projectcalico.org/v3.0/getting-started/kubernetes/tutorials/simple-policy)
* [Star policy demo](http://docs.projectcalico.org/v3.0/getting-started/kubernetes/tutorials/stars-policy/)
* [Advanced policy demo](http://docs.projectcalico.org/v3.0/getting-started/kubernetes/tutorials/advanced-policy)

So far the Simple policy demo has been verified on s390x with Kubernetes v1.7.4, when the porting was conducted. Also note that all images (e.g., nginx, busybox) used in the demo should be s390x compatible. Images pulled directly from the Internet can be used for x86 only, using them on Linux on z will lead to errors.
 