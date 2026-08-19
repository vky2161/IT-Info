# Zabbix 504 Gateway Timeout — SNMP Trap Log Filling Disk

## Problem

Zabbix web interface showed:

    504 Gateway Time-out
    nginx/1.28.0

Login was failing / timing out.

## Root Cause

The Ubuntu root filesystem reached 100% usage because the Zabbix SNMP trap log grew to approximately 44 GB.

File:

    /var/lib/docker/volumes/zabbix-docker_snmptraps/_data/snmptraps.log

This caused MySQL to run out of disk space for temporary files and database operations. MySQL queries became stuck, Zabbix Server could not process database operations normally, and Zabbix Web eventually returned 504 Gateway Timeout.

## 1. Check Disk Space

    df -h /

If you see:

    81G   77G   0G   100% /

check disk usage before troubleshooting MySQL.

## 2. Find Large Directories

    sudo du -xhd1 / 2>/dev/null | sort -h
    sudo du -xhd1 /var 2>/dev/null | sort -h
    sudo du -xhd1 /var/lib/docker 2>/dev/null | sort -h

In this incident:

    /var              52G
    /var/lib          51G
    /var/lib/docker   51G

## 3. Check Docker Storage

    sudo docker system df
    sudo docker system df -v

The Zabbix SNMP trap volume was consuming approximately 47 GB.

## 4. Find SNMP Trap Volume

    sudo docker inspect zabbix-docker-zabbix-snmptraps-1 --format '{{json .Mounts}}'

Volume:

    zabbix-docker_snmptraps

Host location:

    /var/lib/docker/volumes/zabbix-docker_snmptraps/_data

## 5. Check SNMP Trap Log Size

    sudo ls -lh /var/lib/docker/volumes/zabbix-docker_snmptraps/_data/

Problem file:

    snmptraps.log    ~44G

## 6. Clear the Large Log

IMPORTANT: Do NOT delete the Docker volume.

DO NOT run:

    sudo docker volume rm zabbix-docker_snmptraps

Instead, truncate only the log file:

    sudo truncate -s 0 /var/lib/docker/volumes/zabbix-docker_snmptraps/_data/snmptraps.log

Verify:

    sudo ls -lh /var/lib/docker/volumes/zabbix-docker_snmptraps/_data/snmptraps.log

## 7. Verify Free Space

    df -h /

In this incident:

    Before: 81G   77G   0G   100%
    After:  81G   33G   44G   43%

Approximately 44 GB was recovered.

## 8. Restart Zabbix Services

    sudo docker restart zabbix-docker-mysql-server-1
    sudo docker restart zabbix-docker-zabbix-server-1
    sudo docker restart zabbix-docker-zabbix-web-nginx-mysql-1

Check:
sudo docker ps --format "table {{.Names}}\t{{.Status}}

Expected:

    zabbix-docker-mysql-server-1             Up
    zabbix-docker-zabbix-server-1            Up
    zabbix-docker-zabbix-web-nginx-mysql-1   Up ... (healthy)

## 9. Check Zabbix Logs

    sudo docker logs --tail 50 zabbix-docker-zabbix-server-1

Old database messages such as:

    waiting for handler commit

may be present because MySQL was affected while the disk was full.

The important check is that the Zabbix Server remains running normally.

## 10. Verify Login

Open the Zabbix web interface and confirm:

    Login works
    Dashboard loads
    Zabbix Server is running
    Zabbix Web is healthy
    504 Gateway Timeout is resolved

## Quick Emergency Procedure

When Zabbix shows:

    504 Gateway Timeout

FIRST check:

    df -h /

If / is 100%:

    sudo ls -lh /var/lib/docker/volumes/zabbix-docker_snmptraps/_data/snmptraps.log

If snmptraps.log is huge:

    sudo truncate -s 0 /var/lib/docker/volumes/zabbix-docker_snmptraps/_data/snmptraps.log

Then:

    df -h /

Restart services:

    sudo docker restart zabbix-docker-mysql-server-1
    sudo docker restart zabbix-docker-zabbix-server-1
    sudo docker restart zabbix-docker-zabbix-web-nginx-mysql-1

Verify:

    sudo docker ps --format "table {{.Names}}\t{{.Status}}"

## Root Cause Summary

Zabbix 504
    ↓
Root filesystem 100% full
    ↓
SNMP trap log grew to ~44 GB
    ↓
MySQL could not create temporary files / complete database operations
    ↓
MySQL queries became stuck
    ↓
Zabbix Server was affected
    ↓
Zabbix Web timed out
    ↓
Nginx returned 504 Gateway Timeout

## Solution

Clear excessive snmptraps.log → Recover disk space → Restart MySQL/Zabbix services → Verify Zabbix login.

## Important Future Prevention

The SNMP trap log should be monitored and rotated/limited so that it cannot consume the entire root filesystem again.

For future 504 errors, always check:

    df -h /

BEFORE starting to kill MySQL processes or modifying/deleting Zabbix database tables.