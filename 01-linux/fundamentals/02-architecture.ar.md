<p align="left">
  🌐 <strong>Language:</strong> <a href="./02-architecture.md">English</a> | <strong>العربية</strong>
</p>

<div dir="rtl">

# 🏗️ الجزء الثاني: معمارية لينكس ورحلة تنفيذ الأوامر (Linux Architecture)

> **المسار:** <span dir="ltr"><code>01-linux/fundamentals/02-architecture.ar.md</code></span>  
> **الهدف:** فهم طبقات نظام Linux، والفرق بين User Space و Kernel Space، وتتبع الرحلة الكاملة لتنفيذ أمر بسيط مثل `ls -la` من لوحة المفاتيح حتى العتاد وعودة النتيجة إلى الشاشة.

---

## 1. طبقات نظام Linux (System Layers)

ينقسم نظام Linux معمارياً إلى منطقتين معزولتين للحماية والاستقرار:

1. **مساحة المستخدم (User Space):** تعمل فيها تطبيقاتك، الـ Terminal، الـ Shell، والمكتبات القياسية (مثل `glibc`). البرامج هنا **لا تستطيع** الوصول المباشر للعتاد (Hardware).
2. **مساحة النواة (Kernel Space):** تعمل فيها نواة Linux بصلاحيات كاملة لإدارة العتاد والذاكرة والملفات.

الوسيط الوحيد الآمن بينهما هو **واجهة نداءات النظام (System Call Interface - Syscalls)**.

</div>

<div dir="ltr">

```text
+-----------------------------------------------------------------------+
|  USER SPACE (Unprivileged - Ring 3)                                   |
|  +-----------------------+  +-------------------+  +---------------+  |
|  | Applications & Tools  |  |  Shell (bash/zsh) |  |  User Daemons |  |
|  | (ls, nginx, python)   |  |  inside Terminal  |  |  (sshd, etc.) |  |
|  +-----------+-----------+  +---------+---------+  +-------+-------+  |
|              |                        |                    |          |
|  +-----------v------------------------v--------------------v-------+  |
|  |             C Standard Library (glibc / musl)                   |  |
|  +----------------------------------+------------------------------+  |
+-------------------------------------|---------------------------------+
                                      |  System Calls (openat, read, write, execve)
+-------------------------------------v---------------------------------+
|  KERNEL SPACE (Privileged - Ring 0)                                   |
|  +-----------------------------------------------------------------+  |
|  |                    System Call Interface                        |  |
|  +----------------+-----------------+----------------+-------------+  |
|  | Process Mgmt   | Memory Mgmt     | VFS & FS       | Network     |  |
|  | (Scheduler)    | (Paging/Swap)   | (ext4, xfs)    | Stack (TCP) |  |
|  +----------------+-----------------+----------------+-------------+  |
|  |                    Device Drivers                               |  |
|  +----------------------------------+------------------------------+  |
+-------------------------------------|---------------------------------+
                                      |
+-------------------------------------v---------------------------------+
|  HARDWARE LAYER:  [ CPU ]   [ RAM ]   [ SSD / NVMe ]   [ NIC ]        |
+-----------------------------------------------------------------------+
```

</div>

<div dir="rtl">

---

## 2. رحلة تنفيذ الأمر `ls -la` خطوة بخطوة

عندما تكتب `ls -la` وتضغط `Enter`، تحدث الرحلة التالية خلال أجزاء من المللي ثانية:

| المرحلة | الطبقة | ماذا يحدث بالتفصيل؟ |
| ---: | ---: | ---: |
| **1. الإدخال** | Terminal Emulator | يستقبل الحروف `ls -la` من لوحة المفاتيح ويمررها عبر الـ Pseudo-Terminal (`pts`) إلى الـ Shell (`bash`). |
| **2. التحليل (Parsing)** | Shell (`bash`) | يفكك السطر إلى: اسم الأمر (`ls`) + الوسائط (`-la`). يتحقق أولاً هل هو Alias أو Built-in أم برنامج خارجي. |
| **3. البحث في `$PATH`** | Shell (`bash`) | يبحث عن الملف التنفيذي `ls` داخل المجلدات المذكورة في متغير البيئة `$PATH` بالترتيب، فيجده في `/usr/bin/ls`. |
| **4. إنشاء العملية** | Shell إلى Kernel | يستدعي الـ Shell نداء النظام `fork()` لإنشاء عملية فرعية (Child Process)، ثم `execve("/usr/bin/ls", ["ls", "-la"], env)` لتحميل وتشغيل برنامج `ls`. |
| **5. طلب قراءة المجلد** | `ls` إلى Kernel (Syscalls) | يستدعي برنامج `ls` نداءات نظام مثل `openat()` لفتح المجلد الحالي، و `getdents64()` لجلب قائمة الملفات، و `statx()` لجلب الصلاحيات والحجم والتاريخ لكل ملف (بسبب خيار `-l`). |
| **6. التعامل مع العتاد** | Kernel إلى Hardware | يترجم نظام الملفات الافتراضي (VFS) ومشغّل النظام (`ext4`/`xfs`) الطلب إلى قراءة كتل (Blocks) من القرص (SSD/NVMe) أو من الكاش في الذاكرة (Page Cache) إن كانت موجودة مسبقاً. |
| **7. الإخراج للـ Terminal** | Kernel إلى `ls` إلى Terminal | يرتب `ls` البيانات النصية ويستدعي `write(1, ...)` للكتابة إلى المخرج القياسي (`stdout`)، فيلتقطها الـ Terminal ويعرضها لك على الشاشة. |
| **8. إنهاء العملية** | `ls` إلى Shell | ينتهي `ls` عبر `exit_group(0)` (رمز خروج `0` يعني النجاح)، ويعود التحكم للـ Shell ليطبع المحث (Prompt) من جديد. |

---

## 3. أدوات عملية لرؤية المعمارية أثناء العمل

| الأمر | الوظيفة |
| :--- | ---: |
| `type ls` | يوضح هل الأمر Alias أم Built-in أم ملف تنفيذي خارجي. |
| `which ls` | يعرض المسار الكامل للملف التنفيذي الذي سيجده الـ Shell في `$PATH`. |
| `echo $PATH` | يعرض قائمة المجلدات التي يبحث فيها الـ Shell عن الأوامر. |
| `echo $?` | يعرض رمز الخروج (Exit Code) لآخر أمر (`0` = نجاح، غير الصفر = خطأ). |
| `strace -e trace=openat,getdents64,write ls -la` | يتتبع نداءات النظام (System Calls) الحقيقية التي يرسلها `ls -la` إلى النواة. |

</div>

<div dir="ltr">

```bash
# معرفة نوع ومكان الأمر ls
type ls
which ls

# استعراض متغير البحث PATH
echo "$PATH"

# فحص رمز الخروج لآخر أمر
ls -la > /dev/null
echo "Exit Code: $?"
```

</div>

<div dir="rtl">

---

## ⚠️ أخطاء شائعة وتنبيهات أمنية (Gotchas & Best Practices)

1. **الخلط بين الـ Terminal والـ Shell:**
   - **الـ Terminal** (مثل GNOME Terminal, iTerm2, Windows Terminal): هو مجرد نافذة لعرض النصوص واستقبال الإدخال.
   - **الـ Shell** (مثل `bash`, `zsh`, `sh`): هو البرنامج الذي يفسّر أوامرك ويتواصل مع النواة.
2. **الخلط بين `ls -ls` و `ls -la`:**
   - الأمر `ls -la`: يعرض **كل الملفات** بما فيها المخفية (التي تبدأ بنقطة `.`) بالتفصيل (`-l` = long format، `-a` = all).
   - الأمر `ls -ls`: لا يعرض الملفات المخفية! بل يضيف عمود حجم الكتل (Blocks) على اليسار (`-s` = allocated size in blocks).
3. **خطورة إضافة المجلد الحالي `.` في بداية `$PATH`:**
   - لا تضع `.` في `$PATH` (خصوصاً للـ `root`). إذا دخلت مجلداً يحتوي على ملف خبيث باسم `ls` وكتبت `ls`، سيُنفّذ الملف الخبيث بدلاً من `/usr/bin/ls`!
4. **كسر متغير `$PATH` بالخطأ:**
   - عند إضافة مسار جديد، استخدم دائماً `export PATH="$PATH:/new/path"` وليس `export PATH="/new/path"`؛ وإلا ستفقد جميع الأوامر الأساسية مثل `ls` و `cat` في تلك الجلسة!

---

## 🧪 التمرين العملي (Hands-on Lab)

**الهدف:** تتبع مسار الأمر `ls` وفحص نوع الأمر ورموز الخروج وتوثيقها في مجلد التمرين.

</div>

<div dir="ltr">

```bash
# 1. إنشاء مجلد التمرين
mkdir -p ~/linux-lab/part02-architecture

# 2. حفظ نوع الأمر ومساره ومسار البحث PATH
{
  echo "=== TYPE ==="
  type ls
  echo "=== WHICH ==="
  which ls
  echo "=== PATH ==="
  echo "$PATH"
} > ~/linux-lab/part02-architecture/command-lookup.txt

# 3. التحقق من رمز الخروج لأمر ناجح وأمر فاشل
ls /etc/os-release > /dev/null 2>&1
echo "Valid command exit code: $?" > ~/linux-lab/part02-architecture/exit-codes.txt

ls /nonexistent-path-123 > /dev/null 2>&1
echo "Invalid command exit code: $?" >> ~/linux-lab/part02-architecture/exit-codes.txt

# 4. عرض النتائج
cat ~/linux-lab/part02-architecture/command-lookup.txt
cat ~/linux-lab/part02-architecture/exit-codes.txt
```

</div>

<div dir="rtl">

### النتيجة المتوقعة (Expected Output):

</div>

<div dir="ltr">

```text
=== TYPE ===
ls is aliased to `ls --color=auto'
=== WHICH ===
/usr/bin/ls
=== PATH ===
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
Valid command exit code: 0
Invalid command exit code: 2
```

</div>

<div dir="rtl">

### الهيكل الشجري النهائي:

</div>

<div dir="ltr">

```text
~/linux-lab/
└── part02-architecture/
    ├── command-lookup.txt
    └── exit-codes.txt
```

</div>

<div dir="rtl">

---

## ⚡ خلاصة سريعة (TL;DR)

- **مساحة المستخدم (User Space)** معزولة عن **مساحة النواة (Kernel Space)** لحماية النظام؛ والتواصل الوحيد بينهما هو **System Calls**.
- رحلة `ls -la`: الـ **Terminal** ← الـ **Shell** (بحث في `$PATH`) ← `fork()`/`execve()` ← **System Calls** (`openat`, `getdents64`, `statx`, `write`) ← **النواة (VFS + Driver)** ← **العتاد (Hardware)** ← عودة النتيجة لـ `stdout`.
- تحقق من أصل أي أمر عبر `type` و `which`، وتأكد من نجاح الأوامر عبر `echo $?` (`0` = نجاح).
- انتبه: `ls -la` يعرض الملفات المخفية بالتفصيل، أما `ls -ls` فيعرض حجم الكتل بدون الملفات المخفية.

</div>

