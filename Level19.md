# Bandit Level 19 → Level 20

## Level Goal
To gain access to the next level, a setuid binary in the home directory must be used.  
After using it correctly, the password can be found in `/etc/bandit_pass`.

## Command Used
```bash
ls
./bandit20-do cat /etc/bandit_pass/bandit20
## Password
REDACTED
