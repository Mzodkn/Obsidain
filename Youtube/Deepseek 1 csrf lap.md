Of course! Here are your comprehensive, organized university lecture notes on **CSRF (Cross-Site Request Forgery)** based on the provided lab walkthrough.

***

### **Lecture Notes: CSRF (Cross-Site Request Forgery) Labs**

**Core Concept:** CSRF is an attack that tricks an authenticated user into unknowingly submitting a malicious request to a web application they are currently logged into. It exploits the trust a site has in the user's browser.

---

### **1. CSRF Attack Principle**

*   **The Victim:** A logged-in user of the target website (e.g., `vulnerable-website.com`).
*   **The Attacker's Goal:** Perform a state-changing action on behalf of the victim (e.g., change email, transfer funds).
*   **The Mechanism:** The victim is tricked into visiting a malicious webpage (hosted by the attacker) that automatically sends a forged request to the target website. The browser automatically includes the victim's session cookies with this request, making it appear legitimate to the application.

> **Simple Analogy:** You are logged into your bank. I send you a link that, when opened, automatically tells your browser to send a "transfer $1000 to my account" request to the bank. Your browser, still logged in, happily sends the request with your credentials.

---

### **2. Lab 1: CSRF with No Defenses**

#### **A. Vulnerability Analysis**
*   **Observation:** The `change-email` endpoint accepts a POST request with the new email address.
*   **Key Flaw:** **No CSRF token** is present in the request. The application performs the action based solely on the session cookie.
*   **Testing Defenses:**
    *   Removed `Referer` header → **Accepted**.
    *   Removed `Origin` header → **Accepted**.
    *   Changed `Content-Type` → **Accepted**.
    *   Conclusion: The application has no CSRF protections.

#### **B. Exploit Development**
*   **Technique:** Create an HTML form that submits to the vulnerable endpoint.
*   **Exploit Code (Basic Form):**
    ```html
    <html>
      <body>
        <form action="https://vulnerable-website.com/change-email" method="POST">
          <input type="hidden" name="email" value="attacker@gmail.com">
          <input type="submit" value="Click for a surprise!">
        </form>
      </body>
    </html>
    ```
*   **Improvement (Auto-Submit with JavaScript):** Eliminates the need for user interaction.
    ```html
    <html>
      <body>
        <form id="csrf" action="https://vulnerable-website.com/change-email" method="POST">
          <input type="hidden" name="email" value="attacker@gmail.com">
        </form>
        <script>
          document.getElementById("csrf").submit(); // Submits the form automatically
        </script>
      </body>
    </html>
    ```
*   **Attack Flow:** Victim visits the attacker's page → Form auto-submits → Victim's email is changed without their consent.

---

### **3. Lab 2: CSRF with Token Validation - Token Can Be Omitted**

#### **A. Vulnerability Analysis**
*   **Observation:** The `change-email` request now includes a `csrf` token parameter.
*   **Key Flaw:** The application checks the token **only if it is present**. If the parameter is removed entirely, the check is bypassed.
*   **Testing:**
    *   Sending a request with a wrong token → **Rejected**.
    *   Sending a request with the `csrf` parameter completely removed → **Accepted**.

#### **B. Exploit Development**
*   **Technique:** Create a CSRF form that simply **omits the `csrf` parameter**.
*   **Exploit Code:** Identical to Lab 1. The attacker doesn't need to guess or steal the token; they just don't include it.

---

### **4. Lab 3: CSRF with Referer Header Validation**

#### **A. Vulnerability Analysis**
*   **Observation:** The application checks the `Referer` header to ensure the request originates from its own domain.
*   **Key Flaw:** The validation can be bypassed if the attacker can make the `Referer` header appear legitimate.

#### **B. Bypass Techniques & Exploit Development**
*   **Technique 1: Using a Subdirectory**
    *   If the application checks for the presence of its domain name (e.g., `vulnerable-website.com`) anywhere in the `Referer`, the attacker can host their exploit on a path that includes the domain.
    *   **Exploit URL:** `http://attacker-website.com/vulnerable-website.com/exploit.html`
    *   The `Referer` for this page will be: `http://attacker-website.com/vulnerable-website.com/exploit.html`, which contains the required domain string.

*   **Technique 2: Using a URL Parameter**
    *   Similar to above, but including the target domain as a parameter.
    *   **Exploit URL:** `http://attacker-website.com/exploit.html?vulnerable-website.com`

*   **Technique 3: Using the `History.pushState()` API (if applicable)**
    *   Using JavaScript to manipulate the browser's history and URL bar to make the exploit page appear to be from the target domain (requires a specific misconfiguration).

> **Summary:** The core bypass idea is to **make the `Referer` header contain the target domain name** in a way that passes the application's flawed check.

---

### **5. Lab 4: CSRF with Token in Custom Header (Bypass via Method Change)**

#### **A. Vulnerability Analysis**
*   **Observation:** The application requires a CSRF token to be present in a **custom header** (e.g., `X-Csrf-Token`).
*   **Important Security Feature:** Browsers enforce the **Same-Origin Policy (SOP)** on custom headers. An attacker cannot set custom headers in a cross-site request using a simple HTML form.
*   **Key Flaw:** The application accepts the state-changing action via the **GET** method.

#### **B. Exploit Development**
*   **Technique:** Change the request method from POST to GET.
    *   Intercept the POST request in a proxy (like Burp Suite).
    *   Change the method to `GET` and remove the custom header.
    *   The request parameters (e.g., `email`) are moved into the URL as query parameters.
*   **Exploit Code (Using an `<img>` Tag):**
    ```html
    <img src="https://vulnerable-website.com/change-email?email=attacker@gmail.com" onerror="document.forms[0].submit()">
    ```
    *   When the page loads, the browser tries to fetch the image, sending a GET request to the change-email endpoint.
    *   The victim's session cookies are sent automatically.
    *   The email is changed.

#### **C. Alternative Exploit (Using a Form with method="GET")**
    ```html
    <form action="https://vulnerable-website.com/change-email" method="GET">
      <input type="hidden" name="email" value="attacker@gmail.com">
    </form>
    <script>document.forms[0].submit();</script>
    ```

---

### **6. Impact & Real-World Consequences**

*   **Account Takeover:** The primary impact demonstrated in the labs. By changing the victim's email address, an attacker can then perform a "password reset" and have the reset link sent to the new (attacker-controlled) email.
*   **Other Critical Actions:** CSRF can be used for any state-changing function:
    *   Changing account details (password, security questions).
    *   Unauthorized financial transactions.
    *   Posting content on behalf of the user (e.g., social media posts).
    *   Granting permissions to malicious applications.

---

### **Key Takeaways & Defense Summary**

1.  **CSRF is a Trust Exploitation Attack:** It exploits the browser's automatic sending of session credentials.
2.  **Defense is the Server's Responsibility:** Clients cannot protect themselves.
3.  **Primary Defense: Anti-CSRF Tokens**
    *   A unique, unpredictable token must be associated with the user's session.
    *   The token must be included in every state-changing request (via a hidden form field or custom header).
    *   The server must verify the token's presence and validity for every such request.
4.  **Additional Defenses:**
    *   **SameSite Cookies:** Setting the `SameSite=Strict` or `SameSite=Lax` attribute on session cookies prevents them from being sent in cross-site requests.
    *   **Referer/Origin Validation:** Can be used as a secondary defense but is often bypassable.
    *   **Require Re-Authentication:** For highly sensitive actions (e.g., password change, payment), require the user to re-enter their password.

---

### **Glossary**

*   **CSRF (Cross-Site Request Forgery):** An attack that forces an end user to execute unwanted actions on a web application in which they're authenticated.
*   **CSRF Token:** A secret, unique, and unpredictable value used by the server to validate that a request originated from an intended user interface.
*   **Referer Header:** An HTTP header that contains the address of the webpage that linked to the resource being requested.
*   **Same-Origin Policy (SOP):** A critical security mechanism that restricts how a document or script from one origin can interact with resources from another origin.
*   **State-Changing Request:** A request that modifies data on the server (e.g., POST, PUT, DELETE).

---

### **Thought-Provoking & Exam Questions**

**Discussion Questions:**
1.  Why is the Same-Origin Policy (SOP) ineffective at preventing CSRF attacks that use simple HTML forms?
2.  What is the fundamental difference between defending against CSRF using a token in a hidden form field versus a token in a custom header?
3.  If an application uses a CSRF token but also checks the `Referer` header, which defense is more robust and why?

**Potential Exam Questions:**
*   **Short Answer:** Describe a scenario where an attacker could bypass a CSRF token that is implemented in a hidden form field.
*   **Scenario:** An application requires a CSRF token in the `X-CSRF-Token` header for its `/transfer-funds` endpoint, which only accepts POST requests. Is this endpoint vulnerable to CSRF? Justify your answer.
*   **Long Answer:** Walk through the steps of exploiting a CSRF vulnerability to change a user's email address, assuming the application has no defenses.

***

### **Mind Map: CSRF Vulnerability & Exploitation**

```mermaid
graph TD
    A[CSRF Attack] --> B[Core Principle: Trust Exploitation];
    A --> C[Common Vulnerable Endpoints];
    A --> D[Exploit Creation];
    A --> E[Defense Bypass Techniques];

    B --> B1[User is Logged In];
    B --> B2[User Visits Malicious Page];
    B --> B3[Browser Sends Session Cookies];
    B --> B4[Server Trusts the Request];

    C --> C1[Change Email/Password];
    C --> C2[Financial Transactions];
    C --> C3[Post Content];
    C --> C4[Change Permissions];

    D --> D1[HTML Form];
    D --> D2[Auto-Submit with JavaScript];
    D --> D3[Image Tag with GET];
    D --> D4[AJAX Request];

    E --> E1[No CSRF Token];
    E --> E2[Token Can Be Omitted];
    E --> E3[Weak Referer Validation];
    E --> E4[State-Changing GET Requests];
```

These notes provide a structured breakdown of the CSRF labs. To solidify your understanding, it is highly recommended to practice these attacks in a controlled lab environment like the **PortSwigger Web Security Academy**.