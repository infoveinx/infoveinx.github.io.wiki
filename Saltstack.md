## Windows Software Repository
Written as of _v2016.11.5_.  There are around 240 packages in default repository as of July 2017.

Original documentation can be found at [https://docs.saltstack.com/en/latest/topics/windows/windows-package-manager.html](https://docs.saltstack.com/en/latest/topics/windows/windows-package-manager.html)

### Configure Saltmaster
**Configure repository directory location**

The default is **file_roots base**.  Typically this is **/srv/salt**.  Update the following entries in the **master config** with the base path if using a custom path. The salt winrepo fileserver defaults to **salt://win** and cannot be changed.
```
winrepo_dir_ng: '/srv/salt/win/repo-ng'
winrepo_dir: '/srv/salt/win/repo'
```

**Populate the repository**
* salt-run winrepo.update_git_repos

Previous command installation defaults to **/srv/salt/win**.  

### Use Package Repository

**Sync repo to Windows minions**
* salt -G 'os:windows' pkg.refresh_db

**List available packages**
* salt winminion pkg.list_available firefox

**Install a package**
* salt winminion pkg.install firefox version=54.0.1 (_version parameter optional_)

**Uninstall Windows software**
* salt winminion pkg.remove firefox
* salt winminion pkg.purge firefox

### Other
The list of packages that are managed by default can be found in state files in the path of the repository.  Salt versions **2015.8.0 and newer** use the **ng repo** by default.  Please refer to the official documentation for more details on how to create custom package definitions.