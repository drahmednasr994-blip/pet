# 🍎 ابدأ من هنا — ماك + Git من التيرمنال

الوقت: **١٥ دقيقة** · كل خطوة فيها الأمر اللي تنسخه والنتيجة اللي تشوفها.
> الفرع في البرنامج اسمه **`main`** جاهز — مش محتاج تعمل تسمية.

---

## الجزء ٠ — افتح التيرمنال

اضغط **⌘ + Space** → اكتب `Terminal` → **Enter**.
**هتشوف إيه:** نافذة بيضا/سودا فيها سطر بينتهي بـ `%`.

> كل الأوامر دي بتتنسخ وتتلزق: **⌘C** ثم **⌘V** ثم **Enter**.

---

## الجزء ١ — نزّل الملفات

**١.** نزّل **`pet-lovers-clinic-with-git.zip`** من المحادثة.
**٢.** Finder → **Downloads** → دبل كليك على الزيب → هيطلعلك فولدر `pet-lovers-clinic`.
**٣.** حرّكه للـ **Desktop**.

**٤.** في التيرمنال اكتب:
```bash
cd ~/Desktop/pet-lovers-clinic
ls -a | head
```
**هتشوف إيه:** فيه `.git` و `README.md` و `docs` — لو `.git` مش موجود، يبقى انت استخرجت الزيب الغلط (لازم اللي اسمه `-with-git`).

---

## الجزء ٢ — تأكد إن git موجود

```bash
git --version
```
**هتشوف إيه:** `git version 2.x.x` ✅

> **لو ظهرت رسالة فيها `xcode-select` أو `command line developer tools`:** اضغط **Install** واستنى ٣–٥ دقايق، وبعدين كرر الأمر.

**(اختياري بس موصى بيه)** ثبّت Homebrew و GitHub CLI — هيخلوك تعمل كل حاجة بأمر واحد:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install gh
```

---

## الجزء ٣ — عرّف git بنفسك (مرة واحدة)

بدّل الاسم والإيميل ببياناتك (نفس إيميل GitHub):
```bash
git config --global user.name "Ahmed Nasr"
git config --global user.email "your@email.com"
```

---

## الجزء ٤ — سجّل دخول GitHub

### الطريقة أ — الأسهل (لو ثبّتت `gh`)
```bash
gh auth login
```
اختار بالأسهم:
1. **GitHub.com** → Enter
2. **HTTPS** → Enter
3. **Login with a web browser** → Enter
4. هيظهرلك **كود من ٨ حروف** زي `1A2B-3C4D` → دوس Enter → المتصفح هيفتح → الصق الكود → **Authorize**

**هتشوف إيه:** `✓ Logged in as your-username`

### الطريقة ب — من غير `gh` (Token)
1. افتح **github.com/settings/tokens** → **Generate new token (classic)**
2. **Note:** `mac` · **Expiration:** 90 days · علّم على ✅ **repo**
3. **Generate token** → **انسخ التوكن** (هيظهر مرة واحدة بس — احفظه)
4. لما يحمّلك git للباسورد أثناء `git push` → **Username:** اسمك · **Password:** الصق **التوكن** (مش باسورد حسابك)
5. لتخزينه مرة واحدة: `git config --global credential.helper osxkeychain`

> ⚠️ GitHub بقى **مش بيقبل باسورد الحساب** في git — لازم توكن أو SSH.

### الطريقة ج — SSH
```bash
ssh-keygen -t ed25519 -C "your@email.com"    # اضغط Enter ٣ مرات
pbcopy < ~/.ssh/id_ed25519.pub               # نسخ المفتاح
ssh -T git@github.com                         # اختبار
```
الصق المفتاح في **github.com/settings/keys → New SSH key** → وبعدها استخدم لينك الريبو بصيغة `git@github.com:...`.

---

## الجزء ٥ — انشر البرنامج على GitHub

### الأول: اعمل الريبو فاضي
افتح **github.com/new** →
- **Repository name:** `pet-lovers-clinic`
- **Public** ✅ (مهم — الموقع المجاني بيحتاج ريبو عام)
- ⚠️ **متعلمش** على "Add a README file" ولا .gitignore (لازم يبقى فاضي تمامًا)

### وبعدها في التيرمنال
```bash
cd ~/Desktop/pet-lovers-clinic
git remote add origin https://github.com/USERNAME/pet-lovers-clinic.git
git push -u origin main
```
> بدّل `USERNAME` باسم المستخدم بتاعك. لو بتستخدم SSH: `git@github.com:USERNAME/pet-lovers-clinic.git`

**هتشوف إيه:** سطور `Writing objects... 100%` وبعدها `branch 'main' set up to track 'origin/main'` ✅
**اتأكد:** افتح `github.com/USERNAME/pet-lovers-clinic` — هتلاقي **16 commit** والملفات كلها.

<details>
<summary><b>لو ظهرلك خطأ <code>rejected / fetch first</code></b> (يعني الريبو مش فاضي)</summary>

```bash
git pull --rebase origin main
git push -u origin main
```
</details>

### أمر واحد بديل (لو عندك `gh`)
```bash
gh repo create pet-lovers-clinic --public --source=. --remote=origin --push
```

---

## الجزء ٦ — شغّل الأتمتة والموقع

### من التيرمنال (`gh`)
```bash
# ١) فعّل كل الأتمتة
gh workflow list
gh workflow enable "📅 بوست اليوم + جدول النشر"
gh workflow enable "📊 التقرير الأسبوعي"
gh workflow enable "🌐 نشر الموقع"
gh workflow enable "📘 نشر فيسبوك"

# ٢) شغّل البوت مرة يدويًا للتجربة
gh workflow run "📅 بوست اليوم + جدول النشر"
sleep 45 && gh issue list

# ٣) شغّل الموقع (GitHub Pages) على فولدر docs
gh api -X POST repos/USERNAME/pet-lovers-clinic/pages \
  -f "source[branch]=main" -f "source[path]=/docs"

# ٤) هات لينك الموقع
gh api repos/USERNAME/pet-lovers-clinic/pages --jq '.html_url'
```

**هتشوف إيه:** Issue فيه بوست النهاردة + لينك زي
`https://USERNAME.github.io/pet-lovers-clinic/`

### أو من المتصفح (لو مش مرتاح للتيرمنال)
1. **Settings → Actions → General** → **Allow all actions** → Save
2. **Actions** → **I understand my workflows, go ahead and enable them**
3. **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main** + **/docs** → Save
4. استنى دقيقتين → اعمل Refresh → هتلاقي اللينك الأخضر

**انسخ لينك الموقع وحدّثه في:** بايو فيسبوك · إنستجرام · تيك توك · جوجل بيزنس.

---

## الجزء ٧ — جرّب الحجز من الموبايل
افتح `https://USERNAME.github.io/pet-lovers-clinic/booking.html` من الموبايل → املا البيانات → **«احجز على واتساب»** → الرسالة توصل على **01114366426**.

---

## الجزء ٨ — الروتين اليومي بـ git (ده اللي هتعمله كل يوم)

```bash
cd ~/Desktop/pet-lovers-clinic

git pull --rebase          # ١) هات أي تحديث من البوت
git status                 # ٢) شوف إيه اللي اتغير

# ٣) لو عدّلت حاجة (مثلًا الأرقام) → سجّلها وارفعها
git add -A
git commit -m "أرقام الأسبوع + تحديثات"
git push
```

### الأرقام الأسبوعية من التيرمنال
```bash
open -e data/kpi.csv       # هيفتح TextEdit — املا الأرقام واحفظ (⌘S)
git add data/kpi.csv
git commit -m "kpi: أرقام الأسبوع"
git push
```
**مثال سطر واحد (١١ خانة):**
```
2026-12-18,12,4,3,2,1,1450,9,3,2,عرض_الجروومنج_جاب_3
```
التاريخ · رسائل · عملاء جدد · حجوزات · حضروا · مجاش · الإيراد · متابعين جداد · بوستات · تقييمات · ملاحظات.

---

## الجزء ٩ — أوامر git اللي هتحتاجها فعلًا

| الأمر | بيعمل إيه |
|---|---|
| `git status` | إيه اللي اتغير عندي |
| `git log --oneline -10` | آخر ١٠ تعديلات |
| `git diff` | تفاصيل التعديل قبل التسجيل |
| `git add -A` | جهّز كل التعديلات |
| `git commit -m "..."` | سجّل التعديل برسالة |
| `git push` | ارفع على GitHub |
| `git pull --rebase` | نزّل تحديثات البوت |
| `git restore .` | ارجع عن التعديلات اللي مسجلتهاش |
| `git remote -v` | اللينك المتوصل بيه |

---

## الجزء ١٠ — مشاكل ماك الشائعة

| المشكلة | الحل |
|---|---|
| `xcrun: error` / `git: command not found` | `xcode-select --install` → Install → استنى |
| `Support for password authentication was removed` | استخدم **Token** (الجزء ٤ · طريقة ب) مش باسورد الحساب |
| `Permission denied (publickey)` | `ssh -T git@github.com` · اتأكد إن المفتاح مضاف في Settings → SSH keys |
| `remote origin already exists` | `git remote set-url origin https://github.com/USERNAME/pet-lovers-clinic.git` |
| `gh: command not found` | `brew install gh` (ولو brew نفسه مش موجود: brew.sh) |
| الصفحة بتطلع 404 | استنى ٣ دقايق · اتأكد **main** + **/docs** · والريبو **Public** |
| البوت مش بيشتغل | Settings → Actions → **Allow all actions** → Actions → Enable workflows |
| `fatal: not a git repository` | انت في فولدر غلط → `cd ~/Desktop/pet-lovers-clinic` |
| نسيت التوكن | اعملك واحد جديد من github.com/settings/tokens |

---

## ملخص سريع (انسخهم بالترتيب)
```bash
cd ~/Desktop/pet-lovers-clinic
git config --global user.name "Ahmed Nasr"
git config --global user.email "your@email.com"
git remote add origin https://github.com/USERNAME/pet-lovers-clinic.git
git push -u origin main
```
وبعدها: `gh auth login` → الأتمتة → Pages → جرّب الحجز من الموبايل.

**وقفت في خطوة؟** قوللي **رقم الجزء** + **نص رسالة الخطأ** بالحرف، وأنا أقولك الحل بالظبط.
