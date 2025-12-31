# Bandit Level 16 → Level 17

## Level Goal
The credentials for the next level can be retrieved by submitting the current password to a service listening on one port between `31000` and `32000` on `localhost`.  
Only one of these services uses SSL/TLS and returns the next credentials.

## Command Used
```bash
nmap -p 31000-32000 localhost
cat /etc/bandit_pass/bandit16 | openssl s_client -connect localhost:31790 -quiet
## Password
REDACTED
