- **Web cache poisoning** manipulates cache keys to inject malicious content into a cached response, which is then served to other users
  - **Web cache deception** exploits cache rules to trick the cache into storing sensitive or private content, which the attacker can then access.
    
## Web caches
 Content Delivery Networks (CDNs), which use caching to store copies of content on distributed servers
## Cache rules
Determine what can be cached and for how long
Only static content is being cached
- Static file extension rules  `.css, .js`
- Static directory Rules `/static ,/assets`
- File name rules `robots.txt, favicon.icon`
  it can implement a custom rules .
## Construction  a web caches deception attack
1. Identify a target endpoint returns a dynamic responses containing sensitive information . While Focus on endpoints that support the `GET`, `HEAD`, or `OPTIONS` methods as requests that alter the origin server's state are generally not cached. ...`
2.  Identify a discrepancy in how the cache and origin server parse the URL path. This could be a discrepancy in how they:
    - Map URLs to resources.
    - Process delimiter characters.
    - Normalize paths.
3. Craft a malicious URL so when the victim accessing the URL their response gets cached 
Using a cache buster
### Detecting cached responses
by using `x-cache`header 
X-Cache: dynamic `Generally this means the response is not suitable for caching`
X-Cache: refresh  `the cache is outdated and needed to be refreshed`
Cache-Control
### Path mapping discrepancies

URL path mapping is the process of associating URL paths with resources on a server, such as files, scripts, or command executions. There are a range of different mapping styles used by different frameworks and technologies. Two common styles are traditional URL mapping and RESTful URL mapping.

Traditional URL mapping represents a direct path to a resource located on the file system. Here's a typical example:

`http://example.com/path/in/filesystem/resource.html`

- `http://example.com` points to the server.
- `/path/in/filesystem/` represents the directory path in the server's file system.
- `resource.html` is the specific file being accessed.

In contrast, REST-style URLs don't directly match the physical file structure. They abstract file paths into logical parts of the API:

`http://example.com/path/resource/param1/param2`

- `http://example.com` points to the server.
- `/path/resource/` is an endpoint representing a resource.
- `param1` and `param2` are path parameters used by the server to process the request.

Discrepancies in how the cache and origin server map the URL path to resources can result in web cache deception vulnerabilities. Consider the following example:

`http://example.com/user/123/profile/wcd.css`

- An origin server using REST-style URL mapping may interpret this as a request for the `/user/123/profile` endpoint and returns the profile information for user `123`, ignoring `wcd.css` as a non-significant parameter.
- A cache that uses traditional URL mapping may view this as a request for a file named `wcd.css` located in the `/profile` directory under `/user/123`. It interprets the URL path as `/user/123/profile/wcd.css`. If the cache is configured to store responses for requests where the path ends in `.css`, it would cache and serve the profile information as if it were a CSS file.


### Exploiting path mapping discrepancies 
**The web site map `/api/usr/anything` into `/api/usr` witch opens his user profile**
- add arbitrary  segment `api/order/123` will be `api/orders/123/foo.js`
	Remove the cookies to confirm .
	
### Delimiter

  example, `?` is generally used to separate the URL path from the query string
  or `/profile;foo.css`
  - `;` Is used as delimiter in spring frame work
  - may `/profile.css` result an error and `/profile.icon` success
  - Encoded characters `/profile%00foo.js` as 'OpenLiteSpeed server'
```code
Spring: ; /MyAccount;var1=val → Path: /MyAccount
URL: /hello;var=a/world;var1=b;var2=c → Path: /hello/world

Rails: . /MyAccount.html → Path: /MyAccount (default HTML view)
URL: /MyAccount.css → Path: /MyAccount (CSS view or error if not present)

OpenLiteSpeed: %00
URL: /MyAccount%00aaa → Path: /MyAccount

Newline encoded byte in Nginx: a configured rule in nginx
Rule: rewrite /user/(.*) /account/$1 break;
URL: /users/MyAccount%0aaaa → Path: /account/MyAccount
```

## Detecting origin delimiters
1. identify a non-cacheable req : method isn't idempotent such `post`
or with cache headers 
2. append suffix at the end of the req : `/home ----> /homeabc` if res still the same try different endpoint
3. same req with delimiter :` /home ---> /home$abc` if identical the character is delimiter 
`use automate tool to test a list of possible delimiters test unencoded and URL-encoded 

## Detecting cache delimiters 

1. Identify a cacheable req by the res time or x-cache header with HIT
2. Send the same req with a URL path suffix
	   `GET /static-endpoint<delimiter><Random>`
3. compare if is still identical , the character is used as delimiter 

## Normalization 
`/profile/..%2fprivet/home.css ---> /privet/home`
  or Encoding
   `/myAccount%3Fparam" → "/myAccount?param`
   `/home/index → /%68%6f%6d%65%2f%69%6e%64%65%78` and sending the decoded req
   `GET /home/index?cacheBuster
   `GET /aaa/../home/index?cacheBuster or GET /aaa\..\home/index?cacheBuster`
## Static directories

• /static
• /assets
• /wp-content
• /media
• /templates
• /public
• /shared


| Browser                     | Cache Proxy            | Original Server                     |
| --------------------------- | ---------------------- | ----------------------------------- |
| /myAccount$/..%2Fstatic/any | /static/any            | /MyAccount                          |
| /static/..%FMyAccount       | /static/..%FMyaccount  | /MyAccount                          |
|                             | /static/..%5CmyAccount | /static/..\myaccount --> /myaccount |
| /myAccount$/..%FMyAccount   | robots.txt             | /Myaccount                          |
It's important to encode the dot-segment. Otherwise the victim’s browser will resolve it
## Web cache poisoning
### Cache keys
1. Identify and evaluate unkeyed inputs
	   You can identify unkeyed inputs manually by adding random inputs to requests and observing whether or not they have an effect on the response. Param Miner
	   
https://www.blackhat.com/docs/us-17/wednesday/us-17-Gil-Web-Cache-Deception-Attack-wp.pdf