# **🎯 Lecture Notes: IDOR & Access Control Hunting - Live Bug Bounty Session**

## **📚 Executive Summary**
*Live demonstration of hunting Indirect Object References (IDOR) and Access Control vulnerabilities on Starbucks Singapore bug bounty program, focusing on methodology differences and practical testing approaches.*

---

## **1. 🎯 CORE CONCEPTS DISTINCTION**

### **🔍 Key Definitions**
- **IDOR (Insecure Direct Object Reference):**
  - **Failure:** Application doesn't validate user authorization for specific data objects
  - **Attack:** Accessing data you shouldn't see using valid identifiers
  - **Example:** Changing `user_id=123` to `user_id=124` to see another user's profile

- **Access Control Violations:**
  - **Failure:** Application doesn't validate user role for specific mechanisms/functions
  - **Attack:** Using functionality your role shouldn't access
  - **Example:** Regular user accessing admin panel functions

### **🎯 Impact & Importance**
- **Perfect for Beginners:** Contextual, hard to automate, often overlooked
- **Modern Relevance:** Cloud/SaaS apps prioritize data protection over traditional injection attacks
- **High Business Impact:** Direct access to customer data = "crown jewel" for attackers

---

## **2. 🛠️ TESTING METHODOLOGY**

### **📋 Pre-Testing Setup**
```bash
# Organization structure
mkdir video-notes
touch idor-notes.md
```

### **🔧 Essential Tools**
- **Burp Suite** (Proxy/Repeater)
- **Browser Dev Tools** (Storage analysis)
- **JWT.io** (Token analysis)
- **VS Code** (Note-taking)

### **👤 Account Strategy**
- **Multiple Accounts Required:** Use plus addressing (`email+demo1@domain.com`)
- **Self-Registration Preferred:** Look for programs with easy account creation
- **Documentation:** Track accounts, passwords, and unique identifiers

---

## **3. 🔍 IDOR HUNTING PROCESS**

### **📍 Step 1: Application Mapping**
- **Walk through all accessible pages**
- **Identify input vectors:** URL params, hidden fields, cookies, headers
- **Intercept all requests** with Burp Proxy

### **🎯 Step 2: Identify Data Access Mechanisms**
```markdown
## MECHANISMS IDENTIFIED
### Personal Information
- Read: GET /rewards/profile
- Update: POST /rewards/profile

### Payment Methods  
- Read: GET /rewards/api/card
- Create: POST /rewards/card/add

### Gift Cards
- Read: POST /rewards/api/cards (with filter)
- Search: POST /rewards/card/search
```

### **🔬 Step 3: Object Reference Analysis**

#### **Authentication Methods Found:**
1. **Session Token (`off` cookie):** No HTTP-only flag ⚠️
2. **JWT Access Token:** HS256 with short signature ⚠️

#### **Testing Approach:**
```bash
# 1. Minimize requests to essential components
# 2. Test token validation
# 3. Identify object identifiers
# 4. Attempt parameter manipulation
```

### **📊 Step 4: Gift Card IDOR Example**
```json
// Request to search gift cards
POST /rewards/card/search
{
  "cardNumber": "3949000000000000"
}

// Response contains sensitive card data
{
  "cardId": "12345",
  "cardNumber": "3949000000000000", 
  "balance": "$50.00",
  "status": "active"
}
```

**Vulnerability:** Changing `cardNumber` accesses different users' gift card data

---

## **4. 🎪 LIVE TESTING FINDINGS**

### **🚩 Security Pointers Identified**
1. **CSRF token present but not validated** on GET requests
2. **Session token lacks HTTP-only flag** - XSS weaponization risk
3. **JWT uses HS256** (symmetric) vs RS256 (asymmetric)
4. **Mixed authentication patterns** - some endpoints use session tokens, others use JWT
5. **Complex gift card objects** with sequential, predictable identifiers

### **🔍 Testing Results Summary**
| **Mechanism** | **Auth Method** | **IDOR Potential** | **Notes** |
|---------------|-----------------|-------------------|-----------|
| Profile Read | Session Token | ❌ Low | Uses secure `off` cookie |
| Profile Update | Session Token | ❌ Low | Email parameter ignored |
| Payment Cards | JWT Token | 🟡 Medium | JWT signature validated |
| Gift Card Search | JWT Token | ✅ High | Card number manipulation works |

---

## **5. 🧠 KEY INSIGHTS & METHODOLOGY**

### **💡 Testing Philosophy**
- **"Find complexity and tech debt"** - where different systems are stitched together
- **Look for mixed patterns** (session tokens + JWT in same app)
- **Identify sequential/predictable identifiers** for successful IDOR

### **📝 Note-Taking Structure**
```markdown
# PROGRAM: Starbucks Singapore
## POINTERS
1. CSRF token not validated on GET requests
2. Session token no HTTP-only flag

## ACCOUNTS
- demo1@email.com | password123
- demo2@email.com | password123

## MECHANISMS
### Personal Information
- Read: GET /rewards/profile (session token)

## OBJECTS  
### User Object
- Identifiers: nameId, sub (JWT claims)
```

### **🎯 Success Factors for IDOR**
1. **Predictable identifiers** (sequential numbers vs GUIDs)
2. **Client-controlled parameters** for data access
3. **Minimal server-side validation**
4. **Clear object boundaries** (user data, payment cards, etc.)

---

## **6. ❓ THOUGHT-PROVOKING QUESTIONS**

### **🤔 Analytical Questions**
1. Why might developers implement access control on some API methods but forget others?
2. How could you chain an IDOR vulnerability with other attack vectors?
3. What business impact makes gift card IDOR particularly valuable compared to profile data IDOR?

### **🔮 Prediction Questions**
1. Based on the mixed authentication patterns found, where would you expect to find the most vulnerabilities?
2. Why might the Singapore version have different security controls than the US version?

---

## **7. 🔗 CROSS-TOPIC CONNECTIONS**

### **🔄 Related Vulnerabilities**
- **JWT Vulnerabilities:** HS256 brute forcing, "none" algorithm, kid injection
- **XSS:** Session token without HTTP-only flag enables weaponization
- **Business Logic Flaws:** Gift card balance manipulation
- **API Security:** Mixed authentication patterns across endpoints

### **🏗️ Architectural Insights**
- **Microservices Complexity:** Different services may have inconsistent security controls
- **Legacy Integration:** JWT + session tokens suggest gradual modernization
- **Tech Debt:** Predictable identifiers often indicate rushed development

---

## **8. 📈 ASSESSMENT PREPARATION**

### **📝 Potential Exam Questions**
1. "Compare and contrast the testing methodology for IDOR vs Access Control vulnerabilities"
2. "Describe how you would prioritize which endpoints to test first in a large application"
3. "Explain why session tokens without HTTP-only flags represent a secondary risk"

### **🎯 Hands-On Scenarios**
- **Scenario 1:** Given a user profile endpoint, design test cases for IDOR
- **Scenario 2:** Analyze JWT token structure and identify potential weaknesses
- **Scenario 3:** Document findings in bug bounty report format

---

## **9. 🛡️ PREVENTION STRATEGIES**

### **🔒 IDOR Prevention**
- **Indirect References:** Use mapped, random values instead of direct database IDs
- **Authorization Checks:** Always validate user ownership before data access
- **Object-Level Access Control:** Implement consistent permission checks

### **🔐 Access Control Prevention**
- **Role-Based Access Control (RBAC):** Clear role hierarchies
- **Attribute-Based Access Control (ABAC):** Granular permissions for complex systems
- **Centralized Enforcement:** Single access control engine for all requests

---

## **10. 📊 VISUAL CONCEPT MAP**

```
IDOR Hunting Methodology
     ↓
Application Mapping → Identify Mechanisms → Analyze Authentication
     ↓                                      ↓
Document Objects   ←  Test Parameters    ← Minimize Requests
     ↓
Validate Impact & Report
```

---

## **✅ KEY TAKEAWAYS**

### **🎯 Methodology is Everything**
- **IDOR:** Focus on data object references and ownership validation
- **Access Control:** Focus on role permissions and mechanism access
- **Both require:** Careful note-taking, multiple test accounts, understanding application context

### **🚀 Success Factors**
1. **Patience and thoroughness** beat automated tools for these vulnerabilities
2. **Understanding application architecture** reveals the best attack surfaces  
3. **Business context** determines vulnerability impact and priority
4. **Mixed authentication patterns** often indicate security gaps

### **🔮 Part 2 Preview**
*Next session will focus on Access Control violations in applications with complex role-based systems, demonstrating how to bypass role restrictions and access privileged functionality.*


# **🎯 Lecture Notes: Access Control Violations & Advanced Testing Methodology**

## **📚 Executive Summary**
*Live demonstration of hunting Access Control vulnerabilities on Pantheon's bug bounty program, focusing on role-based access control (RBAC) testing methodology and thoughtful application analysis.*

---

## **1. 🎯 CORE CONCEPTS REVISITED**

### **🔍 Key Definitions Refined**
- **IDOR (Insecure Direct Object Reference):**
  - **Focus:** Accessing data you shouldn't see using valid identifiers
  - **Failure:** Application doesn't validate user authorization for specific data objects
  - **Example:** `user_id=123` → `user_id=124` to see another user's profile

- **Access Control Violations:**
  - **Focus:** Using functionality your role shouldn't access
  - **Failure:** Application doesn't validate user role for specific mechanisms/functions
  - **Example:** Regular user accessing admin panel functions

### **🎯 Modern Bug Bounty Mindset Shift**
```markdown
OLD MINDSET: Get foothold → Code execution → Infrastructure access
NEW MINDSET: Access customer data → Business impact → Higher bounties
```

**Why This Matters:**
- Cloud/SaaS applications prioritize data protection over traditional security
- Customer data = "Crown Jewel" for modern businesses
- Higher impact = Better bounties and faster triage

---

## **2. 🎯 TARGET SELECTION STRATEGY**

### **🔍 Ideal Programs for Access Control Testing**
- **Multiple User Roles:** Admin, Team Member, Developer, Auditor
- **Complex Collaboration Features:** Team workspaces, granular permissions
- **Self-Registration:** Easy account creation with plus addressing
- **Business-Critical Data:** Customer information, financial data

### **📋 Pantheon Case Study**
```markdown
## PROGRAM ANALYSIS
- Type: Web hosting platform (Drupal/WordPress)
- Complexity: High (multiple workspaces, team collaboration)
- Roles: Admin, Team Member, Developer, Unprivileged
- Registration: Free accounts with bug crowd email forwarding
```

---

## **3. 🛠️ TESTING METHODOLOGY**

### **📋 Pre-Testing Setup**
```bash
# Organization structure
mkdir access-control-notes
touch pantheon-notes.md
```

### **🔧 Essential Tools**
- **Burp Suite** (Proxy/Repeater/Comparer)
- **Browser Dev Tools** (Storage analysis)
- **VS Code** (Note-taking)
- **Multiple Browser Sessions** (Role management)

### **👥 Account Strategy**
```markdown
## TEST ACCOUNTS
- admin: arson+admin@bugcrowd.ninja
- team: arson+team@bugcrowd.ninja  
- developer: arson+dev@bugcrowd.ninja
- unprivileged: arson+view@bugcrowd.ninja
```

---

## **4. 🔍 APPLICATION MAPPING PROCESS**

### **📍 Step 1: Environment Identification**
```markdown
## WORKSPACE TYPES
### Personal Workspace
- Single user environment
- Limited functionality
- Admin role only

### Team Workspace  
- Multiple user collaboration
- Granular role permissions
- Full feature set
```

### **🎯 Step 2: Role Permission Analysis**
```markdown
## ROLE PERMISSIONS MATRIX
| Mechanism | Admin | Team Member | Developer | Unprivileged |
|-----------|-------|-------------|-----------|-------------|
| Delete Sites | ✅ | ❌ | ❌ | ❌ |
| Create Custom Upstream | ✅ | ❌ | ❌ | ❌ |
| Deploy to Live | ✅ | ✅ | ❌ | ❌ |
| Manage Team | ✅ | ❌ | ❌ | ❌ |
| Export Users | ✅ | ❌ | ❌ | ❌ |
```

### **🔬 Step 3: Mechanism Identification**
- **UI Analysis:** Button visibility, menu options, feature availability
- **HTTP Traffic:** GraphQL operations, API endpoints, traditional routes
- **Session Analysis:** Token structure, authentication methods

---

## **5. 🎪 LIVE TESTING FINDINGS**

### **🚩 Architecture Insights**
1. **GraphQL-Centric Design:** Most functionality through single endpoint
2. **Mixed Authentication:** Session tokens + potential custom implementation
3. **Workspace Isolation:** Personal vs. Team workspace boundaries

### **🔍 Session Token Analysis**
```markdown
## TOKEN STRUCTURE
Format: [user_id]:[session_id]:[signature?]
Example: abc123:def456:ghi789

Characteristics:
- Appears to be custom implementation
- Contains user ID in cleartext
- Potential signature validation
- No HTTP-only flag on some tokens
```

### **🎯 GraphQL Operation Testing**
```markdown
## TESTED OPERATIONS
### CMS Indexed Site List
- Purpose: Read workspace site data
- Access: All roles (expected)
- Impact: Low (benign operation)

### Export Users to CSV  
- Purpose: Export team member data
- Access: Admin only (properly restricted)
- Impact: High (sensitive data exposure)

### Current User ID
- Purpose: Get authenticated user info
- Access: All roles (expected)
- Impact: Low (user-specific data)
```

---

## **6. 🧠 THOUGHTFUL TESTING METHODOLOGY**

### **💡 Core Philosophy**
- **"Understand the application before testing it"**
- **Focus on business logic and user workflows**
- **Look for complexity and technical debt**
- **Document everything systematically**

### **📝 Note-Taking Structure**
```markdown
# PROGRAM: Pantheon
## ENVIRONMENTS
### Personal Workspace
- Single user
- Limited features

### Team Workspace  
- Multiple roles
- Full collaboration

## ROLES IDENTIFIED
### Admin
- Full permissions
- Can manage team and workspace

### Team Member
- Most functionality except destructive actions
- Cannot delete or manage team

### Developer
- Limited to development tasks
- Cannot deploy or manage team

## MECHANISMS TO TEST
### High Impact
- User role modification
- Team member export
- Site deletion

### Medium Impact  
- Deployment permissions
- Workspace settings modification
```

### **🎯 Success Factors**
1. **Patience and thoroughness** over speed
2. **Business context understanding** for impact assessment
3. **Systematic documentation** for comprehensive testing
4. **Multiple perspective analysis** (different roles)

---

## **7. ❓ THOUGHT-PROVOKING QUESTIONS**

### **🤔 Analytical Questions**
1. Why might developers properly restrict some GraphQL operations but miss others?
2. How does the business model influence what data is considered "sensitive"?
3. What compliance implications (GDPR, etc.) affect vulnerability impact assessment?

### **🔮 Prediction Questions**
1. Based on the mixed authentication patterns, where would you expect to find the most vulnerabilities?
2. Why might team workspaces have different security controls than personal workspaces?

---

## **8. 🔗 CROSS-TOPIC CONNECTIONS**

### **🔄 Related Testing Areas**
- **GraphQL Security:** Operation testing, introspection, batching attacks
- **Session Management:** Token analysis, fixation, hijacking
- **Business Logic Flaws:** Workflow bypasses, state manipulation
- **API Security:** Endpoint enumeration, method testing

### **🏗️ Architectural Patterns**
- **Microservices Complexity:** Different services may have inconsistent security
- **Technical Debt:** Mixed authentication suggests gradual modernization
- **Feature Flags:** Different workspace types may use same code with conditional logic

---

## **9. 📈 ASSESSMENT PREPARATION**

### **📝 Potential Exam Questions**
1. "Compare and contrast the testing methodology for IDOR vs Access Control vulnerabilities in a GraphQL-based application"
2. "Describe how you would prioritize access control testing in an application with multiple user roles"
3. "Explain why understanding business context is crucial for access control vulnerability impact assessment"

### **🎯 Practical Scenarios**
- **Scenario 1:** Given a role matrix, design test cases for each permission boundary
- **Scenario 2:** Analyze session token structure and identify potential weaknesses
- **Scenario 3:** Document access control findings in bug bounty report format

---

## **10. 🛡️ PREVENTION STRATEGIES**

### **🔒 Access Control Best Practices**
- **Centralized Authorization:** Single source of truth for permission checks
- **Role-Based Access Control (RBAC):** Clear, hierarchical role definitions
- **Attribute-Based Access Control (ABAC):** Granular permissions for complex systems
- **Deny-by-Default:** Explicit allow lists instead of block lists

### **🔐 Implementation Guidelines**
```markdown
## SECURE PATTERNS
1. Server-side validation for all operations
2. Consistent permission checking across all endpoints
3. Regular access control reviews and testing
4. Principle of least privilege enforcement
```

---

## **11. 📊 VISUAL METHODOLOGY MAP**

```
Access Control Testing Methodology
     ↓
Target Selection → Application Mapping → Role Analysis
     ↓                                      ↓
Mechanism Identification ← Session Analysis ← Environment Understanding
     ↓
Operation Testing → Impact Assessment → Reporting
```

---

## **✅ KEY TAKEAWAYS**

### **🎯 Methodology is Everything**
- **Access Control Testing:** Focus on role permissions and mechanism access
- **Thoughtful Approach:** Understand application before testing
- **Business Context:** Critical for impact assessment and prioritization

### **🚀 Success Factors**
1. **Comprehensive documentation** enables systematic testing
2. **Multiple test accounts** are essential for role-based testing
3. **Business understanding** determines vulnerability impact
4. **Patience and thoroughness** beat automated tools for logic vulnerabilities

### **🔮 Part 3 Preview**
*Next session will combine IDOR and Access Control testing on a desktop application, demonstrating how these vulnerability classes interact and compound impact.*

---

## **🧠 MEMORY AIDS & MNEMONICS**

### **🔤 Access Control Testing Principles (C.R.A.F.T.)**
- **C**ontext: Understand business purpose
- **R**oles: Map all user permissions
- **A**rchitecture: Identify technical implementation
- **F**lows: Test complete user workflows
- **T**horoughness: Document everything systematically

### **📚 Resource Recommendations**
- **OWASP Access Control Cheat Sheet**
- **GraphQL Security Best Practices**
- **Bug Bounty Methodology Guides**
- **Business Impact Assessment Frameworks**

---

**📌 Homework:** Select a bug bounty program with multiple user roles and begin mapping access control boundaries using this methodology. Focus on understanding the business context before starting technical testing.

**🎯 Final Insight:** "The most valuable vulnerabilities often come from understanding the application better than the developers who built it."