This is a fantastic and very detailed walkthrough of **Server-Side Template Injection (SSTI)**, specifically focusing on a **Python/Flask (Jinja2)** environment, leading to **Remote Code Execution (RCE)**.

Here are your highly organized and comprehensive notes on the topic.

---

# 💻 Server-Side Template Injection (SSTI)

## I. Introduction and Core Concepts

### 1. **Definition and Mechanism**

- **What is SSTI?** SSTI occurs when an attacker can inject malicious code into a server-side template, allowing them to interfere with the template engine's rendering process1.
    
- **Vulnerable Component:** This vulnerability is tied to the **framework** and its template engine (e.g., Jinja in Python, Twig in PHP, FreeMarker in Java)2222.
    
- **Root Cause:** The application **parses** the user's input and places it directly into a template string, where it is then handled by the server as executable template code, rather than plain text3.
    
- **Impact:** A successful SSTI can lead to accessing server configurations, reading/writing files, or achieving **Remote Code Execution (RCE)**4.
    

### 2. **Initial Detection (The Oracle)**

The first step is to confirm that the input is being evaluated as a template expression.

- **Payload Test:** Inject a simple mathematical operation within the template syntax (e.g., `{{ 2 * 2 }}`). * **True Indicator:** If the output returns the result of the operation (e.g., **`4`**), the vulnerability exists5.
    

|**Template Engine**|**Common Test Payload**|**Expected Output (If Vulnerable)**|
|---|---|---|
|**Jinja2 (Python/Flask)**|`{{ 7 * 7 }}`|`49`|
|**Twig (PHP)**|`{{ 7 * 7 }}`|`49`|
|**ERB (Ruby)**|`<%= 7 * 7 %>`|`49`|

---

## II. Exploitation Path: RCE via Jinja2

The ultimate goal in SSTI is often **Remote Code Execution (RCE)**. This is achieved by accessing Python's built-in objects that allow command execution.

### 1. **The Core Object Access Chain (Python)**

The exploitation path relies on accessing the base class of any string object to reach the core Python runtime features.

1. **Access the Base Class:** Start by accessing an object that is available in the template scope (e.g., a simple string).
    
2. **Navigate to `object`:** Use the method `__class__` to get the object's class, then `__base__` (or `__bases__` 6) to navigate the inheritance chain until reaching the ultimate base class: **`object`**.
    
3. **Access Subclasses:** From `object`, use **`__subclasses__()`** to retrieve a huge list (an array) of all active classes in the current Python environment7.
    

#### **Payload Step-by-Step (Jinja2 Syntax):**

|**Step**|**Payload**|**Result/Goal**|
|---|---|---|
|**1.** Initial Access (e.g., via empty string)|`{{ "".__class__ }}` or `{{ [].__class__ }}` 8|Returns the `<class 'str'>` or `<class 'list'>` object9.|
|**2.** Get the Base Class|`{{ "".__class__.__mro__[2].__subclasses__() }}`|Navigates the Method Resolution Order (MRO) to find the base class (`object`) and then lists **all** available classes10.|
|**3.** **[Focus]** Find the `subprocess.Popen` Class|`__subclasses__()[278]`|Identify the index number (e.g., **`278`** or **`279`** in the lecture) of the **`subprocess.Popen`** class within the array11.|

### 2. **Achieving Remote Code Execution (RCE)**

Once the `Popen` class is located by its index, it can be instantiated (called) to execute system commands.

- **Target Class:** **`subprocess.Popen`**
    
    - **Function:** Allows execution of external commands and interaction with the operating system shell12.
        
- **Syntax for RCE:**
    
    1. Call the `Popen` class using the correct index (e.g., `[278]`).
        
    2. Provide the necessary arguments to the `Popen` constructor13:
        
        - **Command:** The OS command to execute (e.g., `id`, `ls`, `cat /etc/passwd`).
            
        - **`shell=True`**: Enables command execution through the system shell14.
            
        - **`stdout=-1`** or **`stderr=-1`**: Configuration related to input/output streams (required for some specific Python versions/environments)15.
            

|**Final RCE Payload Components**|**Purpose**|
|---|---|
|`[278]('id', shell=True)`|Instantiates the `Popen` object to run the `id` command16.|
|**`.communicate()`**|Executes the command and fetches the output from the standard output (stdout) stream, making the result visible to the attacker17.|

**Final Example Payload (Conceptual):**

```
{{ "".__class__.__mro__[2].__subclasses__()[278]('id', shell=True).communicate() }}
```

### 3. **Data Extraction Commands (Post-RCE)**

Once RCE is confirmed, the attacker can use standard Linux/shell commands to gather information:

- **`id`**: Shows the current user and group IDs (e.g., `uid=1000(user)`)18.
    
- **`ls`**: Lists files in the current directory (e.g., `app.py`, `Dockerfile`)19.
    
- **`cat [file]`**: Reads the contents of sensitive files (e.g., `cat /etc/passwd` or reading the source code itself, `cat app.py`)20.
    

---

## III. Defense Bypass Techniques

### 1. **Bypassing the Dot (`.`) Character**

- **Scenario:** Sometimes, Web Application Firewalls (WAFs) or sanitization functions block the use of the dot character (`.`) to prevent access to object properties (e.g., `__class__` is blocked)21.
    
- **Bypass Technique:** Use the **`__getattr__`** method with pipe (`|`) and attribute name in parentheses (`()`)22.
    
    - **Standard Syntax:** `obj.property`
        
    - **Bypass Syntax:** `obj|attr('property')` 23
        
- **Application:**
    
    - Instead of `"".__class__`, you would use `""|attr('__class__')`24.
        

### 2. **Template Engine Variations**

- The exact object index and payload syntax will **vary** between different template engines (Jinja, Twig, etc.) and even minor Python version changes252525.
    
- **Conclusion:** Understanding the **exploitation concept** (find an object $\rightarrow$ get base class $\rightarrow$ list subclasses $\rightarrow$ find RCE primitive) is more critical than memorizing specific payloads26.
    

---

## IV. Study Aids and Summary

### 📝 **Glossary of New Terms**

|**Term**|**Definition**|
|---|---|
|**SSTI**|**Server-Side Template Injection**. A vulnerability where user input is executed as template code on the server.|
|**Jinja2**|A popular template engine for the Python web framework **Flask**.|
|**`__subclasses__`**|A Python object method that returns a list of all active classes currently loaded in the Python runtime.|
|**`subprocess.Popen`**|A Python class used to execute a child program in a new process, essential for achieving RCE.|
|**`communicate()`**|A method used after calling a process (like `Popen`) to read its output (stdout/stderr).|
|**RCE**|**Remote Code Execution**. The ultimate goal of SSTI, allowing an attacker to run arbitrary commands on the server.|
|**`|attr('prop')`**|

### 🧠 **Memory Aid (Mnemonic)**

- **C**an **B**ase **S**ubclasses **P**lay **C**ommands:
    
    - **C**lass $\rightarrow$ **B**ase $\rightarrow$ **S**ubclasses $\rightarrow$ **P**open $\rightarrow$ **C**ommunicate
        

### 💡 **Potential Exam Questions**

1. **Exploitation Chain:** Describe the complete chain of Python object methods (`__class__`, `__base__`, `__subclasses__`, `subprocess.Popen`) required to transition from a successful SSTI detection (`{{ 2*2 }}`) to RCE on a Jinja2 template.
    
2. **Defense Bypass:** If a web application blocks the dot character (`.`) within template input, propose and justify a payload technique to successfully call the `__class__` property. 27
    
3. **Cross-Platform Comparison:** Briefly explain why an attacker cannot simply use the `Popen` class index (e.g., 278) discovered in a Python/Jinja2 environment to exploit an SSTI vulnerability in a PHP/Twig environment.
    

### 🔗 **Connections to Other Subjects**

- **Programming (Python):** This attack directly exploits the internal structure of Python's object-oriented system and inheritance (e.g., the **MRO** and `__base__` properties)28.
    
- **Operating Systems:** The final RCE stage (`subprocess.Popen`) is a direct interface with the server's OS shell, allowing interaction with the file system and user privileges.
    

## 🖼️ [Mind Map] Concept Diagram Structure

- **Center:** Server-Side Template Injection (SSTI)
    
- **Branch 1: Detection**
    
    - Sub-branch: The Oracle
        
    - Sub-branch: Payload Examples (Jinja `{{ 2*2 }}`, Twig)
        
- **Branch 2: RCE Exploitation (Jinja2 Path)**
    
    - Sub-branch: Get Base Object (`"".__class__`)
        
    - Sub-branch: Get All Classes (`__subclasses__()`)
        
    - Sub-branch: Find RCE Class (`subprocess.Popen` at index $\sim 278$)
        
    - Sub-branch: Execute (`.communicate('command')`)
        
- **Branch 3: Defense & Bypasses**
    
    - Sub-branch: Filtered Character (e.g., Dot `.` character)
        
    - Sub-branch: Bypass Method (`|attr('prop')`)
        
    - Sub-branch: Other Engines (Twig, ERB, etc.)