<p align="left">
  🌐 <strong>Language:</strong> <a href="./02-files-and-directories.md">English</a> | <strong>العربية</strong>
</p>

<div dir="rtl">

# 📁 الجزء الخامس: التعامل مع الملفات والمجلدات (Files & Directories Operations)

> **المسار:** <span dir="ltr"><code>01-linux/filesystem/02-files-and-directories.ar.md</code></span>  
> **الهدف:** إتقان الأوامر اليومية للتنقل، إنشاء، نسخ، نقل، استعراض، وفحص الملفات والمجلدات في Linux، وفهم إعادة التوجيه (`>` مقابل `>>`) بأمان واحترافية.

---

## 1. جدول أوامر التعامل مع الملفات والمجلدات

| الأمر | الوظيفة | مثال عملي مباشر | ملاحظات مهمة |
| :--- | ---: | :--- | ---: |
| **`pwd`** | طباعة المسار الحالي الكامل (Print Working Directory). | `pwd` | استخدم `pwd -P` لإظهار المسار الحقيقي بدون روابط رمزية. |
| **`ls -la`** | عرض جميع الملفات (بما فيها المخفية `.`) بالتفصيل. | `ls -lah /var/log` | إضافة `-h` تجعل الأحجام مقروءة (`K`, `M`, `G`). |
| **`cd`** | تغيير المجلد الحالي (Change Directory). | `cd /etc/nginx` | `cd ~` أو `cd` للعودة للمنزل، `cd -` للعودة للمجلد السابق، `cd ..` للأعلى مستوى. |
| **`mkdir -p`** | إنشاء مجلد مع إنشاء أي مجلدات أب غير موجودة تلقائياً. | `mkdir -p app/{src,config,logs}` | لا يعطي خطأ إذا كان المجلد موجوداً مسبقاً. |
| **`touch`** | إنشاء ملف فارغ جديد، أو تحديث وقت التعديل لملف موجود. | `touch app/config/app.env` | يمكن إنشاء عدة ملفات دفعة واحدة: `touch a.txt b.txt`. |
| **`cp`** | نسخ الملفات والمجلدات. | `cp -r src/ backup/` | استخدم `-a` (Archive) للحفاظ على الصلاحيات والتواريخ والروابط، و `-i` للتأكيد قبل الاستبدال. |
| **`mv`** | نقل الملفات/المجلدات أو إعادة تسميتها (Rename). | `mv old.conf new.conf` | استخدم `mv -i` لتجنب الكتابة فوق ملف موجود بالخطأ. |
| **`cat`** | طباعة كامل محتوى ملف نصي صغير أو دمج عدة ملفات. | `cat /etc/hosts` | أضف `-n` لترقيم الأسطر. غير مناسب للملفات الضخمة! |
| **`less`** | تصفح الملفات الكبيرة صفحة بصفحة دون تحميلها كلها بالذاكرة. | `less /var/log/syslog` | اختصارات: `/` للبحث، `n` للنتيجة التالية، `G` لآخر الملف، `g` لأوله، `q` للخروج. |
| **`head`** | عرض أول `10` أسطر من الملف (افتراضياً). | `head -n 20 app.log` | ممتاز لمعاينة الترويسة (Header) في ملفات CSV و Logs. |
| **`tail`** | عرض آخر `10` أسطر من الملف، أو متابعته لحظياً. | `tail -n 50 -f app.log` | خيار **`-f`** (Follow) أساسي لمتابعة السجلات الحية أثناء الـ Debugging. |
| **`file`** | كشف النوع الحقيقي للملف (بناءً على محتواه وليس امتداده!). | `file /usr/bin/ls` | يكشف إذا كان الملف نصاً (ASCII) أم تنفيذياً (ELF) أم مضغوطاً (gzip) أم صورة. |
| **`stat`** | عرض البيانات الوصفية الكاملة (Metadata) للملف. | `stat /etc/hosts` | يعرض: الحجم، الـ Inode، الصلاحيات (Octal & Symbolic)، وأوقات `Access`, `Modify`, `Change`. |

---

## 2. إعادة التوجيه: الفرق بين `>` و `>>`

إعادة التوجيه (Output Redirection) تتيح لك حفظ مخرجات أي أمر داخل ملف بدلاً من طباعتها على الشاشة:

| العامل | السلوك | إذا لم يكن الملف موجوداً | إذا كان الملف موجوداً بالفعل |
| :--- | ---: | ---: | ---: |
| **`>`** | **استبدال كامل (Overwrite)** | ينشئ الملف ويكتب فيه. | ⚠️ **يمسح محتوى الملف القديم بالكامل** ويكتب الجديد مكانه! |
| **`>>`** | **إلحاق في النهاية (Append)** | ينشئ الملف ويكتب فيه. | ✅ **يحافظ على المحتوى القديم** ويضيف الجديد في نهاية الملف. |

</div>

<div dir="ltr">

```bash
# 1. إنشاء ملف جديد (أو استبدال محتواه بالكامل) باستخدام >
echo "Line 1: Server initialized" > deploy.log

# 2. إضافة سطر جديد في نهاية الملف دون حذف القديم باستخدام >>
echo "Line 2: Health check passed" >> deploy.log

# 3. عرض النتيجة
cat deploy.log
# Line 1: Server initialized
# Line 2: Health check passed
```

</div>

<div dir="rtl">

> 💡 **إضافة مفيدة للعمل اليومي:**
> - العامل `2> error.log`: توجيه **رسائل الخطأ فقط (`stderr`)** إلى ملف.
> - العامل `&> all.log` أو `> all.log 2>&1`: توجيه **المخرجات العادية والأخطاء معاً** إلى نفس الملف.

---

## ⚠️ أخطاء شائعة وتنبيهات أمنية (Gotchas & Best Practices)

1. **الفرق بين `ls -ls` و `ls -la`:**
   - الأمر `ls -la` يعرض الملفات المخفية (مثل `.env` و `.gitignore`) مع التفاصيل الكاملة.
   - الأمر `ls -ls` لا يعرض الملفات المخفية، بل يطبع حجم الكتل (Blocks) في العمود الأول.
2. **تجنب `rm -rf` أثناء التعلم (وحتى في Production بحذر شديد!):**
   - في Linux، الحذف بـ `rm` **نهائي ولا يذهب لسلة المحذوفات (Trash)**.
   - خطأ بسيط مثل مسافة زائدة في `rm -rf / tmp` قد يمسح النظام بالكامل!
   - **أفضل الممارسات:**
     - استخدم `rm -i` (يطلب تأكيداً) أو اختبر النمط بـ `ls` أولاً قبل حذفه.
     - عند حذف مجلد فارغ استخدم `rmdir`.
3. **مسح ملف إعدادات مهم بالخطأ عبر `>` بدلاً من `>>`:**
   - مثل كتابة `echo "127.0.0.1 app.local" > /etc/hosts` (ستمسح ملف `/etc/hosts` بالكامل!).
   - للحماية المؤقتة في جلستك، يمكنك تفعيل: `set -o noclobber` (يمنع `>` من الكتابة فوق ملف موجود).
4. **استخدام `cat` على ملف ضخم أو ملف Binary:**
   - تشغيل `cat` على ملف سجل بحجم `5GB` أو ملف تنفيذي قد يجمّد الـ Terminal أو يشوّه عرضه. افحص نوع الملف بـ `file` أولاً، وتصفح الملفات الكبيرة بـ `less` أو `head`/`tail`.
5. **نسيان خيار `-r` عند نسخ المجلدات بـ `cp`:**
   - الأمر `cp dir1 dir2` سيفشل للمجلدات؛ يجب استخدام `cp -r` أو `cp -a`.

---

## 🧪 التمرين العملي (Hands-on Lab)

**الهدف:** بناء هيكل مشروع مصغّر باستخدام أوامر الملفات والمجلدات، اختبار `>` و `>>`، وفحص الملفات باستخدام `file`, `stat`, `head`, `tail`.

</div>

<div dir="ltr">

```bash
# 1. إنشاء هيكل مجلدات متداخل بأمر واحد
mkdir -p ~/linux-lab/part05-files/{configs,logs,backups}
cd ~/linux-lab/part05-files
pwd

# 2. إنشاء ملفات إعدادات وسجلات
touch configs/app.conf configs/.secret-env
echo "APP_ENV=staging" > configs/app.conf
echo "APP_PORT=8080" >> configs/app.conf

# 3. توليد ملف سجل من 15 سطراً
for i in $(seq 1 15); do
  echo "2026-12-29 16:00:$i [INFO] Request #$i processed" >> logs/app.log
done

# 4. نسخ ملف الإعدادات للنسخ الاحتياطي ونقل/إعادة تسمية ملف تجريبي
cp -a configs/app.conf backups/app.conf.bak
touch logs/temp.log
mv logs/temp.log logs/archived.log

# 5. فحص الملفات (نوعها، بياناتها، بدايتها، ونهايتها)
ls -la configs/
file configs/app.conf
stat -c "File: %n | Size: %s bytes | Inode: %i | Perms: %A" configs/app.conf
head -n 3 logs/app.log
tail -n 3 logs/app.log
```

</div>

<div dir="rtl">

### النتيجة المتوقعة (Expected Output):

</div>

<div dir="ltr">

```text
/home/devops/linux-lab/part05-files
total 12
drwxr-xr-x 2 devops devops 4096 Dec 29 16:35 .
drwxr-xr-x 5 devops devops 4096 Dec 29 16:35 ..
-rw-r--r-- 1 devops devops   30 Dec 29 16:35 app.conf
-rw-r--r-- 1 devops devops    0 Dec 29 16:35 .secret-env
configs/app.conf: ASCII text
File: configs/app.conf | Size: 30 bytes | Inode: 1442015 | Perms: -rw-r--r--
2026-12-29 16:00:1 [INFO] Request #1 processed
2026-12-29 16:00:2 [INFO] Request #2 processed
2026-12-29 16:00:3 [INFO] Request #3 processed
2026-12-29 16:00:13 [INFO] Request #13 processed
2026-12-29 16:00:14 [INFO] Request #14 processed
2026-12-29 16:00:15 [INFO] Request #15 processed
```

</div>

<div dir="rtl">

### الهيكل الشجري النهائي:

</div>

<div dir="ltr">

```text
~/linux-lab/
└── part05-files/
    ├── backups/
    │   └── app.conf.bak
    ├── configs/
    │   ├── .secret-env
    │   └── app.conf
    └── logs/
        ├── app.log
        └── archived.log
```

</div>

<div dir="rtl">

---

## ⚡ خلاصة سريعة (TL;DR)

- **التنقل والإنشاء:** `pwd`، `cd -` (السابق)، `ls -lah` (الكل + أحجام مقروءة)، `mkdir -p` (مسارات متداخلة)، `touch`.
- **النسخ والنقل:** `cp -a` للنسخ مع حفظ الخصائص، `mv -i` للنقل أو إعادة التسمية بأمان.
- **القراءة والفحص:** `cat` للملفات الصغيرة، `less` للكبيرة، `head`/`tail -f` للبداية والنهاية الحية، `file` لمعرفة النوع الحقيقي، `stat` للـ Inode والبيانات الوصفية.
- **إعادة التوجيه:** **`>`** يمسح القديم ويستبدله، أما **`>>`** فيضيف في النهاية دون حذف.
- **قاعدة أمان:** تجنب `rm -rf` أثناء التعلم، وتأكد من المسار بـ `ls` قبل أي عملية حذف.

</div>

