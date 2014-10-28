### Mac OS Lion (10.7.5) Fresh Install

1. Make sure it has internet connection. Start while holding down `Command` and `R`. Launch `Disk Utility`. Partition the disk.
2. Install the OS.
3. Software updates.
4. **Xcode Command Line Tools** for OS X Lion from the Developer center.
5. The latest **Oracle JDK**.
6. **Droid Sans**, **Droid Sans Mono** from Font Squirrel.
7. Configure **Terminal** to use the **Droid Sans Mono** font, anti-alias text.
8. **vim**. Create `~/.vimrc` and add the configuration (See [Basic Development Setup on Debian](Basic-Development-Setup-on-Debian)).

### Python3

1. Download and install `ActiveTcl 8.5.16`
2. Download and install Python 3
3. Note `pip3` comes with Python 3

### .bash_profile

Besides the lines added by Python and RVM, I also added the following:

* `source ~/.profile`
* `# Make sure /usr/local/bin is before /usr/bin`
* `PATH="/usr/local/bin:${PATH}"`

### Git

1. Skip this if you are on Mavericks (10.9.x).
2. Download and install the latest **git**. Currently only git installer 1.8.4.2 works on 10.7.5. Newer versions of Git gave me errors.
3. **GitX-dev**.

### Python 2.7

Download and install the latest Python. This require root privilege (thus the `sudo`s for `pip` and `virtualenv` below).

#### Pip

1. `pip3` comes with Python 3. Replace with `pip3` for the following commands
2. `curl -O https://bootstrap.pypa.io/get-pip.py`
3. `sudo python get-pip.py`
4. `rm get-pip.py`
5. pip usage
    1. `sudo pip install <pkg>`
    2. `sudo pip install -U <pkg>`
6. pip maintenance
    1. `sudo pip install -U pip`
    2. `sudo pip freeze`
    3. `sudo pip install -U <pkg>`

#### Virtualenv

1. `sudo pip3 install virtualenv`
2. In the directory `~/Applications`:
    1. `virtualenv <env-name>`
    2. `source <env>/bin/activate`
    3. Then can go anywhere and do work. When done, `deactivate`

#### Data Analysis Environment (`data-analysis`)

1. `pip3 install numpy`
2. `pip3 install scipy`
3. `pip3 install matplotlib`
4. `pip3 install ipython[all]`
5. `pip3 install pandas`
6. `pip3 install sympy`
7. `pip3 install nose`

#### AWS Environment (`aws-cli`)

1. `pip3 install awscli`
2. Create `~/.aws/config` and make sure only the user has the access. Add the following:

    ```
    [default]
    region=us-east-1
    aws_access_key_id=<your_aws_access_key_id>
    aws_secret_access_key=<your_aws_secret_access_key>
    
    [profile dev]
    region=us-west-2
    aws_access_key_id=<your_aws_access_key_id>
    aws_secret_access_key=<your_aws_secret_access_key>
    ```

### Ruby

1. **Homebrew** (needed by RVM) `ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"`
2. `\curl -sSL https://get.rvm.io | bash -s stable --ruby`
3. `gem update`
4. `gem install travis`
5. `gem install heroku`
