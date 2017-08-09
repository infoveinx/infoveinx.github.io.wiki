# Python3
## Virtual Environments
### Standard method
Ubuntu 17.04

1. sudo apt-get install python3-venv
2. mkdir ~/Envs
3. python3 -m venv ~/Envs/your_environment
4. source ~/Envs/your_environment/bin/activate

### Virtualenvwrapper method
Ubuntu 17.04

1. sudo apt-get install python3-pip
2. sudo -H pip3 install virtualenvwrapper
3. Add the following to ~/.bashrc and save
```
VIRTUALENVWRAPPER_PYTHON='/usr/bin/python3'
WORKON_HOME=$HOME/Envs
source /usr/local/bin/virtualenvwrapper.sh
```
4. source ~/.bashrc

**Create environment**
```
mkvirtualenv virtualenv_name
```
**Activate virtualenv** Tab completion works for this
```
workon virtualenv_name
```
Exit environment uses standard **deactivate** command.

### Pip Configuration
Ubuntu 17.04

**Change pip list to columns (as of python 3.5.3)**
1. Edit ~/Envs/your_environment/pip.conf
2. Add the following and save
```
[list]
format=columns
```