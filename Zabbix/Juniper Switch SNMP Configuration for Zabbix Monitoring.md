# Juniper Switch SNMP Configuration for Zabbix Monitoring

## Purpose

This document explains how to configure SNMP on a Juniper switch for monitoring with Zabbix and how to verify whether SNMP is already configured.

> **Note:** SNMP is built into Juniper Junos OS. There is no separate SNMP package to install. You only need to configure it. By default, if no SNMP community is configured, SNMP requests are denied.

---

# Prerequisites

- Juniper switch running Junos OS
    
- Administrator (super-user) access
    
- Zabbix Server IP Address
    
- Network connectivity between the Zabbix server and the Juniper management interface
    
- UDP Port **161** allowed between the Zabbix server and the switch
    

---

# Procedure 1 – Check Whether SNMP Is Already Configured

## Step 1: Display the SNMP Configuration

From operational mode, run:

```bash
show configuration snmp
```

If SNMP is configured, the output will resemble:

```text
snmp {
    community public {
        authorization read-only;
        clients {
            192.168.10.100/32;
        }
    }
}
```

If no SNMP configuration exists, the command will return an empty or minimal configuration.

---

## Step 2: Display the Configuration in "set" Format

Run:

```bash
show configuration snmp | display set
```

Example:

```text
set snmp community public authorization read-only
set snmp community public clients 192.168.10.100/32
```

This shows:

- Community String: **public**
    
- Permission: **Read-only**
    
- Allowed Client: **192.168.10.100**
    

---

## Step 3: Check for SNMPv3 Configuration (if used)

Run:

```bash
show snmp v3
```

or

```bash
show configuration snmp
```

If SNMPv3 is configured, the output will include SNMPv3 users, groups, and security settings.

---

# Procedure 2 – Configure SNMP for Zabbix

> **Recommendation:** Use **SNMPv3** in production for authentication and encryption. If your environment uses SNMPv2c, configure it with a read-only community and restrict access to the Zabbix server IP.

## Configure SNMPv2c

Enter configuration mode:

```bash
configure
```

Configure the community string:

```bash
set snmp community public authorization read-only
set snmp community public clients 192.168.10.100/32
```

Where:

- **public** = SNMP community string
    
- **192.168.10.100** = Zabbix Server IP address
    

Commit the configuration:

```bash
commit
save
exit
```

---

# Procedure 3 – Verify the Configuration

Display the configured SNMP settings:

```bash
show configuration snmp
```

or

```bash
show configuration snmp | display set
```

Verify that the community string and allowed client IP are correct.

---

# Procedure 4 – Test SNMP from the Zabbix Server

Install SNMP utilities (if not already installed):

Ubuntu/Debian:

```bash
sudo apt install snmp
```

Test connectivity:

```bash
snmpwalk -v2c -c public <Juniper-IP> system
```

Example:

```bash
snmpwalk -v2c -c public 192.168.10.10 system
```

If SNMP is working, the command returns system information such as:

```text
SNMPv2-MIB::sysDescr.0
SNMPv2-MIB::sysName.0
SNMPv2-MIB::sysUpTime.0
```

---

# Procedure 5 – Add the Juniper Switch to Zabbix

1. Log in to the Zabbix Web Interface.
    
2. Navigate to **Data Collection → Hosts**.
    
3. Select **Create Host**.
    
4. Enter the Host Name.
    
5. Add an **SNMP Interface** using the switch management IP.
    
6. Configure:
    
    - SNMP Version: **v2c** (or **v3** if applicable)
        
    - Community: **public** (or your configured community)
        
7. Apply the appropriate **Juniper by SNMP** template.
    
8. Save the host.
    

After several minutes, verify collected metrics under **Monitoring → Latest Data**.

---

# Useful Verification Commands

|Command|Purpose|
|---|---|
|`show configuration snmp`|Display SNMP configuration|
|`show configuration snmp \| display set`|Display SNMP configuration in set format|
|`show snmp v3`|Display SNMPv3 operational configuration|
|`show interfaces terse \| match me0`|Display management interface IP|
|`show interfaces terse \| match inet`|Display configured IP addresses|
|`snmpwalk -v2c -c <community> <switch-ip> system`|Verify SNMP communication from the Zabbix server|

---

# Troubleshooting

|Issue|Possible Cause|Resolution|
|---|---|---|
|SNMP timeout|Firewall blocking UDP 161|Allow UDP 161 between Zabbix and the switch|
|Authentication failure|Incorrect community string|Verify the configured community on both the switch and Zabbix|
|No data in Zabbix|Wrong management IP|Confirm the switch management IP and SNMP interface|
|Access denied|Zabbix server IP not permitted|Add the Zabbix server IP to the SNMP clients list|

---
