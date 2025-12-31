# Bandit Level 31 → Level 32

## Level Goal
Clone the git repository and find the password for the next level.

## Steps
```bash
mkdir /tmp/bandit31
cd /tmp/bandit31
git clone ssh://bandit31-git@bandit.labs.overthewire.org:2220/home/bandit31-git/repo
cd repo
ls
cat README
echo "May I come in?" > key.txt
git add key.txt
git commit -m "add key"
git push
## Password
REDACTED
