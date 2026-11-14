




i have this telegram-proxy page which just send data to hide my bottoken and retrive the request : 
telegram-proxy.php to the api.telegram/sendMessage api


{"ok":true,"result":{"message_id":3501,"from":{"id":8811658486,"is_bot":true,"first_name":"FT","username":"Secret"},"chat":

{"id":-5283649388,"title":"{"verify"}","type":"group","all_members_are_administrators":false},"date":1792558373,"text":""}}
is there any way someone can get my token bot ?



```json
ip = 67.223.118.245
host = https://bankofkhartum.com

POST  https://bankofkhartum.com/telegram-proxy.php

{"ok":true,"result":{"message_id":3501,"from":{"id":8811658486,"is_bot":true,"first_name":"FT","username":"MH340bot"},"chat":{"id":-5283649388,"title":"BOK\ud83c\udfe6","type":"group","all_members_are_administrators":false},"date":1792558373,"text":"\ud83c\udfe6 New Account Inquiry\n\nService:        Update Your Information\nAccount Number: 800431\nPassword:       800431!mM","entities":[{"offset":3,"length":19,"type":"bold"},{"offset":24,"length":8,"type":"bold"},{"offset":64,"length":15,"type":"bold"},{"offset":80,"length":6,"type":"code"},{"offset":87,"length":9,"type":"bold"},{"offset":103,"length":9,"type":"code"}]}}
```

 

```nmap
Host is up (0.33s latency).
Not shown: 987 filtered tcp ports (no-response)
PORT    STATE  SERVICE        VERSION
20/tcp  closed ftp-data
21/tcp  open   ftp            Pure-FTPd (with SSL/TLS)
|_rpcinfo: ERROR: Script execution failed (use -d to debug)
|_vmware-version: ERROR: Script execution failed (use -d to debug)
25/tcp  open   smtp?
|_rpcinfo: ERROR: Script execution failed (use -d to debug)
|_rpc-grind: ERROR: Script execution failed (use -d to debug)
|_vmware-version: ERROR: Script execution failed (use -d to debug)
|_smtp-commands: Couldn't establish connection on port 25
26/tcp  open   smtp           Exim smtpd 4.100.1
|_rpcinfo: ERROR: Script execution failed (use -d to debug)
| smtp-commands: premium325.web-hosting.com Hello premium325-1.web-hosting.com [197.252.219.35], SIZE 52428800, LIMITS MAILMAX=1000 RCPTMAX=100, 8BITMIME, PIPELINING, PIPECONNECT, STARTTLS, HELP
|_ Commands supported: AUTH STARTTLS HELO EHLO MAIL RCPT DATA BDAT NOOP QUIT RSET HELP
|_vmware-version: ERROR: Script execution failed (use -d to debug)
53/tcp  open   domain         (unknown banner: BIND)
|_rpcinfo: ERROR: Script execution failed (use -d to debug)
| fingerprint-strings: 
|   DNSVersionBindReqTCP: 
|     version
|     bind
|_    BIND
|_vmware-version: ERROR: Script execution failed (use -d to debug)
| dns-nsid: 
|   bind.version: 
|_    BIND
80/tcp  open   http-proxy     HAProxy http proxy 2.0.0 or later
|_http-server-header: ERROR: Script execution failed (use -d to debug)
|_https-redirect: ERROR: Script execution failed (use -d to debug)
|_http-trane-info: ERROR: Script execution failed (use -d to debug)
|_rpcinfo: ERROR: Script execution failed (use -d to debug)
|_vmware-version: ERROR: Script execution failed (use -d to debug)
|_http-title: 403 Forbidden
|_hnap-info: ERROR: Script execution failed (use -d to debug)
110/tcp open   pop3           Dovecot pop3d
|_rpcinfo: ERROR: Script execution failed (use -d to debug)
|_vmware-version: ERROR: Script execution failed (use -d to debug)
143/tcp open   imap           Dovecot imapd
|_imap-capabilities: ENABLE Pre-login listed have LOGIN-REFERRALS ID AUTH=PLAIN STARTTLS OK capabilities SASL-IR IMAP4rev1 more AUTH=LOGINA0001 LITERAL+ IDLE post-login
|_vmware-version: ERROR: Script execution failed (use -d to debug)
|_rpcinfo: ERROR: Script execution failed (use -d to debug)
443/tcp open   ssl/http-proxy HAProxy http proxy 2.0.0 or later
|_vmware-version: ERROR: Script execution failed (use -d to debug)
| ssl-cert: Subject: commonName=*.web-hosting.com
| Subject Alternative Name: DNS:*.web-hosting.com, DNS:web-hosting.com
| Not valid before: 2026-06-03T00:00:00
|_Not valid after:  2026-12-18T23:59:59
|_http-trane-info: ERROR: Script execution failed (use -d to debug)
| tls-alpn: 
|   h2
|   http/1.1
|   http/1.0
|_  http/0.9
|_hnap-info: ERROR: Script execution failed (use -d to debug)
|_http-title: 403 Forbidden
|_http-server-header: ERROR: Script execution failed (use -d to debug)
|_ssl-date: TLS randomness does not represent time
|_rpcinfo: ERROR: Script execution failed (use -d to debug)
465/tcp open   ssl/smtp       Exim smtpd 4.100.1
|_smtp-commands: Couldn't establish connection on port 465
|_vmware-version: ERROR: Script execution failed (use -d to debug)
|_rpcinfo: ERROR: Script execution failed (use -d to debug)
587/tcp open   smtp           Exim smtpd 4.100.1
| smtp-commands: premium325.web-hosting.com Hello premium325-1.web-hosting.com [197.252.219.35], SIZE 52428800, LIMITS MAILMAX=1000 RCPTMAX=100, 8BITMIME, PIPELINING, PIPECONNECT, STARTTLS, HELP
|_ Commands supported: AUTH STARTTLS HELO EHLO MAIL RCPT DATA BDAT NOOP QUIT RSET HELP
|_vmware-version: ERROR: Script execution failed (use -d to debug)
|_rpcinfo: ERROR: Script execution failed (use -d to debug)
993/tcp open   ssl/imap       Dovecot imapd
|_rpcinfo: ERROR: Script execution failed (use -d to debug)
|_vmware-version: ERROR: Script execution failed (use -d to debug)
|_imap-capabilities: AUTH=PLAIN ENABLE more Pre-login OK capabilities SASL-IR IMAP4rev1 post-login have listed LOGIN-REFERRALS AUTH=LOGINA0001 LITERAL+ IDLE ID
995/tcp open   ssl/pop3       Dovecot pop3d
|_pop3-capabilities: AUTH-RESP-CODE PIPELINING SASL(PLAIN LOGIN) USER CAPA RESP-CODES TOP UIDL
|_vmware-version: ERROR: Script execution failed (use -d to debug)
|_rpcinfo: ERROR: Script execution failed (use -d to debug)
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port53-TCP:V=7.992%I=7%D=10/21%Time=6AD8483A%P=x86_64-pc-linux-gnu%r(DN
SF:SVersionBindReqTCP,3F,"\0=\0\x06\x85\0\0\x01\0\x01\0\x01\0\0\x07version
SF:\x04bind\0\0\x10\0\x03\xc0\x0c\0\x10\0\x03\0\0\0\0\0\x05\x04BIND\xc0\x0
SF:c\0\x02\0\x03\0\0\0\0\0\x02\xc0\x0c");
Service Info: Host: premium325.web-hosting.com; Device: load balancer
```