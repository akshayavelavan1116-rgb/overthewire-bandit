# Bandit Level 32 → Level 33

## Level Goal
Escape the restricted shell and obtain the password for bandit33.

## Steps
```bash
ssh bandit33@bandit.labs.overthewire.org -p 2220
# Identify the restricted shell
echo $0
# Open a shell escape using sh or man
man man
# Inside man, type '!' to get a shell
!sh
cat /etc/bandit_pass/bandit33
## Password
REDACTED
