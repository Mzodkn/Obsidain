## iptables

| arg | The type of traffic       |
| --- | ------------------------- |
| -I  | (INPUT/OUTPUT)            |
| -s  | Source ip                 |
| -d  | Destination ip            |
| -j  | (ACCEPT/REJECT /DROP idk) |
| -D  | Delete                    |
| -i  | interface                 |
| -   |                           |

```shell
sudo iptables -L    / sudo iptables -nvL #show table
sudo iptables -Z     #restet the pakge
sudo iptables -vn -L
sudo iptables -F     # stupid
#umbers not that importaint exept with -A idk
sudo iptables -I INPUT 1 -s $IP -j ACCEPT
sudo iptables -I OUTPUT 1 -d $IP -j ACCEPT

sudo iptables -A INPUT -p tcp -s localhost,$IP --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT   #يسمح للكل

#----DROP
sudo iptables -A INPUT -p tcp -s 192.168.1.50 --dport 80 -j DROP
sudo iptables -A INPUT -i vmnat0 -p icmp --icmp-type echo-request -j DROP  # interface

sudo iptables -L INPUT --line-numbers #Listing

#-------DELETING
sudo iptables -D INPUT 2
sudo iptables -D INPUT -p icmp --icmp-type echo-request -j DROP


#---save 
sudo iptables-save | sudo tee /etc/iptables/rules.v4
```

## Firewalls
### Windows
```powershell
netsh advfirewall show currentprofile
netsh advfirewall firewall show rule name=all
```