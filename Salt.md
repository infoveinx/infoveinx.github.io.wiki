# Windows Software Repository
Original documentation can be found at [https://docs.saltstack.com/en/latest/topics/windows/windows-package-manager.html](https://docs.saltstack.com/en/latest/topics/windows/windows-package-manager.html)

### Configure Saltmaster
**Populate the repository**
* salt-run winrepo.update_git_repos

**Sync repo to Windows minions**
* salt -G 'os:windows' pkg.refresh_db

**List available packages**
* salt winminion pkg.list_available firefox

**Install a package**
* salt winminion pkg.install firefox version=54.0.1 (_version parameter optional_)
