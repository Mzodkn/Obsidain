# passive information gathering
- agiliance |crunchbase
- linkedin
- search for about page or employs names
- whois and DNS enumerate 
- nslookup
- ```shell

	nslookup -type=A tryhackme.com 1.1.1.1
	```

- host
```shell
#dig
dig tryhackme.com MX
```
### Search Engines 
- Doorking not just google
```md
link:'URL' any link 
-link:'url' remove this
intitle:'index of' "parent directory"

```
- Netcraft -- online   gathering tool
- recon-ng
- Open-Source Code
- foca
- waybackm
online code repositories, such as GitHub, GitLab and SourceForge
- Github-Doorking
	- Gitrob \Gitleaks \recon-ng
- Services
	  Shodan / Censys
	  Security Headers   --but blocked
	  
- SSL Server Test
	- SSL Server Test from Qualys SSL Labs.
### User Information Gathering
- Email Harvesting `theharvester`
- Social Media Tools
- Social-Searcher  --website
- Site-Specific Tools
- `Twofi scans a user’s Twitter feed and generates a personalized wordlist`
- linkedin2username `script`
- Stack Overflow
- can be harm if we could determine a user working on the target
- Information Gathering Frameworks
- OSINT Framework
- Maltego
- www.pipl.com
- www.pepolefinder.com
- infoga
 
Bug note ::
after usung dork to get bbps try to use the results on security headers , more false headers more bugs Right?
*******

#  Active Information Gathering
## DNS Enumeration 
For more information about   [[Nets (DNS, Ports)]] 
https://dnsdumpster.com/
### Forward Lookup Brute Force
By using a wordlist that contains common hostnames, we can attempt to guess DNS records

```shell
for ip in $(cat list.txt); do host $ip.megacorpone.com; done
```
### Reverse Lookup Brute Force
after identifying a set of ip addresses `102.45.123.x` we will Brute it 

```shell
for ip in $(seq 50 100); do host 38.100.193.$ip; done | grep -v "not found"
```
if we got something like `mail1.som.com` we can guess the others `mail2-10`
### DNS Zone Transfers
is a file that list of IP addresses
```shell
host -l megacorpone.com ns1.megacorpone.com
```

- DNSRecon
- DNSenum
## Port Scanning
### TCP 
**NetCat**  [[SSH services]]
```shell
nc -nvv -w 1 -z 10.11.1.220 3388-3390
```
### UDP
**NetCat** [[SSH services]]
```shell
kali@kali:~$ nc -nv -u -z -w 1 10.11.1.115 160-162
```
## Scanners
- [[Nmap]]
- [[Masscan]]
### Banner grappling
-  [[Nmap]]  `nmap -sV -sT -A 10.11.1.220`
## Methodology 
### Asset Discovery #recon_b
#### Passive
```shell
#Dom
subfinder -d $dom -all -silent          #153 Subs
assetfinder $dom -sub-only | grep $dom  #147 Subs
knockpy --no-http $dom                  #102 Subs
python3 github-subdomains.py -t $token -d $dom | grep -v '@'|sort -u | grep "\.$dom" #241 Subs
findomain -t $dom -q                    #145 Subs
										#Total 245
```
- `censys.io :`12 Subs
#### Active
```shell
awl -v host=$dom '{print $0"."host}' /dnslist > mass.txt
masssdns mass.txt -r ~/resolves.txt -o S -t A -q | awk -F ". "'{print %1}' |sort -u 
#84 Subs 
#Total 245
--------------------------------------------------------------------------------
cat all | grep -p "(\.[\w-]+){3}$"
api.apps.logtic.com
cat all | grep -p "(\.[\w-]+){5}$"
svc.sup.api.apps.logtic.com  #FUZZ every lvl
#new 7
```
##### IP enumeration
`shodan :` use ssl.cert to ensure of ip
	hostname
	ssl
	ss
**Port Scaning**
```shell
naabu -rate 10000 -iL all -silent
```
### Information Gathering
**Url enum**

```shell
echo $dom | waybackurls
echo $dom | gau
python3 paramspider.py --domain $dom -o /dev/null | grep ^http
python3 github-endpoints.py -t $token -d $dom
--------
cat call |gf xss 
kxss

```
raywando/degoogle
```shell
dorky logitech.com
```
**JS Minig**
**Content Discovery**
```shell
ffuf
feroxbuster
digininja/Cewl
```