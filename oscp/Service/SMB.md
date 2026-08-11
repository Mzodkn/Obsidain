**Server Message Block** `SMB:445,NetBios:139`

## Scanning
- ### Nmap [[Nmap]]
```shell
nmap -v -p 139,445 -oG smb.txt 10.11.1.1-254
#Nmap NSE Scripts
ls -1 /usr/share/nmap/scripts/smb*

nmap -v -p 139, 445 --script=smb-os-discovery 10.11.1.227
```
- ### Nbtscan
```shell
sudo nbtscan -r 10.11.1.0/24
```
- #### SMBClIent
```shell
smbclient -L 10.11.1.1
smbclient //192.168.1.9/users
#for old SMB v1
 smbclient  -L 192.168.56.102 --option='client min protocol=NT1'  #or CORE
#can provide the pass as hash
sudo smbmap -H 10.11.1.1 -u ahmed
```
[[]]

## Psexec.py
psexec.py adminstrator@0.0.0.0 cmd.exe
/opt/nxc smb 3.18.205.4 --port 61832 -u joe -p