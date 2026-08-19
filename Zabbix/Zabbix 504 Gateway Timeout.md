# Zabbix 504 Gateway Timeout — Disk Full Due to SNMP Trap Log

## 1. Problem

**Symptom:**

Zabbix web interface shows:

504 Gateway Time-out

nginx/1.28.0

Login may fail or the Zabbix page may take a long time to load.

---

## 2. Root Cause

The Ubuntu server root filesystem became **100% full**.

The main source of disk usage was the Zabbix SNMP trap Docker volume:

/var/lib/docker/volumes/zabbix-docker_snmptraps/_data/snmptraps.log

The `snmptraps.log` file had grown to approximately **44 GB**.

This caused:

Root filesystem → 100% full

        ↓

MySQL cannot create temporary files/tables

        ↓

MySQL queries become stuck / timeout

        ↓

Zabbix Server cannot communicate properly with MySQL

        ↓

Zabbix Web waits for backend response

        ↓

Nginx returns 504 Gateway Timeout

---

# 3. First Check — Disk Space

When Zabbix gives a 504, **check disk space FIRST**.

Run:

df -h /

### Normal example

Filesystem                         Size  Used Avail Use% Mounted on

/dev/mapper/ubuntu--vg-ubuntu--lv   81G   33G   44G  43%

### Problem example

Filesystem                         Size  Used Avail Use% Mounted on

/dev/mapper/ubuntu--vg-ubuntu--lv   81G   77G     0 100%

If `/` is at **100%**, investigate storage before troubleshooting MySQL.

---

# 4. Find What Is Consuming the Disk

Run:

sudo du -xhd1 / 2>/dev/null | sort -h

If `/var` is very large:

sudo du -xhd1 /var 2>/dev/null | sort -h

If `/var/lib/docker` is large:

sudo du -xhd1 /var/lib/docker 2>/dev/null | sort -h

In our incident, the result was approximately:

/var              52G

/var/lib          51G

/var/lib/docker   51G

---

# 5. Check Docker Storage

Run:

sudo docker system df

For detailed information:

sudo docker system df -v

We found:

Local Volumes

zabbix-docker_snmptraps    47.06GB

This identified the SNMP trap volume as the major problem.

---

# 6. Find the SNMP Trap Volume

Check the SNMP trap container:

sudo docker inspect zabbix-docker-zabbix-snmptraps-1 --format '{{json .Mounts}}'

The important mount is:

zabbix-docker_snmptraps

        ↓

/var/lib/zabbix/snmptraps

The actual host location is:

/var/lib/docker/volumes/zabbix-docker_snmptraps/_data

---

# 7. Check SNMP Trap Log Size

Run:

sudo ls -lh /var/lib/docker/volumes/zabbix-docker_snmptraps/_data/

In our incident, it showed:

snmptraps.log    44G

You can also confirm:

sudo du -sh /var/lib/docker/volumes/zabbix-docker_snmptraps/_data

---

# 8. Clear the Huge SNMP Trap Log

⚠️ **Important:** Do NOT delete the Docker volume.

Do NOT run:

sudo docker volume rm zabbix-docker_snmptraps

The safe action is to **truncate the log file** while keeping the file itself.

Use:

sudo truncate -s 0 /var/lib/docker/volumes/zabbix-docker_snmptraps/_data/snmptraps.log

Then verify:

sudo ls -lh /var/lib/docker/volumes/zabbix-docker_snmptraps/_data/snmptraps.log

Expected:

0

or a small size if new traps are already being written.

---

# 9. Verify Disk Space

Immediately check:

df -h /

In our incident:

### Before

81G   77G   0G   100%

### After clearing SNMP trap log

81G   33G   44G   43%

Approximately **44 GB was recovered**.

---

# 10. Restart Zabbix Services

After recovering disk space, restart MySQL:

sudo docker restart zabbix-docker-mysql-server-1

Wait 10–20 seconds.

Then restart Zabbix Server:

sudo docker restart zabbix-docker-zabbix-server-1

Then restart Zabbix Web:

sudo docker restart zabbix-docker-zabbix-web-nginx-mysql-1

Check:

sudo docker ps --format "table {{.Names}}\t{{.Status}}"

Expected:

zabbix-docker-mysql-server-1             Up

zabbix-docker-zabbix-server-1            Up

zabbix-docker-zabbix-web-nginx-mysql-1   Up ... (healthy)

---

# 11. Check Zabbix Server Logs

Run:

sudo docker logs --tail 50 zabbix-docker-zabbix-server-1

You may see old messages such as:

Lock wait timeout exceeded

These were related to the database being affected by the full filesystem.

After recovery, the important thing is that the Zabbix server remains running and the web interface works.

---

# 12. Verify Zabbix Login

Open the Zabbix web interface.

If login works and the dashboard loads normally:

✅ Disk space recovered

✅ MySQL recovered

✅ Zabbix server running

✅ Zabbix web healthy

✅ 504 resolved

---

# 13. Important Warning for Future

If you see:

504 Gateway Timeout

**Do NOT immediately start killing MySQL processes or deleting database tables.**

First run:

df -h /

If it shows:

100%

then investigate disk usage first.

For this particular server, check:

sudo du -sh /var/lib/docker/volumes/zabbix-docker_snmptraps/_data

Then:

sudo ls -lh /var/lib/docker/volumes/zabbix-docker_snmptraps/_data/snmptraps.log

If `snmptraps.log` is huge, **truncate the log**, don't delete the Docker volume.

---

## 🚨 Quick Emergency Procedure

If you're in a hurry in the future:

df -h /

If `/` is 100%:

sudo ls -lh /var/lib/docker/volumes/zabbix-docker_snmptraps/_data/snmptraps.log

If `snmptraps.log` is consuming the disk:

sudo truncate -s 0 /var/lib/docker/volumes/zabbix-docker_snmptraps/_data/snmptraps.log

Then:

df -h /

Restart:

sudo docker restart zabbix-docker-mysql-server-1

sudo docker restart zabbix-docker-zabbix-server-1

sudo docker restart zabbix-docker-zabbix-web-nginx-mysql-1

Finally:

sudo docker ps --format "table {{.Names}}\t{{.Status}}"

### Root cause in one line

> **Zabbix 504 was caused by the Ubuntu root filesystem reaching 100% because the Docker SNMP trap `snmptraps.log` grew to ~44 GB. Clearing the log recovered disk space and restored Zabbix.**


## **Quick emergency flow:**
1. **Zabbix 504 Gateway Timeout**
2. **Identify the Problem**
3. **Check Disk Space**
4. **Check `/var` Usage**
5. **Check Docker Storage**
6. **Identify SNMP Trap Volume**
7. **Check `snmptraps.log` Size**
8. **Clear Large SNMP Trap Log**
9. **Verify Free Disk Space**
10. **Restart MySQL Container**
11. **Restart Zabbix Server**
12. **Restart Zabbix Web**
13. **Verify Zabbix Login & Services**

