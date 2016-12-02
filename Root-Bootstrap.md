### The bootstrap script

Install git `sudo apt-get install git`

Clone this repository `https://github.com/neurite/debian-setup.git`

Run [the root-bootstrap.sh script](https://github.com/neurite/debian-setup/blob/master/root-bootstrap.sh) as root:

  ```bash
  sudo su -
  chmod +x root-bootstrap.sh
  ./root-bootstrap.sh
  ```

Machine will reboot at the end of the script.

### Notes

##### git (included in [root-bootstrap.sh](https://github.com/neurite/debian-setup/blob/master/root-bootstrap.sh))

Git credential helper based on gnome keyring (note this applies to both LXDE and GNOME):

1. `sudo apt-get install libgnome-keyring-dev`
2. `cd /usr/share/doc/git/contrib/credential/gnome-keyring/`
3. `sudo make`
4. `git config --global credential.helper /usr/share/doc/git/contrib/credential/gnome-keyring/git-credential-gnome-keyring`
