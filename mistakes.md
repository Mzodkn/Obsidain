 1- any random char try to crack it 
2- if you think about scenario do it
2- IF YOU THINK ABOUT SCENARIO DO IT
3- with  the tools you have to be specific and not relay on one or two ,,, or even three : )
- i wasn't using the right john-the-reaper 
- my DIR list wasn't good enough 
4- understand and read the documentation  
5- if i faced something or out of no ware text safe it 


- ? write and document every thing 
  your thought and your findings 


 تحليل وقراءة رائعة جداً! ملف الملاحظات الجديد لـ TryHackMe Pwn101 مذهل
  ومنظم بشكل ممتاز. لقد قمت بتحليل الدوال، وحساب الـ offsets، وتحديد
  الثغرات بذكاء شديد (خصوصاً في حسابات الكناري و الـ Integer Overflow).

  هناك بعض الأخطاء الإملائية والمفاهيمية البسيطة التي سأوضحها لك بالتفصيل
  لتجعل ملاحظاتك خالية تماماً من العيوب وصحيحة علمياً 100%.

  ---

  🔍 الملاحظات والتصحيحات بالتفصيل

  1️⃣ تسمية مسجلات المعالج (The ESB register Typo)
   * الخطأ: كتبت في عدة مواضع كلمة esb (مثال: "ترتيب الستاك ببدا ب esb
     --> eip").
   * التصحيح: لا يوجد مسجل في المعالج باسم ESB. أنت تقصد EBP (Base
     Pointer) في الأنظمة 32-bit أو RBP في 64-bit.
   * المفهوم الصحيح لمسجلات الستاك:
       * ESP / RSP: Stack Pointer (يشير إلى قمة الستاك).
       * EBP / RBP: Base Pointer (يشير إلى قاعدة الستاك للـ Frame
         الحالي).
       * EIP / RIP: Instruction Pointer (يشير إلى الأمر التالي الذي سيتم
         تنفيذه).

  ---

  2️⃣ التحدي الأول pwn101 (حقيقة دالة gets)
   * الخطأ: كتبت: "واستعمل gets ليخزن مخلات المستخدم فيه , لاكن عندن حد
     للمدخلات الي هو...gets ... اتذكر في حد ليها"
   * التصحيح: دالة gets() ليس لها أي حد للمدخلات على الإطلاق (No Bounds
     Checking)! هي تقرأ المدخلات حتى يضغط المستخدم Enter (Newline) أو تصل
     لـ EOF وتخزنها في الذاكرة دون النظر لحجم المتغير المستهدف.
       * لهذا السبب دالة gets() تعتبر من أخطر الدوال في لغة C وتم إزالتها
         تماماً من المعايير الحديثة للغة C11. الخطأ هنا ليس لأن المبرمج
         حدد 60 بايت، بل لأن البرنامج يثق بـ gets() التي تسمح لنا بكتابة
         ملايين البايتات وتجاوز الـ 60 بايت المخصصة للمتغير local_48.

  ---

  3️⃣ التحدي الثالث pwn103 (مشكلة محاذاة الـ Stack - MOVAPS Issue)
   * تنبيه مهم جداً لملاحظاتك: كود الـ Payload الخاص بك:

   1     pay = flat(b"a"*40, 0x0000000000401554)
      يعمل بنجاح محلياً في الغالب، لكن عند تشغيله على خادم TryHackMe (الذي
  يعمل بنظام Ubuntu حديث)، قد يواجه البرنامج Segmentation Fault مفاجئ عند
  استدعاء دالة system.
   * السبب: في أنظمة 64-bit، تشترط مكتبة glibc أن يكون الـ Stack محاذياً
     على 16-byte boundary (أي يقبل القسمة على 16) عند استدعاء دالة system
     (بسبب تعليمة معالجة الرسوميات movaps).
   * الحل: لتجنب هذا الكراش دائماً في تحديات الـ ROP بـ 64-bit، نقوم
     بإضافة عنوان أمر ret بسيط (Dummy Gadget) قبل عنوان الدالة المستهدفة
     لإعادة ضبط محاذاة الستاك (Stack Alignment):

   1     # ابحث عن عنوان أمر 'ret' في البرنامج باستخدام ropper أو
     ROPgadget
   2     ret_gadget = 0x0000000000401016 
   3     pay = flat(b"a"*40, ret_gadget, 0x0000000000401554)

  ---

  4️⃣ التحدي الرابع pwn104 (ميكانيكية عمل الـ Shellcode في الـ Stack)
   * كتابتك للـ Payload ممتازة وحساباتك دقيقة:

   1     pay = flat (nop, shell, offset , p64(rip))
   * توضيح متقدم: هل سألت نفسك لماذا لم يقم الـ Shellcode بتخريب نفسه
     أثناء التنفيذ؟
       * عندما يعود البرنامج عن طريق ret إلى الـ rip (الذي يشير لبداية
         الـ NOPs ثم الـ Shellcode)، يصبح مؤشر الستاك RSP يشير إلى مكان
         أعلى في الذاكرة (مباشرة بعد الـ p64(rip)).
       * عندما يبدأ الـ Shellcode بالعمل ويقوم بعمليات دفع للقيم في
         الستاك (push rsi, push rdi...)، فإنه يكتب في العناوين التي يشير
         إليها الـ RSP الجديد (وهي بعيدة عن مكان الـ Shellcode الحالي في
         الأسفل).
       * نصيحة للمستقبل: لو كان حجم الـ Buffer صغيراً جداً، والـ Shellcode
         قريب جداً من الـ RSP الحالي، فإن أول أمر push داخل الـ Shellcode
         قد يقوم بالكتابة فوق بقية الـ Shellcode وتخريبه. في تلك الحالات،
         يُنصح دائماً ببدء الـ Shellcode بأمر يقوم بإبعاد الـ RSP مثل:

   1         add rsp, 100  ; إبعاد مؤشر الستاك لتأمين عمليات الـ push

  ---

  5️⃣ التحدي السادس pwn106 (صيغة Format String)
   * الخطأ الإملائي: كتبت: "اذا ستعملنا p% بتطلع لينا قيم من الذاكرة"
   * التصحيح: الرمز الصحيح هو %p (وليس p%). الرمز %p يخبر دالة printf أن
     تقوم بطباعة القيم كمؤشرات ذاكرة (Hexadecimal Pointers).

  ---

  6️⃣ التحدي السابع pwn107 (حساب الكناري الخرافي! 🎯)
   * حسابك هنا مذهل جداً ويدل على فهم عميق للـ Calling Convention في
     معماريّة x86_64:
      > "نعساااااااااااااااااااااااااااااااااااااان
      > شكرا لجيميناي ذكرني بالعوارة بتاعت calling Convention الي بنطبع
  اول قيم الريجستري
      > rdi, rsi, rdx, rcx, r8, r9 ثم الستاك
      > ديل 6 متغيرات + 7 = 13"
   * تحليل الحساب:
       * المعالج يمرر أول 6 معاملات في الريجسترات (RDI, RSI, RDX, RCX,
         R8, R9).
       * الستاك يبدأ من الخلية السابعة فصاعداً في معاملات printf.
       * المسافة من بداية المتغير var_48 إلى الكناري عند rbp-0x8 هي 0x40
         - 0x8 = 0x38 (تساوي 56 بايت).
       * بقسمة 56 على 8 بايت (حجم الكلمة في 64-bit) نحصل على 7 خلايا.
       * إذاً الكناري يقع في الخلية رقم 7 في الستاك.
       * بجمع الـ 6 مسجلات الأولى مع الخلايا الـ 7 في الستاك: 6 + 7 = 13.
       * الكناري هو المعامل رقم 13 بالفعل! النتيجة صحيحة ومثبتة عملياً في
         الـ GDB بـ %13$lx. عمل عبقري وممتاز جداً!

  ---

  هل ترغب في أن أقوم بالدخول إلى الملف وتعديل هذه النقاط البسيطة (مثل
  تصحيح esb إلى ebp/rbp وتعديل الأخطاء الإملائية) لتصبح الملاحظات جاهزة
  ومثالية؟ أم تود تركها وتجربتها بنفسك؟
▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
 > dsf                                                                   
▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀

╭───────────────────────────────────────────────────────────────────╮
│ ✓  Ask User                                                       │
│                                                                   │
│ User answered:                                                    │
│   Clarification → can you rewitre every thing in english as my    │
│ terminal dosen't support arabic text                              │
╰───────────────────────────────────────────────────────────────────╯
  Translating & Rewriting Pwn101 Notes to English: 
  Rewrite tryhackme-pwn101.md entirely in English with all
  corrections applied.


✦ I will now rewrite and translate the entire tryhackme-pwn101.md file
  into English, incorporating all the corrections we discussed (such as
  correcting the CPU register names from esb to EBP/RBP, explaining how
  gets() behaves without bounds checking, fixing the format string symbol
  from p% to %p, adding stack-alignment ROP details, and keeping all
  instructions clear and professional).

  Steps Taken:
   1. File to Modify: /mnt/storage/Docs/Obsidian Vault/oscp/Binary
      Exploitation/tryhackme-pwn101.md
   2. Action: Overwriting the file with a comprehensive English version
      using the write_file tool.
   3. Reason: The terminal does not support Arabic text display, and we
      want to ensure the notes are conceptually flawless.

  Here is the updated note file content:


  -  WriteFile  tryhackme-pwn101.md → Rejected (+235, -282)

        1 + # TryHackMe - Pwn101 Writeups & Notes
        2
        2 - ## التحدي الاول  pwn101
        3 - شرح التحدي بحل نفسه
        3 + This room focuses on fundamental to intermediate binary
          exploitation techniques on Linux.
        4 +
        5 + ---
        6 +
        7 + ## Challenge 1: pwn101 (Basic Buffer Overflow)
        8 +
        9 + The challenge description hints at the vulnerability:
       10   ```
       11   This should give you a start: 'AAAAAAAAAAA'
       12
       13   Challenge is running on port **9001**
       14   ```
        9 - الي حصل بحصل في الداله لاساسية كالاتي وبسبب دالة setup
          يحصل buffer over flow
       15
       16 + ### Vulnerability Analysis
       17 +
       18 + Let's inspect the `main` function of the binary:
       19 +
       20   ```c
       21   void main(void)
       13 -
      ═══════════════════════════════════════════════════════════════
       22   {
       15 -   char local_48 [60]; //الحد 60 بايت للقرائة
      ═══════════════════════════════════════════════════════════════
       23 +   char local_48 [60]; // 60-byte buffer
       24     int local_c;
       25
       18 -   local_c = 0x539;
      ═══════════════════════════════════════════════════════════════
       26 +   local_c = 0x539; // 1337 in decimal
       27     setup();
       28     banner();
       29     puts(
       30        "Hello!, I am going to shopping.\nMy mom told me to
           buy some ingredients.\nUmmm.. But I have low memory
           capacity, So I forgot most of them.\nAnyway, she is
           preparing Briyani for lunch, Can you help me to buy those
           items :D\n"
       31         );
       32    puts("Type the required ingredients to make briyani: ");

       25 -   gets(local_48); //ناخد البينات من المستخدم (اتذكر في حد
          ليها )
      ═══════════════════════════════════════════════════════════════
       33 +   gets(local_48); // Vulnerable input function
       34     if (local_c == 0x539) {
       35      puts("Nah bruh, you lied me :(\nShe did Tomato rice
           instead of briyani :/");
       36                      /* WARNING: Subroutine does not return
           */
       40     system("/bin/sh");
       41     return;
       42   }
       35 -
      ═══════════════════════════════════════════════════════════════
       43   ```
       44
       38 - في البدايه المبرمج عمل حد الي هو 60بايت بس لحجم المتغير
          `local_48` و استعمل gets ليخزن مخلات المستخدم فيه , لاكن
          عندن حد للمدخلات الي هو     حرف
       39 - والمتغير الي اسمه local_c , البرنامج خزن قيمته في الستاك
       40 - لمن اتعدينا حد الكتابة للlocal_48  كلامنا وصل للمتغير دا
          وغير قيمته و الشرط الي ماكان في طريقه تطلع منه غيرناه
       41 - وفي النهاية البرنامج ادانا شيل :
       45 + The program allocates a 60-byte buffer for `local_48` on
          the stack, immediately followed by the integer variable
          `local_c` (initialized to `0x539`).
       46 + It takes user input using the highly dangerous
          **`gets()`** function.
       47
       43 - ## التحدي الثاني pwn102
       44 - نوع الملف
       45 - ```
       46 - ❯ file pwn102
       48 + > ⚠️ **Key Concept:** `gets()` performs **no bounds
          checking** at all. It reads input until a newline character
          or EOF is encountered, allowing us to write beyond the
          allocated 60 bytes of `local_48` and overwrite the adjacent
          `local_c` variable on the stack.
       49 +
       50 + By overwriting the value of `local_c` to any value other
          than `0x539`, we can bypass the `if` condition check and
          spawn a shell with `system("/bin/sh")`.
       51 +
       52 + ---
       53 +
       54 + ## Challenge 2: pwn102 (Targeted Stack Overwriting)
       55 +
       56 + ### File Information
       57 + ```bash
       58 + $ file pwn102
       59  pwn102: ELF 64-bit LSB pie executable, x86-64, version 1
           (SYSV), dynamically linked, interpreter
           /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0,
           BuildID[sha1]=2612b87a7803e0a8af101dc39d860554c652d165,
           not stripped
       60   ```
       49 - الحمايات:
      ════════════════════════════