# Python3
## Virtual Environments
Ubuntu 17.04

1. sudo apt-get install python3-venv
2. mkdir ~/Envs
3. python3 -m venv ~/Envs/your_environment
4. source ~/Envs/your_environment/bin/activate

### Pip Configuration
Ubuntu 17.04

**Change pip list to columns (as of python 3.5.3)**
1. Edit ~/Envs/your_environment/pip.conf
2. Add the following and save
```
[list]
format=columns
```