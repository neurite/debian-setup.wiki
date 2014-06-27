## Additional Fonts

1. `sudo apt-get install fonts-inconsolata`
2. `sudo apt-get install fonts-droid`

## gcc, g++, gfortran, make, check,

1. `sudo apt-get install gcc`. The GNU C compiler.
2. `sudo apt-get install g++`. This is the GNU C++ compiler, a fairly portable optimizing compiler for C++.
3. `sudo apt-get install gfortran`. The GNU Fortran 95 compiler.
4. `sudo apt-get install make`. GNU Make.
5. `sudo apt-get install check`. Check features a simple interface for defining unit tests.

## DKMS

1. From Ubuntu documentation, "This DKMS (Dynamic Kernel Module Support) package provides support for installing supplementary versions of kernel modules. The package compiles and installs into the kernel tree."
2. `sudo apt-get install dkms`.

## vim

1. `sudo apt-get install vim`
2. Edit `/etc/vim/vimrc` and enable or add the following lines:

    ```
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
    ```

3. Note this set up the global configuration for vim. To configure for the current user, edit `~/.vimrc`.

## curl

1. `sudo apt-get install curl`

## csvtool

1. `sudo apt-get install csvtool`. Handy command line tool for handling CSV files based on OCaml.

## gnome-keyring (needed by git)

1. Edit files `/etc/xdg/autostart/gnome-keyring-*.desktop`
2. Edit `OnlyShowIn=GNOME;Unity;` append `LXDE`
3. `sudo reboot` and make sure the daemon runs `ps aux | grep keyring` 

## git

1. `sudo apt-get -t wheezy-backports install git`
2. `git config --global user.name 'Your Name Here'`
3. `git config --global user.email 'your_email@example.com'`
4. `git config --global credential.helper 'cache --timeout=36000'`
5. `git config --global core.editor vim`
6. `git config --global merge.tool vimdiff`

## The Workspace

1. Remember that we already have a partition mounted at `/workspace`.
2. Create a user directory in `/workspace`
    * `cd /workspace`
    * `sudo mkdir <usr>`
    * `sudo chown <usr>:<usr> <usr>/`
3. Link it in the home directory
    * `cd ~`
    * `ln -s /workspace/<usr>/ Workspace`
