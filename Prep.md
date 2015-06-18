# Host Install
## VM BIOS Settings
Take note of this or print this section or on a different device pull up these instructions.  The goal here is to make sure Virtualization settings have been enabled in your BIOS, these are often required settings in order to run VM images. NOTE: Your BIOS settings may vary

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
### Fedora
_NOTE: Fedora 22 no longer uses yum instead uses dnf, make sure you run the command for your version of Fedora_

For Reference See: [http://www.if-not-true-then-false.com/2010/install-virtualbox-with-yum-on-fedora-centos-red-hat-rhel/](http://www.if-not-true-then-false.com/2010/install-virtualbox-with-yum-on-fedora-centos-red-hat-rhel/)

Run:

`cd /etc/yum.repos.d/`

`sudo wget http://download.virtualbox.org/virtualbox/rpm/fedora/virtualbox.repo`

F22: `dnf install binutils gcc make patch libgomp glibc-headers glibc-devel kernel-headers kernel-devel dkms`

<F22: `yum install binutils gcc make patch libgomp glibc-headers glibc-devel kernel-headers kernel-devel dkms`
`dnf install VirtualBox`

`usermod -a -G vboxusers yourUserName`

`systemctl -l status systemd-modules-load`

`wget http://download.virtualbox.org/virtualbox/4.3.28/Oracle_VM_VirtualBox_Extension_Pack-4.3.28-100309.vbox-extpack`

`sudo VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-4.3.28-100309.vbox-extpack`
## Vagrant
### Fedora 22
`dnf install vagrant`