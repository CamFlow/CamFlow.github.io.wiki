CamFlow is a Linux Security Modules (LSMs) designed to capture data provenance for the purpose of system audit. CamFlow can stack with existing security modules such as SELinux.

## Installing CamFlow

There is two options to install CamFlow building the kernel on the local machine or use [vagrant](https://www.vagrantup.com/) to setup a virtual machine.

### Installation via the package manager

The quickest way to install CamFlow is through the packages hosted on [packagecloud](https://packagecloud.io/camflow/provenance). For now only Fedora 26 is supported. The installation process is really simple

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

This will build and install the CamFlow Linux Security Modules as well as the userspace tools. The whole installation procedure may take a huge amount of time. The installation process may ask for root password.

The kernel configuration derives from the configuration currently present on the system where you run the build. Early in the build process you will be presented with a GUI to customise the kernel configuration. If you are not sure what to do not modify the configuration.

For the installation process to take effect you need to reboot the machine.

``` BASH
sudo reboot now
```

### Setting up a vagrant virtual machine

Using a vagrant virtual machine is much simpler. First you need to install [vagrant](https://www.vagrantup.com/docs/installation/) and [virtualbox](https://www.virtualbox.org/manual/ch02.html).

On ubuntu, for example, that can be done as follow:
``` BASH
sudo apt-get install virtualbox
sudo apt-get install vagrant
```

**Note:** some Linux distributions ship very outdated version of VirtualBox, it is recommended to use the most recent version. It can be downloaded from [their website](https://www.virtualbox.org/wiki/Downloads). Outdated version, and host/guest version mismatch is known to cause all sort of troubles during provision.

Once those two dependencies are installed, we have to do the following:
``` BASH
git clone https://github.com/CamFlow/vagrant.git
cd ./vagrant/rpm
vagrant plugin install vagrant-vbguest
vagrant up
# we reboot after the provision
vagrant halt
vagrant up
```

When booting a VM after successful provision, ensure that CamFlow kernel is picked in the [GRUB](https://www.gnu.org/software/grub/) menu:
![Select CamFlow kernel in the grub menu](http://camflow.org/img/grub.png)

## Configuring provenance capture


The CamFlow kernel configuration can be found at `/etc/camflow.ini`. Follow an example configuration:

``` INI
[provenance]
;unique identifier for the machine, use hostid if set to 0
machine_id=0
;enable provenance capture
enabled=true
;record provenance of all kernel object
all=false
;set opaque file
opaque=/usr/bin/bash
;set tracked file
;tracked=/home/thomas/test.o
;propagate=/home/thomas/test.o
node_filter=directory
node_filter=inode_unknown
node_filter=char
;relation_filter=mmap_write
propagate_node_filter=directory
propagate_node_filter=char
propagate_node_filter=inode_unknown

[ipv4−egress]
; track and propagate on any connection operation on port 80 or 404
;propagate=0.0.0.0/0:80
;propagate=0.0.0.0/0:404

[ipv4−ingress]
; track and propagate on any bind operation
;propagate = 0.0.0.0/0:0

[user]
;track=vagrant

[group]
;propagate=docker
```

See [there](https://github.com/CamFlow/CamFlow.github.io/wiki/Edge-types) for a complete list of edge type, and [here](https://github.com/CamFlow/CamFlow.github.io/wiki/Vertex-types) for a complete list of vertex type.

## Configuring provenance collection

The file `/etc/camflowd.ini` allows to modify the configuration of the provenance publication service. The service need to be restarted for a new configuration to be applied (through `systemctl restart camflowd.service`).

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
The output generated by CamFlow capture mechanism is described [here](https://github.com/CamFlow/CamFlow.github.io/wiki/JSON-output).