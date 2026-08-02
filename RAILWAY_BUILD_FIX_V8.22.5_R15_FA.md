# اصلاح Build Railway — SENTINEL 8.22.5 R15

## علت خطا

در محیط واقعی `python-telegram-bot`، خصوصیت‌های `effective_user` و `effective_chat` خروجی محاسبه‌شده و فقط‌خواندنی کلاس `telegram.Update` هستند و پارامتر سازنده محسوب نمی‌شوند. تست رگرسیون نسخه قبلی آن‌ها را مستقیماً به `Update(...)` می‌فرستاد و Quality Gate با خطای زیر متوقف می‌شد:

```text
TypeError: Update.__init__() got an unexpected keyword argument 'effective_user'
```

## اصلاح

- ساخت Update تست به حداقل API معتبر `Update(update_id=501)` تغییر کرد.
- چون محاسبه کلید کاربر موضوع این تست نیست، تابع `_key` فقط در همان تست با کلید ثابت جایگزین شد.
- تست با Telegram Stub آفلاین و کلاس واقعی PTB سازگار است.
- تمام موارد استفاده از `Update(...)` در پوشه tests بازبینی شد و مورد ناسازگار دیگری وجود نداشت.

## اعتبارسنجی

- کل Suite: 433 تست، 429 موفق، 4 Skip، صفر شکست.
- Quality Gate candidate با آستانه Coverage نسخه Docker اجرا شد.
- Runtime ZIP و checksum پس از اصلاح دوباره ساخته می‌شوند تا Railway دقیقاً همان سورس تست‌شده را Build کند.
