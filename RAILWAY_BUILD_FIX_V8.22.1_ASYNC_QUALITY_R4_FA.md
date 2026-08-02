# اصلاح Build Railway — R4

علت پنهان خطای پس از رفع ۸ تست قبلی، ناقص بودن محیط تست Railway بود. پروژه ۱۳ تست coroutine با `@pytest.mark.asyncio` داشت، اما `pytest-asyncio` در فایل‌های development requirements وجود نداشت؛ بنابراین Railway آن‌ها را Skip می‌کرد. این موضوع پوشش مسیرهای بحرانی را از مرز ۷۵٪ پایین می‌آورد و Quality Gate در مرحله پوشش شکست می‌خورد.

اصلاحات R4:
- افزودن و Pin کردن `pytest-asyncio==1.3.0` در تمام فایل‌های development requirements.
- بارگذاری صریح افزونه در `pytest.ini` و `pyproject.toml`.
- Fail-fast در Quality Gate اگر تست async وجود داشته باشد ولی افزونه نصب نشده باشد.
- اجرای پوشش در گروه‌های ۸ فایل برای جلوگیری از گیرکردن teardown و کاهش مصرف حافظه Railway.
- افزایش timeout آزمون اصلی به ۳۰۰ ثانیه.
- بررسی مستقیم نصب افزونه در Docker Quality Stage.
- افزودن تست رگرسیون برای همین سناریو.
