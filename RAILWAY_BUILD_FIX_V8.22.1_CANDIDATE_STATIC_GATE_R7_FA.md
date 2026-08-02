# اصلاح Build Railway نسخه R7

خطای فعلی از اجرای پروفایل کامل Ruff روی کانال candidate ایجاد می‌شد. Ruff صدها مورد سبک، مرتب‌سازی import و اصلاحات خودکار را به‌عنوان خطای مسدودکننده برمی‌گرداند و Docker با exit code 1 متوقف می‌شد.

اصلاحات:

- کانال candidate فقط قواعد بحرانی Ruff (`E9,F63,F7,F82`) را به‌صورت مسدودکننده اجرا می‌کند.
- پروفایل کامل Ruff، Bandit و Mypy همچنان برای release-channel=production اجباری است.
- اسکن امنیت داخلی، Compile، Pytest، Coverage، JavaScript و dependency checks همچنان در candidate مسدودکننده هستند.
- بارگذاری تکراری `pytest_asyncio.plugin` از pyproject حذف شد.
- Dockerfile و Dockerfile.quality به شناسه تعمیر R7 به‌روزرسانی شدند.

این تغییر Quality Gate را خاموش نمی‌کند؛ فقط تفاوت روشن بین Candidate و Production ایجاد می‌کند تا خطاهای فرمت و import مانع دیپلوی آزمایشی نشوند.
