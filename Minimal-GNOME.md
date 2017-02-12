### GNOME

If you want a typical yet basic desktop based on the very popular GNOME, install `gnome-core`,

`sudo apt-get install gnome-core`

If the above command gives you dependency errors, try the backports,

`sudo apt-get -t jessie-backports install gnome-core`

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