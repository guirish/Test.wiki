# Integrating Istio with Kubernetes

Istio is used as an open platform to connect, manage, and secure microservices in kubernetes cluster across the cloud. The instructions provides you the steps to integrate Istio(v0.4.0) with Kubernetes on Linux on IBM Z for following distribution:

*    RHEL (7.1, 7.2, 7.3, 7.4)
*    Ubuntu (16.04, 17.10)
*    SLES (12, 12 SP1, 12 SP2)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### 1. Build Istio basic components

Instructions for building the basic Istio components, which includes `istioctl` and its  associated binaries can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio)

### 2. Build Istio component Images
#### 2.1) Build prom/statsd-exporter
* Build `quay.io/prometheus/s390x/busybox` images which is referred while building prom/statsd-exporter

  ```bash
  cd /<source_root>/
  export GOPATH=`pwd`
  cd $GOPATH
  git clone https://github.com/prometheus/busybox $GOPATH/src/github.com/prometheus/busybox
  cd $GOPATH/src/github.com/prometheus/busybox
  ```

* Modify Makefile
  ```diff
  --- a/Makefile
  +++ b/Makefile
  @@ -12,10 +12,10 @@
   # limitations under the License.

  REPOSITORY := quay.io/prometheus
  -NAME       := busybox
  +NAME       := s390x/busybox
  BRANCH     := $(shell git rev-parse --abbrev-ref HEAD)
  SUFFIX     ?= -$(subst /,-,$(BRANCH))
  -VERSIONS   ?= uclibc glibc
  +VERSIONS   ?= glibc
  all: deps build
  ```

* Modify glibc/Dockerfile
  ```diff
  --- a/glibc/Dockerfile
  +++ b/glibc/Dockerfile
  @@ -1,4 +1,4 @@
  -FROM        busybox:glibc
  +FROM        s390x/busybox:glibc
   MAINTAINER  The Prometheus Authors <prometheus-developers@googlegroups.com>
  ```

* Modify glibc/Dockerfile.builder
  ```diff
  --- a/glibc/Dockerfile.builder
  +++ b/glibc/Dockerfile.builder
  @@ -1,4 +1,4 @@
  -FROM debian:jessie
  +FROM s390x/ubuntu:16.04

   RUN \
  ```

* Update dependencies and build image locally
  ```
  make deps
  make build
  ```

* Build promethues/statsd_exporter binaries

  ```bash
  git clone https://github.com/prometheus/statsd_exporter $GOPATH/src/github.com/prometheus/statsd_exporter
  cd $GOPATH/src/github.com/prometheus/statsd_exporter
  git checkout v0.4.0
  go build
  ```

* Modify the Dockerfile with following content
  
  ```diff
  --- a/Dockerfile
  +++ b/Dockerfile
  @@ -1,4 +1,4 @@
  -FROM        quay.io/prometheus/busybox:latest
  +FROM quay.io/prometheus/s390x/busybox:glibc-master
  MAINTAINER  The Prometheus Authors <prometheus-developers@googlegroups.com>
  ```

* Then build promethues/statsd_exporter image locally
  ```bash
  make docker
  docker tag statsd-exporter:HEAD prom/statsd-exporter:0.4.0
  ```

#### 2.2) Build Mixer

* Build the ca-certificates.tgz file
  ```
  cd $GOPATH/istio/
  mkdir docker
  cd docker
  ```

* Create file fetch_cacerts.sh with below content
  ```bash
  #!/bin/bash
  WD=$(dirname $0)
  WD=$(cd $WD; pwd)

  set -o errexit 
  set -o nounset
  set -o pipefail

  # based on the following 
  # https://github.com/GoogleCloudPlatform/distroless/blob/master/cacerts/extract.sh

  # https://packages.debian.org/buster/ca-certificates
  # Latest available ca certs as of 2017-12-14
  DEB_CACAERTS=http://ftp.de.debian.org/debian/pool/main/c/ca-certificates/ca-certificates_20170717_all.deb
  DEB=ca-certs.deb

  DEB_DIR=$(mktemp -d)

  # outputs
  # These files are packaged 
  CA_CERTS=${WD}/ca-certificates.tgz


  function cleanup {
    rm -rf "${DEB_DIR}"
  }

  trap cleanup exit

  cd ${DEB_DIR}
  curl -s ${DEB_CACAERTS} --output ${DEB}


  ar -x $DEB data.tar.xz
  tar -xf data.tar.xz ./usr/share/ca-certificates
  tar -xf data.tar.xz ./usr/share/doc/ca-certificates/copyright

  # Concat all the certs.
  CERT_FILE=./etc/ssl/certs/ca-certificates.crt
  mkdir -p $(dirname $CERT_FILE)

  # concat all certs
  for cert in $(find usr/share/ca-certificates -type f | sort); do
    cat $cert >> ${CERT_FILE}
  done

  tar -czf ${CA_CERTS} etc/ssl/certs/ca-certificates.crt usr/share/doc/ca-certificates/copyright
  ``` 

* Run fetch_cacerts.sh script
  ```bash
  chmod +x fetch_cacerts.sh
  ./fetch_cacerts.sh
  ```

* Copy built ca-certificates.tgz and mixs binary to mentioned path
  ```bash
  cp ca-certificates.tgz $GOPATH/istio/mixer/docker
  cd  $GOPATH/istio/mixer/docker
  cp $GOPATH/istio/bazel-out/s390x-fastbuild/bin/mixer/cmd/mixs/linux_s390x_stripped/mixs .
  ```

* Create and update the content of Mixer Dockerfile
  ```
  FROM s390x/ubuntu:16.04

  # obtained from debian ca-certs deb using fetch_cacerts.sh
  ADD ca-certificates.tgz /
  ADD mixs /usr/local/bin/

  ENTRYPOINT ["/usr/local/bin/mixs", "server"]
  CMD ["--configStoreURL=fs:///etc/opt/mixer/configroot","--configStoreURL=k8s://","--logtostderr","--v=2"]
  ```

* Build the mixer image
  ```
  docker build -t istio/mixer:0.4.0 .
  ```

#### 2.3) Build sidecar_initializer image

* Copy `sidecar-initializer` binary to the pilot/docker folder
  ```bash
  cd $GOPATH/istio/pilot/docker
  cp $GOPATH/istio/bazel-out/s390x-fastbuild/bin/pilot/cmd/sidecar-initializer/linux_s390x_stripped/sidecar-initializer .
  ```

* Modify `Dockerfile.sidecar_initializer`
  
   Modify sidecar docker file with base image changes
   ```diff
   index ae6630c..af72556 100644
   --- a/pilot/docker/Dockerfile.sidecar_initializer
   +++ b/pilot/docker/Dockerfile.sidecar_initializer
   @@ -1,3 +1,3 @@
   -FROM scratch
   +FROM s390x/ubuntu:16.04
   ADD sidecar-initializer /usr/local/bin/
   ENTRYPOINT ["/usr/local/bin/sidecar-initializer"]
   ```

* Build sidecar_initializer image
  ```bash
  docker build -f Dockerfile.sidecar_initializer -t istio/sidecar_initializer:0.4.0 .
  ```

#### 2.4) Build envoy_debug image

* Copy `envoy binary` to pilot/docker folder

  Copy the Envoy binary available at <envoy_binary_path> build from the [Proxy](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio-Prox) recipe in said path.

  ```bash
  cp  /<envoy_bin_path>/envoy $GOPATH/istio/pilot/docker/
  ```

* Create Dockerfile.envoy-debug file
  ```
  touch Dockerfile.envoy-debug
  ```

* Update Dockerfile.envoy-debug file
  ```
  FROM s390x/ubuntu:16.04

  ADD envoy /usr/local/bin/envoy
  ```

* Build envoy-debug image

  ```bash
  docker build -f Dockerfile.envoy-debug -t istio/envoy-debug:0.4.0 .
  ```

#### 2.5) Build proxy_debug image

* Update base image in Dockerfile.proxy_debug
  ```diff
  --- a/pilot/docker/Dockerfile.proxy_debug
  +++ b/pilot/docker/Dockerfile.proxy_debug
  @@ -1,5 +1,5 @@
  # Change this and ../../WORKSPACE at the same time
  -FROM gcr.io/istio-testing/envoy-debug:ef74122d5b2841883d7d976d8d11f7382f417b78
  +FROM istio/envoy-debug:0.4.0
  ADD pilot-agent /usr/local/bin/pilot-agent
  ```

* Copy `pilot-agent` binary to <GOPATH>/istio/pilot/docker
  ```
  cp $GOPATH/istio/bazel-out/s390x-fastbuild/bin/pilot/cmd/pilot-agent/linux_s390x_stripped/pilot-agent .
  ```

* Build proxy_debug image
  ```
  docker build -f Dockerfile.proxy_debug -t istio/proxy_debug:0.4.0 .
  docker tag istio/proxy-debug:0.4.0 istio/proxy:0.4.0 

  ```

#### 2.6) Build istio/iptables

* Update base image to s390x/ubuntu in `Dockerfile.iptables`
  ```diff
  --- a/pilot/docker/Dockerfile.iptables
  +++ b/pilot/docker/Dockerfile.iptables
  @@ -1,4 +1,4 @@  
  -FROM ubuntu:xenial
  +FROM s390x/ubuntu:16.04
  RUN apt-get update && apt-get install -y \
  ```

* Build `istio/iptables` image
  ```
  docker build -f Dockerfile.iptables -t istio/iptables:0.4.0 .
  ```

#### 2.7) Build Proxy_init image

* Update the `Dockerfile.proxy_init` to point to iptables
  ```diff
  --- a/pilot/docker/Dockerfile.proxy_init
  +++ b/pilot/docker/Dockerfile.proxy_init
  @@ -1,3 +1,3 @@
  -FROM gcr.io/istio-testing/iptables:20170725-5a9fbbf
  +FROM istio/iptables:0.4.0
  ADD prepare_proxy.sh /usr/local/bin/
  ```

* Build proxy_init image
  ```
  docker build -f Dockerfile.proxy_init -t istio/proxy_init:0.4.0 .
  ```

#### 2.8) Building Pilot

* Copy `pilot-discovery` binary to <GOPATH>/istio/pilot/docker
  ```
   cp /$GOPATH/istio/bazel-out/s390x-fastbuild/bin/pilot/cmd/pilot discovery/linux_s390x_stripped/pilot-discovery .
  ```

* Update the `Dockerfile.pilot` to point to s390x/ubuntu:16.04 
  ```diff
  --- a/pilot/docker/Dockerfile.pilot
  +++ b/pilot/docker/Dockerfile.pilot
  @@ -1,3 +1,3 @@
  -FROM scratch
  +FROM s390x/ubuntu:16.04
  ADD pilot-discovery /usr/local/bin/
  ```

* Build Pilot image
  ``` 
  docker build -f Dockerfile.pilot -t istio/pilot:0.4.0 .
  ```

#### 2.9) Building Istio-ca 

* Copy istio-ca binary to $GOPATH/istio/security/docker
  ```
  cd $GOPATH/istio/security/docker
  cp $GOPATH/istio/bazel-out/s390x-fastbuild/bin/security/cmd/istio_ca/linux_s390x_stripped/istio_ca .
  ```
* Update `Dockerfile.istio-ca`

  ```diff
  --- a/security/docker/Dockerfile.istio-ca
  +++ b/security/docker/Dockerfile.istio-ca
  @@ -1,4 +1,4 @@
  -FROM ubuntu:xenial
  +FROM s390x/ubuntu:16.04

  ADD istio_ca /usr/local/bin/istio_ca
  ```

* Build istio-ca image
  
  ```
  cd $GOPATH/istio/security/docker
  docker build -f Dockerfile.istio-ca -t istio/istio-ca:0.4.0 .
  ```

### 3. Kubernetes local cluster setup with Istio
#### 3.1) Setup local kubernetes cluster
You must have Kubernetes cluster setup of version 1.7.3+ .You should also have a local configured copy of kubectl. Download Kubernetes binary from [Kubernetes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG-1.8.md#v182) .
Setup local cluster using kubeadm, ensure to run as an root user. Backend cluster networking should be enabled using either calico or flannel. At the time of creation of these build instructions Istio was verified using Kubernetes version 1.8.3 and with flannel backend.

#### 3.2) Istio integration with Kubernetes
  ```bash
  cd $GOPATH/istio
  ```

* Update install/kubernetes/istio.yaml

  ```diff
  --- a/install/kubernetes/istio.yaml
  +++ b/install/kubernetes/istio.yaml
  @@ -1111,7 +1111,7 @@ data:
	     #
	     # Statsd metrics collector. Istio mixer exposes a UDP endpoint
	     # to collect and convert statsd metrics into Prometheus metrics.
  -      statsdUdpAddress: istio-mixer.istio-system:9125
  +      #statsdUdpAddress: istio-mixer.istio-system:9125
	     # Uncomment the following line to enable mutual TLS authentication between
	     # sidecars and istio control plane.
	     # controlPlaneAuthPolicy: MUTUAL_TLS
  @@ -1315,8 +1315,6 @@ spec:
	  	 - istio-ingress
	  	 - --zipkinAddress
	  	 - zipkin:9411
  -        - --statsdUdpAddress
  -        - istio-mixer:9125
	  	 - --proxyAdminPort
		 - "15000"
  ```

* Setup Istio Environment
  
  Run istio.yaml and verify if all the istio pods are in running state.
  ```bash
  cd $GOPATH
  kubectl apply -f ./istio/install/kubernetes/istio.yaml
  kubectl get pods -n istio-system
  ```
  You should get output in following form
  ```bash
  NAME                            READY     STATUS    RESTARTS   AGE
  istio-ca-55b954ff7-w564v        1/1       Running   0          3m
  istio-ingress-7df7c46c7-8bg7f   1/1       Running   0          3m
  istio-mixer-59cc756b48-bhmql    3/3       Running   0          3m
  istio-pilot-55bb7f5d9d-klmjg    2/2       Running   0          3m
  ```

### 4. Usage samples
The demos of the simple usage of Istio with Kubernetes can be found at
* [Istio Ingress Controller](https://istio.io/docs/tasks/traffic-management/ingress.html)

So far the Istio Ingress demo has been verified on s390x with Kubernetes v1.8.6 version when the porting was conducted. Also note that all images used in the demo should be s390x compatible. Images pulled directly from the Internet can be used for x86 only, using them on Linux on z will lead to errors.    







