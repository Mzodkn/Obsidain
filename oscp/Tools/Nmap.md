8000note: press `p`



| Command     | Purpos            | Example/after  it               |
| ----------- | ----------------- | ------------------------------- |
| -p          | Specify ports     | (22,21,80),(1-10),(T:139 U:137) |
| -sS         | Stealthy Scan     |                                 |
| sT          | TCP Scan          |                                 |
| sU          | UDP Scan          |                                 |
| sN          | host discovery    |                                 |
| -o(G/)      | Output the result |                                 |
| --top-ports | top specify ports | 100                             |
| A           | ALl               |                                 |
| O           | OS Scan           |                                 |
| sCV         | my favorite       |                                 |
| --script=   | specify scripts   | dns* /--script-args             |
## Network Sweeping 
```shell
nmap -sn 10.11.1.1-254
```
## Nmap Scripting Engine (NSE)
located in 
the `/usr/share/nmap/scripts directory` & `script.db` index for all the script 
```shell
nmap  --scrip-help dns*                     #Show info
nmap 10.11.1.220 --script=dns-zone-transfer #DNS Script
nmap 10.11.1.220 --script=dns*              #Run all DNS Script
sudo nmap --script vuln 10.11.1.10          #Run scripts with category vuln
```
**Some Scripts Requires** `--script-args` and others can damage the target `--script-args=unsafe=1` safely 

```shell
kali@kali:~$ ls -1 /usr/share/nmap/scripts/nfs*
/usr/share/nmap/scripts/nfs-ls.nse
/usr/share/nmap/scripts/nfs-showmount.nse
```
### Rustscan #rustscan

```shell
rustscan -a 192.168.1.7 #ithink all ports 
rustscan -a 192.168.1.7 --ulimit 5000
rustscan -a 192.168.1.7 -p 21,22,23
rustscan -a 192.168.1.7 -r 21-50   #ip range
rustscan -a 192.168.1.7 -- -sC -sV
#for easy view -g /accessible no assci
```

# Massscan #masscan

```shell
sudo masscan -p 1-1000 10.0.0.0 -i tun0
sudo masscan -p80 10.11.1.0/24 --rate=1000 -e tap0 --router-ip 10.11.0.1

```