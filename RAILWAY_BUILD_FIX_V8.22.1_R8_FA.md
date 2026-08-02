# اصلاح نهایی Build Railway — SENTINEL v8.22.1 R8

این بسته از runtime امضاشدهٔ نسخهٔ R7 بازسازی و خطاهای قابل‌بازتولید آن اصلاح شده است.

## خطاهای ریشه‌ای اصلاح‌شده

- مسیر فونت PDF فقط برای Linux تعریف شده بود و quality gate روی محیط‌های بازیابی Windows شکست می‌خورد. انتخاب فونت اکنون به‌ترتیب از override اپراتور، DejaVu روی Railway، فونت Unicode سیستم و fallback داخلی ReportLab انجام می‌شود.
- `coverage==7.13.3` در صورت ناخوانا بودن یکی از پوشه‌های والد با `PermissionError` متوقف می‌شد. هر سه فایل dependency به نسخهٔ اصلاح‌شدهٔ `coverage==7.15.2` ارتقا یافتند.
- Ruff فایل‌های fragment در `bot_runtime` را مستقل تحلیل می‌کرد و namespace تزریق‌شده در `bot.py` را نمی‌دید. استثنای `F821` فقط برای ۱۲ fragment صریح و ثبت‌شده اعمال شد؛ `shared.py` و همهٔ ماژول‌های عادی همچنان کاملاً بررسی می‌شوند.
- یک خطای واقعی `F821` در ثبت شکست اسکن AI رفع شد: اطلاعات exception پیش از خروج از بلوک `except` capture می‌شود.
- فایل‌های test که بدون encoding خوانده می‌شدند به UTF-8 صریح تغییر یافتند.
- محیط‌های مجازی با نام‌هایی مانند `.venv-build` دیگر وارد ZIP انتشار یا اسکن Ruff نمی‌شوند.
- شناسهٔ تعمیر Docker به `railway-candidate-portable-quality-r8` تغییر کرد تا کش لایه‌های R7 دوباره استفاده نشود.

## نتیجهٔ اعتبارسنجی

- Pytest: ۴۱۲ موفق از ۴۱۲، بدون failure
- Application build check: موفق، ۴۹۳ handler
- Ruff critical correctness: موفق
- Dependency boundary، circular import و security scan: موفق
- Mini App JavaScript: موفق
- Coverage کل: ۲۲٪ با حداقل candidate برابر ۱۹٪
- Coverage مسیرهای بحرانی: ۷۵٪ با حداقل candidate برابر ۷۵٪

برای استقرار، محتوای ZIP خروجی را در ریشهٔ repository جایگزین کنید و Railway را با گزینهٔ پاک‌سازی build cache دوباره deploy کنید.
