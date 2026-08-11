This is a great continuation! We'll now transition from the **theory of CSRF** to a **practical demonstration** of how the vulnerability is exploited and how a successful Account Takeover is performed in a lab environment.

---

# 📝 University Lecture Notes: Practical CSRF Attack Lab

## III. 🧪 Practical Application: CSRF Lab Walkthrough

This section documents a step-by-step lab demonstration showing the exploitation of a Cross-Site Request Forgery (CSRF) vulnerability leading to an **Account Takeover (A-T/O)**.

### 1. 🎯 Lab Objective and Initial Analysis

- **Goal:** To change the victim's account email without their consent and gain **Account Takeover**1.
    
- **Target Action:** Changing the user's registered email address2.
    
- **Target Endpoint:** The internal endpoint named `change-email`3.
    
- **Analysis of Valid Request:**
    
    - The request to change the email is captured (e.g., using **Burp Suite Repeater**)4.
        
    - **Initial Finding:** The request contains **no CSRF Token**5. This is the primary indicator of a potential CSRF vulnerability6.
        
    - _Observation:_ If an incorrect or non-existent email is submitted, the server responds with a specific error, confirming the logic flow7.
        

---

### 2. 🛡️ Defense Testing and Bypass

The next step is to test for any secondary defenses the server might be using, such as checking the `Referer` header.

- **Test 1: Referer Header Check**
    
    1. **Action:** The `Referer` Header is **removed** from the intercepted request8.
        
    2. **Hypothesis:** If the server is checking the `Referer` header for a trusted domain, removing it should trigger an error9.
        
    3. **Result:** **No errors** were returned after removing the header, indicating that the server is **not checking the Referer Header** (or the check is weak/disabled)10.
        
    
    - _Conclusion:_ The vulnerability is confirmed to be exploitable, as there is no token and no Referer check11.
        

---

### 3. 💣 Exploitation: Creating the Payload

Since the request to change the email is a simple, predictable request, it can be embedded into an HTML element that automatically triggers a request when the page loads.

- **Payload Mechanism:** Using an **HTML `<img>` tag**12.
    
    - The `<img>` tag sends a **GET request** to the URL specified in its `src` attribute when the page is loaded13.
        
    - **Connection to Previous Topics:** This leverages the browser's automatic inclusion of **session cookies** for the target domain14.
        
- **Malicious Code Structure (Simplified):**
    

HTML

```
<img src="https://vulnerable.site/change-email?email=attacker@example.com">
```

- **Required Parameter:** The request must include the malicious new email address (e.g., `attacker@example.com`) in the URL, replacing the legitimate email parameter15.
    

> **🖼️ Code Incorporation:** The lecturer demonstrated the use of an `<img>` tag to send the CSRF request16. In the notes, this code snippet should be included and highlighted as the **Exploit Code**.

---

### 4. ✅ Successful Account Takeover

When the victim loads the attacker's page containing the malicious `<img>` tag:

1. The victim's browser automatically sends the request (triggered by the `<img>` tag) to the `change-email` endpoint17.
    
2. The browser **automatically includes the victim's session cookies**18.
    
3. The server validates the cookies and executes the request, changing the victim's email to the attacker's email19.
    
4. **Final Step (A-T/O):** With the email now under their control, the attacker logs out (or waits for the victim to log out) and uses the **"Forgot Password"** function. The password reset link is sent to the attacker's new email, allowing them to **fully control the victim's account**20.
    

> **🔑 Mnemonic:** **C**hange **S**ecurity **R**equires **F**orgot. The most critical CSRF target is the function that controls **security** (like email/password), which leads to **Account Takeover** via the **Forgot Password** function.

---

## 5. 💡 Deeper Analysis and Resources

- **Thought-Provoking Question:** This lab used a GET request embedded in an `<img>` tag. How would the payload differ if the server _required_ a **POST** request, and what are the limitations/challenges for an attacker in that scenario? (Hint: Consider using a `<form>` tag with auto-submit JavaScript).
    
- **Connection to Penetration Testing:** The approach in the lab (identifying an action, capturing the request, checking for a token, testing for secondary defenses like `Referer`) is the standard **methodology** for testing any critical, state-changing function for a CSRF vulnerability21.
    
- **Flag for Further Research:** The lab was a simple case. Further practice is required to identify and bypass **different types of CSRF protections**, especially those involving **Referer Header validation logic** or **Weak/Reusable Tokens**22.
    
- **Suggested Resources:**
    
    - **PortSwigger Web Security Academy:** Practice the full suite of CSRF labs23. (Note: Don't look at the solution immediately; try to find the solution yourself first) 24.
        

---

## 6. 📝 Potential Exam Questions

1. **Lab Replication:** Detail the three critical steps a security professional would take (using a tool like Burp Suite) to test a new web application function (e.g., `change-username`) for a CSRF vulnerability.
    
2. **Critique the Defense:** In the lab, the server was vulnerable to A-T/O. Identify and explain the **single most critical defense mechanism** that the developers failed to implement for the `change-email` endpoint.
    
3. **Impact:** Explain why a CSRF vulnerability on a **non-critical** function (e.g., changing a display name) is considered low severity, but the same vulnerability on the **email change** function is classified as a **Critical** vulnerability resulting in Account Takeover.