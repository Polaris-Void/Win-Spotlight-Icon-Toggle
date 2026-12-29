<div dir="rtl" align="center">

<div dir="ltr" align="center">

[English](README.md) | فارسی

</div>

# Win-Spotlight-Icon-Toggle — نمایش/پنهان‌سازی آیکن اسپات‌لایت

**آیکن «دربارهٔ این تصویر بیشتر بدانید» اسپات‌لایت را روی دسکتاپ پنهان یا آشکار کنید.**

اسپات‌لایت ویندوز آیکن «Learn about this picture» را روی دسکتاپ می‌گذارد که از تنظیمات معمول آیکن‌ها حذف نمی‌شود. این دو فایل رجیستری کوچک همان یک مقدار کاربرمحوری را که کنترلش می‌کند برمی‌گردانند — پنهانش کنید یا برگردانید — بدون اسکریپت و بدون دسترسی مدیر.

[![آفلاین صددرصد](https://img.shields.io/badge/offline-100%25-0b7d72)](#safety-fa)
[![بدون وابستگی](https://img.shields.io/badge/dependencies-0-2ea44f)](#requirements-fa)
[![بدون داده‌برداری](https://img.shields.io/badge/telemetry-none-0b7d72)](#safety-fa)
[![فارسی و انگلیسی](https://img.shields.io/badge/i18n-fa%20%C2%B7%20en-d4a72c)](#features-fa)
[![مجوز آپاچی ۲](https://img.shields.io/badge/license-Apache--2.0-blue)](#license-fa)

</div>

---

**دانلود (V6):** [صفحهٔ ریلیز](https://github.com/Polaris-Void/Win-Spotlight-Icon-Toggle/releases/tag/V6) · [Hide.Learn.about.this.picture.reg](https://github.com/Polaris-Void/Win-Spotlight-Icon-Toggle/releases/download/V6/Hide.Learn.about.this.picture.reg) · [Show.Learn.about.this.picture.reg](https://github.com/Polaris-Void/Win-Spotlight-Icon-Toggle/releases/download/V6/Show.Learn.about.this.picture.reg) · [Win-Spotlight-Icon-Toggle.zip](https://github.com/Polaris-Void/Win-Spotlight-Icon-Toggle/releases/download/V6/Win-Spotlight-Icon-Toggle.zip)

<a name="features-fa"></a>
## ویژگی‌ها

- **Hide Learn about this picture.reg** — GUID آیکن دسکتاپ اسپات‌لایت `{2cc5ca98-6485-489a-920e-b3e88a6ccce3}` را در `HKCU\...\Explorer\HideDesktopIcons\NewStartPanel` برابر `1` (پنهان) می‌کند
- **Show Learn about this picture.reg** — همان مقدار را `0` (آشکار) می‌کند — از نظر عملکرد همان پیش‌فرض ویندوز است، هرچند ویندوز خام اصلاً چنین مقداری ندارد
- **فقط برای همین کاربر** — HKCU، پس نه دسترسی مدیر لازم است نه حساب‌های دیگر اثر می‌گیرند
- فایل‌های متنی سادهٔ `.reg` که قبل از اعمال می‌توانید بخوانیدشان

<a name="requirements-fa"></a>
## نیازمندی‌ها

ویندوز ۱۰/۱۱ با پس‌زمینهٔ دسکتاپ اسپات‌لایت. کاربر استاندارد — ارتقا لازم نیست.

## استفاده

1. پوشهٔ `Win-Spotlight-Icon-Toggle` را باز کنید.
2. روی **`Hide Learn about this picture.reg`** دابل‌کلیک و پیام‌های ویرایشگر رجیستری را تأیید کنید.
3. اگر آیکن ماند، روی دسکتاپ راست‌کلیک ← Refresh، یا یک بار خروج و ورود کنید.
4. برای برگرداندنش روی **`Show Learn about this picture.reg`** دابل‌کلیک و تأیید کنید.

## چه چیزی تغییر می‌کند؟

<table dir="rtl" width="100%">
<thead><tr><th align="right">تغییر</th><th align="right">کجا</th><th align="right">بازگردانی</th></tr></thead>
<tbody>
<tr><td align="right">GUID آیکن اسپات‌لایت ۱ (پنهان) یا ۰ (آشکار) می‌شود</td><td align="right">HKCU در `...\Explorer\HideDesktopIcons\NewStartPanel`</td><td align="right">اجرای فایل `.reg` مخالف</td></tr>
</tbody></table>


<a name="safety-fa"></a>
## ایمنی

- این فقط آیکن دسکتاپ را جابه‌جا می‌کند — چرخش والپیپر اسپات‌لایت همچنان کار می‌کند.
- اگر به‌جای اسپات‌لایت والپیپر ثابت دارید، آیکن در هر حال ظاهر نمی‌شود و فایل‌ها اثر دیدنی ندارند.
- فایل Show به‌جای حذف مقدار، `0` صریح می‌نویسد؛ نتیجهٔ دیدنی همان پیش‌فرض خام است.
- فایل‌های `.reg` متن سادهٔ UTF-16 هستند؛ قبل از ادغام در Notepad بازشان کنید و همان یک مقدار را ببینید.

## سوالات متداول

**دسترسی مدیر لازم است؟**
نه — مقدار در هایو کاربر خودتان (HKCU) زندگی می‌کند.

**بعد از پنهان‌کردن آیکن هنوز هست — چرا؟**
اکسپلورر گاهی Refresh دسکتاپ یا خروج/ورود می‌خواهد. آپدیت قابلیتی ویندوز هم ممکن است مقدار را بازنشانی کند؛ Hide را دوباره بزنید.

**این اسپات‌لایت را کامل خاموش می‌کند؟**
نه. فقط آیکن «دربارهٔ این تصویر» پنهان می‌شود؛ پس‌زمینهٔ چرخان اسپات‌لایت می‌ماند.

<a name="license-fa"></a>
## مجوز

تحت [مجوز آپاچی ۲٫۰](LICENSE) منتشر شده است. برای سیاست امنیتی و سلب مسئولیت [SECURITY.md](SECURITY.md) را ببینید.
