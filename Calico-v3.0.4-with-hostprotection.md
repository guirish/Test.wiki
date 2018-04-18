# Host protection
Calico is able to secure the network interfaces of the host itself with  the security policy  model.


*    RHEL (7.3, 7.4)
*    Ubuntu (16.04, 17.10, 18.04)
*    SLES (12 SP2, 12 SP3)


### 1. Build Calico basic components

Instructions for building the basic Calico components, which include `calicoctl` and `calico/node` can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico)

### 2. Install the dependencies

   * For RHEL (7.3, 7.4)
```shell
   sudo yum install ipset iptables
```

   * For SLES (12 SP2, 12 SP3)
```shell
   sudo zypper install ipset iptables
```

   * For Ubuntu (16.04, 17.10, 18.04)
```shell
   sudo apt-get update
   sudo apt-get install ipset iptables
```

### 3. Run Calico to Secure Host Interfaces
After building `calictoctl` and `calico-felix`, it is ready to run [Using Calico to Secure Host Interfaces](http://docs.projectcalico.org/v3.0/getting-started/bare-metal/bare-metal), which contains follows:

- Creating basic connectivity and Calico policy
- Creating host endpoint objects
- Creating more security policy

These have been tested on Linux on IBM Z for the above distributions.