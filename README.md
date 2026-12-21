# Carest-Studio-showcase
Full-stack luxury car detailing &amp; e-commerce platform built with Django, Next.js, Docker &amp; Caddy. (Architecture Showcase — Source code excluded)

# Carest | کارست

### پلتفرم هوشمند مدیریت خدمات دیتیلینگ و مراقبت VIP خودرو

**Carest** یک پلتفرم جامع برای مدیریت و ارائه خدمات تخصصی دیتیلینگ و مراقبت خودرو است که با هدف یکپارچه‌سازی تجربه مشتریان و فرایندهای مدیریتی مراکز خدمات خودرویی توسعه داده شده است.

این پلتفرم ترکیبی از یک وب‌سایت عمومی، فروشگاه آنلاین و سیستم مدیریت یکپارچه است که فرایندهای پذیرش خودرو، مدیریت خدمات، فروش محصولات، سفارش‌ها و صدور فاکتور را در یک محیط واحد فراهم می‌کند.

**Developed by Repto Team**

<sub>Turning Ideas into Digital Reality.</sub>

---

## معرفی پروژه

کارست با هدف ایجاد یک تجربه دیجیتال یکپارچه برای کسب‌وکارهای فعال در حوزه دیتیلینگ و خدمات VIP خودرو طراحی و توسعه داده شده است.

این سیستم دو بخش اصلی دارد:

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
- مدیریت سفارش‌های مشتریان
- ثبت و مدیریت سفارش‌های دستی
- صدور و چاپ فاکتور خدمات و سفارش‌ها
- مدیریت نرخ ارز و قیمت‌گذاری

---

## امکانات و ویژگی‌های فنی

### معماری Full-Stack

پیاده‌سازی سیستم با معماری تفکیک‌شده Frontend و Backend و ارتباط ساختاریافته از طریق API.

### مدیریت وضعیت و داده‌ها

استفاده از Server Actions و Zustand برای مدیریت ارتباطات سمت سرور و وضعیت بخش‌های مختلف رابط کاربری.

### مدیریت سفارش و فاکتور

ثبت اطلاعات مالی سفارش در زمان ثبت، مدیریت وضعیت سفارش‌ها و تولید فاکتورهای قابل چاپ.

### زیرساخت و استقرار

استفاده از Docker و Docker Compose برای مدیریت سرویس‌ها و تفکیک محیط توسعه از محیط عملیاتی.

### امنیت و پایداری

- ارتباط امن از طریق HTTPS
- جداسازی سرویس‌های داخلی از اینترنت عمومی
- استفاده از کوکی‌های امن و HttpOnly
- مدیریت نشست‌های کاربری و مدیریتی
- محدودسازی درخواست‌های حساس
- مدیریت پایدار داده‌ها و فایل‌های رسانه‌ای

---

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

---

## معماری سیستم

Carest با معماری تفکیک‌شده و سرویس‌های کانتینری طراحی شده است.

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

در محیط Production، Caddy به‌عنوان Reverse Proxy مسئول مدیریت ترافیک ورودی و HTTPS است. ارتباط بین سرویس‌های Frontend و Backend در شبکه داخلی Docker انجام می‌شود.

این ساختار به جداسازی مسئولیت‌ها، مدیریت بهتر سرویس‌ها و استقرار قابل اطمینان‌تر کمک می‌کند.

---

## تصاویر پروژه

تصاویر محیط کاربری و بخش‌های مختلف پلتفرم در این قسمت قرار می‌گیرند.

<!-- Add project screenshots to assets/screenshots/ -->

### وب‌سایت و فروشگاه

![Carest Website](assets/screenshots/website.png)

![Carest Website](assets/screenshots/services.png)


### پنل مدیریت

![Carest Admin Panel](assets/screenshots/admin_panel.png)

### مدیریت سفارش‌ها

![Carest Orders](assets/screenshots/panel_admin(2).png)

---

## مشاهده پروژه

**Live Website:** [www.carest.studio](https://www.carest.studio)

**Project Type:** Full-Stack Web Application

**Category:** Automotive Services & E-commerce

**Development Team:** Repto Team

**Status:** Live

---

## درباره کد منبع

این پروژه به‌صورت اختصاصی توسعه داده شده و کد منبع آن به دلایل مالکیت و ملاحظات تجاری به‌صورت عمومی منتشر نشده است.

این مخزن صرفاً با هدف معرفی پروژه، نمایش قابلیت‌های فنی و ارائه مستندات عمومی آن ایجاد شده است.

---

# English Version

## About Carest

**Carest** is a full-stack digital platform designed for VIP automotive detailing, vehicle care services, and an integrated online store.

The platform brings customer-facing experiences and business management operations together in one unified system.

Developed to streamline automotive service operations, Carest combines modern web technologies with a structured backend architecture.

## Core Features

### Customer Platform

- Automotive detailing and service presentation
- Online product catalog
- Product search and filtering
- Shopping cart and online ordering
- Customer accounts and profiles
- Order tracking and status management

### Admin Management System

- Vehicle reception and customer information management
- Service and service-type management
- Product and category management
- Order management
- Manual order creation
- Invoice generation and printing
- Exchange rate and pricing management

## Technical Highlights

- Full-stack architecture with separated frontend and backend
- RESTful API integration
- Server Actions for server-side operations
- Zustand for state management
- Modular and feature-based frontend architecture
- Docker-based deployment
- Automated HTTPS management with Caddy
- Isolated internal services and secure session management
- Persistent data and media storage

## Technology Stack

**Frontend:** Next.js, TypeScript, Tailwind CSS, Zustand

**Backend:** Python, Django, Gunicorn

**Database:** SQLite

**Infrastructure:** Docker, Docker Compose, Caddy

**Communication:** REST API, Server Actions

## System Architecture

Carest uses a containerized architecture with independently managed frontend and backend services.

Caddy acts as the reverse proxy and HTTPS gateway, while internal application services communicate through a private Docker network.

This architecture provides better service isolation, maintainability, and deployment flexibility.

## Project Information

| Attribute | Details |
|---|---|
| Project | Carest |
| Type | Full-Stack Web Application |
| Industry | Automotive Services |
| Development | Repto Team |
| Status | Live |
| Website | [carest.studio](https://www.carest.studio) |

## Source Code

The source code is maintained privately due to project ownership and commercial considerations.

This repository serves as a public portfolio and technical overview of the project.

---

**Designed & Developed by Repto Team**

*Turning Ideas into Digital Reality.*
