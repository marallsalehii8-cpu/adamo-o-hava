# آدم و حوا

وب‌سایت فارسی گروه دف‌نوازان آدم و حوا، ساخته‌شده با Django.

## اجرای پروژه

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

سپس به http://127.0.0.1:8000 بروید.

## تنظیمات استقرار

متغیرهای محیطی زیر را در محیط اجرا تنظیم کنید:
- `DJANGO_SECRET_KEY`
- `DJANGO_DEBUG=False`
- `DJANGO_ALLOWED_HOSTS`

فایل‌های محلی، پایگاه داده توسعه و اسرار محیطی نباید در Git ثبت شوند.
