
| name           | idea                                                                         |
| -------------- | ---------------------------------------------------------------------------- |
| Pass poisoning | reset password , and change `host header` or add one like `x-forwarded-host` |
|                |                                                                              |



## Insecure Authentication
###  Header Injection (The "Redirect" Attack)
- edit `Host` to attacker website in the forget pass functionality , 
   The result ---->  `"https://" + request.getHeader("Host") + "/reset?token=" + token`.
   
- ### HTTP basic authentication
	- weak encrypted  `Authorization: Basic [base64]`
	-  No ` CSRF Token`
### Multi-factor authentication
- #### Bypassing two-factor authentication
	if the use get redirect  to 2FA page after typing his credentials may he is logged in   

- ### Flawed two-factor verification logic
when logging the server create temporarily  cookie to verify users
	`Set-Cookie: account=carlos`
	Changing  the value: `Cookie: account=victim-user ` 
## authentication mechanisms
- ### Keeping users logged in
	ensure it has `httponly` flag to steal it

## Token validating 
website may validate if the token is correct , and dos't validate the date is second phase
```PHP
// Validate reset-password?token=abc123
//no validate the  attacker is athentucate 

POST /password-reset/submit
Host: example.com

username=attacker&new-password=Password123!&token=abc123
```
### Changing headers
```php
POST /forgot-password HTTP/1.1
Host: example.com  // --->atatcker.com

email=victim@gmail.com
//or others like X-Forwarded-Host
```
## Brute forcing
- may the response the same but little different like  without ` . ` in the wrong one
- if the server dosen't check the pass (add long one)for wrong users but check the pass for correct users , check for **response time**
- the rate limit reset when login in
-  Account locking to enumerate users 


## Bypass rate limits
###  Add Headers
- x-forwarded-for : NUM
  - `X-Client-IP`
- `X-Real-IP`
- `True-Client-IP`
###  Changing user passwords
	most sites asking to enter the curent pass to change it,the username can be hidden in REQ and we can brute force it here

## Preventing attacks
- Take care with user credentials
	-  `Use encrypted channel HTTPS`
	- `Don't show users data in there profiles`
	-  `Audit HTTP Responses don't show too much`
- Don't count on users for security
	- `implement password policy . like pass must contain of (1/@/M/a)` 
- Prevent username enumeration
- Implement robust brute-force protection
	- `implement strict, IP-based user rate limitin`
	- `use CAPTCHA`
-  Triple-check your verification logic
- Don't forget supplementary functionality
-  Implement proper multi-factor authentication
### Payloads & POC
#### Host header injections 
- `X-Forwarded-Host: attacker.com`
- `X-Host: attacker.com` 
- `Forwarded: for=12.34.56.78;host=attacker.com`