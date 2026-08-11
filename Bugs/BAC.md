### Broken Access Control vs. Privilege Escalation 
-	**Broken Access Control :** the Vulnerability category/Without Session Tokens
-	**Privilege Escalation :** The Attack Technique /Within session Tokens

 


## Testing
### 1.Reconnaissance
**Map the application** for endpoints ,roles and user 
**`robots.txt`**
**View JS Files** and  **JWT Access Token `jwt.org`** 

## Identify 
	**Look for IDS :** Find all parameters (`user_id`, `account_id`, `file_id`, `order_id`, `cart_id`).
### Test For Vulnerabilities 
- Try to access admin page `GET /admin/panel`
- Forced browsing `admin/panel.html` or other extension `.bak , ,json`
- try changing a `"isAdmin": false` to True
- **JWT Role Manipulation  
- check the req and the res `If its a store change quintity to - to be negative`
- Changin the Req Method (POST,GET,..) or the Header (`X-Original-URL: /admin`)
	- Capitalizing `/ADMIN/DELETEUSER` or adding extension ``/admin/deleteUser.anything`` or adding slash`/`
- 
#Idors


Replacing ids (`user_id=12345`)and exposes unallowed data


### Finding and exploiting IDORS
	Looks for :
-    **Numerical IDs:** `id=1`, `user_id=500`
*   **UUIDs/GUIDs:** Longer, alphanumeric identifiers.
*   **Hashed IDs:** an MD5 hash of the user ID.
*   **Filenames:** `download.php?file=report.pdf`
*   **Tokens in Headers or Cookies.**

 1. Cracking Hashed `u_hash=5d41402abc4b2a76b9719d911017c592`.
	suspect the hash of a simple number (1 for admin then use online tools `md5.org`) 
 2. **Parameter Pollution:**  Changing file extension `from /user/123 to /user/123.json` 
 3. 

### Scenarios 


### Tools I Use While Hunting
• Burp Suite Pro – Intercept and manipulate requests
• Postman – For structured API testing
• jwt.io – Decode, edit, and re-sign JWTs
• ffuf / dirsearch – Brute-force hidden endpoints
• Param Miner – Discover hidden parameters