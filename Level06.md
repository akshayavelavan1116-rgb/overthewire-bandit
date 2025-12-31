# Bandit Level 6 → Level 7

## Level Goal
The password for the next level is stored somewhere on the server with the following properties:
- Owned by user `bandit7`
- Owned by group `bandit6`
- Exactly 33 bytes in size

## Command Used
```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
## Password
REDACTED
