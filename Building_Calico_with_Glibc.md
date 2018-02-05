# Building Calico

The instructions specify the steps to build `Calico` version [v3.0.1](http://docs.projectcalico.org/v3.0/releases/) on Linux on IBM Z  for following distributions:

*    RHEL (7.1, 7.2, 7.3, 7.4)
*    Ubuntu (16.04, 17.10)
*    SLES (12, 12 SP1, 12 SP2, 12 SP3)


_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Prerequisites
  * Go
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).
  * Docker -- Instructions for install Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html)
  * etcd  -- Instructions for building etcd can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-etcd)
### Building Calico
### 1. Install the system dependencies

* RHEL (7.1, 7.2, 7.3, 7.4)
  ```shell
  sudo yum install curl git wget tar gcc glibc-static.s390x make
  ```
  
* SLES (12, 12 SP1, 12 SP2, 12 SP3)
  ```shell
  sudo zypper install curl git wget tar gcc glibc-static.s390x make
  ```

* Ubuntu (16.04, 17.10)
  ```shell
  sudo apt-get update
  sudo apt-get install git curl tar gcc wget make
  ```

### 2. Build dependent 3rd party software

##### 2.1 Build `glibc`
* Download the source code
  ```shell
  cd  /<source_root>/
  export GOPATH=`pwd`
  git clone https://github.com/sgerrand/docker-glibc-builder $GOPATH/src/github.com/projectcalico/docker-glibc-builder
  cd $GOPATH/src/github.com/projectcalico/docker-glibc-builder
  ```

* Modify file `Dockerfile` to use `s390x/ubuntu` as the base image
  ```diff
  @@ -1,4 +1,4 @@
  -FROM ubuntu:16.04
  +FROM s390x/ubuntu
  MAINTAINER Sasha Gerrand <github+docker-glibc-builder@sgerrand.com>
  ```

* Build a docker image and then use it to build `glibc`
  ```shell
  docker build -t glibc-builder .
  docker run --rm -e STDOUT=1 glibc-builder 2.24 /usr/glibc-compat > glibc-bin-2.24.tar.gz 
  ```

* Create a file `ld.so.conf` with following content
  ```bash
  # libc default configuration
  /usr/local/lib
  /usr/glibc-compat/lib
  /usr/lib
  /lib
  ```

### 3. Build `calicoctl` and  `calico/node` image

#### 3.1) Build `go-build`
* This builds a docker image `calico/go-build` that is used to build other components
  ```shell
  cd /<source_root>/
  git clone https://github.com/projectcalico/go-build $GOPATH/src/github.com/projectcalico/go-build
  cd $GOPATH/src/github.com/projectcalico/go-build
  ```
* Create `Dockerfile.s390x` for s390x as follow
  ```bash
  FROM s390x/golang:1.9.2-alpine3.6
  MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

  # Install su-exec for use in the entrypoint.sh (so processes run as the right user)
  # Install bash for the entry script (and because it's generally useful)
  # Install curl to download glide
  # Install git for fetching Go dependencies
  # Install ssh for fetching Go dependencies
  # Install mercurial for fetching go dependencies
  # Install wget for fetching glibc
  # Install make for building things
  # Install util-linux for column command (used for output formatting).
  RUN apk add --no-cache su-exec curl bash git openssh mercurial make wget util-linux tini
  RUN apk upgrade --no-cache

  # Disable ssh host key checking
  RUN echo 'Host *' >> /etc/ssh/ssh_config
  RUN echo '    StrictHostKeyChecking no' >> /etc/ssh/ssh_config

  # Install glibc
  RUN wget -q -O /etc/apk/keys/sgerrand.rsa.pub https://raw.githubusercontent.com/sgerrand/alpine-pkg-glibc/master/sgerrand.rsa.pub
  RUN wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.23-r3/glibc-2.23-r3.apk
  RUN apk add glibc-2.23-r3.apk

  # Disable cgo so that binaries we build will be fully static.
  ENV CGO_ENABLED=0

  # Recompile the standard library with cgo disabled.  This prevents the standard library from being
  # marked stale, causing full rebuilds every time.
  RUN go install -v std

  # Install glide
  RUN go get github.com/Masterminds/glide
  ENV GLIDE_HOME /home/user/.glide

  # Install ginkgo CLI tool for running tests
  RUN go get github.com/onsi/ginkgo/ginkgo

  # Install linting tools.  We pin gometalinter to a working master revision to pick up
  # a go v1.9 compatibility patch that hasn't been released.
  RUN go get -u -d github.com/alecthomas/gometalinter && \
      cd /go/src/github.com/alecthomas/gometalinter && \
      git checkout cc4415ed09f7073d595ee504cad4d98b71a3038e && \
      go install github.com/alecthomas/gometalinter
  RUN ln -s `which gometalinter` /usr/local/bin/gometalinter
  RUN gometalinter --install

  # Install license checking tool.
  RUN go get github.com/pmezard/licenses

  # Install tool to merge coverage reports.
  RUN go get github.com/wadey/gocovmerge

  RUN go get github.com/mikefarah/yaml

  # Install patched version of goveralls (upstream is bugged if not used from Travis).
  RUN wget https://github.com/fasaxc/goveralls/releases/download/v0.0.1-smc/goveralls && \
      chmod +x goveralls && \
      mv goveralls /usr/bin/

  # Ensure that everything under the GOPATH is writable by everyone
  RUN chmod -R 777 $GOPATH

  COPY entrypoint.sh /usr/local/bin/entrypoint.sh
  ENTRYPOINT ["/sbin/tini", "--", "/usr/local/bin/entrypoint.sh"]
  ```

* Modify `Makefile` with following content
  ```diff
  @@ -4,3 +4,6 @@ calico/go-build:
  
   calico/go-build-ppc64le:
          docker build --pull -t calico/go-build-ppc64le -f Dockerfile.ppc64le .
  +
  +calico/go-build-s390x:
  +       docker build -t calico/go-build-s390x  -f Dockerfile.s390x .
  ```

* Then  build `calico/go-build` image
  ```shell
  make calico/go-build-s390x
  docker tag calico/go-build-s390x:latest calico/go-build:latest
  ```

#### 3.2) Build `calicoctl` binary and `calico/ctl` image
* Download the source code
  ```bash
  git clone https://github.com/projectcalico/calicoctl $GOPATH/src/github.com/projectcalico/calicoctl
  cd $GOPATH/src/github.com/projectcalico/calicoctl
  git checkout v2.0.0
  ```

* Modify `Makefile` as follow

  ```diff
  @@ -25,6 +25,12 @@ ifeq ($(ARCH),ppc64le)
          GO_BUILD_VER:=latest
   endif
  
  +ifeq ($(ARCH),s390x)
  +       ARCHTAG:=-s390x
  +       GO_BUILD_VER:=latest
  +endif
  +
  +
   # Determine which OS.
   OS := $(shell uname -s | tr A-Z a-z)
  
  @@ -98,6 +104,9 @@ dist/calicoctl-linux-amd64: $(CALICOCTL_FILES) vendor
   dist/calicoctl-linux-ppc64le: $(CALICOCTL_FILES) vendor
          $(MAKE) OS=linux ARCH=ppc64le ARCHTAG=$(ARCHTAG) binary-containerized
  
  +dist/calicoctl-linux-s390x: $(CALICOCTL_FILES) vendor
  +       $(MAKE) OS=linux ARCH=s390x ARCHTAG=$(ARCHTAG) binary-containerized
  +
   dist/calicoctl-darwin-amd64: $(CALICOCTL_FILES) vendor
          $(MAKE) OS=darwin ARCH=amd64 ARCHTAG=$(ARCHTAG) binary-containerized
  
  ```

* Change directory to `calicoctl` folder
  ```bash
  cd calicoctl
  ```

* Create `Dockerfile.calicoctl.build-s390x` as follow
  ```bash
  FROM s390x/golang:1.8.3
  MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

  # These are only required for running the tests in a container.
  RUN go get github.com/onsi/ginkgo/ginkgo
  RUN go get github.com/onsi/gomega

  WORKDIR /go/src/github.com/projectcalico/calicoctl
  ```

* Create `Dockerfile.calicoctl-s390x` as follow
  ```bash
  FROM s390x/alpine:3.6
  MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

  ADD dist/calicoctl-linux-s390x ./calicoctl

  ENV CALICO_CTL_CONTAINER=TRUE
  ENV PATH=$PATH:/

  WORKDIR /root
  ENTRYPOINT ["/calicoctl"]
  ```

* Build the `calicoctl` binary and `calico/ctl` image
  ```bash
  cd $GOPATH/src/github.com/projectcalico/calicoctl
  ARCH=s390x make calico/ctl
  docker tag calico/ctl-s390x calico/ctl:v2.0.0
  ```

#### 3.3) Build `bird`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/bird $GOPATH/src/github.com/projectcalico/bird
  cd $GOPATH/src/github.com/projectcalico/bird
  git checkout v0.3.1
  ```

* Modify `Dockerfile` as follow
  ```diff
  @@ -1,4 +1,4 @@
  -FROM alpine:latest
  +FROM s390x/alpine:3.6
   MAINTAINER Tom Denham <tom@projectcalico.org>
  
   RUN apk update
  ```

* Run `build.sh` to build 3 executable files (in `dist/`)
  ```shell
  ./build.sh
  ```

#### 3.4) Build `confd`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/confd $GOPATH/src/github.com/projectcalico/confd
  cd $GOPATH/src/github.com/projectcalico/confd
  git checkout v1.0.0
  ```

* Modify `Makefile` as follow
  ```diff
  @@ -14,6 +14,11 @@ ifeq ($(ARCH),ppc64le)
          GO_BUILD_VER?=latest
   endif
  
  +ifeq ($(ARCH),s390x)
  +        ARCHTAG:=-s390x
  +        GO_BUILD_VER?=latest
  +endif
  +
   # Disable make's implicit rules, which are not useful for golang, and slow down the build
   # considerably.
   .SUFFIXES:
  ```

* Build the `confd` binaries
  ```bash
  ARCH=s390x make bin/confd
  ```

#### 3.5) Build `libnetwork-plugin`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/libnetwork-plugin $GOPATH/src/github.com/projectcalico/libnetwork-plugin
  cd $GOPATH/src/github.com/projectcalico/libnetwork-plugin
  git checkout  v1.1.0
  ```

* Modify `Dockerfile` as follow
  ```diff
  @@ -1,4 +1,4 @@
  -FROM alpine
  +FROM s390x/alpine:3.6
   MAINTAINER Tom Denham <tom@projectcalico.org>
   ADD dist/libnetwork-plugin /libnetwork-plugin
   ENTRYPOINT ["/libnetwork-plugin"]
  ```

* Build `libnetwork-plugin`
  ```shell
  make calico/libnetwork-plugin
  ```

#### 3.6) Build `Typha`
* Download the source code
  ```bash
  git clone https://github.com/projectcalico/typha $GOPATH/src/github.com/projectcalico/typha
  cd $GOPATH/src/github.com/projectcalico/typha
  git checkout v0.6.0
  ```

* Modify `Makefile` as follow
  ```diff
  @@ -13,6 +13,11 @@ ifeq ($(ARCH),ppc64le)
          GO_BUILD_VER?=latest
   endif
  
  +ifeq ($(ARCH),s390x)
  +       ARCHTAG:=-s390x
  +       GO_BUILD_VER?=latest
  +endif
  +
   help:
          @echo "Typha Makefile"
          @echo
  ```

* Change directory to `docker-image` folder
  ```bash
  cd docker-image
  ```

* Create `Dockerfile-s390x` as follow
  ```diff
  FROM s390x/alpine:3.6
  MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

  # Since our binary isn't designed to run as PID 1, run it via the tini init daemon.
  RUN apk add --update tini
  ENTRYPOINT ["/sbin/tini", "--"]

  ADD typha.cfg /etc/calico/typha.cfg

  # Put out binary in /code rather than directly in /usr/bin.  This allows the downstream builds
  # to more easily extract the build artefacts from the container.
  RUN mkdir /code
  ADD bin/calico-typha-s390x /code
  WORKDIR /code
  RUN ln -s /code/calico-typha-s390x /usr/bin/calico-typha

  # Run Typha by default
  CMD ["calico-typha"]
  ```

* Build the binaries and docker image for typha
  ```bash
  cd $GOPATH/src/github.com/projectcalico/typha
  ARCH=s390x make calico/typha
  ```

#### 3.7) Build `felix`

* To build `felix` it  needs `felixbackend.pb.go` that is generated by a docker image `calico/protoc`. Let's first built this image.
  ```shell
  git clone https://github.com/tigera/docker-protobuf $GOPATH/src/github.com/projectcalico/docker-protobuf
  cd  $GOPATH/src/github.com/projectcalico/docker-protobuf
  ```

* Create Dockerfile named `Dockerfile-s390x` for s390x as follow
  ```bash
  FROM s390x/golang:1.9.2

  #MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

  ADD . /src
  WORKDIR /src

  ENV PROTOBUF_TAG v3.4.1

  RUN ./build.sh

  ENTRYPOINT ["protoc"]
  ```

* Build docker image `calico/protoc-s390x`
  ```shell
  docker build -t calico/protoc-s390x -f Dockerfile-s390x .
  ```

* Build `felix`
  ```shell
  git clone https://github.com/projectcalico/felix $GOPATH/src/github.com/projectcalico/felix
  cd $GOPATH/src/github.com/projectcalico/felix
  git checkout 3.0.1
  ```

* Modify `Makefile` as follow
  ```diff
  @@ -58,6 +58,12 @@ ifeq ($(ARCH),ppc64le)
          FV_TYPHAIMAGE?=calico/typha-ppc64le:latest
   endif
  
  +ifeq ($(ARCH),s390x)
  +       ARCHTAG:=-s390x
  +       GO_BUILD_VER?=latest
  +       FV_TYPHAIMAGE?=calico/typha-s390x:latest
  +endif
  +
   GO_BUILD_CONTAINER?=calico/go-build$(ARCHTAG):$(GO_BUILD_VER)
   FV_ETCDIMAGE?=quay.io/coreos/etcd:v3.2.5$(ARCHTAG)
   FV_K8SIMAGE?=gcr.io/google_containers/hyperkube$(ARCHTAG):v1.7.5
  ```

* Change directory to `docker-image` folder
  ```bash
  cd docker-image
  ```

* Create `Dockerfile-s390x` as follow
  ```diff
  FROM s390x/alpine:3.6
  MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

  # Since our binary isn't designed to run as PID 1, run it via the tini init daemon.
  RUN apk --no-cache add --update tini
  ENTRYPOINT ["/sbin/tini", "--"]

  # Install Felix's dependencies.
  RUN apk --no-cache add ip6tables ipset iputils iproute2 conntrack-tools

  ADD felix.cfg /etc/calico/felix.cfg
  ADD calico-felix-wrapper usr/bin

  # Put out binary in /code rather than directly in /usr/bin.  This allows the downstream builds
  # to more easily extract the Felix build artefacts from the container.
  RUN mkdir /code
  ADD bin/calico-felix /code
  WORKDIR /code
  RUN ln -s /code/calico-felix /usr/bin

  # Run felix by default
  CMD ["calico-felix-wrapper"]
  ```

* Build the felix binaries
  ```bash
  cd $GOPATH/src/github.com/projectcalico/felix
  ARCH=s390x make calico/felix
  ```

#### 3.8) Build `calico-bgp-daemon`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/calico-bgp-daemon $GOPATH/src/github.com/projectcalico/calico-bgp-daemon
  cd $GOPATH/src/github.com/projectcalico/calico-bgp-daemon
  git checkout v0.2.1
  ```
  
* Modify `Dockerfile`as follow
  ```diff
  @@ -1,4 +1,4 @@
  -FROM alpine:3.4
  +FROM s390x/alpine:3.6
  
   MAINTAINER Gunjan Patel <gunjan@tigera.io>
  
  ```

* Build binaries
  ```shell
  make build-containerized
  ```

#### 3.9) Build image `calico/node`
* Download the source
  ```shell
  git clone https://github.com/projectcalico/calico $GOPATH/src/github.com/projectcalico/calico
  cd $GOPATH/src/github.com/projectcalico/calico
  git checkout v3.0.1
  ```

* Modify `calico_node/Makefile` as follow
  ```diff
  @@ -137,7 +137,7 @@ dist/calicoctl-v1.0.2:
   # variables.  These are used for the STs.
   dist/calicoctl:
          -docker rm -f calicoctl
  -       docker pull $(CTL_CONTAINER_NAME)
  +#      docker pull $(CTL_CONTAINER_NAME)
          docker create --name calicoctl $(CTL_CONTAINER_NAME)
          docker cp calicoctl:calicoctl dist/calicoctl && \
            test -e dist/calicoctl && \
  @@ -259,7 +259,7 @@ $(NODE_CONTAINER_BIN_DIR)/allocate-ipip-addr: dist/allocate-ipip-addr
   ## Build startup.go
   .PHONY: startup
   startup:
  -       GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -v -i -o dist/startup $(LDFLAGS) startup/startup.go
  +       GOOS=linux GOARCH=s390x CGO_ENABLED=0 go build -v -i -o dist/startup $(LDFLAGS) startup/startup.go

   dist/startup: $(STARTUP_FILES) vendor
          mkdir -p dist
  @@ -278,7 +278,7 @@ dist/startup: $(STARTUP_FILES) vendor
   ## Build allocate_ipip_addr.go
   .PHONY: allocate-ipip-addr
   allocate-ipip-addr:
  -       GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -v -i -o dist/allocate-ipip-addr $(LDFLAGS) allocateipip/allocate_ipip_addr.go
  +       GOOS=linux GOARCH=s390x CGO_ENABLED=0 go build -v -i -o dist/allocate-ipip-addr $(LDFLAGS) allocateipip/allocate_ipip_addr.go

   dist/allocate-ipip-addr: $(ALLOCATE_IPIP_FILES) vendor
          mkdir -p dist
  @@ -479,7 +479,7 @@ run-k8s-apiserver: stop-k8s-apiserver run-etcd vendor
          docker run \
                  --net=host --name st-apiserver \
                  --detach \
  -               gcr.io/google_containers/hyperkube-amd64:${K8S_VERSION} \
  +               gcr.io/google_containers/hyperkube-s390x:${K8S_VERSION} \
                  /hyperkube apiserver \
                          --bind-address=0.0.0.0 \
                          --insecure-bind-address=0.0.0.0 \
  ```

* Modify `calico_node/Dockerfile` as follow
  ```diff
  @@ -11,21 +11,18 @@
   # WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   # See the License for the specific language governing permissions and
   # limitations under the License.
  -FROM alpine
  +FROM s390x/alpine:3.6
   MAINTAINER Tom Denham <tom@projectcalico.org>
  
   # Set the minimum Docker API version required for libnetwork.
   ENV DOCKER_API_VERSION 1.21
  
  +COPY pkg /pkg/
   # Download and install glibc for use by non-static binaries that require it.
   RUN apk --no-cache add wget ca-certificates libgcc && \
  -    wget -q -O /etc/apk/keys/sgerrand.rsa.pub https://raw.githubusercontent.com/sgerrand/alpine-pkg-glibc/master/sgerrand.rsa.pub && \
  -    wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.23-r3/glibc-2.23-r3.apk && \
  -    wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.23-r3/glibc-bin-2.23-r3.apk && \
  -    apk add glibc-2.23-r3.apk glibc-bin-2.23-r3.apk && \
  -    /usr/glibc-compat/sbin/ldconfig /lib /usr/glibc/usr/lib && \
  -    apk del wget && \
  -    rm -f glibc-2.23-r3.apk glibc-bin-2.23-r3.apk
  +tar xvf pkg/glibc-bin-2.24.tar.gz && \
  +    mv pkg/ld.so.conf /usr/glibc-compat/etc/ && \
  +    /usr/glibc-compat/sbin/ldconfig /lib /usr/glibc/usr/lib
  
   # Install runit from the community repository, as its not yet available in global
   RUN apk add --no-cache --repository "http://alpine.gliderlabs.com/alpine/edge/community" runit
  ```

* Get the yaml binary if not installed, needed for building `calico/node`
  ```shell
  go get github.com/mikefarah/yaml
  export PATH=$PATH:$GOPATH/bin
  ```

* Build `calico/node`
  ```shell
  docker tag calico/go-build calico/go-build:v0.7
  docker tag calico/libnetwork-plugin calico/libnetwork-plugin:1.1.0
  docker tag calico/felix-s390x calico/felix:3.0.1
  cd $GOPATH/src/github.com/projectcalico/calico/calico_node
  make dist/calicoctl
  mkdir pkg
  cp $GOPATH/src/github.com/projectcalico/docker-glibc-builder/glibc-bin-2.24.tar.gz pkg/
  cp $GOPATH/src/github.com/projectcalico/docker-glibc-builder/ld.so.conf pkg/
  mkdir filesystem/bin
  cp $GOPATH/src/github.com/projectcalico/bird/dist/* filesystem/bin
  cp $GOPATH/src/github.com/projectcalico/confd/bin/confd filesystem/bin
  cp $GOPATH/src/github.com/projectcalico/libnetwork-plugin/dist/libnetwork-plugin filesystem/bin
  cp $GOPATH/src/github.com/projectcalico/felix/bin/calico-felix filesystem/bin
  cp $GOPATH/src/github.com/projectcalico/calico-bgp-daemon/dist/* filesystem/bin
  make calico/node
  ```

#### 3.10) Start `calico/node`

* First start `etcd` that is required by running `calico/node`
  ```shell
  etcd --listen-client-urls=http://<host-ip>:2379 --advertise-client-urls=http://<host-ip>:2379
  ```

* Tag image `calico/node` to `quay.io/calico/node`
  ```shell
  docker tag  calico/node quay.io/calico/node:v3.0.1
  ```

* Start `calico/node`
  ```shell
  cd  $GOPATH/src/github.com/projectcalico/calico/calico_node
  ETCD_ENDPOINTS=http://<host_run_etcd_ip>:2379 dist/calicoctl node run --node-image=quay.io/calico/node:v3.0.1
  ```

Check the output and confirm  that `calico/node` is  successfully started.


### 4. Calico Integration

#### 4. 1 [Calico with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Kubernetes)
#### 4. 2 [Calico with Host Protection](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Host-Protection)


### References:
https://github.com/projectcalico