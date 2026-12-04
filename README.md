# مرسانا بیوتی | Mersana Beauty

مرسانا بیوتی یک وب‌سایت ریسپانسیو و استاتیک برای معرفی و فروش خدمات و محصولات زیبایی است. این پروژه با HTML و CSS پیاده‌سازی شده و چیدمان فارسی و راست‌به‌چپ دارد.

## امکانات

- صفحه اصلی با معرفی سالن، خدمات و محصولات
- کاتالوگ خدمات آرایشگری در دسته‌های مو، ناخن، ابرو و مژه، میکاپ و عروس، پوست، وکس و تاتو
- صفحه محصولات آرایشی و بهداشتی
- معرفی برندها و پیشنهادهای تخفیفی
- فرم رزرو آنلاین نوبت
- سبد خرید و صفحات درباره ما و تماس با ما
- طراحی واکنش‌گرا برای نمایشگرهای موبایل، تبلت و دسکتاپ
- رابط راست‌به‌چپ و فونت فارسی Vazirmatn

## فناوری‌ها

- HTML5
- CSS3
- Vazirmatn از Google Fonts
- بدون فریم‌ورک، وابستگی یا مرحلهٔ build

> این نسخه یک نمونهٔ رابط کاربری (Frontend Prototype) است؛ عملیات رزرو، جستجو، پرداخت و سبد خرید در صفحهٔ سمت کلاینت انجام می‌شود و به سرویس یا پایگاه‌دادهٔ واقعی متصل نیست.

## اجرای پروژه

پروژه هیچ وابستگی یا نصب پکیجی ندارد. برای اجرا کافی است یکی از روش‌های زیر را استفاده کنید:

### روش مستقیم

فایل `index.html` را در مرورگر باز کنید.

### اجرای سرور محلی

با PowerShell در پوشهٔ پروژه اجرا کنید:

```powershell
python -m http.server 5500
```

سپس در مرورگر وارد آدرس زیر شوید:

```text
http://localhost:5500
```

## ساختار پروژه

```text
mersana/
├── index.html       # صفحه اصلی
├── services.html    # خدمات آرایشگری
├── products.html    # فروشگاه محصولات
├── brands.html      # برندها
├── offers.html      # تخفیف‌ها
├── booking.html     # رزرو نوبت
├── cart.html        # سبد خرید
├── about.html       # درباره ما
├── contact.html     # تماس با ما
├── style.css        # استایل‌های مشترک و ریسپانسیو
└── images/          # تصاویر صفحات و کارت‌ها
```

## سفارشی‌سازی

- متن‌ها و داده‌های نمایشی در فایل‌های HTML تغییر می‌کنند.
- متغیرهای رنگ، گردی گوشه‌ها و سایه‌ها در ابتدای `style.css` تعریف شده‌اند.
- تصاویر پروژه در پوشهٔ `images` قرار دارند.
- صفحات همگی از `style.css` مشترک استفاده می‌کنند.

## مسیرهای صفحه

| مسیر | توضیح |
|---|---|
| `index.html` | صفحه اصلی |
| `services.html` | دسته‌بندی و فهرست خدمات |
| `products.html` | فهرست محصولات |
| `brands.html` | برندهای موجود |
| `offers.html` | پیشنهادها و تخفیف‌ها |
| `booking.html` | فرم رزرو نوبت |
| `cart.html` | سبد خرید |
| `about.html` | معرفی مجموعه |
| `contact.html` | اطلاعات و فرم تماس |

## توسعهٔ آینده

برای تبدیل پروژه به یک وب‌سایت کامل می‌توان موارد زیر را اضافه کرد:

- مدیریت کاربران و احراز هویت
- پایگاه‌داده برای محصولات و خدمات
- API برای رزرو و مدیریت نوبت‌ها
- سبد خرید پویا و پردازش پرداخت
- جستجو و فیلتر کردن محصولات
- پنل مدیریت محتوای سایت

## مشارکت

برای پیشنهاد تغییر یا گزارش مشکل، یک Issue یا Pull Request در مخزن پروژه ایجاد کنید.


# Mersana Beauty

Mersana Beauty is a responsive, static website designed to showcase and sell beauty products and services. The project is built using HTML and CSS and features a Persian, right-to-left (RTL) layout.

## Features

- Homepage introducing the beauty salon, its services, and products
- Hair and beauty service catalog organized into the following categories: Hair, Nails, Eyebrows & Eyelashes, Makeup & Bridal, Skincare, Waxing, and Tattoo
- Beauty and personal care products page
- Brand showcase and special discount offers
- Online appointment booking form
- Shopping cart, About Us, and Contact Us pages
- Responsive design optimized for mobile, tablet, and desktop screens
- Right-to-left (RTL) interface with the Vazirmatn Persian font

## Technologies

- HTML5
- CSS3
- Vazirmatn via Google Fonts
- No frameworks, external dependencies, or build process required

> This version is a Frontend Prototype. Booking, search, payment, and shopping cart operations are handled on the client side and are not connected to a real backend service or database.

## Getting Started

The project has no dependencies or package installation requirements. You can run it using either of the following methods:

### Direct Launch

Open the `index.html` file in your web browser.

### Run a Local Server

Open PowerShell in the project directory and run:

```powershell
python -m http.server 5500
```

Then navigate to the following address in your browser:

```text
http://localhost:5500
```

## Project Structure

```text
mersana/
├── index.html       # Homepage
├── services.html    # Beauty services
├── products.html    # Product store
├── brands.html      # Available brands
├── offers.html      # Special offers and discounts
├── booking.html     # Appointment booking
├── cart.html        # Shopping cart
├── about.html       # About us
├── contact.html     # Contact us
├── style.css        # Shared and responsive styles
└── images/          # Page and card images
```

## Customization

- Displayed text and content can be edited directly in the HTML files.
- Color variables, border radii, and shadows are defined at the beginning of `style.css`.
- All project images are stored in the `images` directory.
- All pages share the same `style.css` stylesheet.

## Page Routes

| File | Description |
|---|---|
| `index.html` | Homepage |
| `services.html` | Service categories and listings |
| `products.html` | Product listings |
| `brands.html` | Available brands |
| `offers.html` | Special offers and discounts |
| `booking.html` | Appointment booking form |
| `cart.html` | Shopping cart |
| `about.html` | About the business |
| `contact.html` | Contact information and form |

## Future Improvements

The following features could be added to turn this prototype into a fully functional website:

- User management and authentication
- Database integration for products and services
- API integration for appointment booking and scheduling
- Dynamic shopping cart and payment processing
- Product search and filtering
- Website content management dashboard

## Contributing

To suggest improvements or report issues, please create an Issue or submit a Pull Request in the project repository.