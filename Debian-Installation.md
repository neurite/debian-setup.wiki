## Goals

1. Customize the installation to avoid an overbloated desktop environment
2. Have a lean, efficient system for software development
3. Optimize the performance for SSD
4. Set up a partition around hardware RAID

## Preparation

1. Download [the latest, stable image file](http://www.debian.org/CD/http-ftp/#stable). Only the first iso is needed for installation with internet connection.
  * Or, if you have a reliable internet connection, download the much smaller [network install image](https://www.debian.org/distrib/netinst).
  * **For newer hardware, especially new laptops, you may need the "testing" Debian** which currently is Jessie, the next major release after Wheezy. To download Jessie, check out [the Debian-Installer page](https://www.debian.org/devel/debian-installer/). Download the latest release candidate of Jessie.
2. Write the image to a USB drive
  1. Make sure the drive is **not** mounted. Run `lsblk` and make sure there is no mount point for the device.
  2. Otherwise, must `umount` the drive first. For example, `umount /media/usb0` where `/media/usb0` is the mount point of the USB drive.
  3. Write the image `dd if=/path/to/iso of=/dev/sdx bs=4096`. `/dev/sdx` is the USB drive where `x` can be any letter. **Double check you are writing to the correct drive**.
  4. If the USB drive needs to be restored for normal use after the installation, run `dd if=/dev/zero of=/dev/sdx bs=512 count=1` to zero out the first block.
  5. On Mac OS X, the command to list block devices is `diskutil list`, the mounted volumes are in `/Volumes`, and the command to unmount is `diskutil unmountDisk`. To eject, use `diskutil eject`.
3. Some of the non-free firmware may be needed during installation.
  * Debian has a [firmware wiki](https://wiki.debian.org/Firmware) with detailed instructions. Basically you can [download](http://cdimage.debian.org/cdimage/unofficial/non-free/firmware/) and unpack the firmware onto a removable media (USB drive).
  * Download [Chrome](https://www.google.com/chrome/browser/desktop/) and save the `deb` file onto the same USB drive that also has the firmware.

## Installation

0. On the motherboard setup, make sure **CSM (or BIOS legacy mode) is disabled in UEFI**. This is to guarantee it boots into the UEFI mode.
1. Boot to the USB disk. The screen should display "UEFI Installer" in the title; otherwise revisit the UEFI settings of the motherboard.
2. `Advanced options`, then move to `Expert Install`, but **do not hit Enter yet if you want to set up RAID**
  1. To recognize BIOS RAID, `TAB` (or type `E`) to edit `Expert Install`.
  2. Append `dmraid=true` to the end of the line `linux /install... -- `.
  3. `Ctrl+X` or `F10` to execute the modified command.
3. `Choose language`, set locale to `en_US.UTF-8`
4. `Configure the keyboard`: `American English`
5. `Detect and mount CD-ROM`. This should recognize the USB drive with the Debian iso as the CD-ROM
6. `Load installer components from CD`: Choose none
7. `Detect network hardware`
8. `Configure the network`. Auto-configure `yes` as we are using DHCP. Specify the host name. Leave the domain name empty
9. `Set up users and passwords`
  * `Enable shadow passwords`: `Yes`
  * `Allow login as root`: `No`
10. `Configure the clock`
  * `Set the clock using NTP`: `Yes`
11. `Detect disks`
12. `Partition disks`. Partitioning method: `Manual`
  1. Select the disk to partition. **Note that, if you have set up RAID in the BIOS and have correctly edited the command `Expert Install`, the RAID should appear here as a single disk.**
  2. Partition table type: **gpt**.
  3. Select the free space to set up the following partitions.
    * `sda` (SSD, based on a 256 GB drive)
      1. Mount point: [none]
        * Type: EFI
        * Size: 256 MB
        * Bootable flag: on
      2. Mount point: `/`
        * Type: ext4
        * Size: 100 GB
        * Mount options:
          * Wheezy: `noatime`
          * Jessie: `discard`, `relatime`
      3. Mount point: `/usr/local`
        * Type: ext4
        * Size: 16 GB
        * Mount options:
          * Wheezy: `noatime`, `nodev`
          * Jessie: `discard`, `relatime`, `nodev`
      4. Mount point: `/opt`
        * Type: ext4
        * Size: 16 GB
        * Mount options:
          * Wheezy: `noatime`, `nodev`
          * Jessie: `discard`, `relatime`, `nodev`
      5. Mount point: `/home`
        * Type: ext4
        * Size: 100 GB
        * Mount options:
          * Wheezy: `noatime`, `nodev`, `nosuid`
          * Jessie: `discard`, `relatime`, `nodev`, `nosuid`
    * `sdb` (HDD, bashed on a 1 TB spinning drive)
      1. Mount point: [none]
        * Type: swap
        * Size: 64 GB
      2. Mount point: `/var`
        * Type: ext4
        * Size: 128 GB
        * Mount options:
          * Wheezy: `nodev`, `nosuid`
          * Jessie: `relatime`, `nodev`, `nosuid`
      3. Mount point: `/tmp`
        * Type: ext4
        * Size: 128 GB
        * Mount options:
          * Wheezy: `nodev`, `nosuid`, `noexec`
          * Jessie: `relatime`, `nodev`, `nosuid`, `noexec`
      4. Mount point: `/backup`
        * Type: ext4
        * Size: 512 GB
        * Mount options:
          * Wheezy: `nodev`, `nosuid`, `noexec`
          * Jessie: `relatime`, `nodev`, `nosuid`, `noexec`
    * `RAID10` (RAID)
      1. Mount point: `/samba`
        * Type: ext4
        * Size: 4 TB
        * Mount options: `relative`, `nodev`, `nosuid`, `noexec`
        * Typical use: `largefile`
  4. Note that the SSD drive needs to be further tuned after the installation (See Post-Installation)
  5. Install over existing partitions
    * If we are installing over an existing system, it will show the existing partition as `do not use`.
    * Change `do not use` to the correct file system (e.g. `ext4`), an option will show up `Format the partition`.
    * You can choose to either `format it` or `no, keep existing data` depending on the planned use of the partition.
    * Even if we keep the existing data, we still need to set the mount point and mount options (see the above table).
    * The exception is the swap partition. It is already marked as `F` (format it) and nothing needs to be done for it.
13. `Install the base system`
  * kernel: `linux-image-amd-64` (this installs the same version but free to upgrade to newer kernel versions)
  * initrd (initial ram disk): targeted drivers
14. `Configure the package manager`
  * User network mirror: Yes
  * Protocol: http
  * Country: US
  * Mirror: (choose the closest, e.g. `debian.mirror.frontiernet.net`)
  * Use non-free software: Yes (which implies also using contrib software and can skip the next one)
  * Use contrib software: Yes
  * Services to use: `security updates` and `release updates`
15. `Select and install software`
  * Package usage survey: No
  * Should man and mandb be installed 'setuid man': No
  * Choose only `standard system utilities`, which includes bzip2, dpkg, perl, python, openssl, etc.
  * If you want to install a minimal desktop, make sure do not select any desktop environment. We will install a [[Minimal LXDE]] at a later stage.
16. `Install the GRUB boot loader`
  * Install the GRUB boot loader to master boot record: Yes
17. Finish and reboot
  * Set the system clock to UTC: Yes
  * Remove the USB disk and reboot

## Post-Installation

1. Tune SSD
  * Mount flags
    1. `sudo vi /etc/fstab`
    2. Add `noatime` (to reduce writes) and `discard` (to enable TRIM) to the SSD partitions including the EFIBoot partition
  * I/O scheduler
    1. `cat /sys/block/sda/queue/scheduler` should show `CFQ` as the scheduler
    2. `sudo vi /etc/rc.local` and add this line `echo noop > /sys/block/sda/queue/scheduler`
  * swappiness (only if we are swapping on the SSD; even better set up the swap on a spinning disk)
    1. `cat /proc/sys/vm/swappiness` should show the default value of 60
    2. `cat /proc/sys/vm/vfs_cache_pressure` should show the default value of 100
    3. Edit `/etc/sysctl.conf` and set `vm.swappiness=30` and `vm.vfs_cache_pressure=50`
  * Reboot and verify the changes
2. Package sources `sudo vi /etc/apt/sources.list`
    1. Since we are not using iso images any more for updates, comment out the line that starts with `deb cdrom:[Debian GNU/Linux 7.0.0 _Wheezy_ ...`.
    2. Replace every 'ftp.us.debian.org' with the closest mirror (mine is `debian.mirror.frontiernet.net`).
    3. Note `deb http://security.debian.org/ wheezy/updates main contrib non-free` is for security updates. Keep it there.
    4. Add backports `deb http://debian.mirror.frontiernet.net/debian/ wheezy-backports main contrib non-free`. For many of the packages we explicitly install, we will want newer versions.
3. Upgrade kernel via backports
    1. `sudo apt-get -t wheezy-backports update`.
    2. `sudo apt-get -t wheezy-backports dist-upgrade`. Note this command should upgrade a package `linux-image-(blah, blah)-amd64` which is the kernel.
4. Time to run our first [maintenance](Debian-Maintenance).

## Partitioning Notes

1. Useful information online
  * http://content.hccfl.edu/pollock/aunix1/partitioning.htm
  * https://wiki.archlinux.org/index.php/Partitioning
  * http://docs.fedoraproject.org/en-US/Fedora/18/html/Installation_Guide/s2-diskpartrecommend-x86.html
  * http://www.cyberciti.biz/tips/the-importance-of-linux-partitions.html
  * http://www.skorks.com/2009/08/partitioning-your-hard-drive-during-a-linux-install/
2. What should NOT be on separate partitions
  * The root `/` has `/bin`, `/etc`, `/lib` and they should be kept on the same partition.
  * Also avoid mounting `/usr` on a separate partition. Nowadays, the `/usr` directory has most of the system installed binaries, kernel source tree (e.g. Arch Build Tree), documentations.
3. Recommended partitions
  * `/usr/local` installs packages, built by the user (via `make install`), outside the system's package manager.
  * `/opt` installs self-contained packages.
  * `/var` package cache (note that packages need to be executed from here, so do not set the `no exec` flag), spool (for mail, printing), logs.
4. Useful commands
  * `fdisk -l` or `gdisk -l` to list partitions.
  * `mkfs` to build a Linux file system on a hard disk partition.
  * `lsblk` to list block devices. It reads the `sysfs` file to gather the information.
  * `less /etc/fstab` to view the file system tabs.

## SSD Notes

1. https://wiki.archlinux.org/index.php/Solid_State_Drives
2. http://apcmag.com/how-to-maximise-ssd-performance-with-linux.htm