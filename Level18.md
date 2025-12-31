# Bandit Level 18 → Level 19

## Level Goal
The password for the next level is stored in a file `readme` in the home directory.  
However, `.bashrc` has been modified to log you out immediately upon SSH login.

## Command Used
```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 'cat readme'
## Password
REDACTED
