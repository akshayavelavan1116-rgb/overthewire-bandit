# Bandit Level 27 → Level 28

## Level Goal
Clone git repo and read password.

## Steps
```bash
mkdir /tmp/bandit27
cd /tmp/bandit27
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
cd repo
cat README
## Password
REDACTED
