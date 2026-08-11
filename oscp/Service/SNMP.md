Simple Network Management Protocol (`UDP 161`)
- Used for device monitoring
- **Risk :** IP spoofing and Information leakage
## MIB Tree
Management Information Base (MIB) : organized  database  like a tree
every branch contain Object Identifier **OID** :
always  starts with `1.3.6.1` 
**MIB Reference**

| Proccess               | Object Identifier      |
| ---------------------- | ---------------------- |
| **Running Processes**  | 1.3.6.1.2.1.25.4.2.1.2 |
| **Open TCP Ports**     | 1.3.6.1.2.1.6.13.1.3   |
| **Installed Software** | 1.3.6.1.2.1.25.6.3.1.2 |
| **User Accounts** N/A  | 1.3.6.1.4.1.77.1.2.25  |
| **Storage Units**      | 1.3.6.1.2.1.25.2.3.1.4 |
| **System Path**        | 1.3.6.1.2.1.25.4.2.1.4 |
## Enumerate
**Nmap** [[Nmap]] 
```shell
sudo nmap -sU --open -p 161 10.11.1.1-254 
sudo nmap -sU  -p 161 10.11.1.1 --script=snmp-win32-services
sudo nmap -sU  -p 161 10.11.1.1 --script=snmp-brute --script-args snmp-brute.communitesdb = pass.txt
```

**Brute Force** 
```shell
# community is list of common words and ips list of ips
onesixtyone -c community -i ips

nmap -sU -p 161 --script snmp-brute 10.11.1.X
```
Once we find SNMP service ,We will query them for MIB data
## Windows SNMP Enumeration Example
### Enumerating the Entire MIB Tree
- **snmpwalk** tool 
```shell
kali@kali:~$ snmpwalk -c public -v1 -t 10 10.11.1.14  #public as key but how to find it
iso.3.6.1.2.1.1.1.0 = STRING: "Hardware: x86 Family 6 Model 12 Stepping 2 AT/AT COMPAT
IBLE - Software: Windows 2000 Version 5.1 (Build 2600 Uniprocessor Free)"
iso.3.6.1.2.1.1.2.0 = OID: iso.3.6.1.4.1.311.1.1.3.1.1
iso.3.6.1.2.1.1.3.0 = Timeticks: (2005539644) 232 days, 2:56:36.44
	```
### Enumerating Windows Users
```shell
						#IP		  #OID
snmpwalk -c public -v1 10.11.1.14 1.3.6.1.4.1.77.1.2.25 
iso.3.6.1.4.1.77.1.2.25.1.1.3.98.111.98 = STRING: "bob"
iso.3.6.1.4.1.77.1.2.25.1.1.5.71.117.101.115.116 = STRING: "Guest"
iso.3.6.1.4.1.77.1.2.25.1.1.8.73.85.83.82.95.66.79.66 = STRING: "IUSR_BOB"
```


[HackViser](https://hackviser.com/tactics/pentesting/services/snmp)





