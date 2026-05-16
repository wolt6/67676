# 🦩 FLAMINGO ICE CREAM

موقع فلامنقو آيسكريم - جاهز للنشر على GitHub و Vercel

---

## 📁 هيكل المشروع

```
flamingo-ice-cream/
├── public/
│   ├── index.html          ← الصفحة الرئيسية
│   ├── style.css           ← جميع الأنماط
│   └── images/
│       ├── logo.png        ← شعار البراند
│       ├── truck.jpg       ← صورة سيارة الآيسكريم
│       ├── booth.jpg       ← صورة البوث
│       └── machine.jpg     ← صورة المكائن
├── package.json
├── vercel.json
├── .gitignore
└── README.md
```

---

## 🚀 طريقة الرفع على GitHub

### الخطوة 1 - ثبّت Git (إذا ما عندك)
https://git-scm.com/downloads

### الخطوة 2 - أنشئ Repository جديد
1. افتح github.com
2. اضغط **New repository**
3. اسمه: `flamingo-ice-cream`
4. اتركه **Public**
5. اضغط **Create repository**

### الخطوة 3 - ارفع الملفات (أوامر Terminal)

```bash
# 1. افتح Terminal وانتقل لمجلد المشروع
cd flamingo-ice-cream

# 2. ابدأ Git
git init

# 3. أضف جميع الملفات
git add .

# 4. أول commit
git commit -m "🦩 Flamingo Ice Cream - Initial commit"

# 5. اربط بـ GitHub (غيّر USERNAME باسمك)
git remote add origin https://github.com/USERNAME/flamingo-ice-cream.git

# 6. ارفع
git push -u origin main
```

---

## ⚡ طريقة النشر على Vercel

### الطريقة الأولى - من الموقع (الأسهل)
1. افتح **vercel.com** وسجّل دخول بحساب GitHub
2. اضغط **Add New Project**
3. اختر repository اسمه `flamingo-ice-cream`
4. اضغط **Deploy**
5. ✅ جاهز! يعطيك رابط مثل `https://flamingo-ice-cream.vercel.app`

### الطريقة الثانية - من Terminal
```bash
# ثبّت Vercel CLI
npm install -g vercel

# انشر المشروع
vercel

# اتبع التعليمات، واختر:
# - Link to existing project? No
# - Project name: flamingo-ice-cream
# - Directory: ./
# - Override settings? No
```

---

## 📞 تواصل
- واتساب: 0547150551
- إنستقرام: @flmmgo
