## Video

* NVIDIA

1. `sudo apt-get -t wheezy-backports install nvidia-kernel-dkms` installs 290 MB, 90 packages and rebuilds the kernel
2. During install, it prompts to reboot (in order to disable nouveau) after the installation
3. Create the configuration file `/etc/X11/xorg.conf.d/20-nvidia.conf`

    ```
    Section "Device"
        Identifier "NVS 300"
        Driver "nvidia"
    EndSection
    ```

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