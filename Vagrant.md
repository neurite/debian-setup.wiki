## VirtualBox

## Ruby

1. `\curl -sSL https://get.rvm.io | sudo bash -s stable --ruby`.
2. For LXTerminal, add `source /etc/profile` to `~/.bashrc`, if not already.

## Vagrant

`sudo apt-get install nfs-kernel-server nfs-common`

`sudo dpkg -i path/to/the/vagrant/deb/file`

* Download the Debian package from the Vagrant website.
* `sudo dpkg -i path/to/the/vagrant/deb/file`. Note the same command also upgrades the vagrant package.
* If using NFS to share folders between host and client, the host needs to have the NFS server runing. Install the NFS server, `sudo apt-get install nfs-kernel-server nfs-common`.