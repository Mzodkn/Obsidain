
From the name redirecting to another site Usefull to trick users `they will think its the same site  `


1. Concatenate 
```php
url = google.com + GET[p]//.pdf
location: url 
google.com.pdf
```

2. 
   add commint to seperate it
   `http:eval.com`
3. `google.com#evail.com`
4. `google.com#evail.com\profile`
   can be found most of the time when redirecting from custom  Auth Mechanism  
   
### SSRF With Open Redirect  
if you got `invalid external access ` try to find another endpoint 
```php
// Example accessing another pages (LFI?)
stockapi=food

stockapi=https://192.168.0.1/admin
"Invalid External Access"
//try to use Open_REdirect 
stockapi=/product?red=https://192.168.0.1/admin
"Access allwayed "

```