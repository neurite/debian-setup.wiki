## VirtualBox

## Ruby

1. `\curl -sSL https://get.rvm.io | sudo bash -s stable --ruby`.
2. For LXTerminal, add `source /etc/profile` to `~/.bashrc`, if not already.

## Vagrant

`sudo apt-get install nfs-kernel-server nfs-common`

`sudo dpkg -i Packages/vagrant_1.6.3_x86_64.deb`

* Download the Debian package from the Vagrant website.
* `sudo dpkg -i Packages/vagrant_1.6.3_x86_64.deb`. Note the same command also upgrades the vagrant package.
* If using NFS to share folders between host and client, the host needs to have the NFS server runing. Install the NFS server, `sudo apt-get install nfs-kernel-server nfs-common`.