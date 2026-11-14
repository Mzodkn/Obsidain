
تسريب ملفات التوثيق مثل `swagger.json` أو مسارات `GraphQL` غير المحمية، واكتشاف نقاط نهاية (Endpoints) مخفية داخل ملفات JavaScript في طرف العميل.
## API recon
identify API endpoints
see documentation API 
scan to crawl the API

seclist 
assetsnote
 
###  Identifying API endpoints
 Changing the  `Content-Type`: 
	 Trigger errors
	 Bypass flawed defenses 
	 take advantage of differences in process (good with `JSON` bad with `XML`)
	 
try to add an empty {} to trigger the parameters 
## Finding hidden parameters
- param miner BApp
- Content discovery
  
	```
	`{ "username": "wiener", "email": "wiener@example.com", }`

A concurrent `GET /api/users/123` request returns the following JSON:

`{ "id": 123, "name": "John Doe", "email": "john@example.com", "isAdmin": "false" }````
	
It may include another  people information in friends  object of someone like beautifully beautiful  
```
GET /api/users/137
{
"id": "137",
"firstName": "John",
"role": "member",
"friends": [
{
"id": "138",
"firstName": "Jane",
"role": "administrator"
},
{
"id": "139",
"firstName": "David",
"role": "member"
}
]
}
```
## Injection Attacks 

```
POST /api/login HTTP/1.1
Host: example.com
{
"username": "admin",
"password": "password' or 1=1;--"
}

SELECT * FROM users WHERE username = '$username' AND password = '$password'
```