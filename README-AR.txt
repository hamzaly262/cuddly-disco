# Odoo + PostgreSQL جاهز للرفع على GitHub وRender

## الخطوة 1: تجهيز GitHub
1. افتح https://github.com وسجّل دخولك.
2. أنشئ Repository جديد (مثلاً: odoo-online-ready).
3. ارفع الملفات الموجودة هنا في المستودع:
   - docker-compose.yml
   - .env
   - README-AR.txt
   - مجلدات البيانات الفارغة: db-data، odoo-data، extra-addons

## الخطوة 2: إنشاء خدمة على Render
1. سجل دخولك في https://render.com.
2. اضغط "New" ثم "Web Service".
3. اربط حساب GitHub واختر Repository الذي رفعته.
4. اختر "Docker" كنوع الخدمة.
5. اضغط "Create Web Service".

## الخطوة 3: فتح Odoo
- بعد اكتمال تشغيل الخدمة، Render يعطيك رابط مباشر.
- افتح الرابط في المتصفح.
- عند أول دخول، حدد كلمة مرور Administrator.
- PostgreSQL موجود مسبقاً:
  - User: odoo
  - Password: odoo (أو حسب .env)

الآن يمكنك الدخول والعمل على Odoo من أي مكان.
