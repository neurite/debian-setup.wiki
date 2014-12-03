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

Note this set up the global configuration for vim. To configure for the current user, edit `~/.vimrc`.

## curl

`sudo apt-get install curl`

## csvtool

`sudo apt-get install csvtool`

Handy command line tool for handling CSV files based on OCaml.

## git

`sudo apt-get -t wheezy-backports install git`

(or `sudo apt-get -t wheezy-backports upgrade git` if already installed)

Git Global configuration

    git config --global user.name 'your name here'
    git config --global user.email 'your_email@example.com'
    git config --global credential.helper 'cache --timeout=36000'
    git config --global core.editor vim
    git config --global merge.tool vimdiff

## The Workspace

1. Remember that we already have a partition mounted at `/workspace`.
2. Create a user directory in `/workspace`
    * `cd /workspace`
    * `sudo mkdir <usr>`
    * `sudo chown <usr>:<usr> <usr>/`
3. Link it in the home directory
    * `cd ~`
    * `ln -s /workspace/<usr>/ Workspace`
