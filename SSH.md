# SSH Setup

## Adding Keys

- Checking for existing SSH keys: `ls -la ~/.ssh`
    - Look for pairs with one member that ends in `.pub`
- Generating an SSH key: `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`
    - Enter file name/path in `~/.ssh/`
    - Enter a passphrase
- Use whatever methodology the Git host specifies to supply the public key (file ending in `.pub`)

## SSH Config

```
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_rsa_github
  AddKeysToAgent yes
```

# Using SSH

1. Start the SSH agent: `eval $(ssh-agent -s)`
2. Add the SSH identity (only necessary if the key isn't in `config`): `ssh-add ~/.ssh/<file_path>`
3. Start using git and enter the key passphrase when necessary