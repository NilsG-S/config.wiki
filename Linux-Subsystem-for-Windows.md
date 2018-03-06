# Setup

1. Find "Turn Windows features on or off"
2. Check the button for "Windows Subsystem for Linux"
3. Click "OK"
4. Follow the instructions (including a restart)
5. Go to the Microsoft Store and install Ubuntu
6. Run "bash.exe" and follow the instructions (including user setup)
7. Setup GitHub SSH (as per the SSH wiki)
8. Setup Git email and name

## LXRunOffline

Once base WSL is setup:

1. Create a backup of the base WSL with: `sudo tar -cvpzf /mnt/c/software/wsl/sources/base.tar.gz --exclude=/mnt/c/ --one-file-system /`
2. Get LXRunOffline from: https://github.com/DDoSolitary/LxRunOffline
3. Put LXRunOffline on the path
4. Create new instances of the base image with: `lxrunoffline install -n <instance_name> -f <path_to_image> -d C:\software\wsl\<instance_name>`
5. Run an instance with: `lxrunoffline run -n <instance_name>`
6. Do further setup for individual instances, like Go

### Notes

- `lxrunoffline help` gets a list of commands
- `lxrunoffline <command> --help` gets options for a command
- You start off logged in as root, so you can log in to a user via: `login <username>`

# Useful Commands

- Copy contents of file to Windows clipboard: `cat <file_path> | clip.exe`
- Windows path to Ubuntu files: `C:\Users\WINDOWS_USERNAME\AppData\Local\Packages\CanonicalGroupLimited.UbuntuonWindows_79rhkp1fndgsc\LocalState\rootfs\home\LINUX_USERNAME`