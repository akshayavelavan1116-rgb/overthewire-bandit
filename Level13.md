# Bandit Level 13 → Level 14

## Level Goal
The password for the next level is stored in `/etc/bandit_pass/bandit14` and can only be read by user `bandit14`.  
Instead of a password, a private SSH key is provided to log into the next level.

## Command Used
```bash
ls
cat sshkey.private
chmod 600 sshkey.private
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
## Password
REDACTED
