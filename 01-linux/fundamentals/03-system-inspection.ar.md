<p align="left">
  🌐 <strong>Language:</strong> <a href="./03-system-inspection.md">English</a> | <strong>العربية</strong>
</p>

<div dir="rtl">

# 📊 الجزء الثالث: فحص النظام ومراقبة الأداء (System Inspection & Performance)

> **المسار:** <span dir="ltr"><code>01-linux/fundamentals/03-system-inspection.ar.md</code></span>  
> **الهدف:** إتقان أوامر الفحص السريع لأي خادم Linux عند الدخول إليه لأول مرة (First 60 Seconds Inspection)، وفهم مؤشرات المعالج والذاكرة والقرص بشكل دقيق (`Load Average`, `Threads`, `Swap`, `VIRT`, `RES`).

---

## 1. جدول أوامر الفحص والمراقبة الأساسية

| الأمر | الوظيفة | الخيارات الأكثر استخداماً في DevOps |
| :--- | ---: | ---: |
| `whoami` | يعرض اسم المستخدم الحالي للجلسة. | `whoami` |
| `id` | يعرض رقم المستخدم (`UID`)، المجموعة الأساسية (`GID`)، وجميع المجموعات المنتمي لها (مثل `sudo`, `docker`). | `id` أو `id username` |
| `hostname` | يعرض اسم الخادم (Host Name). | `hostname -I` (لعرض عناوين الـ IP الخاصة بالجهاز) |
| `uname` | يعرض معلومات النواة والمعمارية. | `uname -a` (كل المعلومات)، `uname -r` (إصدار النواة)، `uname -m` (المعمارية مثل `x86_64`) |
| `uptime` | يعرض مدة تشغيل الخادم، عدد المستخدمين، ومتوسط الحمل (**Load Average**) لآخر `1, 5, 15` دقيقة. | `uptime` أو `uptime -p` (بصيغة مقروءة) |
| `free` | يعرض استهلاك الذاكرة العشوائية (RAM) وذاكرة التبديل (Swap). | `free -h` (بصيغة مقروءة `Gi`/`Mi`)، `free -h -s 2` (تحديث كل ثانيتين) |
| `df` | يعرض المساحة المستخدمة والمتاحة على الأقراص ونقاط التحميل (Mount Points). | `df -h` (المساحة)، `df -Th` (مع نوع نظام الملفات)، `df -i` (فحص الـ **Inodes**) |
| `htop` | مراقب أداء تفاعلي فوري للمعالج، الذاكرة، الـ Swap، العمليات، والـ Threads. | اختصارات: `F6` للفرز، `t` لعرض الشجرة، `H` لإظهار/إخفاء الـ Threads، `/` للبحث، `q` للخروج |

</div>

<div dir="ltr">

```bash
# روتين الفحص السريع عند الدخول لأي سيرفر (First-Minute Triage)
whoami && id
hostname && hostname -I
uname -a
nproc                    # عدد أنوية المعالج (CPU Cores)
uptime
free -h
df -Th
df -ih
```

</div>

<div dir="rtl">

---

## 2. مفاهيم الأداء الأساسية التي يجب فهمها بدقة

### أ. متوسط الحمل (Load Average) في `uptime`

مثال مخرج `uptime`:

</div>

<div dir="ltr">

```text
14:32:10 up 12 days,  4:15,  1 user,  load average: 0.45, 0.80, 1.10
```

</div>

<div dir="rtl">

- الأرقام الثلاثة تمثل متوسط عدد العمليات التي **تعمل أو تنتظر** المعالج (أو القرص I/O) خلال آخر **1 دقيقة**، **5 دقائق**، و **15 دقيقة**.
- **القاعدة الذهبية:** قارن الـ Load Average دائماً بعدد أنوية المعالج (`nproc`):
  - إذا كان لديك `4 Cores` وكان الـ Load يساوي `2.0` ← النظام مرتاح (نصف الطاقة).
  - إذا كان الـ Load يساوي `4.0` ← النظام يعمل بكامل طاقته دون اختناق.
  - إذا كان الـ Load يساوي `8.0` ← هناك طابور انتظار واختناق واضح!

---

### ب. الفرق بين Processes و Threads

- **العملية (Process):** برنامج قيد التنفيذ يمتلك مساحة ذاكرة مستقلة وموارد خاصة به وله `PID`.
- **الخيط التنفيذي (Thread):** أصغر وحدة تنفيذ داخل العملية. يمكن لعملية واحدة (مثل Nginx أو Java JVM أو Python Worker) تشغيل عدة **Threads** تتشارك نفس مساحة الذاكرة لتنفيذ مهام متوازية بسرعة أكبر وتكلفة أقل.
- **في `htop`:** اضغط **`H`** لإظهار أو إخفاء الـ Threads الخاصة بالمستخدم (تظهر عادةً بلون أخضر مختلف عن العمليات الرئيسية).

---

### ج. ذاكرة التبديل (Swap)

- **ذاكرة Swap** هي مساحة مخصصة على القرص الصلب (ملف أو قسم) يستخدمها النظام كـ "امتداد احتياطي" عندما تمتلئ الذاكرة العشوائية (RAM).
- **كيف تعمل؟** تنقل النواة صفحات الذاكرة الخاملة مؤقتاً من الـ RAM إلى الـ Swap لإفساح المجال للتطبيقات النشطة.
- **متى تصبح خطراً؟** القرص أبطأ بمئات المرات من الـ RAM. إذا بدأ النظام ينقل البيانات باستمرار ذهاباً وإياباً بين الـ RAM والـ Swap (**Swap Thrashing**)، ينهار أداء الخادم بالكامل.
- لمعرفة درجة ميل النظام لاستخدام الـ Swap (من `0` إلى `100`):

</div>

<div dir="ltr">

```bash
cat /proc/sys/vm/swappiness
```

</div>

<div dir="rtl">

---

### د. الفرق بين `VIRT` و `RES` و `SHR` في `htop` / `top`

عند فحص استهلاك ذاكرة أي عملية في `htop`، ستجد 3 أعمدة أساسية:

| العمود | الاسم الكامل | المعنى الدقيق | هل يمثل الاستهلاك الفعلي للـ RAM؟ |
| :--- | :--- | ---: | ---: |
| **`VIRT`** | Virtual Memory Size | إجمالي الذاكرة الافتراضية التي **حجزتها/طلبتها** العملية (تشمل المكتبات المشتركة، الملفات المربوطة `mmap`، الـ Swap، والذاكرة المحجوزة التي لم تُستخدم فعلياً بعد). | ❌ **لا** — رقم كبير هنا طبيعي جداً ولا يعني تسرب ذاكرة بالضرورة. |
| **`RES`** | Resident Set Size | الذاكرة الفعلية الحقيقية الموجودة حالياً في الـ **RAM** التي تستهلكها العملية (غير منقولة للـ Swap). | ✅ **نعم** — هذا هو المؤشر الأهم لمراقبة استهلاك الذاكرة الفعلي وتسرب الذاكرة (Memory Leaks). |
| **`SHR`** | Shared Memory Size | الجزء من الـ `RES` الذي تتشاركه العملية مع عمليات أخرى (مثل مكتبات النظام المشتركة `.so`). | جزئياً (مشترك بين عدة عمليات). |

---

## ⚠️ أخطاء شائعة وتنبيهات أمنية (Gotchas & Best Practices)

1. **الذعر من انخفاض عمود `free` في أمر `free -h`:**
   - نظام Linux يستغل الذاكرة الفارغة كـ **Page Cache (`buff/cache`)** لتسريع قراءة القرص، ويحررها فوراً عند حاجة أي تطبيق لها.
   - **الصواب:** راقب دائماً عمود **`available`**، وليس `free`.
2. **سبب بطء `du -sh /*` وكيف نتجنبه:**
   - تشغيل `du -sh /*` قد يعلق أو يستهلك وقتاً طويلاً جداً لأنه يحاول مسح أنظمة ملفات افتراضية (`/proc`, `/sys`, `/dev`) وأقراص الشبكة (NFS) والمجلدات الضخمة في وقت واحد.
   - **الحل الآمن والسريع:** استخدم `-x` (`--one-file-system`) للبقاء داخل قرص الجذر فقط، أو حدد المجلد المستهدف:

</div>

<div dir="ltr">

```bash
sudo du -shx /* 2>/dev/null | sort -h
# أو فحص مجلد محدد بعمق واحد فقط
sudo du -h --max-depth=1 /var 2>/dev/null | sort -h
```

</div>

<div dir="rtl">

3. **رسالة `No space left on device` رغم وجود مساحة فارغة في `df -h`:**
   - قد تكون **الـ Inodes** قد امتلأت (بسبب ملايين الملفات الصغيرة مثل ملفات الـ cache أو sessions). تحقق دائماً عبر `df -ih`.
4. **استخدام `htop` بحذر مع صلاحيات `root`:**
   - الضغط بالخطأ على `F9` (`kill`) وأنت فاتح `htop` بصلاحيات `sudo` قد يوقف خدمة إنتاج حرجة فوراً. افتح `htop` بدون `sudo` للمراقبة العادية.

---

## 🧪 التمرين العملي (Hands-on Lab)

**الهدف:** إنشاء لقطة فحص كاملة (Health Snapshot) للخادم الحالي وحفظها في ملفات منظمة.

</div>

<div dir="ltr">

```bash
# 1. إنشاء مجلد التمرين
mkdir -p ~/linux-lab/part03-inspection

# 2. حفظ هوية المستخدم والنظام
{
  echo "User: $(whoami)"
  echo "ID: $(id)"
  echo "Hostname: $(hostname)"
  echo "Kernel: $(uname -r)"
  echo "CPU Cores: $(nproc)"
  echo "Uptime: $(uptime)"
} > ~/linux-lab/part03-inspection/system-summary.txt

# 3. حفظ حالة الذاكرة والأقراص والـ Inodes
free -h > ~/linux-lab/part03-inspection/memory.txt
df -Th > ~/linux-lab/part03-inspection/disk-space.txt
df -ih > ~/linux-lab/part03-inspection/disk-inodes.txt

# 4. عرض ملخص التقرير
cat ~/linux-lab/part03-inspection/system-summary.txt
cat ~/linux-lab/part03-inspection/memory.txt
```

</div>

<div dir="rtl">

### النتيجة المتوقعة (Expected Output):

</div>

<div dir="ltr">

```text
User: devops
ID: uid=1000(devops) gid=1000(devops) groups=1000(devops),27(sudo)
Hostname: devops-vm
Kernel: 6.8.0-45-generic
CPU Cores: 4
Uptime:  14:40:12 up 2 days,  3:11,  1 user,  load average: 0.18, 0.22, 0.19
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       1.4Gi       4.2Gi       120Mi       2.1Gi       6.0Gi
Swap:          2.0Gi          0B       2.0Gi
```

</div>

<div dir="rtl">

### الهيكل الشجري النهائي:

</div>

<div dir="ltr">

```text
~/linux-lab/
└── part03-inspection/
    ├── disk-inodes.txt
    ├── disk-space.txt
    ├── memory.txt
    └── system-summary.txt
```

</div>

<div dir="rtl">

---

## ⚡ خلاصة سريعة (TL;DR)

- **هوية ومعلومات النظام:** `whoami`, `id`, `hostname`, `uname -a`.
- **الحمل والأداء:** `uptime` يُقرأ بمقارنته مع `nproc` (عدد الأنوية).
- **الذاكرة:** في `free -h` راقب **`available`** وليس `free`؛ والـ **Swap** هو خط دفاع احتياطي على القرص (امتلاؤه النشط = بطء حاد).
- **الفرق بين `VIRT` و `RES`:** عمود `VIRT` = الذاكرة الافتراضية المحجوزة، أما **`RES`** = الاستهلاك الفعلي الحقيقي من الـ RAM.
- **الأقراص:** `df -Th` للمساحة، `df -ih` للـ Inodes، وتجنب `du -sh /*` واستبدله بـ `du -shx /*`.

</div>

