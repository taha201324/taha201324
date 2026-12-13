# راه‌اندازی پروفایل سه‌بعدی گیت‌هاب

این بسته یک README شخصی‌سازی‌شده و یک GitHub Actions workflow دارد که دو تصویر را به‌صورت خودکار تولید و به‌روز می‌کند:

- تقویم مشارکت سه‌بعدی و متحرک
- انیمیشن Snake روی نمودار مشارکت‌ها

## ۱. ساخت مخزن پروفایل

در GitHub یک مخزن **Public** بساز که نامش دقیقاً با نام کاربری GitHub تو یکی باشد. برای نمونه اگر نام کاربری `yourname` است، مخزن باید `yourname/yourname` باشد. این شرط GitHub برای نمایش Profile README است.

## ۲. بارگذاری فایل‌ها

محتویات این بسته را در ریشه همان مخزن قرار بده، به شکلی که ساختار زیر ایجاد شود:

```text
.
├── README.md
├── SETUP_FA.md
├── assets/
│   └── tia-profile-banner.svg
└── .github/
    └── workflows/
        └── profile-visuals.yml
```

## ۳. فعال‌کردن GitHub Actions

در مخزن به مسیر زیر برو:

`Settings → Actions → General → Workflow permissions`

گزینه `Read and write permissions` را فعال و ذخیره کن. Workflow برای ثبت فایل‌های SVG تولیدشده به دسترسی نوشتن مخزن نیاز دارد.

## ۴. اجرای اولیه

به تب `Actions` برو، گردش‌کار `Update profile visuals` را باز کن و `Run workflow` را بزن.

پس از موفقیت، این فایل‌ها در مخزن ایجاد می‌شوند:

- `profile-3d-contrib/profile-season-animate.svg`
- `dist/github-contribution-grid-snake.svg`
- `dist/github-contribution-grid-snake-dark.svg`

README از همین مسیرهای محلی استفاده می‌کند. پس از تولید فایل‌ها، تصاویر در پروفایل نمایش داده می‌شوند.

## ۵. به‌روزرسانی خودکار

Workflow هر روز اجرا می‌شود و با هر تغییر در workflow هم می‌توان آن را دستی اجرا کرد. زمان زمان‌بندی بر مبنای UTC است.

## نکته‌ها

- این پروژه از `GITHUB_TOKEN` خودکار GitHub Actions استفاده می‌کند؛ نیازی به ساخت Personal Access Token یا قراردادن رمز در مخزن نیست.
- اکشن‌های خارجی در فایل Workflow با شناسه commit ثابت شده‌اند تا به نسخه‌ای متغیر مانند `@latest` وابسته نباشند.
- اولین اجرا باید دستی انجام شود تا SVGها ساخته شوند.
- اگر مخزن شاخه اصلی‌اش `master` است، مقدار `main` در بخش `push.branches` را به `master` تغییر بده.
