# اصلاح نهایی Build Railway — SENTINEL v8.22.1 Clean Bundle R2

علت تکرار خطای ۸ تست، ترکیب فایل‌های قدیمی Repository با کد و تست‌های نسخه جدید بود. در این نسخه، Docker دیگر `COPY . .` انجام نمی‌دهد و کل برنامه را فقط از `sentinel_runtime.zip` امضاشده و دارای SHA-256 بازسازی می‌کند.

## اصلاحات اصلی

- حذف کامل وابستگی Build به فایل‌های پراکنده و قدیمی GitHub.
- محدودشدن Build Context به سه فایل `restore_runtime.py`، `sentinel_runtime.zip` و فایل checksum.
- بررسی SHA-256 قبل از Extract.
- استخراج در پوشه کاملاً خالی `/app`.
- مقایسه بایت‌به‌بایت تمام فایل‌های Extractشده با Bundle.
- اجرای Quality Gate روی همان سورسی که وارد Image نهایی می‌شود.
- حفظ جدایی دکمه Back، Cancel، Pagination و Permission Toggle.
- بررسی خروجی PDF دوره سیگنال و وجود تمام سناریوهای Regression.

## نتیجه آزمون روی استخراج تمیز Bundle

- 44 فایل تست
- 408 تست جمع‌آوری و اجراشده
- 404 موفق
- 4 Skip
- 0 شکست

Smokeهای Offline، پرداخت دستی، Load، Security Scan، Circular Import، Dependency Boundary، Compile و Mini App JavaScript نیز موفق بودند.
