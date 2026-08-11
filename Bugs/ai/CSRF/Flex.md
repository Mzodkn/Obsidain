# 📝 University Lecture Notes: Web Application Security

## II. 🚫 Cross-Site Request Forgery (CSRF) Attack

### 1. 🔍 Definition and Core Mechanism

- **Key Concept:** **Cross-Site Request Forgery (CSRF)**1, often pronounced "Sea-Surf" or known as XSRF.
    
- **What it is:** A vulnerability where a malicious website or attacker sends a request on behalf of a victim's browser to a web application where the victim is currently authenticated2.
    
- **The Flaw:** The target application's function accepts **"foreign" or "external requests"** 3without verifying the request's origin4. The site simply trusts any request that appears to be from a legitimate user5.
    

|**Attacker Component (Left Side)**|**Vulnerable Target (Right Side)**|
|---|---|
|**Exploit Code (HTML Form)** 888 on an attacker-controlled server.|**Endpoint/Function** with the CSRF vulnerability.|

#### **Summary of Attack Flow:**

1. **Victim is Authenticated:** The victim is logged into a legitimate site (e.g., Facebook)9.
    
2. **Attacker Lures:** The attacker sends a malicious link to the victim101010.
    
3. **Automatic Cookie Inclusion:** When the victim opens the link, their browser automatically includes the **valid session cookies** for the legitimate site with the request (even though the request originated from a _different_ site)11.
    
4. **Action Performed:** The vulnerable server receives the request, sees the valid cookies, and executes the malicious action on the victim's behalf12.
    

> **🖼️ Diagram/Visual Information:** The lecturer referred to a "simple graph/drawing" showing the **Exploit Code** on the left communicating with the **Endpoint/Function** on the right. This visual should be drawn to illustrate the one-way request path initiated by the attacker but executed with the victim's authority (cookies)13.

---

### 2. 💣 Attack Impact: From Annoyance to Account Takeover

- **Low Impact Example:** Changing the victim's profile name (e.g., from Muhammad Hany to Muhammad Sayed)14.
    
- **High Impact Example: Account Takeover (A-T/O)** 15
    
    - This is achieved by targeting a critical function, specifically **the function that changes the user's linked email**16.
        
    - **Attack Chain:**
        
        1. Attacker exploits CSRF to change the victim's account email to the attacker's email (e.g., `2@gmail.com`)1717.
            
        2. Attacker uses the "Forgot Password" function on the legitimate site18181818.
            
        3. The password reset link is sent to the newly changed email (the attacker's email)19.
            
        4. The attacker changes the password and gains **full control** of the victim's account20.
            

> **💡 Real-World Application:** CSRF is often used to execute state-changing actions without the user's consent, such as transferring funds, making purchases, or changing security settings.

---

### 3. 🛡️ Defenses and Bypass Techniques

The primary defense against CSRF is the **CSRF Token**21. Bypassing these defenses is key to a successful attack.

#### **A. CSRF Token Testing/Bypasses**

A CSRF token acts like a **shared secret/password** between the server and the user's session22. It should be a large, random, unreadable value (**unreadable bytes**)23.

1. **No Token/Missing Token Check:**
    
    - **Test:** **Remove the token** from the request and submit it24.
        
    - **Vulnerability:** The server either never generated a token 25or fails to validate it, treating it as "present for decoration"26.
        
2. **Weak/Predictable Token (Weak Token)**27:
    
    - **Vulnerability:** The token is **constant/fixed** for all requests or is generated from easily guessable information (e.g., sequential numbers 28or simple hashing of a number/username 29).
        
    - **Testing Idea:** Use a **brute-force** approach on predictable hashes (e.g., MD5 hash of small numbers like 1, 2, 3...)30.
        
3. **Reusable Token (Re-zable Token)**3131:
    
    - **Vulnerability:** The server saves and accepts tokens that were previously used3232.
        
    - **Impact:** If an attacker can steal _one_ old token (e.g., via **XSS** 3333or a **leak** in a GET request 34), they can use it repeatedly for CSRF.
        
4. **Request Method Mismatch:**
    
    - **Test:** Change the malicious request from the expected **POST** method to a **GET** method35.
        
    - **Vulnerability:** The developer may only apply the token check logic to POST requests, causing a conflict and bypass for GET requests36.
        

#### **B. Secondary Defense Bypasses**

1. **Referer Header Check**3737:
    
    - **Defense:** The server checks the `Referer` header to confirm the request originated from its own trusted domain3838.
        
    - **Bypass:** **Flaws in the check logic** (e.g., poor string matching) can allow an attacker's domain to pass the check3939.
        
    - _Connection to Previous Topics:_ Understanding the **`Referer` Header** (a networking basic) is crucial here40404040.
        
2. **Content-Type Check (JSON Assumption)**41:
    
    - **Defense Mistake:** Developers sometimes mistakenly believe that requiring the request body to be in a specific format, like **JSON** (via the `Content-Type` header), is sufficient protection, ignoring the need for a CSRF token42.
        
    - **Bypass:** If the developer only checks for the presence of the `Content-Type` header but not the format's origin, the attacker can submit the request without the expected JSON type (e.g., as HTML) or by simply deleting/modifying the header43.
        

> **🚩 Flag for Further Research/Clarification:** The specific technical details of bypassing the **Referer Header** check, especially the case the speaker mentioned with the IBM bug, would require further study44444444.

---

### 4. 🧠 Memory Aids & Connections

- **Mnemonic for CSRF:** **C**an **S**omeone **R**equest **F**or (me)? (Highlights that the request is on behalf of the user.)
    
- **Connection to XSS (Cross-Site Scripting):** XSS can be an _enabling attack_. If a site has both XSS and a strong CSRF token, the XSS vulnerability could be used to **steal the CSRF token** from the victim's session and then perform the CSRF attack4545.
    

---

### 5. 📚 Glossary of New Terms

| **Term**                     | **Definition**                                                                                                                                                                     |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CSRF**                     | **Cross-Site Request Forgery** - An attack that coerces a victim's web browser into sending an undesired request to a web application in which they are currently authenticated46. |
| **CSRF Token**               | A unique, secret, and unpredictable value generated by the server and sent with every state-changing request to prevent CSRF attacks47.                                            |
| **Account Takeover (A-T/O)** | A high-severity attack where an unauthorized third party successfully gains control of a user's account48.                                                                         |
| **Exploit Code**             | The code (usually an HTML form) created by the attacker to initiate the malicious request49.                                                                                       |
| **Referer Header**           | An HTTP header that identifies the address of the page (or link) that referred the current request50505050.                                                                        |

---

### 6. ❓ Potential Exam Questions

1. **Scenario Analysis:** Describe the full attack chain required to achieve **Account Takeover** using a CSRF vulnerability. What function is typically targeted, and why is this method highly effective? 51
    
2. **Defense Mechanism:** Explain the concept of a **CSRF Token**, including how it is generated (mentioning `random bytes` and `MD5` as an example) and how the server uses it to prevent a forged request. 52525252
    
3. **Bypass Techniques:** A developer states, "Our system is safe from CSRF because all sensitive requests use JSON bodies." Is this statement accurate? Explain two ways a CSRF attack could still succeed, focusing on the **Content-Type** and **CSRF Token** logic. 53
    
4. **Hands-On:** Outline two different methods an attacker could use to steal a **Weak/Reusable CSRF Token** from a victim. 54545454