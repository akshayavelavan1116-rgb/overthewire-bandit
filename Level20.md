# Bandit Level 20 → Level 21

## Level Goal
A setuid binary in the home directory connects to `localhost` on a specified port.  
It reads one line of input and compares it with the password of the previous level (`bandit20`).  
If the password is correct, it returns the password for the next level (`bandit21`).

## Command Used
```bash
cat /etc/bandit_pass/bandit20 | nc -l 12345 &
./suconnect 12345
## Password
REDACTED
