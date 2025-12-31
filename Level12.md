# Bandit Level 12 → Level 13

## Level Goal
The password for the next level is stored in the file `data.txt`, which is a hexdump of a file that has been repeatedly compressed.

## Command Used
```bash
mkdir /tmp/bandit12dir
cp data.txt /tmp/bandit12dir/
cd /tmp/bandit12dir
xxd -r data.txt > data.bin
file data.bin
# repeat decompression based on file type, e.g., gzip, bzip2, tar
## Password
REDACTED
