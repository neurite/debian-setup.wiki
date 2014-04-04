## Prerequisites

### DKMS

DKMS is recommended for VirtualBox. "Ubuntu/Debian users might want to install the dkms package to ensure that the VirtualBox host kernel modules (vboxdrv, vboxnetflt and vboxnetadp) are properly updated if the linux kernel version changes during the next apt-get upgrade." It should have already been installed (also needed for installing the NVIDIA drivers).

### Evince

Basically needs to install a PDF viewer as required by VirtualBox. By default, installing VirtualBox will pull in Zathura, which is not as stable as Evince. Run `sudo apt-get install evince` to install Evince. Another light-weight option is `xpdf`, which installs the same number of new packages as Evince.

## VirtualBox Installation

Note the Debian VirtualBox package is not so up-to-date. We will install VirtualBox from an alternative source.

1. Download the Oracle public key for apt-secure and install the key `sudo apt-key add oracle_vbox.asc`. The key file can be removed after being added to apt.
2. Add a new file `virtbox.list` to `/etc/apt/sources.list.d/`.
3. Add this line `deb http://download.virtualbox.org/virtualbox/debian wheezy contrib` to the `virtbox.list` file.
4. Update with the Oracle VirtualBox packages `sudo apt-get update`.
5. Install VirtualBox `sudo apt-get install virtualbox-4.3`.
6. Fix the `vboxusers` user group for accessing USB devices. Note that installing VirtualBox will add the user group `vboxusers`. The documentation says, "VirtualBox accesses USB devices through special files in the file system. When VirtualBox is installed, these are made available to all users in the `vboxusers` system group. In order to be able to access USB from guest systems, make sure that you are a member of this group."
    1. To view the list of groups `groups <user>` (or `id <user>`)
    2. If not in the group, add to the group `sudo gpasswd -a <user> vboxusers` (or `sudo usermod -a -G vboxusers <user>`)
7. Customize VirtualBox
    1. `mkdir ~/VirtualBoxVMs`
    2. Start VirtualBox. File -> Preferences -> General. Set the Default Machine Folder to `/home/eric/VirtualBoxVMs`.
8. Install guest additions (***THIS REQUIRES A DESKTOP ENVIRONMENT***)
    1. On the guest, `sudo apt-get install dkms`
    2. On the host, find the guest-additions iso in `/var/lib/dpkg/info/virtualbox-4.3.list`
    3. From the guest's menu, mount `/usr/share/virtualbox/VBoxGuestAdditions.iso` as CD-ROM
        1. On the guest, `sudo mkdir /mnt/vbga`
        2. On the guest, `sudo mount /dev/cdrom /mnt/vbga`
    4. Run `sudo sh ./vbga/VBoxLinuxAdditions.run` on the guest to install the gust additions
    5. Then `sudo umount /mnt/vbga/`
    6. Power off the guest and remove the attached iso
    7. Power up the guest and should now be able to switch to seamless mode

## Typical Guest Systems

### Basic small/large-debian-7.3-x86_64-20140319

* small - 64-bit, 2 CPUs, 2 GB memory, 16 GB VMDK,  64 MB video memory
* large - 64-bit, 6 CPUs, 4 GB memory, 32 GB VMDK, 128 MB video memory
* Enable `PAE/NX`
* Choose `Intel PRO/1000 MT Server (82545EM)` as the simulated network adapter and attached to `NAT`
* separate /home partition
* user non-free software
* `sudo apt-get install dkms`
* `sudo apt-get install fonts-inconsolata`
* `sudo apt-get install fonts-droid`
* `sudo apt-get install upgrade-system`
* `sudo upgrade-system`
* `sudo apt-get install g++`
* `sudo apt-get install make`
* `sudo apt-get install checkinstall`
* `sudo apt-get install vim`
* `sudo vim /etc/vim/vimrc`
* `sudo apt-get install git`
* `sudo apt-get install openjdk-7-jdk`
* `sudo update-alternatives --config java` and make sure Java 7 is the default
* `sudo vim /etc/profile` and add the following lines
```
  export JAVA_HOME="/usr/lib/jvm/java-7-openjdk-amd64"
  PATH="$JAVA_HOME/bin:$PATH"
```
* `sudo apt-get install python-pip`
* `sudo pip install --upgrade pip`
* `sudo pip install --upgrade distribute`
* `sudo pip install --upgrade SOAPpy`
* `sudo pip install --upgrade chardet`
* `sudo pip install virtualenv`
* `mkdir ~/Workspace`
* `sudo upgrade-system`

### Octave

(To be written)