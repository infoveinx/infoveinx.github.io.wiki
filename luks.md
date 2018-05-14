# Linux Unified Key Setup (LUKS)
## Example USB Device
### Setup
1. Use fdisk or parted to create a primary partition on device. (**fdisk /dev/sdX** or **parted /dev/sdX**)
2. **cryptsetup luksFormat /dev/sdX1** (provide passphrase to use to encrypt and decrypt)
3. **cryptsetup luksOpen /dev/sdX1 extdrive** (enter passphrase)
4. Create filesystem, ie ext4.  **mkfs.ext4 /dev/mapper/extdrive**
5. **cryptsetup luksClose extdrive**
---

### Use Device
1. **cryptsetup luksOpen /dev/sdX1 extdrive** (enter passphrase)
2. **mount /dev/mapper/extdrive /mnt/extdrive**
3. **umount /mnt/extdrive**
4. **cryptsetup luksClose extdrive**
---

### Backup LUKS Header
Backup the header and store it somewhere safe.  This is important to do because the header can become corrupt, and you will not be able to unlock the device.

1. **cryptsetup luksHeaderBackup /dev/sdX1 --header-backup-file /root/backup_header**
---

### Restore Header
Do this step if ever your header becomes corrupt and you're unable to unlock device.
1. **cryptsetup luksHeaderRestore /dev/sdX1 --header-backup-file /root/backup_header**
