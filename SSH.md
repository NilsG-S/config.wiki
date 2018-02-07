# SSH Client Setup

## Adding Keys

- Checking for existing SSH keys: `ls -la ~/.ssh`
    - Look for pairs with one member that ends in `.pub`
- Generating an SSH key: `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`
    - Enter file name/path in `~/.ssh/`
    - Enter a passphrase
    - Note: `-C "your_email@example"` is only specified by GitHub
- Use whatever methodology the Git host specifies to supply the public key (file ending in `.pub`)

## SSH Config

```
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_rsa_github
  AddKeysToAgent yes
```

- `Host` indicates the nickname for the SSH host.
    - So you should be able to `ssh <nickname>` and hit the real URL
- `HostName` indicates the real URL for the host

Note: using nicknames for Git hosts often won't work, so it's better to use the real URL

## Bad Owner or Permissions Errors

If you're trying to use SSH and get errors talking about your config file, you may have to change the permissions on it.

1. Change permissions to be read/write for user **only**: `chmod 600 ~/.ssh/config`
2. If that doesn't fix it, change the file owner to the current user (don't sudo!): `chown $USER ~/.ssh/config`

# Using SSH

1. Start the SSH agent: `eval $(ssh-agent -s)`
2. Add the SSH identity (only necessary if the key isn't in `config`): `ssh-add ~/.ssh/<file_path>`
3. Enter the key passphrase when necessary

## Switching Git Repository from HTTPS to SSH

If Git is still asking for a username and password after you set up your ssh keys, you may need to switch the repository from HTTPS to SSH.

1. Check origin type: `git remote -v`
2. If necessary, change origin type: `git remote set-url origin git@github.com:name/repo`

# Useful Commands

- List identities in SSH agent: `ssh-add -l`
- Add ssh identity to remote server: `ssh-copy-id -i <file_path>.pub <user>@<host>`
    - Alternatively: `cat <file_path>.pub | ssh -p <ssh_port> <user>@<host> "mkdir -p ~/.ssh && cat >>  ~/.ssh/authorized_keys"`
- Using SSH to copy files: `scp <source> <destination>`
    - LOCAL to REMOTE while on LOCAL: `scp /path/to/file username@REMOTE:/path/to/destination`
    - LOCAL to REMOTE while on REMOTE: `scp username@LOCAL:/path/to/file /path/to/destination`
    - REMOTE to LOCAL while on LOCAL: `scp username@REMOTE:/path/to/file /path/to/destination`

# SSH Server Setup

## Server Config

- Edit server config: `sudo vi /etc/ssh/sshd_config`
    - Remember to restart the SSH server afterward: `sudo service ssh restart`

### Hardening

- Set `#PasswordAuthentication yes` to `PasswordAuthentication no` after adding an authorized key
