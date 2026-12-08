## التنقل وإدارة المشروع

cd C:\d\deep-learning-project → دخول مجلد المشروع

Get-ChildItem -Force → عرض الملفات حتى المخفية

## البيئة الافتراضية

python -m venv .venv → إنشاء بيئة خاصة (مرة واحدة)

.venv\Scripts\Activate.ps1 → تفعيل البيئة وظهور (.venv)

## المكتبات

pip install ... → تثبيت مكتبات داخل البيئة

pip freeze > requirements.txt → حفظ قائمة المكتبات في ملف

## الملفات وVS Code

New-Item اسم → إنشاء ملف فاضي

code اسم → فتح الملف في VS Code

Get-Content اسم → عرض محتوى الملف

## Git

git status → معرفة التغييرات غير المحفوظة في Git

