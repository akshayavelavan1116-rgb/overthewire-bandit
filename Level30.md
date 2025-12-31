# Bandit Level 30 → Level 31

## Level Goal
Clone the git repository and find the password stored in a git tag.

## Steps
```bash
mkdir /tmp/bandit30
cd /tmp/bandit30
git clone ssh://bandit30-git@bandit.labs.overthewire.org:2220/home/bandit30-git/repo
cd repo
git tag
git show secret
## Password
REDACTED
