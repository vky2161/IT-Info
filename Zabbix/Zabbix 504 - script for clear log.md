## Problem

[Zabbix 504 Gateway Timeout](./Zabbix%20504%20Gateway%20Timeout.md)
Please review the linked file first, then proceed with the script accordingly.

Zabbix web interface showed:

    504 Gateway Time-out
    nginx/1.28.0

Login was failing / timing out.
## **1. Create the automation script**

Create a file:

```
sudo nano /usr/local/sbin/clean-snmptraps.sh
```

Paste this script:

```

#!/bin/bash

# Configuration
LOG_FILE="/var/lib/docker/volumes/zabbix-docker_snmptraps/_data/snmptraps.log"
MAX_SIZE=$((1024 * 1024 * 1024))  # 1 GB

echo "=================================="
echo " Zabbix SNMP Trap Log Maintenance"
echo "=================================="

# Check root disk usage
DISK_USAGE=$(df -P / | awk 'NR==2 {gsub("%","",$5); print $5}')

echo "Root disk usage: ${DISK_USAGE}%"

# Check whether disk is full
if [ "$DISK_USAGE" -ge 100 ]; then

    echo "WARNING: Root disk is full!"

    # Check log file
    if [ ! -f "$LOG_FILE" ]; then
        echo "ERROR: SNMP trap log file not found!"
        exit 1
    fi

    FILE_SIZE=$(stat -c%s "$LOG_FILE")

    echo "SNMP log size: $((FILE_SIZE / 1024 / 1024)) MB"

    # Truncate only if log exceeds 1 GB
    if [ "$FILE_SIZE" -gt "$MAX_SIZE" ]; then

        echo "Log exceeds 1 GB. Clearing log..."

        truncate -s 0 "$LOG_FILE"

        echo "SUCCESS: SNMP trap log cleared."

    else
        echo "Log is below 1 GB. No action taken."
    fi

else
    echo "Disk usage is below 100%."
    echo "No cleanup required."
fi

echo "Maintenance completed."
```

## **2. Give execution permission**

```
sudo chmod +x /usr/local/sbin/clean-snmptraps.sh
```

## **3. Run it manually once a month**

Whenever you want to perform monthly maintenance, execute:

```
sudo /usr/local/sbin/clean-snmptraps.sh
```

Example output:

**Sample execution**

Success

```
Zabbix SNMP Trap Log Maintenance

Root disk usage: 100%
WARNING: Root disk is full!
SNMP log size: 2048 MB
Log exceeds 1 GB. Clearing log...
SUCCESS: SNMP trap log cleared.

Maintenance completed.
```

## **4. Important considerations**

- The script only clears the log when root disk usage is 100% or higher.
    
- It only clears the log if its size exceeds 1 GB.
    
- `truncate` does not delete the file or change its inode.
    
- It does not restart Docker or Zabbix.
    
- Run it with `sudo` because it requires root permissions.
    

**My recommendation:** Initially, keep this as a manual monthly script. Run it and verify the output before considering automatic scheduling.