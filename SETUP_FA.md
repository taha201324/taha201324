# راهنمای پروفایل GitHub طاها

این مخزن، صفحهٔ معرفی عمومی حساب `taha201324` و فایل‌های هویت بصری آن است.

## فایل‌های اصلی

```text
.
├── README.md
├── SETUP_FA.md
├── README_SETUP.txt
├── assets/
│   ├── taha-avatar.svg
│   ├── taha-banner.svg
│   ├── taha-mark.svg
│   └── tia-ai-architecture.svg
├── dist/
│   ├── github-contribution-grid-snake.svg
│   └── github-contribution-grid-snake-dark.svg
├── profile-3d-contrib/
│   └── profile-tia-purple.svg
└── .github/workflows/profile-visuals.yml
```

## عکس پروفایل حساب

طرح آواتار در `assets/taha-avatar.svg` و نشان شفاف در `assets/taha-mark.svg` ذخیره شده‌اند. نسخهٔ PNG آمادهٔ بارگذاری نیز جداگانه تحویل داده شده است.

برای اعمال PNG روی حساب:

1. فایل PNG آواتار را از پیوست این گفتگو ذخیره کن.
2. به [تنظیمات پروفایل GitHub](https://github.com/settings/profile) برو.
3. در بخش تصویر پروفایل، گزینهٔ ویرایش یا تغییر تصویر را انتخاب و فایل PNG را بارگذاری کن.

تغییر عکس حساب GitHub از طریق README یا commit مخزن انجام نمی‌شود.

## بنر README

بنر در ابتدای `README.md` قرار دارد و از مسیر `assets/taha-banner.svg` بارگذاری می‌شود. اندازهٔ طرح ۱۶۰۰×۵۰۰ است. در صورت جایگزینی، همین مسیر را حفظ کن تا لینک README نشکند.

## انتخاب مخزن‌های برگزیده (Pins)

تنظیم Pinها از صفحهٔ پروفایل حساب انجام می‌شود، نه از مخزن README. پیشنهاد فعلی:

1. [TIA CITY](https://github.com/taha201324/tia-city)
2. [Tia AI](https://github.com/taha201324/Tia-AI)
3. [Tia Lab](https://github.com/Tia-app/tia-lab.io)
4. [TIA QuickClick Pro](https://github.com/taha201324/TIA-CLICK-)

فعلاً چهار پروژهٔ مستندتر را نمایش بده؛ دو جای خالی بهتر از Pin کردن مخزن آزمایشی یا ناقص است.

برای تنظیم، پروفایل GitHub را باز کن، `Customize your pins` را انتخاب کن و مخزن‌ها را به ترتیب بالا قرار بده.

## Bio پیشنهادی حساب

```text
Software Developer | Python · JavaScript · Flutter · AI
Building apps, intelligent systems & interactive worlds.
```

برای تغییر آن، از [تنظیمات پروفایل](https://github.com/settings/profile) و بخش Bio استفاده کن.

## توضیح کوتاه مخزن پروفایل

در بخش About مخزن `taha201324/taha201324` این توضیح را قرار بده:

```text
Taha's developer portfolio: AI, systems, apps, and interactive science.
```

این فیلد و Bio حساب از فایل‌های مخزن جدا هستند و باید در رابط GitHub ذخیره شوند.

## نمودارهای مشارکت

Workflow موجود در `.github/workflows/profile-visuals.yml` هر روز نمودار سه‌بعدی مشارکت‌ها و انیمیشن Snake را به‌روز می‌کند. اجرای دستی نیز از مسیر زیر امکان‌پذیر است:

`Repository → Actions → Generate profile visuals → Run workflow`

مجوز `contents: write` در خود workflow تعریف شده است. برای اجرای آن نیازی به ساخت Personal Access Token یا قراردادن کلید شخصی در مخزن نیست.

## تصاویر پروژه‌ها

- Tia Lab از تصویر صفحهٔ اصلی واقعی خودش استفاده می‌کند.
- نمودار Tia AI یک تصویر معماری است، نه اسکرین‌شات یک رابط کاربری.
- تصاویر و گزارش‌های مرورگر TIA CITY از workflow مربوط به Visual QA قابل مشاهده‌اند: [GitHub Actions](https://github.com/taha201324/tia-city/actions/workflows/tia-city-visual-qa.yml).

## نکته‌های نگهداری

- فقط پروژه‌هایی را در بخش Featured نمایش بده که لینک، README و وضعیتشان بررسی شده باشد.
- تصویرهای پروژه باید اسکرین‌شات واقعی یا نمودار معماری با برچسب روشن باشند؛ نمودار را به‌جای تصویر محصول جا نزن.
- وضعیت تست‌ها را واقعی بنویس و نشان موفقیت را بدون اجرای موفق اضافه نکن.
- هیچ توکن، رمز، کلید API، فایل پیکربندی خصوصی یا اطلاعات حساب را در مخزن عمومی قرار نده.
- مخزن‌های قدیمی را صرفاً برای خلوت‌کردن صفحه حذف نکن؛ در صورت نیاز آن‌ها را Archive کن.
