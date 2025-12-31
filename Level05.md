# Bandit Level 5 → Level 6

## Level Goal
The password for the next level is stored in a file somewhere under the `inhere` directory with the following properties:
- Human-readable  
- Exactly 1033 bytes in size  
- Not executable  

## Command Used
```bash
cd inhere
find . -type f -size 1033c ! -executable
cat ./maybehere07/.file2
## Password
REDACTED
