# Bandit Level 25 → Level 26

## Level Goal
Shell is a pager (`more`). Break out to bash to get next password.

## Steps
```bash
ssh bandit26@bandit.labs.overthewire.org -p 2220
# At --More-- prompt press 'v' to open vi
# In vi:
:set shell=/bin/bash
:shell
cat /etc/bandit_pass/bandit26
## Password
REDACTED

