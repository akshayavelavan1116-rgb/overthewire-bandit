# Bandit Level 23 → Level 24

## Level Goal
A program is running automatically at regular intervals from `cron`.  
To retrieve the next password, you need to create your **own shell script**.  
Keep in mind that the script is removed once executed, so save a copy if needed.

## Command Used
```bash
echo "cat /etc/bandit_pass/bandit24" > /tmp/myscript.sh
chmod +x /tmp/myscript.sh
# Wait for cron to execute or manually trigger it
## Password
REDACTED
