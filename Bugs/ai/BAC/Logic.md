بناءً على ملاحظاتك السابقة، قمت بإعادة صياغة النوتس بأسلوب احترافي يجمع بين **الشرح التقني المكتوب** و**الخطوات العملية (Actionable Steps)** و**الأكواد الجاهزة**. هذا الأسلوب سيجعلك أسرع بكثير أثناء الـ Bug Bounty لأنك لن تحتاج للتفكير في "كيفية التجربة"، بل ستنفذ مباشرة.

إليك النموذج المطور لنوتس "Insecure Authentication":

---

# 🛡️ Vulnerability Category: Insecure Authentication

## 1. Password Reset Poisoning (Host Header Injection)

**الهدف:** خداع السيرفر ليرسل رابط استعادة كلمة المرور إلى سيرفر المهاجم بدلاً من السيرفر الأصلي.

### 🔍 الخطوات العملية (Checklist):

- [ ] اطلب استعادة كلمة مرور لبريد الضحية.
    
- [ ] اعترض الطلب (Intercept) باستخدام Burp Suite.
    
- [ ] قم بتعديل الهيدر `Host` أو إضافة هيدرز بديلة.
    

### 🧪 الـ Payloads للتجربة:

1. **تعديل مباشر:** تغيير `Host: example.com` إلى `Host: attacker.com`.
    
2. **استخدام هيدرز التوجيه:**
    
    HTTP
    
    ```
    X-Forwarded-Host: attacker.com
    X-Host: attacker.com
    X-Forwarded-Server: attacker.com
    ```
    
3. **الهيدر المزدوج (Duplicate Host):**
    
    HTTP
    
    ```
    Host: example.com
    Host: attacker.com
    ```
    

**النتيجة المتوقعة:** وصول إيميل للضحية يحتوي على: `https://attacker.com/reset?token=xyz123`.

---

## 2. Multi-Factor Authentication (MFA) Bypasses

**الهدف:** الدخول للحساب دون الحاجة لكود التحقق الثاني.

### 🛠️ تقنيات التجاوز:

- **Response Manipulation:** عند إدخال كود خطأ، غير الاستجابة (Response) من السيرفر:
    
    - _من:_ `{"success":false}`
        
    - _إلى:_ `{"success":true}` أو `{"status":"ok"}`
        
- **Direct Navigation:** حاول الدخول لروابط داخلية مباشرة مثل `/dashboard` أو `/settings` بعد إدخال الباسورد وقبل إدخال كود الـ MFA.
    
- **Broken Logic (Cookie Substitution):**
    
    أثناء عملية الـ MFA، تحقق من الكوكيز. إذا وجدتها هكذا: `Set-Cookie: verify=carlos`
    
    قم بتغييرها إلى: `Cookie: verify=admin`.
    

---

## 3. Rate Limit Bypass (Brute Force)

**الهدف:** كسر الحماية التي تمنع المحاولات المتكررة لتخمين الباسورد.

### 🚀 طرق التجاوز:

- **Header Spoofing:** أضف هذه الهيدرز في كل طلب مع تغيير الرقم (IP) في كل مرة:
    
    - `X-Forwarded-For: 127.0.0.1`
        
    - `X-Client-IP: 127.0.0.2`
        
    - `X-Real-IP: 127.0.0.3`
        
- **Null Byte / Padding:** جرب إضافة مسافة أو حرف غير مرئي لاسم المستخدم (مثلاً: `admin` ثم `admin%00`).
    
- **Response Analysis:** انتبه للفروقات الدقيقة في الاستجابة (Response Time). إذا كان السيرفر يأخذ وقتاً أطول عند تجربة "يوزر موجود" مقارنة بـ "يوزر غير موجود"، فهذا يعني وجود **Username Enumeration**.
    

---

## 4. Token Validation Flaws

**الهدف:** استغلال ضعف معالجة التوكن في المرحلة الثانية من استعادة الباسورد.

### 💻 نموذج الكود المصاب (Vulnerable Code):

PHP

```
// الموقع يتحقق من التوكن في الرابط فقط، لكنه لا يتحقق من صاحب الطلب في الـ POST
POST /password-reset/submit
Host: example.com

username=attacker&new-password=Hacked123!&token=valid_victim_token
```

**نصيحة للمراجعة:** تأكد دائماً أن السيرفر يربط التوكن (Token) باسم المستخدم (Username) في قاعدة البيانات ولا يقبل تغيير باسورد أي مستخدم آخر باستخدام توكن صحيح.

---

### 💡 لماذا هذا التنسيق أفضل؟

1. **رموز بصرية (Emojis):** تسهل على عينك التفريق بين المواضيع بسرعة.
    
2. **أكواد جاهزة:** يمكنك نسخ الـ Payloads مباشرة إلى Burp Suite.
    
3. **Checklists:** تضمن أنك لم تنسَ أي تجربة (Test Case) أثناء فحص الموقع.
    
4. **شرح الـ Logic:** يوضح لك "لماذا" تعمل هذه الثغرة، مما يساعدك في اكتشاف أنواع جديدة منها.
    

**هل تفضل إضافة قسم خاص بـ "أدوات مقترحة" لكل ثغرة؟** مثل استخدام `ffuf` للـ Brute Force أو `Turbo Intruder` للـ Race Conditions؟