### Python 2.7

#### Pip

1. `curl -O https://bootstrap.pypa.io/get-pip.py`
2. `sudo python get-pip.py`
3. `rm get-pip.py`
4. pip usage
    1. `sudo pip install <pkg>`
    2. `sudo pip install -U <pkg>`
5. pip maintenance
    1. `sudo pip install -U pip`
    2. `sudo pip freeze`
    3. `sudo pip install -U <pkg>`

#### Virtualenv

1. `sudo pip install virtualenv`
2. In the directory `~/Apps`:
    1. `virtualenv <env-name>`
    2. `source <env>/bin/activate`
    3. Then do go anywhere and do work. When done, `deactivate`

#### Data Analysis Environment

#### AWS Environment