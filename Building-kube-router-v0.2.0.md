## Building Kube-Router

The DRAFT instructions provided below specify the steps to build [Kube-Router](https://github.com/cloudnativelabs/kube-router) version v0.2.0 on Linux on IBM Z for the following distributions:

*    Ubuntu (16.04, 18.04)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and Installing Kube-Router


### 1.1) Install dependencies

* Ubuntu (16.04, 18.04)
  ```
  sudo apt-get update && sudo apt-get install vim git
  ```
  * Docker -- Instructions for installation of Docker can be found [here](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-repository).

  _**Note:**_ Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix.
 
  * Go (1.7+) -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go). 

### 1.2) Build kube-router
```
export GOPATH=/<source_path>/
git clone https://github.com/cloudnativelabs/kube-router.git  $GOPATH/src/github.com/cloudnativelabs/kube-router
cd $GOPATH/src/github.com/cloudnativelabs/kube-router
git checkout v0.2.0
```

*  Modify `$GOPATH/src/github.com/cloudnativelabs/kube-router/Makefile` as follows:

```diff
@@ -26,6 +26,10 @@ else ifeq ($(GOARCH), arm64)
ARCH_TAG_PREFIX=$(GOARCH)
FILE_ARCH=ARM aarch64
DOCKERFILE_SED_EXPR?=
+else ifeq ($(GOARCH), s390x)
+ARCH_TAG_PREFIX=$(GOARCH)
+FILE_ARCH=IBM S/390
+DOCKERFILE_SED_EXPR?=
else
DOCKERFILE_SED_EXPR?=
FILE_ARCH=x86-64
```
* Build image and binary    
```
cd $GOPATH/src/github.com/cloudnativelabs/kube-router
make container
```

### 1.3) Run Tests (Optional)
```
cd $GOPATH/src/github.com/cloudnativelabs/kube-router
make test
```


### References:
https://github.com/cloudnativelabs/kube-router
