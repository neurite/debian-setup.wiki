`sudo dpkg -i path/to/the/vagrant/deb/file`

`sudo apt-get install nfs-kernel-server nfs-common`

1. [Download](http://www.google.com/search?q=vagrant+download) the Debian package from the Vagrant website.
2. `sudo dpkg -i path/to/the/vagrant/deb/file`. Note **the same command also upgrades the vagrant package**.
3. If using NFS to share folders between host and client, the host needs to have the NFS server runing. Install the NFS server, `sudo apt-get install nfs-kernel-server nfs-common`.