<div align="center">

# 🛍️ Rivora — Monorepo E-Commerce Platform

**A modern, scalable, and secure full-stack MERN e-commerce engine featuring comprehensive admin controls, customer wallet, live chat support, sales reporting, and cloud infrastructure.**

[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-v18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-5.2-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![AWS S3](https://img.shields.io/badge/AWS_S3-Cloud_Storage-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/s3/)
[![Razorpay](https://img.shields.io/badge/Razorpay-Payment_Gateway-02042B?style=for-the-badge&logo=razorpay&logoColor=0070E0)](https://razorpay.com/)

[Key Features](#-key-features) • [Tech Stack](#-tech-stack) • [Architecture](#-project-architecture) • [Getting Started](#-getting-started) • [Environment Variables](#-environment-configuration) • [Deployment](#-deployment)

</div>

---

## 🌟 Overview

**Rivora** is a enterprise-ready, monorepo e-commerce platform built with **React 19**, **Node.js/Express v5**, and **MongoDB**. Designed for seamless shopping and effortless administration, Rivora includes real-time customer support, custom promotional coupon engines, automated sales analytics, and cloud-native file management.

---

## ✨ Key Features

### 🛍️ User Storefront & Experience
- **Authentication & Security**: Email Sign-in/Registration, OTP Verification via Nodemailer, Password Reset flows, and Password Change management.
- **Glassmorphism UI**: Sleek glass Navigation Bar, responsive Footer, dynamic sliders using `Swiper`, and smooth animations using `Framer Motion`.
- **Product Catalog & Search**: Category-based browsing, real-time filtering, product rating & user reviews, and responsive product detail showcases.
- **Wishlist & Shopping Cart**: Dedicated wishlist tracking, persistent cart management, stock availability validation, and promo code applications.
- **In-App Digital Wallet**: Integrated user wallet with top-up options, balance ledger, and direct checkout via Wallet balance (`WalletPayment`).
- **Checkout & Multi-Payment**: Flexible payment options supporting both **Razorpay Payment Gateway** and **Wallet Payments**.
- **Order Management & Returns**: Complete order history, order success/failure tracking, item return requests, and multi-address management.
- **PDF Invoice Generation**: Downloadable client-side order receipts and formal invoice PDFs rendered via `jsPDF` and `jspdf-autotable`.
- **Live Chatbox Support**: Interactive support widget (`Chatbox.jsx`) backed by real-time messaging services.

### 🛡️ Admin Management & Operations
- **Analytics & Sales Reports**: Comprehensive analytics dashboard featuring visual sales reports, revenue trends, and filterable data tables exportable to PDF.
- **Order & Return Processing**: Centralized order management dashboard to update tracking statuses and process customer item returns.
- **Product & Inventory Management**: CRUD operations for products, stock inventory control, multiple image uploads, and offer/discount tagging.
- **Category & Homepage Banner Customization**: Dynamic control over featured home categories and homepage banner promotions (`SiteManagement.jsx`).
- **User Management**: View registered customers, manage active accounts, and toggle user permissions or blocks.
- **Customer Messages Desk**: Manage and respond to direct customer contact inquiries and support tickets (`CustomerMessages.jsx`).
- **Promotional Coupon System**: Create and configure percentage/fixed discount coupons with expiration and usage constraints.

### ⚙️ Backend Engine & Architecture
- **Hardened REST API**: Built on Express v5 with `Helmet` security headers, CORS origin protection, and IP rate-limiting via `express-rate-limit`.
- **Stateless JWT Authorization**: Secure token verification combined with salted `bcryptjs` password encryption and cookie parser middleware.
- **AWS S3 Storage Integration**: Direct cloud image uploading utilizing `@aws-sdk/client-s3` and `multer-s3`.
- **Real-Time Communication**: `Socket.io` integration for instant notification dispatching and live chat updates.
- **Automated Database Seeding**: Integrated seed scripts (`seeder.js`) to automatically populate initial database models on startup.
- **Structured Enterprise Logging**: Multi-transport logging using `Winston` with `winston-daily-rotate-file` for automated log management.

---

## 🛠 Tech Stack

| Category | Technologies & Libraries |
| :--- | :--- |
| **Frontend Framework** | React 19.2, React Router v7, React DOM, Web Vitals |
| **UI & Animations** | Tailwind CSS 3.4, Framer Motion 12, Lucide React Icons, Swiper 12, PostCSS |
| **Form Handling & Validation** | React Hook Form 7, @hookform/resolvers 5, Joi 18 |
| **PDF Generation** | jsPDF 4, jsPDF-AutoTable 5 |
| **Backend Core** | Node.js, Express v5.2, HTTP, Nodemon |
| **Database & Models** | MongoDB, Mongoose 9 (Users, Products, Orders, Cart, Wallet, Returns, Reviews, Coupons, Messages) |
| **Security & Auth** | JSON Web Tokens (JWT), BcryptJS, Helmet 8, Express Rate Limit 8, Cookie Parser |
| **Cloud Storage & Media** | AWS SDK (v3) S3, Multer, Multer S3 |
| **Payments & Communications** | Razorpay SDK, Nodemailer 8, Socket.io 4 |
| **Logging & Utilities** | Winston 3, Winston Daily Rotate File 5 |

---

## 📂 Project Architecture

```
Rivora/
├── 📁 Backend/
│   ├── 📁 Config/           # DB connection & app environment settings
│   ├── 📁 Controllers/      # Request logic (Auth, Products, Orders, Wallet, Admin, Coupons, etc.)
│   ├── 📁 Middlewares/      # Auth JWT verification, rate limiters, Helmet & error handlers
│   ├── 📁 Modals/           # Mongoose schemas (User, Product, Order, Cart, Coupon, Return, Review, etc.)
│   ├── 📁 Routes/            # Express route files (auth, product, order, wallet, coupon, chatbox, etc.)
│   ├── 📁 Services/         # AWS S3 image services, email dispatchers, Razorpay handlers
│   ├── 📁 utils/            # Winston logger, automated seeders, helper functions
│   ├── 📄 ecosystem.config.js # PM2 load balancing & production process setup
│   ├── 📄 server.js         # Backend server entry point & shutdown handlers
│   └── 📄 package.json
│
├── 📁 Frontend/
│   ├── 📁 src/
│   │   ├── 📁 api/          # Axios instance & API service handlers
│   │   ├── 📁 Components/   # Navigation bar, Footer, Review Modals, Reusable UI widgets
│   │   ├── 📁 Pages/
│   │   │   ├── 📁 Admin/    # Dashboard, Sales Reports, Product, User, Order & Site Management
│   │   │   └── 📁 User/     # Home, Shop, Product Details, Cart, Checkout, Wallet, Wishlist, Chatbox
│   │   └── 📄 App.js        # React Router routes & app wrapper
│   ├── 📄 .env              # Frontend environment variables
│   └── 📄 package.json
│
├── 📄 AWS_DEPLOYMENT_GUIDE.md # Production deployment guide for AWS EC2 & S3
└── 📄 README.md
```

---

## ⚙️ Environment Configuration

### 🔑 Backend (`Backend/.env`)
```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/rivora_ecommerce
JWT_SECRET=your_jwt_super_secret_key
JWT_EXPIRE=7d

# AWS S3 Cloud Credentials
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_REGION=ap-south-1
AWS_BUCKET_NAME=your_s3_bucket_name

# Razorpay Credentials
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret

# Nodemailer / SMTP Settings
EMAIL_SERVICE=gmail
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_email_app_password
```

### 💻 Frontend (`Frontend/.env`)
```env
REACT_APP_API_URL=http://localhost:5000
REACT_APP_RAZORPAY_KEY_ID=rzp_test_your_key_here
```

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (`>= 18.x`)
- [MongoDB](https://www.mongodb.com/) instance running locally or via MongoDB Atlas
- [npm](https://www.npmjs.com/) package manager

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Anulakshmpb/Rivora.git
cd Ecommerce-website
```

### 2️⃣ Backend Setup
```bash
cd Backend

# Install dependencies
npm install

# Run backend development server
npm run dev # or: node server.js
```
> The API server will launch on `http://localhost:5000`. Database connection and automatic seeders will initialize.

### 3️⃣ Frontend Setup
Open a second terminal window:
```bash
cd Frontend

# Install dependencies
npm install

# Start React development server
npm start
```
> The client app will open automatically at `http://localhost:3000`.

---

## ☁️ Deployment & Production

- **PM2 Process Management**: Production process management configured via [`ecosystem.config.js`](file:///c:/Users/anulakshmi/Ecommerce-website/Backend/ecosystem.config.js).
  ```bash
  pm2 start ecosystem.config.js
  ```
- **AWS Infrastructure & SSL**: Detailed walkthrough for deploying on AWS EC2 with NGINX reverse proxy, SSL certificates, and S3 media storage is available in [`AWS_DEPLOYMENT_GUIDE.md`](file:///c:/Users/anulakshmi/Ecommerce-website/AWS_DEPLOYMENT_GUIDE.md).

---

## 🔒 Security Features

- **Rate Limiting**: Protection against brute-force and DDoS attacks on auth and user endpoints.
- **Data Validation**: Strict payload validation using `Joi` and `express-validator`.
- **Security Headers**: Managed HTTP security headers via `Helmet`.
- **Password Hashing**: Salted hashing with `BcryptJS` for all stored credential strings.

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📜 License

Distributed under the **ISC License**.

---

<div align="center">

Crafted with ❤️ for security, scalability, and premium user experience.

</div>