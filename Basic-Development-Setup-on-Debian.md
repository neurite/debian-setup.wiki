## Additional Fonts

`sudo apt-get install fonts-droid fonts-inconsolata`

## gcc, g++, gfortran, make, check,

`sudo apt-get install gcc g++ gfortran make check`

* `gcc` The GNU C compiler.
* `g++` This is the GNU C++ compiler, a fairly portable optimizing compiler for C++.
* `gfortran` The GNU Fortran 95 compiler.
* `make` GNU Make.
* `check` Check features a simple interface for defining unit tests.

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

Git credential helper based on gnome keyring (note this applies to both LXDE and GNOME):

1. `sudo apt-get -t wheezy-backports install libgnome-keyring-dev`
2. `cd /usr/share/doc/git/contrib/credential/gnome-keyring/`
3. `sudo make`
4. `git config --global credential.helper /usr/share/doc/git/contrib/credential/gnome-keyring/git-credential-gnome-keyring`

## Python

1. Python dependencies (required by certain Python packages)

    ```bash
    
    # Python header files
    sudo apt-get install python-dev python3-dev
    
    # Linear algebra package needed by scipy
    sudo apt-get install libblas3 libblas-dev liblapack3 liblapack-dev
    
    # FreeType libraries needed by matplotlib
    sudo apt-get install libfreetype6 libfreetype6-dev

    # Dependencies needed by cryptography
    sudo apt-get install libffi-dev libssl-dev
    ```

2. `sudo apt-get -t jessie-backports install python python3`

3. Optionally `sudo apt-get -t jessie-backports install python-pip python3-pip` which installs different pip binaries for Python 2 and Python 3 respectively.  The commands to run pip are `pip` and `pip3` correspondingly.  Warning `pip` installs and upgrades Python packages including itself.  However, using `pip` directly in Debian can easily lead to a mess.  Instead **we let Debian manage Python at the parent OS level and use `pip` only in virtual environments.**  Commonly used `pip` commands:
    * `sudo pip list`
    * `sudo pip install <pkg>`
    * `sudo pip install --upgrade <pkg>`

4. `sudo apt-get -t jessie-backports install virtualenv`.  This installs `virtualenv` that is based on Python 3. Use it to create Python virtual environments that either Python 2 or Python 3.  Note the default is Python 3.
    * For example, `virtualenv --python=python3 data-analysis` would create a virtual environment for doing data analysis. Note that we should not `sudo` it.
    * `source data-analysis/bin/activate` would activate the virtual environment.
    * `pip` can then be used to install packages within this virtual environment. In this virtual environment, both `pip` and `pip3` points to the same binary which is Python 3 based. This is because, when we created this virtual environment, we specifically asked for Python 3.
        * `pip install --upgrade pip`
        * `pip list` and then upgrade each and every package
        * `pip install numpy`
        * `pip install scipy`
        * `pip install matplotlib`
        * `pip install ipython[all]`
        * `pip install pandas`
        * `pip install sympy`
    * When done, `deactivate` to exit the virtual environment.

## Ruby

`sudo apt-get -t jessie-backports install ruby ruby-dev`

## PostgreSQL

`sudo apt-get -t jessie-backports install postgresql-client`

Install and run the PostgreSQL server from a virtual machine via Docker or Vagrant.

## Next Step

Now it is time to install a desktop, either [[Minimal LXDE]] or [[Minimal GNOME]]. Even though both install the basic version of each, keep in mind that LXDE is much lighter than GNOME. Choose LXDE if you want a super lean desktop, you don't mind manually installing and setting up additional packages on top of LXDE (can be challenging), and you don't care much about the visual appeal. On the other hand, GNOME provides many of the packages such as pulse audio, a display manager, a wireless network manager, a PDF viewer right out of the box. You will find that most of them will be needed at some point and need to be installed anyways.