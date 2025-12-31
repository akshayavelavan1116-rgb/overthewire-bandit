# Bandit Level 24 → Level 25

## Level Goal
A daemon is listening on port 30002.  
It returns the password for bandit25 if given:
- the password for bandit24
- the correct 4‑digit numeric pincode

The pincode must be brute‑forced (0000–9999).
You do NOT need to create a new connection each time.

## Command Used
```bash
for i in $(seq -w 0000 9999); do
  echo "BANDIT24_PASSWORD $i"
done | nc localhost 30002
## Password
REDACTED
