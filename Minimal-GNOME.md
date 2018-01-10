### Important Note

This Wiki page is **deprecated** and will be removed. Please visit the Github page for [Minimal GNOME](https://neurite.github.io/debian-setup/docs/0501-gnome.html).

### GNOME

If you want a typical yet basic desktop based on the very popular GNOME, install `gnome-core`,

`sudo apt-get install gnome-core`

If the above command gives you dependency errors, try the backports,

`sudo apt-get -t jessie-backports install gnome-core`

Alternatively, also will install just the GNOME shell, pretty lean and mean,

`sudo apt-get install gdm3 xserver-xorg-legacy`

Note:

This is a pre-release of Debian Strech. Need to add xserver-xorg-legacy otherwise it will not work, might be related to [this bug]( https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=801749)


### Google Chrome

Open `Terminal` and use the command below to edit sources.list,

`sudo gedit /etc/apt/sources.list`

Append the text below to the list end,

`deb http://dl.google.com/linux/chrome/deb/ stable main`

Then use `wget` to download the public key,

`wget https://dl-ssl.google.com/linux/linux_signing_key.pub`

Install the public key,

`sudo apt-key add linux_signing_key.pub`

Now update local package and install chrome stable version,

`sudo apt-get update`

`sudo apt-get install google-chrome-stable`

### VPN

`sudo apt-get install network-manager-openvpn network-manager-openvpn-gnome`

Note installing `gnome-core` should have already installed network manager.

### Network Manager

To let Network Manager also manager wired connections, edit `/etc/NetworkManager/NetworkManager.conf`. Change to `true`:
```
[ifupdown]
managed=true
```

Wireless has no internet connection. Again edit `/etc/NetworkManager/NetworkManager.conf` and comment out the following like so:
```
# The primary network interface
# allow-hotplug eth0
# iface eth0 inet dhcp
```