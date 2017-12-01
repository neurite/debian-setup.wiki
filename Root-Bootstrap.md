### Prerequisites

Make sure you have edited `/etc/apt/sources.list` to comment out the CD-ROM source.

### The bootstrap script

Install git

  ```bash
  sudo apt-get install git
  ```

Clone this repository

  ```bash
  mkdir -p ~/Workspace
  cd ~/Workspace
  git clone https://github.com/neurite/debian-setup.git
  ```

Run [the root-bootstrap.sh script](https://github.com/neurite/debian-setup/blob/master/root-bootstrap.sh) as root:

  ```bash
  cd ~/Workspace/debian-setup
  chmod +x root-bootstrap.sh
  sudo su
  ./root-bootstrap.sh
  ```

Machine will reboot at the end of the script.

### Notes

##### git (included in [root-bootstrap.sh](https://github.com/neurite/debian-setup/blob/master/root-bootstrap.sh))

If run git without a desktop, for example via ssh, can set the git credential helper to store:

`git config --global credential.helper store`

It will store your passwords unencrypted on disk, default at `~/.git-credentials`, protected only by filesystem permissions. Better use an access token instead of your git password.

If you plan to use a desktop, git credential helper based on gnome keyring (note this applies to both LXDE and GNOME).

1. `sudo apt-get install libgnome-keyring-dev`
2. `cd /usr/share/doc/git/contrib/credential/gnome-keyring/`
3. `sudo make`
4. `git config --global credential.helper /usr/share/doc/git/contrib/credential/gnome-keyring/git-credential-gnome-keyring`

Don't forget to customize your git:

* `git config --global user.name '<your.name>'`
* `git config --global user.email '<your.email>'`
* `git config --global core.editor 'vim'`

Finally remember that, if you set up personal access tokens (recommended) for your GitHub account, use them instead of passwords.
