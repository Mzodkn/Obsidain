These notes cover a comprehensive lecture on **Cross-Site Scripting (XSS)**, its different types, and advanced exploitation techniques including a combination with CSRF.

---

# 🌐 Cross-Site Scripting (XSS)

## I. Introduction and Core Mechanics

### 1. **Definition and Impact**

- **XSS** is a vulnerability that allows an attacker to inject **client-side scripts** (usually **JavaScript**) into a web page viewed by other users.
    
- **Impact:** Attackers can steal cookies (session IDs), deface websites, redirect users, or perform actions on the user's behalf.
    

### 2. **Initial Detection and Required Characters**

- **Test Location:** Any input field where the input is reflected or stored and then displayed to a user. This includes Search bars, Names, Comments, Posts, and Messages1.
    
- **Testing Strategy:** Always use a **unique word** (not common words like "flex," which might be confused with CSS) to easily find the injected input in the page's source code2.
    
- **Essential XSS Characters:** Attackers need to ensure these characters are not filtered by the application:
    
    - **Single Quote** (`'`)
        
    - **Double Quote** (`"`)
        
    - **Opening/Closing HTML Tags** (`<` and `>`) 3
        

### 3. **Key JavaScript Elements in XSS**

- **`document.getElementById()`:** A standard JavaScript function used to retrieve an HTML element based on its `ID` attribute4.
    
- **`innerHTML`:** An HTML element property used, often in conjunction with `document.getElementById()`, to write content (including other HTML tags like `<h1>` or `<img>`) inside a specified HTML tag5.
    
    - **Summary:** Using `innerHTML` is dangerous because the browser handles the content as **executable HTML**, not as a plain string6. Its presence in application code is a strong indicator of a potential DOM XSS vulnerability7.
        

---

## II. Types of Cross-Site Scripting (XSS)

### 1. **Stored XSS (Persistent)**

- **Mechanism:** The malicious payload is permanently stored on the **server** (e.g., in a database)8.
    
- **Vector:** Comments, forum posts, or user profiles.
    
- **Execution:** Every time the vulnerable page is loaded, the stored script is retrieved from the server and executed in the victim's browser9.
    

### 2. **Reflected XSS (Non-Persistent)**

- **Mechanism:** The malicious payload is delivered via the **URL** (Query String) or input and is immediately **reflected** back to the user in the page response10.
    
- **Vector:** Search results pages (e.g., `search.php?query=<script>...`).
    
- **Execution:** Requires social engineering to trick a victim into clicking a malicious link11.
    

### 3. **DOM-Based XSS**

- **Mechanism:** The vulnerability exists entirely on the **Client-Side** (within the user's browser) due to vulnerable **JavaScript code**12.
    
- **Root Cause:** JavaScript code takes a user-controlled value (like a URL fragment) and prints it to the page without proper validation (e.g., using `innerHTML`)13.
    

### 4. **Blind XSS**

- **Mechanism:** This is a variant of **Stored XSS**, but the attacker **does not see the result** of the injection14.
    
- **Vector:** Input forms that send data to a back-end system (like a **feedback form** or administrative dashboard)15.
    
- **Detection:** Requires specialized payloads that attempt to communicate **out-of-band** (e.g., sending a request to an external server controlled by the attacker) to confirm if the script executed on the backend administrator's browser16.
    

---

## III. Advanced Exploitation Example: XSS and CSRF Combo

The lecture demonstrated an advanced attack that uses XSS to perform a **Cross-Site Request Forgery (CSRF)** action, specifically to change a victim's email address.

### 1. **The Attack Goal**

- **Objective:** Change the email address of any user who visits the attacker's malicious page, without the user seeing any visible change17.
    
- **Challenge:** Modern applications use **CSRF tokens** (unique, one-time secret values) to prevent this, meaning the attacker's script must **obtain and use** the valid token.
    

### 2. **Payload Stages (Using JavaScript/Fetch)**

The XSS payload executes a multi-step process:

1. **Stage 1: Obtain the CSRF Token** 18
    
    - The script first sends an HTTP GET request to the user's account settings page (e.g., `/my-account`).
        
    - It then parses the HTML response body from that request to **extract the valid, current CSRF token**19.
        
2. **Stage 2: Execute the Forgery** 20
    
    - The script sends a second, powerful **HTTP POST request** to the email change endpoint (e.g., `/change-email`).
        
    - This POST request includes the malicious data:
        
        - The **new email address**21.
            
        - The **extracted CSRF token** from Stage 122.
            
3. **Result:** The application, believing the request came from the legitimate user with a valid token, processes the request and changes the email23.
    
    - **Impact:** Any user visiting the vulnerable page is silently compromised24.
        

---

## IV. Study Aids and Next Steps

### 🧠 **Memory Aid (Mnemonic)**

- **S**ome **R**eally **D**angerous **B**ugs: **S**tored, **R**eflected, **D**OM, **B**lind (The four main types of XSS).
    

### ❓ **Thought-Provoking Questions**

1. In a Stored XSS attack, if the application is patched to sanitize the content, how would the attacker's existing payload in the database be handled by browsers that have cached the old, vulnerable version of the page?
    
2. **[Flag for Research/Clarification]** What are the most common JavaScript **sinks** (the location where data is written to the DOM) that lead to DOM XSS, beyond just `innerHTML`? (e.g., `document.write`, `location.href`).
    

### 💡 **Potential Exam Questions**

1. **Define and differentiate** between Reflected XSS and DOM XSS, explaining where the core vulnerability lies in each case (server vs. client-side code).
    
2. Describe the minimum two-step process a complex **XSS/CSRF** payload must execute to successfully change a user's sensitive account setting without being blocked by a standard CSRF token defense.
    

### 📚 **Further Research/Resources**

- **OWASP Top 10:** Specifically the "Injection" category and the XSS Prevention Cheat Sheet.
    
- **PortSwigger Web Security Academy:** XSS Labs (for hands-on practice, especially with the advanced CSRF/XSS combination).
    

### 📝 **Glossary of New Terms**

|**Term**|**Definition**|
|---|---|
|**`innerHTML`**|A JavaScript property used to get or set the HTML content of an element; dangerous because it executes HTML code.|
|**CSRF Token**|A unique, secret value used by web applications to verify that a request was intentionally generated by the authenticated user, not a malicious third party.|
|**DOM XSS**|Cross-Site Scripting attack executed solely within the browser's Document Object Model, often via vulnerable JavaScript.|
|**Out-of-Band**|Communication method used in Blind XSS where the injected script attempts to contact an external server to prove execution.|

---

## [Mind Map] Concept Diagram Structure