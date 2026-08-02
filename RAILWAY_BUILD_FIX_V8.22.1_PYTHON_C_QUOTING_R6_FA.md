# اصلاح نهایی Build Railway — Sentinel v8.22.1 R6

## علت خطای ثبت‌شده

مرحله نصب وابستگی‌ها موفق بود و `pip check` پیام `No broken requirements found` داد. شکست Build از فرمان بررسی نسخه `pytest-asyncio` در Dockerfile ایجاد می‌شد:

```dockerfile
python -c "import pytest_asyncio; print(\'pytest-asyncio=\' + pytest_asyncio.__version__)"
```

در پوسته POSIX، بک‌اسلش‌های قبل از تک‌کوتیشن داخل دابل‌کوتیشن حذف نمی‌شوند و عیناً به Python می‌رسند؛ در نتیجه Python با خطای زیر متوقف می‌شد:

```text
SyntaxError: unexpected character after line-continuation character
```

## اصلاحات R6

1. فرمان `python -c` در هر دو فایل `Dockerfile` و `Dockerfile.quality` با کوتیشن معتبر POSIX/Python جایگزین شد.
2. بارگذاری اجباری `-p pytest_asyncio.plugin` از `pytest.ini` حذف شد؛ این پلاگین از Entry Point خودکار Pytest بارگذاری می‌شود و بارگذاری دوباره می‌تواند خطای `Plugin already registered` ایجاد کند.
3. تست رگرسیون Build به‌روزرسانی شد تا هم کوتیشن خراب و هم بارگذاری دوباره پلاگین را رد کند.
4. فونت‌های DejaVu و تنظیمات Coverage در هر دو Dockerfile یکسان‌سازی شدند تا Quality Dockerfile مستقل نیز تست PDF را اجرا کند.
5. `sentinel_runtime.zip` از سورس اصلاح‌شده بازسازی و SHA-256 داخلی دوباره تولید شد.
6. استخراج تمیز Bundle، تطابق بایت‌به‌بایت، Compile Python، JavaScript و مجموعه کامل Pytest دوباره بررسی شد.

## نتیجه اعتبارسنجی محلی

- تست‌های شناسایی‌شده: 409
- موفق: 405
- Skip: 4 (وابسته به Telegram Runtime واقعی در محیط محلی)
- ناموفق: 0
- Coverage کل: 21٪ (حد Candidate: 19٪)
- Coverage مسیرهای حیاتی: 75٪ (حد Candidate: 75٪)
- Compile Python: موفق
- Mini App JavaScript: موفق
- Runtime bundle restore: موفق

## محدودیت شفاف

Docker Engine داخل محیط بررسی محلی در دسترس نبود؛ بنابراین خود Image روی Docker محلی ساخته نشد. با این حال، فرمان دقیق شکست‌خورده Railway به‌صورت مستقل اجرا شد، Bundle تمیز استخراج شد و Quality Gate تا تولید Proof معتبر تکمیل شد.
