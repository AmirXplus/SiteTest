
<div align="center">

# 🧪 SiteTest

**Experimental Digital Storefront**

An unfinished experimental e-commerce project exploring dynamic products, user authentication, order management, and backend integrations.

پروژه آزمایشی فروشگاه دیجیتال؛ بررسی سیستم محصولات پویا، کاربران، سفارش‌ها و اتصال به بک‌اند

[![Website](https://img.shields.io/badge/Website-Preview-8A2BE2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://sidkashoptest.netlify.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/AmirXplus/SiteTest)
[![Status](https://img.shields.io/badge/Status-Experimental-orange?style=for-the-badge)](https://github.com/AmirXplus/SiteTest)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)

[🇺🇸 English](#-english) · [🇮🇷 فارسی](#-فارسی)

</div>

---

## 🇺🇸 English

## ⚠️ Project Status

**SiteTest is an unfinished experimental project.**

It is preserved as a development experiment and should not be considered a production-ready e-commerce platform.

Some integrations and application flows may require additional configuration, testing, or implementation.

## 📌 About

**SiteTest** is an experimental digital storefront developed to explore a more advanced shopping experience.

Unlike a simple static product page, the project contains multiple application components, including dynamic product rendering, user authentication interfaces, order handling, support tickets, administrative views, and backend integration.

The repository also includes alternative service implementations and fallback data handling.

🌐 **Preview:** https://sidkashoptest.netlify.app/

## ✨ Implemented Components

- 🛍️ Dynamic product catalog
- 🔎 Product category filters
- 💰 Pricing table
- 🛒 Shopping cart interface
- 👤 User login and registration interfaces
- 📦 Checkout workflow
- 🎫 User support ticket interface
- 🛠️ Administrative dashboard interface
- 📊 Order, user, and ticket management views
- 🗄️ Supabase integration
- 🔄 Fallback data handling
- 🔐 Experimental Telegram verification module
- 📱 Responsive frontend layout

> These are components present in the source code. Their production readiness and complete end-to-end operation are not guaranteed.

## 🧰 Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | User interface and responsive styling |
| JavaScript | Application logic |
| Supabase | Backend and database integration |
| Telegram | Experimental verification integration |
| Git | Version control |

## 📂 Project Structure

```text
SiteTest/
├── fallback-data.js
├── index.html
├── main.js
├── style.css
├── supabase-config.js
├── supabase-service-complete.js
├── supabase-service-fixed.js
├── supabase-service.js
├── telegram-2fa.js
├── README.md
└── LICENSE
```

### 📄 Important Files

| File | Description |
|---|---|
| `index.html` | Main application interface and page structure |
| `style.css` | Application styling |
| `main.js` | Main frontend logic |
| `fallback-data.js` | Fallback data implementation |
| `supabase-config.js` | Supabase client configuration |
| `supabase-service.js` | Main Supabase service implementation |
| `supabase-service-fixed.js` | Alternative service implementation |
| `supabase-service-complete.js` | Additional service implementation |
| `telegram-2fa.js` | Telegram verification module |

## 🧩 Application Architecture

### 1. Main Interface

`index.html` provides the main page structure and contains the application interface.

It includes the product area, pricing section, user dialogs, checkout interface, support section, and administrative interface.

### 2. Dynamic Product Catalog

Products are rendered dynamically rather than being limited to hardcoded HTML cards.

The interface includes category filters and product information such as:

- Product name
- Description
- Price
- Category
- Product actions

### 3. User Authentication Interface

The frontend includes login and registration interfaces.

The forms collect user information and connect to the application's authentication logic.

### 4. Shopping Cart and Checkout

The project includes a shopping cart interface and a checkout workflow.

The checkout interface is intended to collect the information needed to continue an order.

### 5. Support Tickets

Users have an interface for submitting and viewing support tickets.

### 6. Administrative Interface

The source includes an administrative dashboard interface with sections for:

- Orders
- Support tickets
- Users
- General statistics

### 7. Backend Integration

The project uses Supabase-related service files.

The application attempts to load its backend services and includes alternative implementations and fallback data handling.

### 8. Telegram Verification

An experimental Telegram verification module is included in the repository.

Its integration should be reviewed and tested carefully before being used in a real authentication workflow.

## 🚀 Getting Started

### Requirements

- A modern web browser
- Git
- A code editor
- Internet connection
- A configured Supabase project for backend-dependent features

Python is optional and can be used as a local development server.

### 1. Clone the Repository

```bash
git clone https://github.com/AmirXplus/SiteTest.git
```

### 2. Enter the Project Directory

```bash
cd SiteTest
```

### 3. Run a Local Server

Because the project loads JavaScript files and external services, using a local HTTP server is recommended.

```bash
python -m http.server 8000
```

Open:

```text
http://localhost:8000
```

> Opening the HTML file directly with `file://` may cause issues with JavaScript module loading or external requests.

## ⚙️ Backend Configuration

The project includes Supabase configuration and service files.

Before testing backend-dependent features:

1. Create or select a Supabase project.
2. Review the configuration file.
3. Use the appropriate public client key.
4. Configure database tables and policies.
5. Enable Row Level Security where appropriate.
6. Test authentication and data access.
7. Verify that users can only access the records they are authorized to access.

### 🔐 Important Supabase Security Notes

- Never place a Supabase `service_role` key in frontend code.
- A public anonymous key is not a substitute for database security.
- Configure Row Level Security policies carefully.
- Never rely only on frontend checks for administrator permissions.
- Keep privileged operations on a trusted backend.

## 💻 Platform Setup

### 🪟 Windows

Install Git and Python if needed.

Open PowerShell:

```powershell
git clone https://github.com/AmirXplus/SiteTest.git
cd SiteTest
```

Open in VS Code:

```powershell
code .
```

Run the local server:

```powershell
py -m http.server 8000
```

### 🐧 Linux

Install the required tools:

```bash
sudo apt update
sudo apt install git python3
```

Clone and run:

```bash
git clone https://github.com/AmirXplus/SiteTest.git
cd SiteTest
python3 -m http.server 8000
```

### 🍎 macOS

Install command-line tools:

```bash
xcode-select --install
```

Clone and run:

```bash
git clone https://github.com/AmirXplus/SiteTest.git
cd SiteTest
python3 -m http.server 8000
```

### 📱 Android / Termux

Update Termux:

```bash
pkg update && pkg upgrade
```

Install Git and Python:

```bash
pkg install git python
```

Clone the repository:

```bash
git clone https://github.com/AmirXplus/SiteTest.git
cd SiteTest
```

Start the local server:

```bash
python -m http.server 8000
```

Open:

```text
http://127.0.0.1:8000
```

## 🛠️ Development Guide

### Editing the Frontend

Use `index.html` to modify the page structure and interface.

Use `style.css` to change the visual design.

### Editing Application Logic

Use `main.js` for the main application behavior.

### Updating Product Data

Review the product loading logic and the fallback data implementation.

Make sure that changes remain compatible with the expected product data structure.

### Working with Supabase

Review the service files before changing database operations.

Avoid maintaining multiple conflicting service implementations in production.

Choose one tested implementation and document its expected configuration.

### Testing Checklist

Before considering the project ready:

- [ ] Verify the product catalog loads correctly.
- [ ] Test category filters.
- [ ] Test cart calculations.
- [ ] Test login and registration flows.
- [ ] Test checkout validation.
- [ ] Test support ticket submission.
- [ ] Verify database access policies.
- [ ] Test administrator permissions.
- [ ] Test external verification integrations.
- [ ] Test mobile and desktop layouts.
- [ ] Review browser console errors.

## 🐙 GitHub Editing

1. Open the [SiteTest repository](https://github.com/AmirXplus/SiteTest).
2. Select the file you want to modify.
3. Click the pencil icon.
4. Edit the source code.
5. Enter a commit message.
6. Click **Commit changes**.

For larger changes, clone the repository and work locally.

## 🔄 Updating the Repository

Get the latest changes:

```bash
git pull origin main
```

Upload modifications:

```bash
git add .
git commit -m "Update SiteTest"
git push origin main
```

## 🌍 Deployment

The frontend can be deployed to static hosting providers, but backend-dependent features require correctly configured external services.

### Netlify

1. Sign in to Netlify.
2. Import the GitHub repository.
3. Select `AmirXplus/SiteTest`.
4. Set the publish directory to the project root.
5. Configure any required environment or external service settings.
6. Deploy.

### Cloudflare Pages

1. Open Cloudflare Dashboard.
2. Select Workers & Pages.
3. Create a Pages project.
4. Connect the GitHub repository.
5. Configure the production branch.
6. Deploy.

### GitHub Pages

GitHub Pages can host the static frontend, but it does not provide a backend database or secure server-side authentication by itself.

Configure external services separately.

### Vercel

1. Import the repository.
2. Review the deployment configuration.
3. Configure the required external services.
4. Deploy the frontend.

## 🔐 Security & Production Readiness

This repository is experimental.

Before using it in a real environment:

- Remove personal information from public source files.
- Never expose private credentials.
- Review all Supabase database policies.
- Keep privileged operations on a secure backend.
- Validate uploaded files.
- Review authentication and verification flows.
- Avoid storing sensitive payment information in frontend code.
- Test all integrations independently.

## 🤝 Contributing

Suggestions, bug reports, and improvements are welcome.

Because this project is unfinished, contributions may require additional review before they can be integrated.

## 📄 License

This project is licensed under the **MIT License**.

See [LICENSE](LICENSE) for details.

---

## 🇮🇷 فارسی

## ⚠️ وضعیت پروژه

**SiteTest یک پروژه آزمایشی و ناتمام است.**

این مخزن برای نگهداری آزمایش‌های توسعه و بررسی ایده‌های مختلف حفظ شده است و نباید به‌عنوان یک فروشگاه آماده استفاده در محیط واقعی در نظر گرفته شود.

برخی از قابلیت‌ها و اتصال‌ها ممکن است به تنظیمات بیشتر، آزمایش یا تکمیل نیاز داشته باشند.

## 📌 درباره پروژه

**SiteTest** یک پروژه آزمایشی فروشگاه دیجیتال است که با هدف بررسی تجربه خرید پیشرفته‌تر توسعه داده شده است.

برخلاف یک صفحه ساده نمایش محصول، این پروژه شامل چندین بخش مختلف است؛ از جمله نمایش پویای محصولات، رابط ورود و ثبت‌نام، مدیریت سفارش، تیکت پشتیبانی، پنل مدیریت و اتصال به بک‌اند.

همچنین چند پیاده‌سازی جایگزین برای سرویس‌ها و سیستم داده پشتیبان در مخزن وجود دارد.

🌐 **پیش‌نمایش:** https://sidkashoptest.netlify.app/

## ✨ بخش‌های پیاده‌سازی‌شده

- 🛍️ کاتالوگ پویای محصولات
- 🔎 فیلتر محصولات بر اساس دسته‌بندی
- 💰 جدول قیمت‌ها
- 🛒 رابط سبد خرید
- 👤 رابط ورود و ثبت‌نام کاربران
- 📦 فرایند تکمیل سفارش
- 🎫 رابط تیکت پشتیبانی
- 🛠️ رابط پنل مدیریت
- 📊 بخش مدیریت سفارش‌ها، کاربران و تیکت‌ها
- 🗄️ اتصال به Supabase
- 🔄 سیستم داده جایگزین
- 🔐 ماژول آزمایشی تأیید تلگرام
- 📱 رابط کاربری واکنش‌گرا

> موارد بالا بخش‌هایی هستند که در سورس‌کد دیده می‌شوند؛ کامل بودن عملکرد همه آن‌ها در محیط واقعی تضمین نشده است.

## 🧰 فناوری‌های استفاده‌شده

| فناوری | کاربرد |
|---|---|
| HTML5 | ساختار برنامه |
| CSS3 | رابط کاربری و طراحی واکنش‌گرا |
| JavaScript | منطق برنامه |
| Supabase | اتصال به بک‌اند و دیتابیس |
| Telegram | اتصال آزمایشی تأیید هویت |
| Git | مدیریت نسخه‌ها |

## 📂 ساختار پروژه

```text
SiteTest/
├── fallback-data.js
├── index.html
├── main.js
├── style.css
├── supabase-config.js
├── supabase-service-complete.js
├── supabase-service-fixed.js
├── supabase-service.js
├── telegram-2fa.js
├── README.md
└── LICENSE
```

### 📄 معرفی فایل‌های مهم

| فایل | توضیحات |
|---|---|
| `index.html` | رابط اصلی و ساختار صفحات |
| `style.css` | استایل برنامه |
| `main.js` | منطق اصلی فرانت‌اند |
| `fallback-data.js` | داده‌های جایگزین |
| `supabase-config.js` | تنظیمات اتصال به Supabase |
| `supabase-service.js` | پیاده‌سازی اصلی سرویس Supabase |
| `supabase-service-fixed.js` | پیاده‌سازی جایگزین سرویس |
| `supabase-service-complete.js` | پیاده‌سازی تکمیلی سرویس |
| `telegram-2fa.js` | ماژول تأیید تلگرام |

## 🧩 معماری و نحوه عملکرد

### ۱. رابط اصلی

فایل `index.html` ساختار اصلی برنامه و رابط کاربری را فراهم می‌کند.

بخش محصولات، قیمت‌ها، فرم‌های کاربری، پرداخت، پشتیبانی و پنل مدیریت در این فایل قرار دارند.

### ۲. کاتالوگ پویای محصولات

محصولات به‌صورت پویا نمایش داده می‌شوند و فقط به کارت‌های ثابت HTML محدود نیستند.

رابط محصولات اطلاعاتی مانند موارد زیر را نمایش می‌دهد:

- نام محصول
- توضیحات
- قیمت
- دسته‌بندی
- عملیات مربوط به محصول

### ۳. رابط ورود و ثبت‌نام

پروژه شامل رابط‌های ورود و ثبت‌نام کاربران است.

فرم‌ها اطلاعات موردنیاز کاربر را دریافت کرده و به منطق احراز هویت برنامه متصل می‌شوند.

### ۴. سبد خرید و پرداخت

یک رابط سبد خرید و فرایند تکمیل سفارش در پروژه وجود دارد.

این بخش برای جمع‌آوری اطلاعات موردنیاز جهت ادامه فرایند سفارش طراحی شده است.

### ۵. تیکت پشتیبانی

کاربران رابطی برای ثبت و مشاهده درخواست‌های پشتیبانی دارند.

### ۶. پنل مدیریت

در سورس‌کد یک رابط مدیریتی وجود دارد که بخش‌های زیر را شامل می‌شود:

- سفارش‌ها
- تیکت‌های پشتیبانی
- کاربران
- آمار کلی

### ۷. اتصال به بک‌اند

پروژه از فایل‌های مختلف سرویس Supabase استفاده می‌کند.

برنامه تلاش می‌کند سرویس‌های بک‌اند را بارگذاری کند و در کنار آن، پیاده‌سازی‌های جایگزین و داده‌های پشتیبان نیز دارد.

### ۸. تأیید تلگرام

یک ماژول آزمایشی برای تأیید از طریق تلگرام در مخزن قرار دارد.

پیش از استفاده از آن در سیستم احراز هویت واقعی، باید عملکرد و امنیت اتصال به‌طور کامل بررسی شود.

## 🚀 راه‌اندازی پروژه

### پیش‌نیازها

- مرورگر به‌روز
- Git
- ویرایشگر کد
- اینترنت
- پروژه Supabase تنظیم‌شده برای قابلیت‌های وابسته به بک‌اند

Python اختیاری است و برای اجرای سرور محلی استفاده می‌شود.

### ۱. دریافت مخزن

```bash
git clone https://github.com/AmirXplus/SiteTest.git
```

### ۲. ورود به پوشه پروژه

```bash
cd SiteTest
```

### ۳. اجرای سرور محلی

به دلیل بارگذاری فایل‌های JavaScript و اتصال به سرویس‌های خارجی، اجرای پروژه با سرور HTTP محلی پیشنهاد می‌شود.

```bash
python -m http.server 8000
```

سپس وارد آدرس زیر شوید:

```text
http://localhost:8000
```

> بازکردن مستقیم فایل HTML با `file://` ممکن است باعث بروز مشکل در بارگذاری ماژول‌های JavaScript یا درخواست‌های خارجی شود.

## ⚙️ تنظیمات بک‌اند

پروژه شامل فایل‌های تنظیمات و سرویس‌های Supabase است.

قبل از آزمایش قابلیت‌های وابسته به بک‌اند:

۱. یک پروژه Supabase ایجاد یا انتخاب کنید.

۲. فایل تنظیمات را بررسی کنید.

۳. از کلید عمومی مناسب برای کلاینت استفاده کنید.

۴. جدول‌ها و سیاست‌های دیتابیس را تنظیم کنید.

۵. در صورت نیاز Row Level Security را فعال کنید.

۶. احراز هویت و دسترسی به داده‌ها را آزمایش کنید.

۷. مطمئن شوید کاربران فقط به اطلاعات مجاز خود دسترسی دارند.

### 🔐 نکات امنیتی Supabase

- کلید `service_role` را هرگز در کد فرانت‌اند قرار ندهید.
- کلید عمومی ناشناس به‌تنهایی امنیت دیتابیس را تأمین نمی‌کند.
- سیاست‌های Row Level Security را با دقت تنظیم کنید.
- برای دسترسی ادمین فقط به بررسی‌های سمت کاربر اعتماد نکنید.
- عملیات دارای دسترسی ویژه را در بک‌اند مطمئن انجام دهید.

## 💻 راه‌اندازی در سیستم‌عامل‌ها

### 🪟 ویندوز

در صورت نیاز Git و Python را نصب کنید.

PowerShell را باز کنید:

```powershell
git clone https://github.com/AmirXplus/SiteTest.git
cd SiteTest
```

بازکردن در VS Code:

```powershell
code .
```

اجرای سرور:

```powershell
py -m http.server 8000
```

### 🐧 لینوکس

نصب ابزارها:

```bash
sudo apt update
sudo apt install git python3
```

دریافت و اجرای پروژه:

```bash
git clone https://github.com/AmirXplus/SiteTest.git
cd SiteTest
python3 -m http.server 8000
```

### 🍎 مک

نصب ابزارهای خط فرمان:

```bash
xcode-select --install
```

دریافت و اجرای پروژه:

```bash
git clone https://github.com/AmirXplus/SiteTest.git
cd SiteTest
python3 -m http.server 8000
```

### 📱 اندروید / ترموکس

به‌روزرسانی ترموکس:

```bash
pkg update && pkg upgrade
```

نصب Git و Python:

```bash
pkg install git python
```

دریافت پروژه:

```bash
git clone https://github.com/AmirXplus/SiteTest.git
cd SiteTest
```

اجرای سرور:

```bash
python -m http.server 8000
```

در مرورگر گوشی وارد شوید:

```text
http://127.0.0.1:8000
```

## 🛠️ راهنمای توسعه

### ویرایش فرانت‌اند

برای تغییر ساختار و رابط کاربری از `index.html` استفاده کنید.

برای تغییر ظاهر و استایل‌ها فایل `style.css` را ویرایش کنید.

### ویرایش منطق برنامه

فایل `main.js` منطق اصلی برنامه را مدیریت می‌کند.

### تغییر اطلاعات محصولات

منطق بارگذاری محصولات و فایل داده جایگزین را بررسی کنید.

تغییرات باید با ساختار داده‌ای مورد انتظار برنامه سازگار باشند.

### کار با Supabase

قبل از تغییر عملیات دیتابیس، فایل‌های سرویس را بررسی کنید.

از نگهداری چند پیاده‌سازی متناقض در نسخه نهایی خودداری کنید.

یک پیاده‌سازی آزمایش‌شده را انتخاب و تنظیمات موردنیاز آن را مستند کنید.

### فهرست آزمایش

قبل از آماده دانستن پروژه، موارد زیر را بررسی کنید:

- [ ] بارگذاری صحیح کاتالوگ محصولات
- [ ] عملکرد فیلتر دسته‌بندی
- [ ] محاسبات سبد خرید
- [ ] فرایند ورود و ثبت‌نام
- [ ] اعتبارسنجی اطلاعات پرداخت
- [ ] ثبت تیکت پشتیبانی
- [ ] سیاست‌های دسترسی دیتابیس
- [ ] سطح دسترسی مدیر
- [ ] اتصال‌های خارجی و تأیید هویت
- [ ] نمایش صحیح در موبایل و دسکتاپ
- [ ] خطاهای Console مرورگر

## 🐙 ویرایش در GitHub

۱. وارد [مخزن SiteTest](https://github.com/AmirXplus/SiteTest) شوید.

۲. فایل موردنظر را انتخاب کنید.

۳. روی آیکون مداد کلیک کنید.

۴. کد را ویرایش کنید.

۵. پیام Commit بنویسید.

۶. روی **Commit changes** کلیک کنید.

برای تغییرات بزرگ‌تر، مخزن را دریافت و به‌صورت محلی ویرایش کنید.

## 🔄 به‌روزرسانی مخزن

برای دریافت تغییرات جدید:

```bash
git pull origin main
```

برای ارسال تغییرات:

```bash
git add .
git commit -m "Update SiteTest"
git push origin main
```

## 🌍 انتشار پروژه

فرانت‌اند پروژه روی سرویس‌های میزبانی استاتیک قابل انتشار است؛ اما قابلیت‌های وابسته به بک‌اند به سرویس‌های خارجی تنظیم‌شده نیاز دارند.

### Netlify

۱. وارد Netlify شوید.

۲. مخزن GitHub را Import کنید.

۳. مخزن `AmirXplus/SiteTest` را انتخاب کنید.

۴. پوشه انتشار را روی Root پروژه تنظیم کنید.

۵. تنظیمات سرویس‌های خارجی موردنیاز را بررسی کنید.

۶. پروژه را Deploy کنید.

### Cloudflare Pages

۱. وارد Cloudflare Dashboard شوید.

۲. بخش Workers & Pages را باز کنید.

۳. یک پروژه Pages بسازید.

۴. مخزن GitHub را متصل کنید.

۵. Branch اصلی را انتخاب کنید.

۶. پروژه را منتشر کنید.

### GitHub Pages

GitHub Pages می‌تواند فرانت‌اند استاتیک را میزبانی کند؛ اما به‌تنهایی دیتابیس بک‌اند یا احراز هویت امن سمت سرور ارائه نمی‌دهد.

سرویس‌های خارجی باید جداگانه تنظیم شوند.

### Vercel

۱. مخزن را Import کنید.

۲. تنظیمات انتشار را بررسی کنید.

۳. سرویس‌های خارجی موردنیاز را تنظیم کنید.

۴. فرانت‌اند را منتشر کنید.

## 🔐 امنیت و آمادگی انتشار

این مخزن آزمایشی است.

قبل از استفاده واقعی:

- اطلاعات شخصی را از فایل‌های عمومی حذف کنید.
- اطلاعات محرمانه را منتشر نکنید.
- سیاست‌های دسترسی Supabase را بررسی کنید.
- عملیات حساس را در بک‌اند امن انجام دهید.
- فایل‌های آپلودی را اعتبارسنجی کنید.
- فرایندهای ورود و تأیید را بررسی کنید.
- اطلاعات پرداخت حساس را در فرانت‌اند نگهداری نکنید.
- همه اتصال‌های خارجی را جداگانه آزمایش کنید.

## 🤝 مشارکت

از پیشنهادها، گزارش خطاها و بهبودهای پروژه استقبال می‌شود.

به دلیل ناتمام بودن پروژه، مشارکت‌ها ممکن است پیش از ادغام به بررسی و اصلاح بیشتری نیاز داشته باشند.

## 📄 مجوز

این پروژه تحت مجوز **MIT** منتشر شده است.

برای جزئیات بیشتر فایل [LICENSE](LICENSE) را مطالعه کنید.
