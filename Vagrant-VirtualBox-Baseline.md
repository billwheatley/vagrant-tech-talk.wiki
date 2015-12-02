# Network / Internet Warning
The following instructions may download in excess of **2 GB** of data, plan on having a reliable high speed connection when following these instructions.

Don't use this on Red Hat VPN or Red Hat Internal Network, Vagrant would require some complicated network configuration if you need to do this on something other then the Red Hat guest wireless or a plain old Internet Connection.  Also many client network configurations may have these same issue.

# Host Install
NOTE: these instructions are heavily based on Linux hosts (specifically Fedora 22), some instructions may have to be modified for a given OS but should be obvious.
 
## Host BIOS Settings
You may need to update your BIOS settings for virtualization, these are often required settings in order to run VM images on your host. 

Take note of this or print this section or on a different device pull up these instructions.  

_NOTE: Your BIOS settings may vary_

* Reboot Your machine
* Enter into your BIOS settings

### Lenovo X1 Carbon (Other Lenovo's are similar)
* Select the Security "Tab"
* Select Virtualization from the options
* Enable all virtualization options:
* _Intel Virtualization Technology [Enabled]_
* _Intel VT-d Feature [Enabled]_
* Press F10 and Save the BIOS Settings

### Have a Different BIOS?
Typically you are looking for a virtualization security setting, it needs to be allowed / enabled and typically by default it is disabled.

If you fail to set this correctly you will get a cryptic error on your first **vagrant up**

## Tested Host OS'es
The Following host OS'es have been tested with these instructions.  If you don't see your OS here don't fear many of the instructions are adaptable.

* Fedora 22 (Bill)
* Fedora 21 (Bill & Elliot), including a clean host OS install
* RHEL 7.2 (Bill)
* OS X (Marshall)

## Virtual Box
Install Virtual Box 4.3.x

_NOTE: this was tested and the following instructions are for VirtualBox 4.3.x, VirtualBox 5.0.x is brand new and it is possible to complete the lab but you you are on your own for troubleshooting issues_

### OS X / Windows 
[Download Virtualbox](https://www.virtualbox.org/wiki/Downloads) (4.3.x is supported by these instructions)

and install

### Fedora 22 Specific Instructions (adaptable to Fedora 21 and earlier)
_NOTE: Fedora 22 no longer uses **yum**, instead it uses a **yum** fork called **dnf**, you can substitute **yum** for **dnf** in most cases if you are using an older version of Fedora_

Run:

`cd /etc/yum.repos.d/`

`sudo wget http://download.virtualbox.org/virtualbox/rpm/fedora/virtualbox.repo`

`sudo dnf clean all`

`sudo dnf upgrade`

_If you get a kernel upgrade reboot your machine and pick up here_

`sudo dnf install binutils gcc gcc-c++ make patch libgomp glibc-headers glibc-devel kernel-headers kernel-devel dkms ruby-devel git`

`sudo dnf install VirtualBox-4.3`

_Take Note of the specific version of virtual box that is downloaded (ex: 4.3.30)_

`sudo usermod -a -G vboxusers yourUserName`

`sudo systemctl restart systemd-modules-load.service`

### RHEL 7
`cd /etc/yum.repos.d/`

`sudo wget http://download.virtualbox.org/virtualbox/rpm/rhel/virtualbox.repo`

`sudo yum update`

_If you get a kernel upgrade reboot your machine and pick up here_

`sudo yum install epel-release`

`sudo yum install binutils gcc gcc-c++ make patch libgomp glibc-headers glibc-devel kernel-headers kernel-devel dkms ruby-devel git`

`sudo yum install VirtualBox-4.3`

_Take Note of the specific version of virtual box that is downloaded (ex: 4.3.30)_

`sudo usermod -a -G vboxusers yourUserName`

`sudo systemctl restart systemd-modules-load.service`

### Alternative: Fedora < 22 / RHEL / CentOS distro instructions
All other RHEL based distos go [here](http://www.if-not-true-then-false.com/2010/install-virtualbox-with-yum-on-fedora-centos-red-hat-rhel/) for **VirtualBox** installation

Also make sure you have the following packages installed (the instructions in the link lack some of these):

`sudo yum install binutils gcc gcc-c++ make patch libgomp glibc-headers glibc-devel kernel-headers kernel-devel dkms ruby-devel`

## Vagrant
Install Vagrant

### Fedora 22 (or other RHEL based distro, use 'yum')
`sudo dnf install vagrant`

### RHEL 7.2

change to a temp dir ie:

`cd ~/Downloads/` 

`wget https://releases.hashicorp.com/vagrant/1.7.4/vagrant_1.7.4_x86_64.rpm`

`sudo rpm -i vagrant_1.7.4_x86_64.rpm`

### OS X / Windows 
Install vagrant [here] (http://www.vagrantup.com/downloads.html)

## Download the Specific Extension Pack For your version of Virtual Box
### VirtualBox-4.3 package in virtual box yum repo was on version 4.3.34 (12/1/2015)
cd to a temp directory

`wget http://download.virtualbox.org/virtualbox/4.3.34/Oracle_VM_VirtualBox_Extension_Pack-4.3.34.vbox-extpack`

`sudo VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-4.3.34.vbox-extpack`

### Virtualbox version is something other then 4.3.34
Find it the file with extension **.vbox-extpack** for your version by browsing for your version [here](http://download.virtualbox.org/virtualbox/) then select a .vbox-extpack file in that directory, you can adapt the instructions from above

## vagrant-vbguest plug-in
Install the the vagrant vbguest plugin 

_NOTE: Don't be on the redhat vpn when doing this, vagrant has a complicated network configuration and it will fail if you're on a vpn)._

_NOTE 2: You'll need to install this plugin after every 'vagrant destroy' too (just an FYI)._

`vagrant plugin install vagrant-vbguest`

## Vagrantfile
To get the lab's Vagrantfile cd to the dir you want to run this out of:

`git clone https://github.com/billwheatley/vagrant-tech-talk.git`

`cd vagrant-tech-talk`

# VM Config
## Virtual Machine Memory Settings
By default the VM will be configured for **4GB** of memory and **"4" CPUs**. It is recommended you commit 2-4 CPUs and 2-4 GBs, with the higher end preferable depending on your system limitations.

Edit Vagrantfile (cloned from git repo) based on your system specs. Look for the following line need to edit the values for 

`vb.cpus`

`vb.memory`

## The first 'vagrant up' and establishment of the lab baseline
This process will install all the packages needed for base line lab install.

**Capped Data Plan / Bandwidth Warning**: The following may download large amounts of data, plan on having a reliable high speed connection. Also understand what this means to any data limits/caps you may have on your Internet connection.

On Host:

`vagrant up --provider virtualbox`

Give it about 10 minutes (typically after the box downloads and a your guest additions are installed and the provisioning has started), then sit back and relax and let vagrant & puppet configure an environment for a change, this may take over an hour (or longer for slower internet connections) some process are more verbose then others so if you don't see console messages for awhile don't fear and kill the process, wait for your prompt to return.

## Post Vagrant Up

`vagrant reload`

If you get the gnome login prompt everything and no errors related to mounting went fine. Password is 

`vagrant`

# Linux Host System Update Notice Before Lab
Once you have an environment up and running, Kernel upgrades on the Host and sometimes the guest can be problematic, see troubleshooting for more help

# Troubleshooting 
## Fedora Host (or whatever distro) just upgraded my Kernel and now I can't 'vagrant up'
systemd distro: `sudo systemctl restart systemd-modules-load.service`

## "Vagrant up" produces a number of attempts to have the host connect to the guest via ssh (more then just a couple times)
Make sure sshd is running on the guest machine

Guest OS: `systemctrl start sshd.service`

Once Host Connects to guest (completing vagrant up)

Host OS: `vagrant provision`

## Linux Manual RPM Installation for VirtualBox 5.0 (if your adventurous)

You can use the direct RPMs to install vagrant/virtualbox. Make sure the package managed versions are uninstalled:

`sudo dnf remove vagrant virtualbox*`

Then install the rpms:

`sudo rpm -i http://download.virtualbox.org/virtualbox/5.0.0/VirtualBox-5.0-5.0.0_101573_fedora22-1.x86_64.rpm`

`sudo rpm -i https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.4_x86_64.rpm`