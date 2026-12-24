<div dir="rtl" align="right">

# مشخصات نمودارهای فعالیت (Activity Diagram Specifications)
**پروژه:** پلتفرم سیستم مدیریت یادگیری دانشگاهی (University LMS)  
**تحویلی:** مورد ۵ از لیست ۱۳گانه — نمودارهای Activity  
**مدل مرجع:** `models/LMS_Project.mdl`  
**خروجی‌های تصویری:** `docs/diagrams-export/05-activity-diagram-ACT-ExamAndAppealFlow.jpg` , `docs/diagrams-export/05-activity-diagram-ACT-EnrollCourse.jpg`

---

## ۱. نمودار اصلی: `ACT_EnrollCourse` (فرایند انتخاب واحد)
- **محرک (Trigger):** ارسال درخواست انتخاب واحد توسط دانشجو برای یک درس منتشرشده.
- **ستون‌ها (Swimlanes / Partitions):** `Student`، `ApplicationService`، `MySQL`.
- **شرط‌ها و مرزهای کلیدی (Guards & ACID Boundary):**
  - اعتبارسنجی نشست و باز بودن بازه انتخاب واحد (`FR-02`, `FR-14`).
  - اجرای `ValidateEnrollmentRules` جهت کنترل سقف واحد (`BR-01`)، پیش‌نیازها (`BR-02`) و تداخل زمانی (`FR-34..FR-36`).
  - استفاده از **Fork/Join** برای بررسی ظرفیت و ثبت اولیه `Enrollment(Pending)` داخل تراکنش ACID.
  - در صورت تکمیل ظرفیت (`enrolled_count >= capacity`)، اجرای `ROLLBACK` و صدور `CourseCapacityException`.
  - در صورت موفقیت، افزایش اتمی `enrolled_count`، تغییر وضعیت به `Enrolled` و اجرای `COMMIT`.
- **هدف کارایی:** حداکثر تاخیر سمت سرور `Delay-S-Max <= 0.3s` (`NFR-02`).

---

## ۲. نمودار تکمیلی: `ACT_ExamAndAppealFlow` (آزمون و اعتراض به نمره)
- **محرک (Trigger):** شروع یا ارسال آزمون توسط دانشجو؛ و در صورت نیاز، ثبت اعتراض پس از انتشار نمره نهایی.
- **ستون‌ها (Swimlanes / Partitions):** `Student`، `ApplicationService`، `Professor`، `MySQL`.
- **شرط‌ها و مرزهای کلیدی (Guards & Audit Boundary):**
  - اجازه شروع آزمون فقط برای دانشجویان دارای وضعیت `Enrolled` در بازه زمانی مجاز (`FR-56`).
  - ذخیره تدریجی پاسخ‌ها (`FR-57`) و ارسال خودکار در صورت اتمام تایمر (`FR-58`).
  - تصحیح خودکار سوالات چهارگزینه‌ای (`AutoGradeMCQ`) حداکثر در `0.3s` برای ۵۰ سوال (`FR-59`, `NFR-05`).
  - ارجاع سوالات تشریحی (`EssayQuestion`) به صف تصحیح استاد (`FR-60`, `FR-61`).
  - محاسبه نمره نهایی طبق فرمول `BR-04` و انتشار آن (`FR-62`, `FR-63`).
  - در مسیر اختیاری `SubmitAppeal`: ثبت `GradeAppeal(Pending)` و بررسی توسط استاد (`ResolveAppeal`). در صورت `Accepted`، به‌روزرسانی اتمی `final_score` همراه با ثبت لاگ ممیزی (`FR-71`, `FR-75`).

---

## ۳. هم‌راستایی با مدل و مخزن
- نام گره‌ها، شرط‌ها و کلاس‌ها دقیقاً با `docs/02-srs.fa.md` و `docs/03-use-case-specifications.fa.md` یکسان نگه داشته شده است.
- مدل نهایی و خروجی‌های تصویری منحصراً از طریق **IBM Rational Rose** (`models/LMS_Project.mdl`) تولید و در مخزن نگهداری می‌شوند.

</div>
