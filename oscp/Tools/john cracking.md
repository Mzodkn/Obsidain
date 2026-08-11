في مشكلة في تعريف مكان كلمات السر لازم fu;; path
/obt/john/run
```bash

# echo the hash without newlines 
echo -n "940d71e8655ac41efb5f8ab850668505b86dd64186a66e57d1483e7f5fe6fd81" > final_hash.txt 
john hashfile.txt                                           #Crack hashes with default settings
john --wordlist=wordlist.txt hashfile.txt                   #Use a custom wordlist
john --rules --wordlist=wordlist.txt hashfile.txt           #Enable rules for advanced mutations
john --incremental hashfile.txt                             #Incremental brute force attack
john --mask=?d?d?d?d hashfile.txt                           #Mask attack for 4-digit PINs
john --show hashfile.txt                                    #Display cracked passwords
john --restore=session_name                                 #Resume a saved session
john --session=my_session hashfile.txt                      #Save progress with a session name


moz@moz-hub:~$ john --show --format=gost final_hash.txt


john --format=gost --wordlist=/home/moz/Downloads/easypeasy_1596838725703.txt final_hash.txt
```

## Shadw file
```shell
john -w=/word/path shadw.txt

john --show shadw.txt

john --wordlist=
/root/wordlist.txt --format=sha512crypt
```
- .pfg
```shell
pdfcrack -f flag.pfg -w /usr/rockt.txt
```

- .zip
```shell-session
zip2john flag.zip > ziph.txt
john --wordlist=/usr/share/wordlists/rockyou.txt ziphash.txt
```

