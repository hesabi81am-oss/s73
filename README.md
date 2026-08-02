# SENTINEL 8.23.1

نسخهٔ یکپارچهٔ ربات تلگرام و Mini App سنتینل برای استقرار روی Railway. مسیرهای سیگنال، پرداخت، ژورنال، پشتیبانی، کمپین و پنل مدیریت از دیتابیس و سرویس‌های مشترک استفاده می‌کنند.

> این بسته **Release Candidate** است. تأیید نهایی Production به تست زنده Telegram، PostgreSQL، Redis و Docker روی محیط Railway نیاز دارد.

## تغییر مهم نسخه 8.23.1

- اصلاح مسیر اجرایی Gemini با Function Calling واقعی و Router قطعی برای فرمان‌های حساس مدیر.
- محدودسازی Gemini کاربر به پرسش‌های ازپیش‌تعریف‌شده درباره حساب خودش، سیگنال، ژورنال، ریسک، VIP و راهنمای ربات.
- آموزش کار با ربات و آموزش ترید به‌عنوان تنها دو مسیر آموزشی؛ محتوای پولی با رسید و تأیید ادمین و محافظت از فوروارد.
- خرید Mini App با کد تخفیف اختیاری، کلید Idempotency خودکار، نمایش مبلغ نهایی و پیش‌نمایش رسید.
- مسابقه کندل با سؤال، مدت و رتبه‌بندی ۱۰/۷/۵/۳؛ مسابقه جهت بازار بعد از خبر با جایزه قابل‌کنترل.
- تکمیل CRM خط فروش، پیام مستقیم و ارسال کد تخفیف، مرکز نگهداشت و تمدید هوشمند.
- پروفایل ماشین‌حساب با سرمایه و اهرم‌های ثابت فارکس/کریپتو و جریان سرمایه خودم یا سرمایه جدید.
- رفرال با امتیاز قابل‌کنترل و تمدید ۳۰روزه VIP پس از خرید دو کاربر دعوت‌شده.
- آلبوم دو عکس سیگنال، حذف دوره بسته‌شده، و ناوبری پاک و یکپارچه در منوهای ربات.

## تغییر مهم نسخه 8.22.4

- رفع خطای عمومی گفت‌وگوی Gemini که با پیام «خطای پیش‌بینی‌نشده» و شناسه پیگیری نمایش داده می‌شد.
- نگه‌داشتن Conversation State هنگام خطای Provider، Parser، دیتابیس یا اجرای ابزار.
- افزودن پاسخ بازیابی محلی بر پایه داده‌های واقعی Sentinel؛ برای تیکت‌ها، وضعیت، اولویت و موارد اخیر نمایش داده می‌شود.
- هدایت خودکار درخواست ادمین اصلی از حوزه عمومی مدیریت به حوزه مرتبط مانند تیکت، سیگنال، کانال، CRM، ریسک و سیستم.
- حذف ادعای نادرست «عملیات ذخیره شد» از Error Handler عمومی؛ رخداد با شناسه بازیابی ثبت می‌شود.
- حفظ کنترل مجوز مدیران فرعی و جلوگیری از عبور خودکار آن‌ها میان حوزه‌های مدیریتی.

## تغییرات رابط تلگرام نسخه قبلی

- Reply Keyboard پایین چت به‌طور کامل حذف شده است.
- هر کیبورد ذخیره‌شده از نسخه‌های قبلی با `ReplyKeyboardRemove` پاک می‌شود.
- دکمه سمت چپ کادر پیام تلگرام به منوی Commandهای ربات اختصاص یافته است.
- Mini App دیگر جای منوی Command را نمی‌گیرد و از دکمه داخل پیام یا فرمان `/miniapp` باز می‌شود.
- دکمه‌های «شروع مجدد» و «لغو عملیات» از منوی اصلی داخل پیام حذف شده‌اند.
- فرمان‌های فارسی و انگلیسی برای Start، Menu، VIP، قیمت بازار، ماشین‌حساب، رفرال، حساب، مرکز معاملات، سیگنال، پشتیبانی، Mini App، زبان، شناسه و لغو عملیات ثبت می‌شوند.

## معماری داده

- **سیگنال:** ربات/Mini App → صف مشترک → انتشار کانال → Feed مشترک.
- **VIP و Billing:** سفارش و رسید → تأیید ادمین → Entitlement مشترک.
- **ژورنال:** معامله دستی یا سیگنال گرفته‌شده → Repository مشترک → آمار و PDF.
- **پشتیبانی:** ربات/Mini App → تیکت مشترک → Outbox اعلان تلگرام.
- **کمپین و دوره:** دوره‌های نام‌دار، آرشیو، گزارش PDF و تحلیل کمپین در هر دو رابط.

## بررسی آفلاین

```bash
PYTHONPATH=. python -m pytest -q
python scripts/build_webapp_assets.py
python scripts/staging_smoke.py --offline
python scripts/server_preflight.py
python scripts/security_scan.py
```

در محیطی که `python-telegram-bot` نصب نیست، تست‌ها از Shim محدود استفاده می‌کنند. این Shim وارد Runtime یا Docker Image نمی‌شود.

## تأیید زنده Staging

```bash
export TEST_DATABASE_URL='postgresql://...'
export TEST_REDIS_URL='redis://...'
export TEST_BOT_TOKEN='...'
export TEST_PUBLIC_CHANNEL_ID='-100...'
export TEST_PRIVATE_CHANNEL_ID='-100...'
python scripts/live_staging_attestation.py
```

نبود این متغیرها با وضعیت `NOT_ATTESTED` ثبت می‌شود و به‌معنای تست زنده نیست.

## Docker و Railway

```bash
docker build --no-cache -t sentinel:8.23.1 .
docker build --no-cache -f Dockerfile.quality -t sentinel-quality:8.23.1 .
```

- Start Command دستی تنظیم نکنید؛ Dockerfile و `railway.toml` مسیر اجرا را تعیین می‌کنند.
- در Polling فقط یک Replica اجرا شود؛ برای چند Replica از Webhook استفاده شود.
- Liveness: `/healthz`
- Readiness: `/readyz`
- داده‌ها و رسیدها باید روی PostgreSQL/Volume پایدار یا فضای خصوصی سازگار نگهداری شوند.

## فایل‌های نسخه

- `RELEASE_NOTES_V8.22.4_FA.md`
- `IMPLEMENTATION_REPORT_V8.22.4_FA.md`
- `FINAL_AUDIT_V8.22.4_FA.md`
- `QUALITY_PROOF.json`
- `RELEASE_MANIFEST.json`
- `SHA256SUMS.txt`

## Gemini AI Command Center — Primary Admin Full Access (v8.22.4)

در R14، مسیر گفت‌وگوی داخل تلگرام در برابر خطاهای غیرمنتظره مقاوم شده است. پاسخ Gemini یا گزارش بازیابی Sentinel به کاربر تحویل می‌شود و گفت‌وگو در حالت فعال باقی می‌ماند.

SENTINEL exposes a server-side Gemini layer for management, CRM, user behavior, channel content, tickets, signals, risk, system monitoring, education and commerce. When the authenticated numeric primary administrator enables full access, Gemini can invoke every registered Sentinel administrator action, including payment approval/rejection, VIP-plan management, discounts, user/admin management and direct signal publication.

Every call still passes the shared action registry, primary-admin identity check, closed payload schema, explicit-command binding, permission validation and security audit. Delegated administrators remain permission-bound. Human-attestation/meta-approval endpoints are not recursively exposed as Gemini tools.

Raw shell execution, arbitrary SQL, secret extraction, unrestricted file-system access, direct deployment and direct MT5 order execution are infrastructure primitives rather than Sentinel application actions, so they are not added to the model tool catalog.

Configure Gemini only through Railway server variables. Never place the API key in Mini App JavaScript or a downloadable package. See `GEMINI_RAILWAY_VARIABLES_TEMPLATE.txt`.

End users remain isolated from administrator tools and other users' data. Their AI access can be set to `VIP only` or `all users` from the bot or Mini App.
