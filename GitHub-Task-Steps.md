# تاسك GitHub - خطوة بخطوة (VS Code)

## الفكرة
هنرفع مشروع الـ visualization بتاعنا على GitHub بنفس الـ workflow اللي اتشرح في السكشن.

## 0) تجهيز
1. نزّل Git من git-scm.com وعمل حساب على github.com.
2. أول مرة بس، في الـ terminal:
```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 1) اعمل Repository على GitHub
New repository ← اسمه `sales-viz-project` ← خلّيه Public ← اختار Add README ← Create.

## 2) Clone
```
git clone https://github.com/<your-username>/sales-viz-project.git
cd sales-viz-project
code .
```

## 3) حط الملفات
انسخ جوّا الفولدر: `sales_2025.csv` و `dashboard.html` و `.gitignore` (جاهزين في فولدر المشروع).
```
git status
```

## 4) Branch (ممنوع تشتغل على main مباشرة)
```
git checkout -b feature/add-dashboard
```

## 5) Add + Commit (على مرحلتين عشان تعمل commits صغيرة)
```
git add sales_2025.csv
git commit -m "feat: add sales dataset"
git add dashboard.html .gitignore
git commit -m "feat: add interactive sales dashboard and gitignore"
```

## 6) Push
```
git push origin feature/add-dashboard
```

## 7) Pull Request
على GitHub هيظهر زرار **Compare & pull request** ← اكتب وصف ← Create pull request.
زميلك يعمل Review ويدوس **Merge**. لو مفيش زميل، اعمل Merge بنفسك للتدريب.

## 8) Sync
```
git checkout main
git pull origin main
```

## 9) (اختياري) تجربة Merge Conflict
- اتنين يعدّلوا نفس السطر في README على branches مختلفة.
- افتح الملف في VS Code، هتلاقي `<<<<<<<` و `=======` و `>>>>>>>`، سيب الكود الصح وامسح العلامات.
- `git add .` ثم `git commit -m "fix: resolve README conflict"` ثم `git push`.

## اللي تسلّمه
- لينك الـ repo.
- Screenshot من الـ Pull Request بعد الـ Merge.
- Screenshot من `git log --oneline`.
