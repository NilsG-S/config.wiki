# Useful Commands

- Find disk usage: `df -h`
- Shutdown: `sudo shutdown -h now`
- Check status of service: `service <service_name> status`
- Restart service: `sudo service <service_name> restart`
- Get information about network interfaces: `ip addr`
- The `-e` option for `echo` allows `\n` to be used
- Change users with the `su` command
    - Drop out of root by using `su <username>`
- Using singlequotes with `echo` prevents expansion of system variables
- Find text in files: `grep -E <pattern to find> <files>`
- Find files in directory: `find <target directory> -type f -not -path <file pattern to ignore> -a -not -path <file pattern to ignore>`
    - Ex: `find . -type f -not -path './.git/*' -a -not -path './*.swp'`
    - Find pattern in files: `find . -type f -not -path './.git/*' -a -not -path './*.swp' | xargs grep -nE 'message|temp'`
- Login to a specific user via: `login <username>`
- List available versions of package: `apt-cache madison <package name>`