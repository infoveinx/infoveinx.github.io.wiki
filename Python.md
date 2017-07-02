# Python3
## Virtual Environments
Ubuntu 17.04

1. sudo apt-get install python3-venv
2. mkdir ~/env
3. python3 -m venv ~/env/your_environment
4. source ~/env/your_environment/bin/activate

### Pip Configuration
Ubuntu 17.04

**Change pip list to columns (as of python 3.5.3)**
1. Edit ~/env/your_environment/pip.conf
2. Add the following and save
```
[list]
format=columns
```