# Carest | کارست

### پلتفرم هوشمند مدیریت خدمات دیتیلینگ و مراقبت VIP خودرو

**Carest** یک پلتفرم فول‌استک برای مدیریت و ارائه خدمات تخصصی دیتیلینگ و مراقبت خودرو است؛ ترکیبی از وب‌سایت عمومی، فروشگاه آنلاین و سیستم مدیریت یکپارچه که پذیرش خودرو، مدیریت خدمات، فروش محصولات، سفارش‌ها و صدور فاکتور را در یک محیط واحد فراهم می‌کند.

🌐 **Live:** [www.carest.studio](https://www.carest.studio)
👥 **Developed by:** [Repto Team](https://github.com/ReptoTeam)
📌 **Status:** Live — Architecture showcase, source code excluded

![Carest Website](assets/screenshots/website.png)

---

## معرفی پروژه

کارست برای ایجاد یک تجربه دیجیتال یکپارچه برای کسب‌وکارهای فعال در حوزه دیتیلینگ و خدمات VIP خودرو طراحی و توسعه داده شده است و دو بخش اصلی دارد:

### ۱. وب‌سایت و پنل مشتریان

- معرفی خدمات تخصصی دیتیلینگ و مراقبت خودرو
- نمایش دسته‌بندی‌ها و محصولات فروشگاه
- جستجو و فیلتر محصولات
- سبد خرید و ثبت سفارش آنلاین
- حساب کاربری و مدیریت اطلاعات مشتری
- مشاهده و پیگیری وضعیت سفارش‌ها

### ۲. پنل مدیریت یکپارچه

- پذیرش و ثبت اطلاعات خودروهای مشتریان
- مدیریت خدمات و انواع سرویس‌ها
- مدیریت محصولات و دسته‌بندی‌ها
- مدیریت سفارش‌های مشتریان و ثبت سفارش دستی
- صدور و چاپ فاکتور خدمات و سفارش‌ها
- مدیریت نرخ ارز و قیمت‌گذاری

---

## تصاویر پروژه

### وب‌سایت و فروشگاه

![Carest Services](assets/screenshots/services.png)

### پنل مدیریت

![Carest Admin Panel](assets/screenshots/admin_panel.png)

### مدیریت سفارش‌ها

![Carest Orders](<assets/screenshots/panel_admin(2).png>)

---

## ویژگی‌های فنی

- **معماری Full-Stack:** تفکیک Frontend و Backend و ارتباط ساختاریافته از طریق API
- **مدیریت وضعیت و داده:** Server Actions و Zustand برای ارتباطات سمت سرور و وضعیت رابط کاربری
- **مدیریت سفارش و فاکتور:** ثبت اطلاعات مالی سفارش در زمان ثبت، مدیریت وضعیت و تولید فاکتور قابل چاپ
- **زیرساخت و استقرار:** Docker و Docker Compose برای مدیریت سرویس‌ها و تفکیک محیط توسعه از محیط عملیاتی
- **امنیت و پایداری:** HTTPS، جداسازی سرویس‌های داخلی از اینترنت عمومی، کوکی‌های امن و HttpOnly، مدیریت نشست‌ها، محدودسازی درخواست‌های حساس و مدیریت پایدار داده‌ها و فایل‌های رسانه‌ای

## فناوری‌های استفاده‌شده

| بخش | تکنولوژی |
|---|---|
| Frontend | Next.js, TypeScript |
| UI Styling | Tailwind CSS |
| State Management | Zustand |
| Backend | Python, Django |
| Application Server | Gunicorn |
| Database | SQLite |
| Reverse Proxy | Caddy |
| Containerization | Docker, Docker Compose |
| Communication | REST API, Server Actions |

## معماری سیستم

```text
              Internet
                  |
                  v
              Caddy
             /     \
            v       v
       Next.js    Django
       Frontend   Backend
                     |
                     v
                  SQLite
```

در محیط Production، ‏Caddy به‌عنوان Reverse Proxy مسئول مدیریت ترافیک ورودی و HTTPS است و ارتباط سرویس‌های Frontend و Backend در شبکه داخلی Docker انجام می‌شود؛ ساختاری برای جداسازی مسئولیت‌ها، مدیریت بهتر سرویس‌ها و استقرار قابل اطمینان‌تر.

## درباره کد منبع

این پروژه به‌صورت اختصاصی توسعه داده شده و کد منبع آن به دلایل مالکیت و ملاحظات تجاری به‌صورت عمومی منتشر نشده است. این مخزن صرفاً برای معرفی پروژه، نمایش قابلیت‌های فنی و ارائه مستندات عمومی آن ایجاد شده است.

---

# English Version

## About Carest

**Carest** is a full-stack digital platform for VIP automotive detailing, vehicle care services, and an integrated online store. It brings the customer-facing experience and business management operations together in one unified system.

🌐 **Live:** [www.carest.studio](https://www.carest.studio) · **Status:** Live · **Development:** Repto Team

## Core Features

**Customer platform:** service presentation, product catalog with search and filtering, shopping cart and online ordering, customer accounts, and order tracking.

**Admin system:** vehicle reception and customer management, service and product management, order management with manual order creation, invoice generation and printing, and exchange-rate and pricing management.

## Technical Highlights

- Full-stack architecture with separated frontend and backend
- RESTful API integration and Server Actions
- Zustand state management and a modular, feature-based frontend
- Docker-based deployment with automated HTTPS via Caddy
- Isolated internal services, secure session management, and persistent data and media storage

## Technology Stack

**Frontend:** Next.js, TypeScript, Tailwind CSS, Zustand
**Backend:** Python, Django, Gunicorn
**Database:** SQLite
**Infrastructure:** Docker, Docker Compose, Caddy
**Communication:** REST API, Server Actions

## Source Code

The source code is maintained privately due to project ownership and commercial considerations. This repository serves as a public portfolio and technical overview of the project.

---

**Designed & Developed by Repto Team**

*Turning Ideas into Digital Reality.*
