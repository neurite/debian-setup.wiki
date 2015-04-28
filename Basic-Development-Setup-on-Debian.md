## Additional Fonts

`sudo apt-get install fonts-droid fonts-inconsolata`

## gcc, g++, gfortran, make, check,

`sudo apt-get install gcc g++ gfortran make check`

* `gcc` The GNU C compiler.
* `g++` This is the GNU C++ compiler, a fairly portable optimizing compiler for C++.
* `gfortran` The GNU Fortran 95 compiler.
* `make` GNU Make.
* `check` Check features a simple interface for defining unit tests.

## libblas3, libblas-dev, liblapack3, liblapack-dev

`sudo apt-get install libblas3 libblas-dev liblapack3 liblapack-dev`

Linear algebra package needed by scipy.

## DKMS

`sudo apt-get install dkms`

From Ubuntu documentation, "This DKMS (Dynamic Kernel Module Support) package provides support for installing supplementary versions of kernel modules. The package compiles and installs into the kernel tree."

## vim

`sudo apt-get install vim`

Edit `/etc/vim/vimrc` and enable or add the following lines:

```bash
syntax on
set background=dark
filetype plugin indent on
set showcmd
set showmatch
set ignorecase
set smartcase
set incsearch
set autowrite
set hidden
set mouse=a
set number
set ruler
set tabstop=4
set shiftwidth=4
set expandtab
```

Note this set up the global configuration for vim. To configure for the current user, edit `~/.vimrc`.

## curl

`sudo apt-get install curl`

## csvtool

`sudo apt-get install csvtool`

Handy command line tool for handling CSV files based on OCaml.

## git

`sudo apt-get -t jessie-backports install git` or

`sudo apt-get -t jessie-backports upgrade git` if already installed

Git global configuration:

    git config --global user.name 'your name here'
    git config --global user.email 'your_email@example.com'
    git config --global core.editor vim
    git config --global merge.tool vimdiff

_Git credential helper based on gnome keyring_:

1. `sudo apt-get -t wheezy-backports install libgnome-keyring-dev`
2. `cd /usr/share/doc/git/contrib/credential/gnome-keyring/`
3. `sudo make`
4. `git config --global credential.helper /usr/share/doc/git/contrib/credential/gnome-keyring/git-credential-gnome-keyring`
5. `sudo mv /etc/pkcs11/modules/gnome-keyring-module /etc/pkcs11/modules/gnome-keyring.module` (see [bug](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=687953))

## Python

1. `sudo apt-get -t jessie-backports install python python3`
2. `sudo apt-get -t jessie-backports install python-pip python3-pip`. Note the command is to run pip is `pip` and `pip3`.
3. `sudo pip-3.2 install --upgrade pip` upgrades pip. The commands after the upgrade is `pip`, `pip3`, and `pip3.2`. They all point at the same pip program.  **Warning**: This would overwrite the pip for Python 2 if one is installed.  Alternatively leave to Debian to manage the pip packages.
4. `sudo pip list` lists the packages managed by pip. Upgrade them one by one.
5. `sudo pip install virtualenv`

## Ruby

`sudo apt-get -t jessie-backports install ruby`

## PostgreSQL

`sudo apt-get -t jessie-backports install postgresql-client`

Install and run the PostgreSQL server from a virtual machine via Docker or Vagrant.

## Next Step

Now it is time to install a desktop, either [[Minimal LXDE]] or [[Minimal GNOME]]. Even though both install the basic version of each, keep in mind that LXDE is much lighter than GNOME. Choose LXDE if you want a super lean desktop, you don't mind manually installing and setting up additional packages on top of LXDE (can be challenging), and you don't care much about the visual appeal. On the other hand, GNOME provides many of the packages such as pulse audio, a display manager, a wireless network manager, a PDF viewer right out of the box. You will find that most of them will be needed at some point and need to be installed anyways.