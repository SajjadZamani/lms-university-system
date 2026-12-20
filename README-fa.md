<div dir="rtl" align="right">

# سامانه جامع مدیریت یادگیری دانشگاهی (LMS)

این مخزن شامل مستندات تحلیل و طراحی شیءگرا (بر پایه استاندارد IEEE Std 830 و UML 2.x)، فایل مدل‌سازی **IBM Rational Rose (`.mdl`)**، کدهای مهندسی رو به جلو به زبان **C++17** و اسکریپت‌های پایگاه‌داده **MySQL 8.x** است.

## ساختار مخزن
- `docs/`: اسناد تحلیلی (شرح مسئله، SRS، سناریوهای Use Case و ماتریس ردیابی نیازمندی‌ها) و خروجی تصویری نمودارها (`diagrams-export/`).
- `models/`: فایل اصلی و مرجع پروژه در Rational Rose (`LMS_Project.mdl`).
- `src/`: پیاده‌سازی لایه‌های Domain، Application و Infrastructure به زبان C++17.
- `database/`: اسکریپت‌های DDL (`01_schema.sql`) و داده‌های نمونه (`02_seed_data.sql`) برای MySQL.
- `tests/`: تست‌های واحد (Unit Tests) برای اعتبارسنجی قوانین کسب‌وکار.

## فهرست تحویلی‌های ۱۳گانه
1. سند معرفی و شرح مسئله پروژه (`docs/01-problem-statement-fa.md`)
2. سند نیازمندی‌های نرم‌افزار - SRS (`docs/02-srs-fa.md`)
3. نمودار Use Case
4. مستندات و سناریوهای Use Case (`docs/03-use-case-specifications-fa.md`)
5. نمودار Activity
6. نمودار Sequence
7. نمودار Collaboration
8. نمودار Statechart
9. نمودار Class
10. نمودار Package
11. نمودار Component
12. نمودار Deployment
13. فایل پروژه Rational Rose (`models/LMS_Project.mdl`)

## پیش‌نیازهای فنی
- **مدل‌سازی:** IBM Rational Rose
- **کامپایلر:** GCC/Clang یا MSVC با پشتیبانی از C++17
- **پایگاه‌داده:** MySQL Server 8.x

## وضعیت پیشرفت پروژه
- [x] راه‌اندازی ساختار Git و فایل `.gitignore`
- [x] تکمیل سند معرفی و شرح مسئله (`01-problem-statement-fa.md`)
- [x] تکمیل سند SRS (`02-srs-fa.md`)
- [ ] مدل‌سازی کامل در Rational Rose (`LMS_Project.mdl`)
- [ ] تولید و تکمیل کدهای C++17 و اسکریپت‌های MySQL

## مجوز
این پروژه تحت **مجوز MIT** منتشر شده است. برای جزئیات بیشتر، به فایل `LICENSE` مراجعه کنید.


</div>
