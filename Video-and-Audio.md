## Video

* NVIDIA

1. `sudo apt-get -t wheezy-backports install nvidia-kernel-dkms` installs 290 MB, 90 packages and rebuilds the kernel
2. During install, it prompts to reboot after the installation in order to disable nouveau
3. `sudo apt-get -t wheezy-backports install nvidia-xconfig` and `sudo nvidia-xconfig`
4. `sudo reboot`
5. After reboot and after desktop is installed, there should be `NVIDIA X Server Settings` under `Preferences`

## Audio

* ALSA

1. `sudo apt-get install alsa`
2. `cat /proc/asound/cards` lists 2 sound cards. The USB card is listed as the second one.
3. `sudo vi /etc/modprobe.d/alsa-base.conf` to change the order of the sound cards.
    1. Comment out `options snd-usb-audio index=-2`
    2. Add `options snd-hda-intel index=-2` at the end
    3. Save and reboot