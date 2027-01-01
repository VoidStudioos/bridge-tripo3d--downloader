<div dir="rtl">

[English README](README.md)

# Bridge 3D Studio (`bridge-tripo3d--downloader`)

ساختار اولیه مانیفست افزونه Chrome Manifest V3 برای **Bridge 3D Studio**، با هدف کشف دارایی‌های سه‌بعدی مجاز و بررسی، تبدیل و خروجی‌گیری از مش‌های محلی (local meshes).

## وضعیت فعلی

این مخزن در حال حاضر تنها شامل فایل تعریف Manifest V3 (`manifest.json` نسخه `2.0.0`) و فایل مجوز است. فایل‌های ورودی افزونه که در `manifest.json` به آن‌ها اشاره شده (`popup.html`، `worker.js` و `studio.html`) هنوز در این مخزن کامیت نشده‌اند؛ بنابراین تا زمان افزوده شدن این فایل‌ها امکان بارگذاری آن به‌عنوان یک افزونه فعال وجود ندارد.

## فایل‌های پیاده‌سازی‌شده

- `manifest.json`: پیکربندی Chrome Manifest V3 شامل مجوزهای `activeTab`، `scripting` و `downloads`، پنجره بازشو (`popup.html`)، سرویس‌ورکر پس‌زمینه (`worker.js`) و صفحه تنظیمات (`studio.html`).
- `LICENSE`: مجوز پروژه.

## نصب و اجرا

پس از افزوده شدن فایل‌های سورس افزونه یا انتشار نسخه بسته‌بندی‌شده در بخش [انتشارها در گیت‌هاب (GitHub Releases)](https://github.com/VoidStudioos/bridge-tripo3d--downloader/releases):

1. فایل آرشیو انتشار را دانلود و استخراج کنید.
2. آدرس `chrome://extensions` را باز کرده، گزینه **Developer mode** (حالت برنامه‌نویس) را فعال کنید و روی **Load unpacked** کلیک نمایید.
3. پوشه استخراج‌شده حاوی `manifest.json` را انتخاب کنید.

## نحوه استفاده

در حال حاضر هیچ رابط کاربری اجرایی یا منطق تبدیل مش در این مخزن پیاده‌سازی نشده است. برای مشاهده ساختار برنامه‌ریزی‌شده افزونه، فایل `manifest.json` را ببینید.

## مشارکت

1. مخزن را Fork کنید و یک شاخه (branch) برای پیاده‌سازی خود (`popup.html`، `worker.js`، `studio.html` و ابزارهای مش) بسازید.
2. بارگذاری افزونه به‌صورت unpacked را در مرورگر کروم تست کنید.
3. یک Pull Request با توضیح تغییرات خود باز کنید.

## مجوز (License)

فایل [LICENSE](LICENSE) را مشاهده کنید.

</div>
