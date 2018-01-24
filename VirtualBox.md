# Setup

## Ubuntu Desktop 16.04

1. Install the OS, downloading updates
2. Install Guest Additions
    - Latest and Greatest
        1. Make sure you have the latest version of VirtualBox
        2. `sudo apt-get update`
        3. `sudo apt-get upgrade`
        4. Click on the "Devices" menu
        5. Click Install Guest Additions CD Image
        6. Follow on-screen prompts
        7. Restart
    - Automated
        1. `sudo apt-get install update`
        2. `sudo apt-get install virtualbox-guest-dkms virtualbox-guest-utils virtualbox-guest-x11`
3. Modify Settings:
    - Machine => Settings => General => Advanced => Shared Clipboard
    - Machine => Settings => General => Advanced => Drag'n'Drop
    - View => Auto-Resize Guest Display (checked)
4. Install Git: `sudo apt-get install git`

## Ubuntu Server 16.04

1. Install the OS, downloading updates
2. Modify Settings:
    - Machine => Settings => General => Advanced => Shared Clipboard
    - View => Auto-Resize Guest Display (checked)
3. Install Git: `sudo apt-get install git`

Attempting to just use ssh into a headless instance:

Attempt 1:

- `sudo apt install openssh-server`
- edit `/etc/ssh/sshd_config`
    - `PermitRootLogin yes` allows for ssh so I can do the initial key setup. I could also use a USB drive if that gets too complicated.
- `sudo systemctl restart sshd.service` or `sudo service ssh restart`
- Forward port 22 (ssh port) of guest to client in VirtualBox.
- On the client: `ssh 127.0.0.1`
    - For some reason I keep on getting permission denied.

Attempt 2:

1. Add a second adapter to VM => Settings => Network => Adapter 2 with the following values:
    - Attached to: "Host-only Adapter"
    - Name: "VirtualBox Host-Only Ethernet Adapter"
2. `sudo apt install openssh-server`
3. If the last interface has no `inet` value
    1. `sudo vi /etc/network/interfaces`: add another set of configurations for it
    2. `sudo service networking restart`