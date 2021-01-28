



# Building Apache Flink

The DRAFT instructions provided below specify the steps to build [Apache Flink](https://flink.apache.org/) version 1.11.2  on Linux on IBM Z for the following distributions:  
*	RHEL (7.8, 7.9, 8.1, 8.2, 8.3)  
*	SLES (12 SP5, 15 sp2)
*	Ubuntu (18.04, 20.04, 20.10)  


_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and Install Apache Flink
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ``` 
  
#### 1.1) Download and install Java

Download and install AdoptOpenJDK 11 (Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11#s390x_linux).

 _**Note:** At the time of creation of these build instructions, Flink was verified with `AdoptOpenJDK 11 with OpenJ9 (build openj9-0.18.1)`._


#### 1.2) Set Environment variables

```bash
export SOURCE_ROOT=/<source_root>/
export JAVA_HOME=<path to installed java>
export PATH=$JAVA_HOME/bin:$PATH
```

#### 1.3) Install Maven 3.3.9
```bash
cd $SOURCE_ROOT
wget http://www.eu.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
tar -xvzf apache-maven-3.3.9-bin.tar.gz
export PATH=$PATH:$SOURCE_ROOT/apache-maven-3.3.9/bin/
mvn --version
```

#### 1.4) Install Protobuf

* RHEL (7.8, 7.9)
     ```bash
     sudo yum install -y autoconf automake gcc-c++ git gzip libtool make zlib-devel
     ```
     
* RHEL (8.1, 8.2, 8.3)
     ```bash
     sudo yum install -y autoconf automake bzip2 diffutils gcc-c++ git gzip libtool make tar wget zlib-devel
     ```
	 
* SLES (12 SP5, 15 SP1, 15 SP2)
     ```bash
     sudo zypper install -y autoconf automake bzip2 gawk gcc-c++ git gzip libtool make tar wget zlib-devel
     ```

* Ubuntu 18.04
     ```bash
     sudo apt-get update  
	 sudo apt-get install -y autoconf automake g++ gcc git gzip libtool make zlib1g-dev
     ```

* Ubuntu (20.04, 20.10)
     ```bash
     sudo apt-get update
     sudo apt-get install -y autoconf automake bzip2 g++ gcc git gzip libtool make tar wget zlib1g-dev
     ```
	 
* GCC 7.5.0 (Only for RHEL 7.x, SLES 12 Sp5)
	```bash
	cd $SOURCE_ROOT
	wget http://ftp.gnu.org/gnu/gcc/gcc-7.5.0/gcc-7.5.0.tar.gz
	tar xzf gcc-7.5.0.tar.gz
	cd gcc-7.5.0/
	./contrib/download_prerequisites
	mkdir build
	cd build/
	../configure --enable-shared --disable-multilib --enable-threads=posix --with-system-zlib --enable-languages=c,c++
	make -j 2       # Or a higher number for more parallelism
	sudo make install
	sudo cp /usr/local/lib64/libstdc* /usr/lib64/
	export PATH=/usr/local/bin:$PATH
	export LD_LIBRARY_PATH=/usr/local/lib64:$LD_LIBRARY_PATH
	```

* Build and Install v3.7.1
	```bash
	mkdir -p $SOURCE_ROOT/Protoc3.7.1
	cd $SOURCE_ROOT/Protoc3.7.1
	git clone https://github.com/protocolbuffers/protobuf.git
	cd protobuf
	git checkout v3.7.1
	git submodule update --init --recursive
	./autogen.sh
	./configure
	make
	sudo make install
	sudo ldconfig
	mvn install:install-file -DgroupId=com.google.protobuf -DartifactId=protoc -Dversion=3.7.1 -Dclassifier=linux-s390_64 -Dpackaging=exe -Dfile=$SOURCE_ROOT/Protoc3.7.1/protobuf/src/.libs/protoc
	```

* Build v3.14.0
	```bash
	mkdir -p $SOURCE_ROOT/Protoc3.14.0
	cd $SOURCE_ROOT/Protoc3.14.0
	git clone https://github.com/protocolbuffers/protobuf.git
	cd protobuf
	git checkout v3.14.0
	git submodule update --init --recursive
	./autogen.sh
	./configure
	make
	mvn install:install-file -DgroupId=com.google.protobuf -DartifactId=protoc -Dversion=3.14.0 -Dclassifier=linux-s390_64 -Dpackaging=exe -Dfile=$SOURCE_ROOT/Protoc3.14.0/protobuf/src/.libs/protoc
	```

#### 1.5) Build Rocksdb jar
* RHEL (7.8, 7.9)
     ```bash
     sudo yum install -y snappy-devel zlib-devel bzip2-devel lz4-devel
     ```
     
* RHEL (8.1, 8.2, 8.3)
     ```bash
     sudo yum install -y snappy-devel gflags-devel zlib-devel bzip2-devel lz4-devel libzstd-devel
     ```
	 
* SLES (12 SP5, 15 SP2)
     ```bash
     sudo zypper install -y snappy-devel zlib-devel libbz2-devel liblz4-devel libzstd-devel
     ```

* Ubuntu (18.04, 20.04, 20.10)
     ```bash
     sudo apt-get update  
	 sudo apt-get -y install g++ libgflags-dev libsnappy-dev zlib1g-dev libbz2-dev libzstd-dev liblz4-dev
     ```
	 
* Install gflags (For RHEL 7.x and SLES only)
     ```bash
  cd $SOURCE_ROOT/
  git clone https://github.com/gflags/gflags.git
  cd gflags && git checkout v2.0
  ./configure && make && sudo make install
     ```

* Install zstd (For RHEL 7.x only)
     ```bash
  cd $SOURCE_ROOT/
   wget https://github.com/facebook/zstd/archive/v1.1.3.tar.gz
   mv v1.1.3.tar.gz zstd-1.1.3.tar.gz
   tar zxvf zstd-1.1.3.tar.gz
   cd zstd-1.1.3
   make && sudo make install
     ```	 

* Download rocksdb source 
  ```bash
  cd $SOURCE_ROOT/
  git clone https://github.com/dataArtisans/frocksdb.git
  cd frocksdb/
  git checkout FRocksDB-5.17.2
  ```
  
Do following required code changes
```diff
--- a/Makefile
+++ b/Makefile
@@ -1635,7 +1635,7 @@ else ifeq ($(PLATFORM), OS_OPENBSD)
                ARCH := 32
        endif
 else
-       ARCH := $(shell getconf LONG_BIT)
+       ARCH := $(shell uname -m)
 endif

 ifeq (,$(findstring ppc,$(MACHINE)))
```

* Build rocksdb jar
  ```bash
	cd $SOURCE_ROOT/frocksdb
	make -j 4 rocksdbjavastatic
	mvn install:install-file -DgroupId=com.data-artisans -DartifactId=frocksdbjni -Dversion=5.17.2-artisans-2.0 -Dpackaging=jar -Dfile=$SOURCE_ROOT/frocksdb/java/target/rocksdbjni-5.17.2-linuxs390x.jar
  ```

#### 1.6) Build otj-pg-embedded jar

* Install maven 3.5.0 or higher
```bash
	cd $SOURCE_ROOT/
	wget https://downloads.apache.org/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz
	tar -xvzf apache-maven-3.6.3-bin.tar.gz
	export PATH=`pwd`/apache-maven-3.6.3/bin:$PATH
```

* Build and Install PostgreSQL from [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-PostgreSQL-13.x) and follow below steps:
```bash
	cd $SOURCE_ROOT/postgresql-13.1/tmp_install/usr/local
	sudo zip -r /usr/local/pgsql-linux-s390x-binaries.zip pgsql
```

* Download source code of otj-pg-embedded
```bash
	cd $SOURCE_ROOT/
	git clone https://github.com/opentable/otj-pg-embedded.git
	cd otj-pg-embedded/ && git checkout otj-pg-embedded-0.13.3
``` 
Do following required code changes
```diff
--- a/repack-postgres.sh
+++ b/repack-postgres.sh
@@ -10,19 +10,19 @@ RSRC_DIR=$PWD/target/generated-resources
 cd `dirname $0`

 PACKDIR=$(mktemp -d -t wat.XXXXXX)
-LINUX_DIST=dist/postgresql-$VERSION-linux-x64-binaries.tar.gz
+LINUX_DIST=dist/pgsql-linux-s390x-binaries.tar.gz
 OSX_DIST=dist/postgresql-$VERSION-osx-binaries.zip
 WINDOWS_DIST=dist/postgresql-$VERSION-win-binaries.zip

 mkdir -p dist/ target/generated-resources/
-[ -e $LINUX_DIST ] || wget -O $LINUX_DIST "http://get.enterprisedb.com/postgresql/postgresql-$VERSION-linux-x64-binaries.tar.gz"
+[ -e $LINUX_DIST ] || curl -o $LINUX_DIST "file:///usr/local/pgsql-linux-s390x-binaries.tar.gz"
 [ -e $OSX_DIST ] || wget -O $OSX_DIST "http://get.enterprisedb.com/postgresql/postgresql-$VERSION-osx-binaries.zip"
 [ -e $WINDOWS_DIST ] || wget -O $WINDOWS_DIST "http://get.enterprisedb.com/postgresql/postgresql-$VERSION-windows-x64-binaries.zip"

 tar xzf $LINUX_DIST -C $PACKDIR
 pushd $PACKDIR/pgsql
-tar cJf $RSRC_DIR/postgresql-Linux-x86_64.txz \
-  share/postgresql \
+tar cJf $RSRC_DIR/postgresql-Linux-s390x.txz \
+  share \
   lib \
   bin/initdb \
   bin/pg_ctl \
```
* Install otj-pg-embedded jar
```bash
	mvn clean install -DskipTests
	mvn install:install-file -DgroupId=com.opentable.components -DartifactId=otj-pg-embedded -Dversion=0.13.3 -Dpackaging=jar -Dfile=$SOURCE_ROOT/otj-pg-embedded/target/otj-pg-embedded-0.13.3.jar
```

#### 1.7) Build Flink
  ```bash
    export PATH=$SOURCE_ROOT/apache-maven-3.3.9/bin:$PATH
	cd $SOURCE_ROOT
	git clone https://github.com/apache/flink
	cd flink
	git checkout release-1.11.2
  ```

Do following required code changes
```diff
--- a/flink-python/pom.xml
+++ b/flink-python/pom.xml
@@ -388,7 +388,7 @@ under the License.
                                                        <goal>run</goal>
                                                </goals>
                                                <configuration>
-                                                       <protocVersion>${protoc.version}</protocVersion>
+                                                       <protocArtifact>com.google.protobuf:protoc:3.7.1</protocArtifact>
                                                        <inputDirectories>
                                                                <include>pyflink/proto</include>
                                                        </inputDirectories>
```

```diff
--- a/flink-core/src/main/java/org/apache/flink/util/ProcessorArchitecture.java
+++ b/flink-core/src/main/java/org/apache/flink/util/ProcessorArchitecture.java
@@ -54,6 +54,7 @@ public enum ProcessorArchitecture {
         * The little-endian mode of the 64 bit Power-PC architecture.
         */
        PPC64_LE(MemoryAddressSize._64_BIT, "ppc64le"),
+       S390X(MemoryAddressSize._64_BIT, "s390x"),
```

  ```bash
	cd $SOURCE_ROOT/flink
	mvn clean install -DskipTests
  ```


## Step 2: Run test suite (Optional)
  ```bash
	cd $SOURCE_ROOT/flink
	mvn test -Drat.ignoreErrors=true
  ```        


## Step 3: Start a Cluster (Optional)
```bash
cd $SOURCE_ROOT/flink
./bin/start-cluster.sh
```

## References:
https://flink.apache.org/
