
Simple Mail Transfer Protocol on port `25` utilized to handle the sending of emails
**POP and IMAP**
## Comparison at a Glance

| Feature               | POP3                                 | IMAP                              |
| --------------------- | ------------------------------------ | --------------------------------- |
| **Storage Location**  | Your local device (PC/Phone)         | The remote server                 |
| **Multi-device Sync** | No (Messages stay on one device)     | **Yes** (Everything is synced)    |
| **Internet Needs**    | Only to download; reading is offline | Constant connection for full sync |
| **Outgoing Mail**     | Sent items stored only on your PC    | Sent items synced to the server   |
| **Speed**             | Fast for reading (once downloaded)   | Can be slower on poor connections |
POP, or "Post Office Protocol" more simplistic approach of downloading the inbox from the mail server
IMAP, "Internet Message Access Protocol" are both email protocols
## How it works
1. The mail user agent, which is either your email client or an external program. connects to the SMTP server of your domain, e.g. smtp.google.com. This initiates the SMTP handshake. This connection works over the SMTP port- which is usually 25. Once these connections have been made and validated, the SMTP session starts.  

2. The process of sending mail can now begin. The client first submits the sender, and recipient's email address- the body of the email and any attachments, to the server.  

3. The SMTP server then checks whether the domain name of the recipient and the sender is the same.

4. The SMTP server of the sender will make a connection to the recipient's SMTP server before relaying the email. If the recipient's server can't be accessed, or is not available- the Email gets put into an SMTP queue.  #Open_relaying

5. Then, the recipient's SMTP server will verify the incoming email. It does this by checking if the domain and user name have been recognised. The server will then forward the email to the POP or IMAP server, as shown in the diagram above.  

6. The E-Mail will then show up in the recipient's inbox.
## Enumerating 
SMTP has two commands to verify users:   **Note : take too long**
 - **VRFY** `is user there`
 - **EXPN**  `Shows memebers of certin group ` like `EXPN staff`
 - **RCPT TO** 
```shell
kali@kali:~$ nc -nv 10.11.1.217 25
(UNKNOWN) [10.11.1.217] 25 (smtp) open
220 hotline.localdomain ESMTP Postfix
VRFY root                           #VREF
EXPN staff                          #EXPN
#RCPT
RCPT FROM attacker@gma.com
RCPT TO   admin@target.com

--------------------------------------smtp-user-enum
smtb-user-enum -m VRFY -U rockyou.txt -t 1.1.1.1 -w 20
```
 We can do this manually, over a telnet. But MSFconsole is better "_smtp_enum_" 
#### **Alternatives** ways 


110

```

nmap -p 110 --script=pop3-capabilities,pop3-ntlm-info,banner


```