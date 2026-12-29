<p align="left">
  🌐 <strong>Language:</strong> <a href="./README.md">English</a> | <strong>العربية</strong>
</p>

<div dir="rtl">

# 🐧 01 - لينكس لمهندسي DevOps

مرجع عملي شامل (Cheat Sheet & Study Guide) لتعلم **Linux** من الأساسيات حتى إدارة الأنظمة في بيئات الإنتاج (Production)، ضمن رحلة **`devops-engineering-journey`**.

---

## 🗺️ خريطة المحتوى (Table of Contents)

### 1️⃣ الأساسيات والبنية والمراقبة (`fundamentals/`)

| الجزء | الملف | المواضيع المغطاة |
| ---: | :--- | ---: |
| **الجزء الأول** | [`fundamentals/01-basics-and-distros.ar.md`](./fundamentals/01-basics-and-distros.ar.md) | مفهوم Linux، الفرق بين Kernel و Distribution، مقارنة Ubuntu / Debian / RHEL |
| **الجزء الثاني** | [`fundamentals/02-architecture.ar.md`](./fundamentals/02-architecture.ar.md) | طبقات النظام، User Space vs Kernel Space، رحلة تنفيذ الأمر `ls -la` حتى العتاد |
| **الجزء الثالث** | [`fundamentals/03-system-inspection.ar.md`](./fundamentals/03-system-inspection.ar.md) | أوامر الفحص والمراقبة (`whoami`, `id`, `uname`, `uptime`, `free`, `df`, `htop`)، شرح Threads و Swap و `RES` vs `VIRT` |

### 2️⃣ نظام الملفات والتعامل معه (`filesystem/`)

| الجزء | الملف | المواضيع المغطاة |
| ---: | :--- | ---: |
| **الجزء الرابع** | [`filesystem/01-filesystem-hierarchy.ar.md`](./filesystem/01-filesystem-hierarchy.ar.md) | بنية الجذر `/`، الروابط الرمزية (`bin -> usr/bin`)، المجلدات الأساسية، `/etc/machine-id`، وتنظيف السجلات بأمان |
| **الجزء الخامس** | [`filesystem/02-files-and-directories.ar.md`](./filesystem/02-files-and-directories.ar.md) | أوامر الملفات والمجلدات (`pwd`, `ls -la`, `mkdir -p`, `cp`, `mv`, `less`, `tail`, `file`, `stat`) والفرق بين `>` و `>>` |

### 🔜 الأقسام القادمة

- مجلد [`permissions/`](./permissions/) — الصلاحيات، الملكية، `chmod`, `chown`, `umask`, و ACLs.
- مجلد [`processes/`](./processes/) — إدارة العمليات، الإشارات (`kill`, `SIGTERM`, `SIGKILL`)، والعمل في الخلفية.
- مجلد [`services/`](./services/) — إدارة الخدمات عبر `systemd` و `systemctl` و `journalctl`.

---

## 🎯 كيف تستخدم هذا المرجع؟

1. اقرأ الشرح النظري السريع وافهم **لماذا** يعمل النظام بهذه الطريقة.
2. طبّق أوامر كل قسم مباشرة في الـ Terminal (يفضل على VM أو حاوية Docker للتجربة الآمنة).
3. راجع قسم **⚠️ أخطاء شائعة وتنبيهات أمنية** لتجنب أخطاء بيئات الإنتاج.
4. نفّذ **التمرين العملي (Hands-on Lab)** وقارن نتيجتك بالنتيجة المتوقعة.
5. قبل أي مقابلة عمل، راجع قسم **خلاصة سريعة (TL;DR)** في نهاية كل ملف.

</div>

