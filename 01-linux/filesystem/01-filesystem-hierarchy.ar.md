<p align="left">
  🌐 <strong>Language:</strong> <a href="./01-filesystem-hierarchy.md">English</a> | <strong>العربية</strong>
</p>

<div dir="rtl">

# 🗂️ الجزء الرابع: نظام ملفات لينكس (Linux Filesystem Hierarchy)

> **المسار:** <span dir="ltr"><code>01-linux/filesystem/01-filesystem-hierarchy.ar.md</code></span>  
> **الهدف:** فهم بنية شجرة الملفات في Linux بدءاً من الجذر `/` وفق معيار **FHS (Filesystem Hierarchy Standard)**، وفهم الروابط الرمزية الحديثة، ووظيفة كل مجلد أساسي، وكيفية تنظيف السجلات (Logs) بأمان دون تعطيل الخدمات.

---

## 1. فلسفة Linux وبنية الجذر `/`

في Linux، **لا توجد أقراص `C:\` أو `D:\`** كما في Windows. كل شيء يبدأ من نقطة واحدة هي **الجذر `/` (Root Directory)**، وجميع الأقراص والشبكات والأجهزة تُربط (Mounted) كمجلدات داخل هذه الشجرة الواحدة.

</div>

<div dir="ltr">

```text
/  (Root Directory)
├── bin   -> usr/bin      (Symlink: أوامر المستخدم الأساسية)
├── sbin  -> usr/sbin     (Symlink: أوامر إدارة النظام)
├── lib   -> usr/lib      (Symlink: المكتبات المشتركة)
├── lib64 -> usr/lib64    (Symlink: مكتبات 64-bit)
├── boot/                 (النواة وملفات الإقلاع GRUB)
├── dev/                  (ملفات الأجهزة مثل /dev/sda و /dev/null)
├── etc/                  (ملفات إعدادات النظام والتطبيقات)
├── home/                 (مجلدات المستخدمين العاديين)
├── opt/                  (البرامج الإضافية/الطرف الثالث)
├── proc/                 (نظام ملفات افتراضي في الذاكرة لمعلومات النواة والعمليات)
├── root/                 (مجلد المنزل الخاص بالمستخدم الخارق root)
├── run/                  (بيانات وقت التشغيل Runtime: ملفات PID و Sockets)
├── srv/                  (بيانات الخدمات مثل مواقع الويب/FTP)
├── sys/                  (معلومات العتاد والأجهزة من النواة)
├── tmp/                  (ملفات مؤقتة تُحذف عادةً عند إعادة التشغيل)
├── usr/                  (البرامج والمكتبات والملفات التنفيذية للنظام)
└── var/                  (البيانات المتغيرة: السجلات Logs، قواعد البيانات، الكاش)
```

</div>

<div dir="rtl">

---

## 2. الروابط الرمزية الحديثة (Merged `/usr` Symlinks)

في توزيعات Linux الحديثة (مثل Ubuntu 20.04+، Debian 12، RHEL 8/9)، عند تشغيل `ls -la /` ستلاحظ روابط رمزية (Symbolic Links) تبدأ بحرف `l`:

</div>

<div dir="ltr">

```text
lrwxrwxrwx  1 root root  7 Apr 22  2024 bin -> usr/bin
lrwxrwxrwx  1 root root  7 Apr 22  2024 lib -> usr/lib
lrwxrwxrwx  1 root root  9 Apr 22  2024 lib64 -> usr/lib64
lrwxrwxrwx  1 root root  8 Apr 22  2024 sbin -> usr/sbin
```

</div>

<div dir="rtl">

**لماذا تم دمجها؟**
تاريخياً كان `/bin` و `/usr/bin` منفصلين لصغر حجم الأقراص القديمة. اليوم تم توحيد جميع الملفات التنفيذية والمكتبات داخل `/usr/` لتسهيل التحديثات وعمل Snapshots آمنة، مع الإبقاء على الروابط الرمزية (`bin -> usr/bin`) للحفاظ على التوافقية مع السكريبتات القديمة (مثل `#!/bin/bash`).

---

## 3. شرح المجلدات الأساسية بالتفصيل

| المجلد / المسار | الوظيفة الأساسية | أمثلة عملية مهمة في DevOps |
| :--- | ---: | ---: |
| **`/home`** | مجلدات المنزل (Home Directories) لجميع المستخدمين العاديين. | `/home/devops/.ssh/authorized_keys` |
| **`/root`** | مجلد المنزل الخاص بالمستخدم الخارق **`root`** فقط (معزول عن `/home` لضمان توفره حتى لو كان `/home` على قرص منفصل). | `/root/.bashrc`, `/root/.ssh` |
| **`/etc`** | جميع ملفات الإعدادات (Configuration Files) النصية للنظام والخدمات. | `/etc/passwd`, `/etc/hosts`, `/etc/ssh/sshd_config`, `/etc/nginx/`, `/etc/os-release` |
| **`/var`** | البيانات المتغيرة (Variable Data) التي تنمو وتنكمش باستمرار أثناء عمل الخادم. | `/var/log/`, `/var/lib/docker/`, `/var/cache/` |
| **`/var/log/journal`** | المكان الذي يخزن فيه **`systemd-journald`** سجلات النظام الثنائية (Binary Logs) بشكل دائم على القرص. | يُدار ويُقرأ عبر أداة `journalctl` فقط. |
| **`/proc`** | **نظام ملفات افتراضي (Virtual Filesystem)** موجود في الـ RAM فقط (لا يستهلك مساحة قرص). يعرض حالة النواة والعمليات الحية. | `/proc/cpuinfo`, `/proc/meminfo`, `/proc/<PID>/status` |
| **`/dev/null`** | "الثقب الأسود" في Linux (Null Device). أي بيانات تُرسل إليه يتم التخلص منها فوراً بصمت. | إخفاء رسائل الخطأ: `find / -name "*.conf" 2>/dev/null` |
| **`/opt`** | مخصص لتثبيت حزم الطرف الثالث (Third-party / Optional Software) المستقلة عن مدير حزم التوزيعة. | `/opt/prometheus`, `/opt/datadog-agent`, `/opt/google` |
| **`/boot`** | يحتوي على نواة Linux (`vmlinuz-*`)، وملف الإقلاع الأولي (`initrd.img-*`)، ومحمّل الإقلاع (`grub/`). | امتلاء `/boot` يمنع تحديث النواة، وحذفه يمنع إقلاع الخادم! |

---

## 4. ما هو `/etc/machine-id` ولماذا يهم مهندس DevOps؟

- **ما هو؟** ملف نصي يحتوي على معرّف فريد (32 حرفاً سداسياً عشرياً) يمثل هوية جهاز Linux هذا، يُولَّد تلقائياً عند التثبيت الأول للنظام.
- **من يستخدمه؟** يستخدمه `systemd-journald` (لتسمية مجلد السجلات داخل `/var/log/journal/<machine-id>`), و `DHCP` (في بعض الإعدادات للحصول على عنوان IP)، وأدوات المراقبة والـ Networking.
- **معلومة ذهبية في السحابة والـ VMs:** عند عمل **Clone** لقالب VM (مثل VMware أو Cloud Image)، إذا لم تقم بتصفير `/etc/machine-id` قبل الاستنساخ، ستحصل جميع الخوادم المستنسخة على **نفس الهوية** مما قد يسبب **تعارض عناوين IP** عبر DHCP!

</div>

<div dir="ltr">

```bash
# الطريقة القياسية لعرضه
cat /etc/machine-id

# عند تجهيز قالب VM (Template) قبل الاستنساخ فقط:
sudo truncate -s 0 /etc/machine-id
```

</div>

<div dir="rtl">

---

## 5. تنظيف السجلات (Logs) بطريقة آمنة في Production

عندما يمتلئ القرص بسبب السجلات في `/var/log`، **إياك وحذف الملفات النشطة بالأمر `rm`!** استخدم الطرق الآمنة التالية:

### أ. تنظيف سجلات `systemd-journald` (`/var/log/journal`)

</div>

<div dir="ltr">

```bash
# 1. فحص المساحة التي تستهلكها سجلات journald حالياً
journalctl --disk-usage

# 2. تقليص السجلات بحيث لا تتجاوز 100 ميجابايت
sudo journalctl --vacuum-size=100M

# 3. أو الاحتفاظ بسجلات آخر 7 أيام فقط
sudo journalctl --vacuum-time=7d
```

</div>

<div dir="rtl">

### ب. تفريغ ملف سجل نصي نشط (مثل Nginx أو تطبيق يعمل حالياً)

</div>

<div dir="ltr">

```bash
# تفريغ محتوى الملف إلى 0 بايت مع الحفاظ على الملف والـ Inode والـ File Descriptor
sudo truncate -s 0 /var/log/app/application.log
```

</div>

<div dir="rtl">

**لماذا `truncate -s 0` وليس `rm`؟**
عندما تحذف ملف سجل مفتوحاً بواسطة خدمة تعمل (مثل `nginx` أو `java`) باستخدام `rm`:

1. يختفي اسم الملف من المجلد، **لكن العملية ما زالت تمسك بالملف (Open File Descriptor)**.
2. **لا تتحرر المساحة على القرص** (`df -h` يبقى ممتلئاً!) حتى تعيد تشغيل الخدمة.
3. أما `truncate -s 0` فيُفرغ حجم الملف إلى `0` بايت فوراً وتتحرر المساحة في نفس اللحظة دون الحاجة لإعادة تشغيل الخدمة!

---

## ⚠️ أخطاء شائعة وتنبيهات أمنية (Gotchas & Best Practices)

1. **الفرق بين `root` و `/root` و `/`:**
   - لا تخلط بين `cd /` (الذهاب لجذر النظام) و `cd /root` (الذهاب لمنزل المستخدم الخارق `root`).
2. **عدم حذف ملفات الـ Logs النشطة بأمر `rm`:**
   - استخدم دائماً `truncate -s 0` للملفات النصية، و `journalctl --vacuum-size` لسجلات `journald`، وفعّل `logrotate` للحل الدائم.
3. **عدم لمس `/var/lib` يدوياً:**
   - مجلد `/var/lib` يحتوي على البيانات الحساسة وحالة البرامج (قواعد بيانات PostgreSQL/MySQL، حاويات وصور Docker، قاعدة بيانات `dpkg`/`rpm`). أي حذف أو تعديل يدوي فيه قد يدمّر قواعد البيانات أو يكسر مدير الحزم.
4. **سبب بطء `du -sh /*` وكيف نتجنبه:**
   - المجلدان `/proc` و `/sys` أنظمة ملفات افتراضية، ومسحهما مع `/` يبطئ الأمر ويُنتج أخطاء `Permission denied`. استخدم دائماً:

</div>

<div dir="ltr">

```bash
sudo du -shx /* 2>/dev/null | sort -h
```

</div>

<div dir="rtl">

5. **العبث بـ `/boot` أو `/etc/fstab` دون نسخة احتياطية:**
   - أي خطأ في `/boot` أو `/etc/fstab` قد يمنع الخادم من الإقلاع نهائياً.

---

## 🧪 التمرين العملي (Hands-on Lab)

**الهدف:** استكشاف الروابط الرمزية في `/`، قراءة معلومات من `/proc`، اختبار `/dev/null`، وتجربة `truncate -s 0` بأمان على ملف سجل تجريبي.

</div>

<div dir="ltr">

```bash
# 1. إنشاء مجلد التمرين
mkdir -p ~/linux-lab/part04-filesystem

# 2. حفظ الروابط الرمزية الموجودة في الجذر /
ls -la / | grep '^l' > ~/linux-lab/part04-filesystem/root-symlinks.txt

# 3. قراءة معرّف الجهاز ومعلومات المعالج من /proc
cat /etc/machine-id > ~/linux-lab/part04-filesystem/machine-id.txt
grep -m 1 "model name" /proc/cpuinfo > ~/linux-lab/part04-filesystem/cpu-model.txt

# 4. محاكاة ملف log ضخم وتفريغه بأمان عبر truncate
printf '2026-12-29 INFO Sample log line\n%.0s' {1..100} > ~/linux-lab/part04-filesystem/demo.log
ls -lh ~/linux-lab/part04-filesystem/demo.log

truncate -s 0 ~/linux-lab/part04-filesystem/demo.log
ls -lh ~/linux-lab/part04-filesystem/demo.log

# 5. اختبار /dev/null لإخفاء أخطاء الصلاحيات
ls /root /etc/os-release 2>/dev/null
```

</div>

<div dir="rtl">

### النتيجة المتوقعة (Expected Output):

</div>

<div dir="ltr">

```text
-rw-r--r-- 1 devops devops 3.2K Dec 29 16:30 /home/devops/linux-lab/part04-filesystem/demo.log
-rw-r--r-- 1 devops devops    0 Dec 29 16:30 /home/devops/linux-lab/part04-filesystem/demo.log
/etc/os-release
```

</div>

<div dir="rtl">

### الهيكل الشجري النهائي:

</div>

<div dir="ltr">

```text
~/linux-lab/
└── part04-filesystem/
    ├── cpu-model.txt
    ├── demo.log          (حجمه الآن 0 بايت)
    ├── machine-id.txt
    └── root-symlinks.txt
```

</div>

<div dir="rtl">

---

## ⚡ خلاصة سريعة (TL;DR)

- كل شيء في Linux يبدأ من الجذر **`/`**؛ وفي التوزيعات الحديثة `bin -> usr/bin` و `sbin -> usr/sbin` و `lib -> usr/lib`.
- المجلد **`/etc`** للإعدادات، **`/var`** للبيانات المتغيرة والـ Logs، **`/proc`** ملفات افتراضية في الذاكرة، **`/opt`** لبرامج الطرف الثالث، **`/boot`** للإقلاع، و **`/dev/null`** للتخلص من المخرجات/الأخطاء.
- الملف **`/etc/machine-id`** هو الهوية الفريدة للنظام (يُصفَّر قبل استنساخ قوالب VMs).
- **تنظيف السجلات بأمان:** `journalctl --vacuum-size=100M` لسجلات النظام، و `truncate -s 0` لملفات الـ Logs النشطة — **ولا تستخدم `rm` عليها ولا تلمس `/var/lib` يدوياً**.

</div>

