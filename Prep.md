# Host Install
## Virtual Box
Install Virtual Box
### Fedora 22
_NOTE: Fedora 22 no longer uses yum, these instructions will not work with older Fedora Hosts_

For Reference See: [http://www.if-not-true-then-false.com/2010/install-virtualbox-with-yum-on-fedora-centos-red-hat-rhel/](http://www.if-not-true-then-false.com/2010/install-virtualbox-with-yum-on-fedora-centos-red-hat-rhel/)

Run:

`cd /etc/yum.repos.d/`

`sudo wget http://download.virtualbox.org/virtualbox/rpm/fedora/virtualbox.repo`

`dnf install binutils gcc make patch libgomp glibc-headers glibc-devel kernel-headers kernel-devel dkms`

`dnf install VirtualBox`

`usermod -a -G vboxusers yourUserName`

`systemctl -l status systemd-modules-load`

`wget http://download.virtualbox.org/virtualbox/4.3.28/Oracle_VM_VirtualBox_Extension_Pack-4.3.28-100309.vbox-extpack`

`sudo VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-4.3.28-100309.vbox-extpack`
## Vagrant
### Fedora 22
`dnf install vagrant`