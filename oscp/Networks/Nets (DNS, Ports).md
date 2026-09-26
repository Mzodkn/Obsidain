## Net Ports 

- socket i think
- `sudo lsof -i -P -n | grep -i listen`

| **Legacy Command** | **Modern Command** | **Description**                                                                  |
| ------------------ | ------------------ | -------------------------------------------------------------------------------- |
| `ifconfig`         | `ip a`             | Show IP addresses                                                                |
| `netstat -tulpn`   | `ss -tulpn`        | Show listening ports (**T**CP, **U**DP, **L**istening, **P**rocess, **N**umeric) |
| `route -n`         | `ip r`             | Show routing table                                                               |
| `arp -a`           | `ip n`             | Show ARP neighbors                                                               |

most of arg running on both

| tool     | arg    |             |
| -------- | ------ | ----------- |
| ss       | -a     | -anp        |
| netstate | -tulpn | -ano & -anp |
|          | vaun   |             |
|          | vtan   |             |
- /sbin/route
- 
----------------------------------

## DNS

| Record                      | purpose                                                                        |
| --------------------------- | ------------------------------------------------------------------------------ |
| **NS**  `Nameserver`        | name of the authoritative servers hosting the DNS records for a domain.        |
| **A**  `record`             | IP address of a Hostname                                                       |
| **PTR**  `Pointer Records`  | Used in reverse lookup zones, and  to find the records associated with an IP . |
| **CNAME**  `Canonical Name` | Used to create aliases for other host records.                                 |
| **TXT**                     | contain any arbitrary data  `domain ownership verfication`                     |
| **MX** `Mail Exchange`      | email servers                                                                  |
## En Tools
- dnsenum

----------------------
### http server  #http_server
```python
#2x
python -m SimpleHTTPServer 7331
#3x
python3 -m http.server 7331
```

```php
php -S 0.0.0.0:8000
```

```ruby
#ruby
ruby -run -e httpd . -p 9000

#busybox
sybox
busybox httpd -f -p 10000
```
