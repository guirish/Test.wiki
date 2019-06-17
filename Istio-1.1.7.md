  # Building Istio

The DRAFT instructions provided below specify the steps to build [Istio](https://github.com/istio/istio) version 1.1.7 on Linux on IBM Z for following distributions:

* Ubuntu 18.04

### _**General Note:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install the dependencies   
   ```
    export SOURCE_ROOT=/<source_root>/
   ```

* Istio Proxy - v1.1.7 (Ubuntu)     
Follow instructions for building Istio Proxy 1.1.7 

* Ubuntu 18.04  
  ```
  sudo apt-get update  
  sudo apt-get install -y golang-1.10 pkg-config zip tar zlib1g-dev unzip git vim tar wget automake autoconf libtool make curl libcurl3-dev bzip2 mercurial patch
  export PATH=/usr/lib/go-1.10/bin:$PATH
  ```	

* Install Helm - v2.9.1
 
    ```
    export GOPATH=$SOURCE_ROOT
    cd $GOPATH
    wget https://github.com/Masterminds/glide/releases/download/v0.13.0/glide-v0.13.0-linux-s390x.tar.gz
    tar -xzf glide-v0.13.0-linux-s390x.tar.gz
    export PATH=$GOPATH/linux-s390x:$PATH
    git clone https://github.com/kubernetes/helm.git $GOPATH/src/k8s.io/helm
    cd $GOPATH/src/k8s.io/helm
    git checkout v2.9.1
    make bootstrap build
    ``` 
    _**Note:**_ The `helm` binary will be created in `$GOPATH/src/k8s.io/helm/bin/` folder .
    

## Step 2: Download, configure and build Istio

#### 2.1)  Download Istio
  ```
  cd $GOPATH
  export PATH=$PATH:$GOPATH/bin
  mkdir -p $GOPATH/src/istio.io && cd $GOPATH/src/istio.io
  git clone https://github.com/istio/istio.git
  cd istio
  git checkout 1.1.7
  ```

#### 2.2)  Edit `$GOPATH/src/istio.io/istio/bin/init.sh` file to refer to local Envoy binaries:

```diff
@@ -114,25 +114,25 @@ if [ ! -f "$ISTIO_ENVOY_DEBUG_PATH" ] || [ ! -f "$ISTIO_ENVOY_RELEASE_PATH" ] ;
     rm -f "${ISTIO_OUT}/envoy" "${ROOTDIR}/pilot/pkg/proxy/envoy/envoy" "${ISTIO_BIN}/envoy"

     # Download debug envoy binary.
-    mkdir -p "$ISTIO_ENVOY_DEBUG_DIR"
+    mkdir -p $ISTIO_ENVOY_DEBUG_DIR/usr/local/bin
+    cp <path-to-envoy-debug-binary/envoy> $ISTIO_ENVOY_DEBUG_DIR/usr/local/bin
     pushd "$ISTIO_ENVOY_DEBUG_DIR"
     if [ "$LOCAL_OS" == "Darwin" ] && [ "$GOOS" != "linux" ]; then
        ISTIO_ENVOY_DEBUG_URL=${ISTIO_ENVOY_MAC_RELEASE_URL}
     fi
     echo "Downloading envoy debug artifact: ${DOWNLOAD_COMMAND} ${ISTIO_ENVOY_DEBUG_URL}"
-    time ${DOWNLOAD_COMMAND} "${ISTIO_ENVOY_DEBUG_URL}" | tar xz
     cp usr/local/bin/envoy "$ISTIO_ENVOY_DEBUG_PATH"
     rm -rf usr
     popd

     # Download release envoy binary.
-    mkdir -p "$ISTIO_ENVOY_RELEASE_DIR"
+    mkdir -p $ISTIO_ENVOY_RELEASE_DIR/usr/local/bin
+    cp  <path-to-envoy-release-binary/envoy> $ISTIO_ENVOY_RELEASE_DIR/usr/local/bin
     pushd "$ISTIO_ENVOY_RELEASE_DIR"
     if [ "$LOCAL_OS" == "Darwin" ] && [ "$GOOS" != "linux" ]; then
        ISTIO_ENVOY_RELEASE_URL=${ISTIO_ENVOY_MAC_RELEASE_URL}
     fi
     echo "Downloading envoy release artifact: ${DOWNLOAD_COMMAND} ${ISTIO_ENVOY_RELEASE_URL}"
-    time ${DOWNLOAD_COMMAND} "${ISTIO_ENVOY_RELEASE_URL}" | tar xz
     cp usr/local/bin/envoy "$ISTIO_ENVOY_RELEASE_PATH"
     rm -rf usr
     popd

```  

#### 3.3)  Edit file `$GOPATH/src/istio.io/istio/bin/init_helm.sh` to refer to local Helm binary: 

```diff
@@ -67,10 +67,7 @@ if [ ! -f "${ISTIO_OUT}/version.helm.${HELM_VER}" ] ; then
     TD=$(mktemp -d)
     # Install helm. Please keep it in sync with .circleci
     cd "${TD}" && \
-        curl -Lo "${TD}/helm.tgz" "https://storage.googleapis.com/kubernetes-helm/helm-${HELM_VER}-${LOCAL_OS}-amd64.tar.gz" && \
-        tar xfz helm.tgz && \
-        mv ${LOCAL_OS}-amd64/helm "${ISTIO_OUT}/helm-${HELM_VER}" && \
-        cp "${ISTIO_OUT}/helm-${HELM_VER}" "${ISTIO_OUT}/helm" && \
+        cp <path-to-Helm-binary/helm> ${ISTIO_OUT}/helm && \
         rm -rf "${TD}" && \
         touch "${ISTIO_OUT}/version.helm.${HELM_VER}"
 fi

``` 	
	
#### 3.4) Build Istio

  ```
  cd $GOPATH/src/istio.io/istio
  sudo env PATH=$PATH make build
  ```
   
## Step 3: Run the test cases (optional)
  
  ```
  cd $GOPATH/src/istio.io/istio
  sudo chmod +x $GOPATH/bin/envoy
  sudo chmod +x $GOPATH/out/linux_s390x/release/envoy
  sudo env PATH=$PATH make test
  ```
   
## Reference
https://istio.io/