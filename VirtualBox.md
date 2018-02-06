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

1. Go to: VirtualBox => File => Host Network Manager
    - Remove DHCP from the network
2. Create a virtual machine
    - Make sure to use fixed size virtual drives (it's faster)
3. Add a second adapter to VM => Settings => Network => Adapter 2 with the following values:
    - Attached to: "Host-only Adapter"
    - Name: "VirtualBox Host-Only Ethernet Adapter"
4. Install the OS, downloading updates (`apt update, upgrade`)
5. `sudo apt install openssh-server`
6. `sudo vi /etc/network/interfaces` and add the following:

```
auto enp0s8
iface enp0s8 inet static
address 192.168.56.101
netmask 255.255.255.0
network 192.168.56.1
```

Where `192.168.56.1` is the IP configured in Host Network Manager, `192.168.56.101` is the desired VM address (first three parts are the same as `network`), and `netmask` is as configured in Host Network Manager.

`enp08s8` refers to the host only network. The name can by identified by running `ip addr` and looking for the item with no IP.

7. `sudo service networking restart`
8. Add SSH hardening (see SSH wiki entry)
9. Install Git: `sudo apt-get install git`
10. Clone the configuration repository `https://github.com/NilsG-S/config.git`
11. Run `sudo ./config/scripts/vim.sh`
12. Do any additional configuration for Vim

I need to:

- Talk about setting up GitHub SSH
- Drop out of root user during certain parts of the setup script (sudoing all the time prevents stuff from being accessible)
- Remove existing Vim install before adding a new one
- Compute a checksum for Vim 8 and target a specific version of the repository
- Have the script copy vim configs as well
