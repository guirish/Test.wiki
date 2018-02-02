# Building Calico

The instructions specify the steps to build `Calico` version [v3.0.1](http://docs.projectcalico.org/v3.0/releases/) on Linux on IBM Z  for following distributions:

*    RHEL 7.3
*    Ubuntu 16.04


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

* RHEL 7.3
  ```shell
  sudo yum install curl git wget tar gcc glibc-static.s390x make
  ```
  
* Ubuntu 16.04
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
* Create `Dockerfile.s390x` for s390x
  ```bash
  cp Dockerfile Dockerfile.s390x
  ```

* Modify the `Dockerfile.s390x` with following content
  ```diff
  --- Dockerfile  2018-01-22 04:07:31.479156000 -0500
  +++ Dockerfile.s390x    2018-01-22 04:32:10.226425000 -0500
  @@ -1,4 +1,4 @@
  -FROM golang:1.9.2-alpine3.6
  +FROM s390x/golang:1.9.2-alpine3.6
   MAINTAINER Tom Denham <tom@projectcalico.org>
  
   # Install su-exec for use in the entrypoint.sh (so processes run as the right user)
  @@ -10,7 +10,7 @@
   # Install wget for fetching glibc
   # Install make for building things
   # Install util-linux for column command (used for output formatting).
  -RUN apk add --no-cache su-exec curl bash git openssh mercurial make wget util-linux docker tini
  +RUN apk add --no-cache su-exec curl bash git openssh mercurial make wget util-linux tini
   RUN apk upgrade --no-cache
  
   # Disable ssh host key checking
  @@ -43,7 +43,6 @@
       git checkout cc4415ed09f7073d595ee504cad4d98b71a3038e && \
       go install github.com/alecthomas/gometalinter
   RUN ln -s `which gometalinter` /usr/local/bin/gometalinter
  -RUN gometalinter --install
  
   # Install license checking tool.
   RUN go get github.com/pmezard/licenses
  @@ -51,9 +50,6 @@
   # Install tool to merge coverage reports.
   RUN go get github.com/wadey/gocovmerge
  
  -# Install CLI tool for working with yaml files
  -RUN go get github.com/mikefarah/yaml
  -
   # Install patched version of goveralls (upstream is bugged if not used from Travis).
   RUN wget https://github.com/fasaxc/goveralls/releases/download/v0.0.1-smc/goveralls && \
       chmod +x goveralls && \
  ```

* Modify the `Makefile` with following content
  ```diff
  diff --git a/Makefile b/Makefile
  index 3b95bf1..3b2fce6 100644
  --- a/Makefile
  +++ b/Makefile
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
  docker tag calico/go-build:latest calico/go-build:latest
  ```

#### 3.2) Build `calicoctl` binary and `calico/ctl` image
* download the source code
  ```bash
  git clone https://github.com/projectcalico/calicoctl $GOPATH/src/github.com/projectcalico/calicoctl
  cd $GOPATH/src/github.com/projectcalico/calicoctl
  git checkout v2.0.0
  ```

* Modify `Makefile` for s390x

  ```diff
  diff --git a/Makefile b/Makefile
  index ee456ed..ae5a87d 100644
  --- a/Makefile
  +++ b/Makefile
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

* create the following files
  ```bash
  cd calicoctl
  cp Dockerfile.calicoctl.build Dockerfile.calicoctl.build-s390x
  cp Dockerfile.calicoctl Dockerfile.calicoctl-s390x
  ```

* Make the following changes to `Dockerfile.calicoctl.build-s390x`
  ```diff
  --- calicoctl/Dockerfile.calicoctl.build        2018-01-22 04:46:03.677783000 -0500
  +++ calicoctl/Dockerfile.calicoctl.build-s390x  2018-01-22 05:13:30.813417000 -0500
  @@ -1,4 +1,4 @@
  -FROM golang:1.7
  +FROM s390x/golang:1.8.3
   MAINTAINER Tom Denham <tom@tigera.io>
  
   # These are only required for running the tests in a container.
  ```

* Also change `Dockerfile.calicoctl-s390x` as shown below
  ```diff
  --- calicoctl/Dockerfile.calicoctl      2018-01-22 04:46:03.672889000 -0500
  +++ calicoctl/Dockerfile.calicoctl-s390x        2018-01-22 05:17:13.368985000 -0500
  @@ -1,21 +1,10 @@
  -FROM alpine:3.4
  +FROM s390x/alpine:3.6
   MAINTAINER Tom Denham <tom@projectcalico.org>
  
  -ADD dist/calicoctl-linux-amd64 ./calicoctl
  +ADD dist/calicoctl-linux-s390x ./calicoctl
  
   ENV CALICO_CTL_CONTAINER=TRUE
   ENV PATH=$PATH:/
  
  -# glibc and libltdl are needed by docker command line tool
  -ENV GLIBC_VERSION 2.23-r3
  -RUN apk add --no-cache libltdl
  -RUN apk add --no-cache --update wget openssl ca-certificates && \
  -  wget -q -O /etc/apk/keys/sgerrand.rsa.pub https://raw.githubusercontent.com/sgerrand/alpine-pkg-glibc/master/sgerrand.rsa.pub && \
  -  wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/${GLIBC_VERSION}/glibc-${GLIBC_VERSION}.apk && \
  -  wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/${GLIBC_VERSION}/glibc-bin-${GLIBC_VERSION}.apk && \
  -  apk add glibc-${GLIBC_VERSION}.apk glibc-bin-${GLIBC_VERSION}.apk && \
  -  rm -f glibc-${GLIBC_VERSION}.apk glibc-bin-${GLIBC_VERSION}.apk && \
  -  apk del openssl ca-certificates wget
  -
   WORKDIR /root
   ENTRYPOINT ["/calicoctl"]
  ```

* Build the `calicoctl` binary and `calico/ctl` image
  ```bash
  ARCH=s390x make calico/ctl
  ```

#### 3.3) Build `bird`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/bird $GOPATH/src/github.com/projectcalico/bird
  cd $GOPATH/src/github.com/projectcalico/bird
  git checkout v0.3.1
  ```

* Modify `Dockerfile` as shown below
  ```diff
  diff --git a/Dockerfile b/Dockerfile
  index 193dbb1..f8f58ca 100644
  --- a/Dockerfile
  +++ b/Dockerfile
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
* download the source code
  ```shell
  git clone https://github.com/projectcalico/confd $GOPATH/src/github.com/projectcalico/confd
  cd $GOPATH/src/github.com/projectcalico/confd
  git checkout v1.0.0
  ```

* Make the following changes to `Makefile` as shown below
  ```diff
  diff --git a/Makefile b/Makefile
  index ec18773..412f6d1 100644
  --- a/Makefile
  +++ b/Makefile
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

* Modify `Dockerfile` as shown below
  ```diff
  diff --git a/Dockerfile b/Dockerfile
  index da657a0..fc2bfdb 100644
  --- a/Dockerfile
  +++ b/Dockerfile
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

#### 3.6) Build `felix`

* To build `felix` it  needs `felixbackend.pb.go` that is generated by a docker image `calico/protoc`. Let's first built this image.
  ```shell
  git clone https://github.com/tigera/docker-protobuf $GOPATH/src/github.com/projectcalico/docker-protobuf
  cd  $GOPATH/src/github.com/projectcalico/docker-protobuf
  ```

* Create Dockerfile for s390x
  ```bash
  cp Dockerfile Dockerfile-s390x
  ```

* Modify `Dockerfile-s390x` as shown below
  ```diff
  --- Dockerfile  2018-01-23 01:54:41.670377000 -0500
  +++ Dockerfile-s390x    2018-01-23 02:09:39.545879000 -0500
  @@ -1,11 +1,11 @@
  -FROM golang:1.9.2
  +FROM s390x/golang:1.9.2
  
  -MAINTAINER Shaun Crampton <shaun@tigera.io>
  +MAINTAINER Vaibhav Vaingankar <vaibhavv@us.ibm.com>
  
   ADD . /src
   WORKDIR /src
  
  -ENV PROTOBUF_TAG v3.5.1
  +ENV PROTOBUF_TAG v3.4.1
  
   RUN ./build.sh
  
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

* Make the following changes to `Makefile`
  ```diff
  --- a/Makefile
  +++ b/Makefile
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

* Create dockerfile for s390x
  ```bash
  cd docker-image
  cp Dockerfile Dockerfile-s390x
  ```

* Edit `Dockerfile-s390x` as shown below
  ```diff
  --- Dockerfile  2018-01-22 08:47:16.737344000 -0500
  +++ Dockerfile-s390x    2018-01-23 05:14:01.172898000 -0500
  @@ -1,20 +1,10 @@
  -FROM alpine:3.4
  -MAINTAINER Shaun Crampton <shaun@tigera.io>
  +FROM s390x/alpine:3.6
  +MAINTAINER Vaibhav Vaingankar <vaibhavv@us.ibm.com>
  
   # Since our binary isn't designed to run as PID 1, run it via the tini init daemon.
   RUN apk --no-cache add --update tini
   ENTRYPOINT ["/sbin/tini", "--"]
  
  -# Download and install glibc in one layer
  -RUN apk --no-cache add wget ca-certificates libgcc && \
  -    wget -q -O /etc/apk/keys/sgerrand.rsa.pub https://raw.githubusercontent.com/sgerrand/alpine-pkg-glibc/master/sgerrand.rsa.pub && \
  -    wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.23-r3/glibc-2.23-r3.apk && \
  -    wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.23-r3/glibc-bin-2.23-r3.apk && \
  -    apk add glibc-2.23-r3.apk glibc-bin-2.23-r3.apk && \
  -    /usr/glibc-compat/sbin/ldconfig /lib /usr/glibc/usr/lib && \
  -    apk del wget && \
  -    rm -f glibc-2.23-r3.apk glibc-bin-2.23-r3.apk
  -
   # Install Felix's dependencies.
   RUN apk --no-cache add ip6tables ipset iputils iproute2 conntrack-tools
  
  ```

* Build the felix binaries
  ```bash
  ARCH=s390x make bin/calico-felix
  ```

#### 3.7) Build `Typha`
* Download the source code
  ```bash
  git clone https://github.com/projectcalico/typha $GOPATH/src/github.com/projectcalico/typha
  cd $GOPATH/src/github.com/projectcalico/typha
  git checkout v0.6.0
  ```

* Make the following changes to `Makefile`
  ```diff
  --- a/Makefile
  +++ b/Makefile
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

* Create the Dockerfile for s390x
  ```bash
  cd docker-image
  cp Dockerfile Dockerfile-s390x
  ````

* Make the following changes for `Dockerfile-s390x`
  ```diff
  --- Dockerfile  2018-01-23 04:08:58.475044000 -0500
  +++ Dockerfile-s390x    2018-01-23 04:28:43.147536000 -0500
  @@ -1,5 +1,5 @@
  -FROM alpine:3.4
  -MAINTAINER Shaun Crampton <shaun@tigera.io>
  +FROM s390x/alpine:3.6
  +MAINTAINER Vaibhav Vaingankar <vaibhavv@us.ibm.com>
  
   # Since our binary isn't designed to run as PID 1, run it via the tini init daemon.
   RUN apk add --update tini
  @@ -10,9 +10,9 @@
   # Put out binary in /code rather than directly in /usr/bin.  This allows the downstream builds
   # to more easily extract the build artefacts from the container.
   RUN mkdir /code
  -ADD bin/calico-typha-amd64 /code
  +ADD bin/calico-typha-s390x /code
   WORKDIR /code
  -RUN ln -s /code/calico-typha-amd64 /usr/bin/calico-typha
  +RUN ln -s /code/calico-typha-s390x /usr/bin/calico-typha
  
   # Run Typha by default
   CMD ["calico-typha"]
  ```

* Build the binaries and docker image for typha
  ```bash
  cd ..
  ARCH=s390x make calico/typha
  ```

#### 3.8) Build `calico-bgp-daemon`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/calico-bgp-daemon $GOPATH/src/github.com/projectcalico/calico-bgp-daemon
  cd $GOPATH/src/github.com/projectcalico/calico-bgp-daemon
  git checkout v0.2.1
  ```
  
* Modify `Dockerfile` to change `FROM alpine:3.4` to `FROM s390x/alpine:3.6` and run
  ```diff
  diff --git a/Dockerfile b/Dockerfile
  index afa9033..9901b64 100644
  --- a/Dockerfile
  +++ b/Dockerfile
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
* download the source
  ```shell
  git clone https://github.com/projectcalico/calico $GOPATH/src/github.com/projectcalico/calico
  cd $GOPATH/src/github.com/projectcalico/calico
  git checkout v3.0.1
  ```

* Modify `calico_node/Makefile`
  ```diff
  diff --git a/calico_node/Makefile b/calico_node/Makefile
  index 7b7c186..8411f68 100644
  --- a/calico_node/Makefile
  +++ b/calico_node/Makefile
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

  ```

* Modify `calico_node/Dockerfile`
  ```diff
  diff --git a/calico_node/Dockerfile b/calico_node/Dockerfile
  index 9720e5e..363ee23 100644
  --- a/calico_node/Dockerfile
  +++ b/calico_node/Dockerfile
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

#### 4. 1 [Calico with Docker](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Docker)
#### 4. 2 [Calico with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Kubernetes)
#### 4. 3 [Calico with Host Protection](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Host-Protection)
#### 4. 4 [Calico with Mesos](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Mesos)


### References:
https://github.com/projectcalico