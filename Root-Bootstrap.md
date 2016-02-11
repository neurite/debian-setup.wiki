Run [the root-bootstrap.sh script](https://github.com/neurite/debian-setup/blob/master/root-bootstrap.sh) as root:

  ```bash
  sudo su -
  chmod +x root-bootstrap.sh
  ./root-bootstrap.sh
  ```

Machines will reboot at the end of the script.

##### git

Git credential helper based on gnome keyring (note this applies to both LXDE and GNOME):

1. `sudo apt-get install libgnome-keyring-dev`
2. `cd /usr/share/doc/git/contrib/credential/gnome-keyring/`
3. `sudo make`
4. `git config --global credential.helper /usr/share/doc/git/contrib/credential/gnome-keyring/git-credential-gnome-keyring`

##### python

Install only core Python packages at the OS level. The core Python packages include `python`, `python3`, `python-pip`, `python3-pip`, and `virtualenv`.

Python environments, such as the SciPy stack, will be set up locally via `virtualenv`.

Do not run `pip` directly. Run `pip` only in virtual environments.

Certain dependencies, such as `libblas3`, `libblas-dev`, `liblapack3`, `liblapack-dev` needed by the SciPy virtual environment, need to be installed explicitly.