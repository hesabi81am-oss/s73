# اصلاح نهایی Build Railway — R5

در R4 افزونه اجرای تست‌های async اضافه شد، اما حالت `auto` می‌توانست coroutineها و fixtureهای نامرتبط را نیز تصاحب کند و زمان Build را ناپایدار کند. در R5 حالت `strict` فعال شده است؛ بنابراین فقط ۱۳ تستی که صریحاً با `@pytest.mark.asyncio` مشخص شده‌اند توسط افزونه اجرا می‌شوند.

موارد نهایی:
- `pytest-asyncio==1.3.0` در همه فایل‌های Development Requirements.
- بارگذاری اجباری افزونه با `-p pytest_asyncio.plugin`.
- `asyncio_mode = strict` و loop scope ثابت.
- جلوگیری از Skip خاموش تست‌های coroutine در Quality Gate.
- پوشش تست به گروه‌های ۸ فایل برای پایداری Railway.
- timeout آزمون اصلی ۳۰۰ ثانیه.
- نصب فونت‌های PDF در Quality Stage.
- تست‌های Back/Cancel با کلاس واقعی PTB سازگار شده‌اند.
