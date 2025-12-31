# Bandit Level 29 → Level 30

## Level Goal
Clone the git repository and find the password hidden in another branch.

## Steps
```bash
mkdir /tmp/bandit29
cd /tmp/bandit29
git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo
cd repo
git branch -a
git checkout dev
cat README
## Password
REDACTED
