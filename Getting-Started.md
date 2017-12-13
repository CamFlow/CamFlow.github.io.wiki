CamFlow is a Linux Security Module (LSM) designed to capture data provenance for the purpose of system audit. CamFlow can stack with existing security modules such as SELinux.

## Installing CamFlow

There are two options to install CamFlow: (1) building the kernel on the local machine; or (2) use [vagrant](https://www.vagrantup.com/) to set up a virtual machine.

### 1. Installation via the package manager

The quickest way to install CamFlow is through the packages hosted on [packagecloud](https://packagecloud.io/camflow/provenance). For now, only Fedora 26 is supported. The installation process is really simple

``` BASH
curl -s https://packagecloud.io/install/repositories/camflow/provenance/script.rpm.sh | sudo bash
sudo dnf install camflow
```

Next we need to activate the two CamFlow services:

``` BASH
sudo systemctl enable camconfd.service
sudo systemctl enable camflowd.service
```

After reboot we should be ready to use CamFlow.

``` BASH
sudo reboot now
```

### Building from source

#### Dependencies

First we need to install the dependencies required to build our kernel.

##### Fedora

``` BASH
sudo dnf groupinstall 'Development Tools'
sudo dnf install ncurses-devel cmake clang gcc-c++ wget git openssl-devel zlib patch mosquitto
```

##### Ubuntu

``` BASH
sudo apt-get -y install build-essential
sudo apt-get -y install libncurses-dev cmake clang g++ wget git libssl-dev bc nano patch mosquitto
```

#### Building and Installing the kernel

We first need to clone the `camflow-install` repository:

``` BASH
git clone https://github.com/CamFlow/camflow-install
```

We then get the installation started:
``` BASH
cd camflow-install
make all
```

This will build and install the CamFlow Linux Security Module as well as the userspace tools. The whole installation procedure may take a huge amount of time. The installation process may ask for root password.

The kernel configuration derives from the configuration currently present on the system where you run the build. Early in the build process you will be presented with a GUI to customise the kernel configuration. If you are not sure what to do, do not modify the configuration.

For the installation process to take effect you need to reboot the machine.

``` BASH
sudo reboot now
```

### 2. Setting up a vagrant virtual machine

Using a vagrant virtual machine is much simpler. First you need to install [vagrant](https://www.vagrantup.com/docs/installation/) and [virtualbox](https://www.virtualbox.org/manual/ch02.html).

On Ubuntu, for example, that can be done as follows:
``` BASH
sudo apt-get install virtualbox
sudo apt-get install vagrant
```

**Note:** Some Linux distributions ship very outdated version of VirtualBox. It is recommended to use the most recent version. This can be downloaded from [their website](https://www.virtualbox.org/wiki/Downloads). Outdated versions, and host/guest version mismatch are known to cause all sorts of troubles during provisioning.

After the installations you will see some directories, for example:
``` BASH
vagrant, vagrant-master, virtualbox-5.1_5.1.28-117968~Ubuntu~xenial_amd64.deb
```
The vagrant directory contains:
``` BASH
LICENSE, README.md, basic-fedora, dev-fedora, docker-fedora, light, rpm
```
You will be working from the rpm directory, as shown in the code below.

Once vagrant and virtualbox are installed, you have to install a Linux kernel in the virtualbox and then install the CamFlow LSM within it. This process is called "provisioning". After that, you must halt the execution in the virtualbox and select the new kernel that contains the CamFlow LSM:

``` BASH
git clone https://github.com/CamFlow/vagrant.git
cd ./vagrant/rpm
vagrant plugin install vagrant-vbguest
vagrant up
# we reboot after the provisioning
vagrant halt
vagrant up
```

When booting a VM after successful provisioning, ensure that the CamFlow kernel is chosen in the [GRUB](https://www.gnu.org/software/grub/) menu:
![Select CamFlow kernel in the grub menu](http://camflow.org/img/grub.png)

## Configuring provenance capture


The CamFlow kernel configuration can be found at `/etc/camflow.ini`. An example configuration follows:

``` INI
[provenance]
;unique identifier for the machine, use hostid if set to 0
machine_id=0
;enable provenance capture
enabled=true
;record provenance of all kernel object
all=false
node_filter=directory
node_filter=inode_unknown
node_filter=char
node_filter=envp
; propagate_node_filter=directory
relation_filter=sh_read
relation_filter=sh_write
; propagate_relation_filter=write

[compression]
; enable node compression
node=true
edge=true

[file]
;set opaque file
opaque=/usr/bin/bash
;set tracked file
;track=/home/thomas/test.o
;propagate=/home/thomas/test.o

[ipv4−egress]
;propagate=0.0.0.0/0:80
;propagate=0.0.0.0/0:404
;record exchanged with local server
;record=127.0.0.1/32:80

[ipv4−ingress]
;propagate=0.0.0.0/0:80
;propagate=0.0.0.0/0:404
;record exchanged with local server
;record=127.0.0.1/32:80


[user]
;track=vagrant
;propagate=vagrant
;opaque=vagrant

[group]
;track=vagrant
;propagate=vagrant
;opaque=vagrant

[secctx]
;track=system_u:object_r:bin_t:s0
;propagate=system_u:object_r:bin_t:s0
;opaque=system_u:object_r:bin_t:s0
```

See [there](https://github.com/CamFlow/CamFlow.github.io/wiki/Edge-types) for a complete list of edge types, and [here](https://github.com/CamFlow/CamFlow.github.io/wiki/Vertex-types) for a complete list of vertex types.

## Configuring provenance collection

The file `/etc/camflowd.ini` allows you to modify the configuration of the provenance publication service. The service needs to be restarted for a new configuration to be applied (through `systemctl restart camflowd.service`).

``` INI
[general]
; used for test and debug purpose
; output=null
; output=mqtt
output=log
log=/tmp/audit.log

[mqtt]
address=m12.cloudmqtt.com:17065
username=camflow
password=test
; message delivered: 0 at most once, 1 at least once, 2 exactly once
qos=2
```
The output generated by the CamFlow capture mechanism is described [here](https://github.com/CamFlow/CamFlow.github.io/wiki/JSON-output).