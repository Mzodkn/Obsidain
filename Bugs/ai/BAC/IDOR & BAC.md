Of course! Here are your comprehensive, organized university lecture notes on **Broken Authentication & Access Control**.

***

### **Lecture Notes: Broken Authentication & Access Control**

**Core Concept:** These vulnerabilities occur when an application's mechanisms for verifying user identity (Authentication) and controlling what they can do (Access Control) are flawed, allowing attackers to compromise passwords, keys, session tokens, or exploit implementation flaws to assume other users' identities or privileges.

---

### **1. Brute Force Attacks**

#### **A. Definition & Concept**
*   A trial-and-error method used to decode sensitive data like passwords or PINs.
*   The attacker submits many guesses, typically automated with software, until the correct value is found.

#### **B. Types & Attack Vectors**

*   **Weak Passwords:**
    *   **Concept:** Users employ easily guessable passwords (e.g., `password`, `1234`, `admin`).
    *   **Exploitation:** Attackers use small, targeted wordlists to quickly guess credentials.
    *   **Key Point:** This is often considered a user behavior problem, but the system should enforce strong password policies.

*   **Denial-of-Service (DoS) via Brute Force:**
    *   **Concept:** Overwhelming a service (like a login endpoint) with a massive number of requests.
    *   **Impact:**
        *   Can crash the application or a specific service (e.g., chat functionality).
        *   Makes the service unavailable for legitimate users.
        *   **Example:** Sending thousands of messages to a user's chat can crash the mobile app.

*   **Account Lockout Mechanisms:**
    *   **Concept:** The application locks an account after a certain number of failed login attempts.
    *   **The Flaw:** An attacker can use this feature maliciously to lock out legitimate users by continuously attempting to log in to their accounts.
    *   **Real-World Impact:** This is a form of Denial-of-Service against a specific user.

---

### **2. One-Time Password (OTP) Vulnerabilities**

#### **A. What is OTP/2FA?**
*   A second layer of security beyond a password (e.g., a code sent via SMS).
*   **Purpose:** To verify that the person logging in is the legitimate owner of the account, even if the password is stolen.

#### **B. Common OTP Vulnerabilities**

*   **1. Brute-Forcible OTP:**
    *   **Scenario:** The OTP is a short, numeric code (e.g., 4 digits = 10,000 possibilities).
    *   **Exploitation:** If there is no rate limiting, an attacker can automate requests to try all possible codes.
    *   **Defense:** Implement rate limiting and use longer, alphanumeric codes.

*   **2. Acceptance of Old/Expired OTPs:**
    *   **Scenario:** The system accepts an OTP that was generated in the past but has already been used or should have expired.
    *   **Impact:** If an attacker steals an old OTP, they can reuse it to gain access.

*   **3. Fixed OTP per User:**
    *   **Scenario:** A user is assigned a static, unchanging OTP.
    *   **Flaw:** If the OTP is discovered, the account is permanently compromised. Defeats the entire purpose of a *One-Time* Password.

*   **4. Long OTP Validity Window:**
    *   **Scenario:** An OTP is valid for an excessively long time (e.g., 24 hours).
    *   **Risk:** Gives an attacker a large time window to steal and use the OTP.

*   **5. OTP Leaked in Response:**
    *   **Scenario:** The OTP token is returned in the server's response after a request (e.g., for a password reset).
    *   **Critical Flaw:** An attacker can intercept this response and use the token to take over the account without needing access to the user's email or phone.
    *   **Real-World Example:** A password reset endpoint that returns the reset token in the API response instead of only sending it via email.

*   **6. OTP Leaked in Client-Side Files:**
    *   **Scenario:** The OTP value is stored or visible within JavaScript files or other client-side resources.
    *   **How to Find:** Analyze the application's JavaScript code during runtime (using Developer Tools) to find where the OTP is validated or stored.

*   **7. Bypass via Response Manipulation:**
    *   **Scenario:** The client-side application checks the server's response (e.g., for a `success: true` flag or a `200 OK` status) to determine if the OTP was correct.
    *   **Exploitation:** Use a tool like Burp Suite to intercept the server's response (which says `success: false`) and change it to `success: true` before it reaches the client.
    *   **Impact:** The client application is tricked into believing the correct OTP was entered, potentially granting access to sensitive information or functions.

*   **8. Logic Flaw: Skipping the OTP Step:**
    *   **Scenario:** After initial login, the application creates a session. If the user directly navigates to a post-login page (e.g., `/profile`) instead of the OTP entry page, the OTP check is skipped.
    *   **Flaw:** The application fails to verify that the user completed the 2FA step on every privileged request.

---

### **3. Insecure Direct Object References (IDOR) - Revisited & Advanced**

#### **A. Core Concept Recap**
*   **Definition:** Accessing an object (file, database record) by manipulating a reference to it (ID, key, filename) without proper authorization checks.
*   **Simple Example:** Changing `download.php?file_id=1` to `file_id=2` to download another user's file.

#### **B. Impact & Business Context**
*   The severity of an IDOR vulnerability is determined by its **Business Impact**.
*   **Low Impact:** Accessing another user's basic profile information.
*   **Critical Impact:** Accessing financial records, transaction history, salary information, or personal identification data. For a bank, this is a critical vulnerability.

#### **C. Advanced IDOR Techniques**

*   **Horizontal Privilege Escalation:** Accessing data of another user at the same privilege level (e.g., user A views user B's email).
*   **Vertical Privilege Escalation:** Accessing functions or data reserved for higher-privileged users (e.g., a normal user accessing an admin panel).
*   **Mass IDOR via Brute Force:** If object references are sequential (1, 2, 3...), an attacker can brute-force all possible IDs to download every file on the server.
*   **Parameter Pollution:** Changing the file extension in an API endpoint (e.g., from `/api/user/123` to `/api/user/123.json`) can sometimes return data in a different, more revealing format.

---

### **4. Forced Browsing**

#### **A. Definition**
*   Accessing files or directories by guessing their names or paths instead of following legitimate links within the application.

#### **B. Methodology**
*   Use **wordlists** (e.g., `SecLists`) containing common filenames (`admin.php`, `config.txt`), directories (`/admin`, `/backup`), and API endpoints.
*   Automate the process with tools to brute-force these paths.

#### **C. Examples**
*   Directly accessing `https://site.com/admin` despite no link to it.
*   Finding a backup file (`backup.zip`) or configuration file (`.env`) that was left in a web-accessible directory.
*   Bypassing authentication by directly accessing an internal dashboard page after login, skipping any post-login security checks.

---

### **5. Other Common Vulnerabilities**

*   **Use of Default Credentials:** Applications or admin panels left with default passwords (e.g., `admin:admin`). Always check for these during reconnaissance.
*   **Weak Token Generation:** Session or password reset tokens that are predictable (e.g., based on the current time). If an attacker can figure out the pattern, they can generate valid tokens for any user.

---

### **Key Takeaways & Summary**

1.  **Broken Authentication** revolves around weaknesses in proving user identity (passwords, OTPs, sessions).
2.  **Broken Access Control** revolves around failures in enforcing what authenticated users are allowed to do (IDOR, Forced Browsing).
3.  **Think Like the Application:** Understand how the app identifies you (Authentication) and then how it decides what you can see/do (Access Control). Flaws in this logic chain are where vulnerabilities lie.
4.  **Impact is King:** The business context determines the severity of a vulnerability. Accessing financial data is almost always critical.

---

### **Glossary**

*   **Authentication:** Verifying "who you are."
*   **Access Control:** Determining "what you are allowed to do."
*   **Brute Force Attack:** An automated method of guessing credentials.
*   **OTP/2FA (One-Time Password / Two-Factor Authentication):** A second, temporary credential for verifying identity.
*   **IDOR (Insecure Direct Object Reference):** An access control flaw where a user can access unauthorized objects by manipulating references.
*   **Rate Limiting:** A defense mechanism that limits the number of requests from a single source.
*   **Forced Browsing:** Accessing resources by directly requesting URLs instead of following links.

---

### **Thought-Provoking & Exam Questions**

**Discussion Questions:**
1.  What is the fundamental difference between a brute-force attack causing a Denial-of-Service and one aimed at cracking a password?
2.  Why is a "fixed OTP" considered a critical vulnerability, and how does it undermine the purpose of two-factor authentication?
3.  An IDOR vulnerability allows you to view another user's email address. How would you argue the severity of this finding to a company that doesn't think it's a serious issue?

**Potential Exam Questions:**
*   **Short Answer:** Name three common vulnerabilities in OTP implementations.
*   **Scenario:** A password reset endpoint returns a success message along with the reset token in the JSON response. What vulnerability is this, and what is the attack scenario?
*   **Long Answer:** Describe the process of exploiting an IDOR vulnerability in a file download function. How could an attacker leverage this to access all files on the server?

***

### **Mind Map: Broken Authentication & Access Control**

```mermaid
graph TD
    A[Broken Auth & Access Control] --> B[Broken Authentication];
    A --> C[Broken Access Control];

    B --> B1[Brute Force Attacks];
    B1 --> B1a[Weak Passwords];
    B1 --> B1b[DoS via Brute Force];
    B1 --> B1c[Account Lockout Abuse];

    B --> B2[OTP Vulnerabilities];
    B2 --> B2a[Brute-Forcible Code];
    B2 --> B2b[Acceptance of Old OTPs];
    B2 --> B2c[OTP Leaked in Response];
    B2 --> B2d[Client-Side Bypass];

    C --> C1[IDOR];
    C1 --> C1a[Horizontal Escalation];
    C1 --> C1b[Vertical Escalation];
    C1 --> C1c[Mass Data Extraction];

    C --> C2[Forced Browsing];
    C2 --> C2a[Directory Brute-Forcing];
    C2 --> C2b[Accessing Hidden Files/Endpoints];

    B --> B3[Default Credentials];
    C --> C3[Weak Token Generation];
```

These notes provide a structured breakdown of the lecture. To deepen your understanding, I recommend practicing these concepts on intentionally vulnerable platforms like **OWASP Juice Shop** or **PortSwigger's Web Security Academy**.