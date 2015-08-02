# Host Install
## VM BIOS Settings
Take note of this or print this section or on a different device pull up these instructions.  The goal here is to make sure Virtualization settings have been enabled in your BIOS, these are often required settings in order to run VM images on your host. 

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

## Virtual Box
Install Virtual Box

_NOTE: if you are installing on RHEL <= 6.X the systemd command will not work in the Fedora section, you will need to uses an init script instead, see the link below for more details_

### Non-Linux OS'es
_NOTE: this was tested and the following instructions are for VirtualBox 4.3.x, VirtualBox 5.0.x is brand new and it is possible to complete the lab but you you are on your own for troubleshooting issues_

[Download Virtualbox](https://www.virtualbox.org/wiki/Downloads)


### Fedora 22 Specific Instructions
_NOTE: Fedora 22 no longer uses **yum**, instead it uses a **yum** fork called **dnf**, you can substitute **yum** for **dnf** in most cases if you are using an older version of Fedora_

Run:

`cd /etc/yum.repos.d/`

`sudo wget http://download.virtualbox.org/virtualbox/rpm/fedora/virtualbox.repo`

'sudo dnf clean all`

`sudo dnf upgrade`

_If you get a kernel upgrade reboot your machine_

`sudo dnf install binutils gcc make patch libgomp glibc-headers glibc-devel kernel-headers kernel-devel dkms ruby-devel`

`sudo dnf install VirtualBox`

`sudo usermod -a -G vboxusers yourUserName`

`sudo systemctl -l status systemd-modules-load`

### Non Fedora 22 RHEL based distro instructions
All other RHEL Distos go [here](http://www.if-not-true-then-false.com/2010/install-virtualbox-with-yum-on-fedora-centos-red-hat-rhel/) for **VirtualBox** installation

## Vagrant
Install Vagrant
### Fedora
`sudo dnf install vagrant`

`wget http://download.virtualbox.org/virtualbox/4.3.28/Oracle_VM_VirtualBox_Extension_Pack-4.3.28-100309.vbox-extpack`

`sudo VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-4.3.28-100309.vbox-extpack`

### OSX/Windows
Install vagrant and Virtualbox here:

http://www.vagrantup.com/downloads.html

https://www.virtualbox.org/wiki/Downloads

### Vagrantfile
After installing vagrant, install the the vagrant vbguest plugin (don't be on the redhat vpn when doing this, vagrant has a complicated network configuration and it will fail if you're on a vpn). You'll need to install this plugin after every 'vagrant destroy' too.

`vagrant plugin install vagrant-vbguest`

In the dir you want to run out of 

`git clone https://github.com/billwheatley/vagrant-tech-talk.git`

`cd vagrant-tech-talk`

Look at Vagrantfile. You may need to edit the values for 

`vb.cpus`

`vb.memory`

It is recommended you commit half or less of CPUs/RAM. Edit this file based on your system specs. 

This process will install all the packages needed for Gnome and can take up to an hour (but should be completely automated). 

`vagrant up --provider virtualbox`

After it completes run 

`vagrant reload`

If you get the gnome login prompt everything and no errors related to mounting went fine. Password is 

`vagrant`

# Troubleshooting 
## Fedora (or whatever distro) just upgraded my Kernel and now I can't 'vagrant up'
systemd distro: `systemctl restart systemd-modules-load.service`

## "Vagrant up" produces a number of attempts to have the host connect to the guest via ssh (more then just a couple times)
Make sure sshd is running on the guest machine

Guest OS: `systemctrl start sshd.service`

Once Host Connects to guest (completing vagrant up)

Host OS: `vagrant provision`

## Manual RPM Installation
You can use the direct RPMs to install vagrant/virtualbox. Make sure the package managed versions are uninstalled:

`sudo dnf remove vagrant virtualbox*`

Then install the rpms:

`sudo rpm -i http://download.virtualbox.org/virtualbox/5.0.0/VirtualBox-5.0-5.0.0_101573_fedora22-1.x86_64.rpm`

`sudo rpm -i https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.4_x86_64.rpm`