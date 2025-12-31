# Bandit Level 11 → Level 12

## Level Goal
The password for the next level is stored in the file `data.txt`, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions (ROT13).

## Command Used
```bash
tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt
## Password
REDACTED
