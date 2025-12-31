# Bandit Level 14 → Level 15

## Level Goal
The password for the next level can be retrieved by submitting the password of the current level to port 30000 on localhost.

## Steps
```bash
# Login to bandit14
ssh bandit14@bandit.labs.overthewire.org -p 2220

# Submit password to port 30000 using netcat
cat /etc/bandit_pass/bandit14 | nc localhost 30000
## Password
REDACTED

