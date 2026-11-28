<div align="center">

# 🛒 InstaCart - On-Demand Grocery Delivery Platform

An end-to-end, enterprise-grade grocery delivery platform engineered with **React 19**, **Node.js**, **Express 5**, **Prisma ORM**, **PostgreSQL (Neon)**, **Inngest**, **Stripe**, and **Leaflet Maps**. Featuring three specialized user experiences: **Customer Storefront**, **Store Admin Portal**, and **Delivery Rider Logistics System**.

[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![React 19](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS_v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Express 5](https://img.shields.io/badge/Express_5-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![Prisma ORM](https://img.shields.io/badge/Prisma_ORM-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL_Neon-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://neon.tech/)
[![Inngest](https://img.shields.io/badge/Inngest-Background_Jobs-blueviolet?style=for-the-badge)](https://www.inngest.com/)
[![Stripe](https://img.shields.io/badge/Stripe-Payments-635BFF?style=for-the-badge&logo=stripe&logoColor=white)](https://stripe.com/)
[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-success?style=for-the-badge&logo=vercel)](https://grocery-delivery-b429-eta.vercel.app/)

---

### 🌐 Live Application
> **🚀 Live Demo Website:** **[grocery-delivery-b429-eta.vercel.app](https://grocery-delivery-b429-eta.vercel.app/)**  
> *(Fully deployed and interactive on Vercel)*

---

</div>

## 📖 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
  - [1. Customer Experience](#1-customer-experience)
  - [2. Admin Operations Dashboard](#2-admin-operations-dashboard)
  - [3. Delivery Partner Logistics Portal](#3-delivery-partner-logistics-portal)
  - [4. Automated Background Workflows (Inngest)](#4-automated-background-workflows-inngest)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Directory Structure](#-directory-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [1. Clone Repository](#1-clone-repository)
  - [2. Backend Setup](#2-backend-setup)
  - [3. Frontend Setup](#3-frontend-setup)
  - [4. Inngest Dev Server](#4-inngest-dev-server)
- [Environment Variables](#-environment-variables)
- [Database Schema](#-database-schema)
- [API Reference](#-api-reference)
- [Deployment](#-deployment)
- [License](#-license)

---

## 🌟 Overview

**InstaCart** is a modern full-stack web application that replicates the fast, seamless experience of modern quick-commerce grocery services (like Instacart or Blinkit). It bridges customers, grocery store administrators, and delivery riders in real time:

- **Customers** can browse organic groceries across categories, filter products, manage their cart, save delivery addresses with pin-point coordinates, check out securely via Stripe or Cash on Delivery, and watch their delivery rider arrive on an interactive live map.
- **Administrators** have a unified control center for catalog inventory, low-stock warnings, order processing, and delivery partner fleet management.
- **Delivery Riders** have a mobile-friendly portal to accept deliveries, broadcast real-time GPS locations to buyers, and verify handoffs using a secure 6-digit OTP.
- **Event-Driven Workflows** run seamlessly via **Inngest**, handling automated rider assignments, low-stock alerts, and scheduled monthly marketing newsletters.

---

## ✨ Key Features

### 1. Customer Experience
- 🛍️ **Rich Product Catalog**: Categorized items (Fruits & Vegetables, Dairy, Bakery, Beverages, Pantry, Meat, etc.) with real-time stock indicators and organic badges.
- 🔍 **Search & Filter**: Instant product search with debounced querying, price sorting, and category filters.
- 🛒 **Persistent Cart**: Synchronized cart state with quantity controls and real-time total calculations.
- 📍 **Saved Addresses**: Manage multiple delivery locations with latitude/longitude coordinates and default selection.
- 💳 **Flexible Payments**: Integrated **Stripe Checkout** for card payments, paired with Cash on Delivery (COD) support.
- 🗺️ **Live Order Tracking**: Interactive **Leaflet** map showing rider location, status timeline (Placed $\rightarrow$ Assigned $\rightarrow$ Packed $\rightarrow$ Out for Delivery $\rightarrow$ Delivered), and order details.
- 🔐 **Delivery OTP**: 6-digit one-time password system to ensure packages are securely handed over to the rightful customer.

### 2. Admin Operations Dashboard
- 📊 **Real-time Analytics**: Summary metrics for total orders, registered users, active inventory, out-of-stock warnings, and recent order stream.
- 📦 **Product Catalog Management**: Add, update, and remove products with Cloudinary image upload, pricing, units, and inventory tracking.
- 📋 **Order Management**: View complete order histories, monitor live order states, and update fulfillment milestones.
- 🛵 **Rider Management**: Register delivery partners, track active vehicle types (Bike, Scooter, Car), and manually assign orders when needed.
- 🛡️ **Role-Based Security**: Protected routes and actions via email whitelist verification against `ADMIN_EMAILS`.

### 3. Delivery Partner Logistics Portal
- 📱 **Dedicated Portal**: Tailored mobile-first interface for riders (`/delivery/login` & `/delivery`).
- 📦 **Order Queue**: View active and completed deliveries with customer contact information and delivery address.
- 📍 **Live GPS Streaming**: Uses the browser's Geolocation API (`watchPosition`) to transmit coordinates to the server every few seconds during active transit.
- 🔑 **OTP Completion Guard**: Delivery can only be marked as complete after validating the customer's 6-digit OTP.
- 🚫 **Cancellation Handling**: Ability to flag failed deliveries with cancellation reason logging.

### 4. Automated Background Workflows (Inngest)
- ⚠️ **Low-Stock Alert**: Automatically triggers when product inventory drops below 10 units after an order, notifying administrators via formatted HTML emails.
- 🤖 **Auto-Assign Rider**: Listens for newly placed orders, waits 5 minutes, searches for idle active riders, creates a secure OTP, and assigns the delivery automatically.
- 📅 **Monthly Payday Offers Cron**: Runs on the 1st of every month at 10:00 AM (`0 10 1 * *`) to email personalized top discounts and deals to all registered users.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph Clients["Frontend Clients (React 19 + Vite)"]
        Customer["Customer Storefront\n(Catalog, Cart, Tracking)"]
        AdminUI["Admin Dashboard\n(Products, Orders, Riders)"]
        RiderUI["Delivery Rider Portal\n(Tasks, GPS Location, OTP)"]
    end

    subgraph Backend["Express 5 REST API + Middleware"]
        AuthMiddleware["JWT & RBAC Middleware"]
        APIRoutes["Routes (Products, Orders, Addresses, Delivery, Admin)"]
        UploadRoute["Cloudinary Image Handler"]
        StripeWebhook["Stripe Webhook Handler"]
    end

    subgraph Data["Data & Background Services"]
        Prisma["Prisma ORM"]
        NeonDB[(PostgreSQL / Neon)]
        InngestEngine["Inngest Engine\n(Event Triggers & Crons)"]
        Cloudinary["Cloudinary Storage"]
        Nodemailer["SMTP Mail Server"]
        StripeAPI["Stripe Payment API"]
    end

    Customer -->|"REST / JWT"| APIRoutes
    AdminUI -->|"REST / JWT (Admin)"| APIRoutes
    RiderUI -->|"REST / Geolocation"| APIRoutes
    RiderUI -->|"Send GPS Coordinates"| APIRoutes
    Customer -->|"Poll Live Location"| APIRoutes

    APIRoutes --> AuthMiddleware
    AuthMiddleware --> Prisma
    Prisma --> NeonDB

    APIRoutes --> InngestEngine
    InngestEngine --> Nodemailer
    InngestEngine --> Prisma
    APIRoutes --> UploadRoute --> Cloudinary
    Customer --> StripeAPI --> StripeWebhook --> APIRoutes
```

---

## 💻 Tech Stack

| Domain | Technology | Description |
| :--- | :--- | :--- |
| **Frontend Framework** | [React 19](https://react.dev/) | Modern UI library with functional components & hooks |
| **Build Tool** | [Vite 8](https://vitejs.dev/) | Next-generation fast frontend tooling |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com/) | High-performance atomic CSS framework |
| **Routing** | [React Router v7](https://reactrouter.com/) | Declarative client-side routing & protected routes |
| **Mapping & Geolocation** | [Leaflet](https://leafletjs.com/) / [React-Leaflet](https://react-leaflet.js.org/) | Interactive mapping for real-time order tracking |
| **Icons & Notifications** | [Lucide React](https://lucide.dev/) / [React Hot Toast](https://react-hot-toast.com/) | Modern UI icons and non-intrusive toast alerts |
| **Backend Framework** | [Express 5](https://expressjs.com/) | Fast, unopinionated Node.js REST API framework |
| **Language** | [TypeScript](https://www.typescriptlang.org/) | End-to-end type safety for client & server |
| **Database & ORM** | [Prisma ORM 7](https://www.prisma.io/) + [PostgreSQL (Neon)](https://neon.tech/) | Type-safe ORM connecting to serverless Postgres |
| **Background Jobs** | [Inngest](https://www.inngest.com/) | Durable execution engine for crons and event workflows |
| **Payments** | [Stripe](https://stripe.com/) | Checkout sessions and webhook payment confirmation |
| **Image Storage** | [Cloudinary](https://cloudinary.com/) | Cloud storage and CDN optimization for product images |
| **Email Service** | [Nodemailer](https://nodemailer.com/) | Transactional emails and admin stock notifications |

---

## 📂 Directory Structure

```text
Grocery-Delivery/
├── client/                     # Frontend Application (React 19 + Vite)
│   ├── public/                 # Static public assets
│   ├── src/
│   │   ├── assets/             # Images, category definitions, theme constants
│   │   ├── components/         # Reusable UI components
│   │   │   ├── Checkout/       # Multi-step checkout widgets (Address, Payment, Review)
│   │   │   ├── Delivery/       # Rider order cards, OTP modal, cancel modal
│   │   │   ├── Home/           # Hero, Category cards, Features, Newsletter
│   │   │   ├── OrderTracking/  # Live map, timeline progress, OTP display
│   │   │   ├── Navbar.tsx      # Customer header navigation & cart badge
│   │   │   ├── Footer.tsx      # Footer links and brand notes
│   │   │   └── CartSidebar.tsx # Slide-out cart drawer
│   │   ├── config/             # Axios instance & interceptors
│   │   ├── context/            # React Context (AuthContext, CartContext)
│   │   ├── pages/              # Route pages (Home, Products, Checkout, Tracking, etc.)
│   │   │   ├── admin/          # Admin Dashboard, Products, Orders, Riders
│   │   │   └── delivery/       # Rider Login & Delivery Dashboard
│   │   ├── types/              # Client TypeScript models
│   │   ├── App.tsx             # Application routes & layout bindings
│   │   └── main.tsx            # Application entry point
│   ├── package.json
│   ├── vite.config.ts
│   └── vercel.json
│
├── server/                     # Backend API (Node.js + Express 5)
│   ├── config/                 # Prisma, Cloudinary, Nodemailer instances
│   ├── controllers/            # Controller business logic
│   │   ├── addressController.ts
│   │   ├── adminController.ts
│   │   ├── authController.ts
│   │   ├── deliveryPartnerController.ts
│   │   ├── orderController.ts
│   │   ├── productController.ts
│   │   └── webhooks.ts         # Stripe payment webhook handler
│   ├── inngest/                # Event workflows & scheduled jobs
│   │   └── index.ts            # Low stock, Auto-assign rider, Monthly offers
│   ├── middleware/             # Auth, Admin, and Delivery JWT verification
│   ├── prisma/
│   │   └── schema.prisma       # Database models (User, Address, Product, Order, Rider)
│   ├── routes/                 # REST endpoint routers
│   ├── seed.ts                 # Database seeding script
│   ├── server.ts               # Express entrypoint & middleware configuration
│   ├── package.json
│   └── vercel.json
│
├── .gitignore                  # Git ignore rules (includes claude.md)
└── README.md                   # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites
Make sure you have installed on your local machine:
- [Node.js](https://nodejs.org/) (v18.0.0 or higher)
- [npm](https://www.npmjs.com/) or [pnpm](https://pnpm.io/)
- A free [Neon PostgreSQL](https://neon.tech/) account (or local PostgreSQL instance)
- A free [Cloudinary](https://cloudinary.com/) account
- A [Stripe](https://stripe.com/) account for test payment keys

---

### 1. Clone Repository

```bash
git clone https://github.com/rounak-01-one/Grocery-Delivery.git
cd Grocery-Delivery
```

---

### 2. Backend Setup

1. **Navigate to the server directory & install dependencies:**
   ```bash
   cd server
   npm install
   ```

2. **Configure environment variables:**
   Create a `.env` file in the `server` directory (refer to [Environment Variables](#-environment-variables)):
   ```bash
   cp .env.example .env
   ```

3. **Initialize the database:**
   Generate the Prisma client and push your schema to PostgreSQL:
   ```bash
   npx prisma generate
   npx prisma db push
   ```

4. **Seed sample grocery products:**
   ```bash
   npm run seed
   ```

5. **Start the backend development server:**
   ```bash
   npm run server
   ```
   *The API will start running at `http://localhost:5000`.*

---

### 3. Frontend Setup

1. **Open a new terminal, navigate to the `client` directory & install dependencies:**
   ```bash
   cd client
   npm install
   ```

2. **Configure environment variables:**
   Create a `.env` file in the `client` directory:
   ```bash
   cp .env.example .env
   ```
   *(Ensure `VITE_BASE_URL` points to `http://localhost:5000/api`)*

3. **Start the frontend development server:**
   ```bash
   npm run dev
   ```
   *The client will start running at `http://localhost:5173`.*

---

### 4. Inngest Dev Server

To test and trigger background jobs locally (low stock notifications, rider auto-assignment, and cron jobs):

1. **Run the Inngest local development server:**
   ```bash
   npx inngest-cli@latest dev -u http://localhost:5000/api/inngest
   ```
2. Open `http://localhost:8288` to explore the Inngest dashboard, trigger events, and inspect job execution steps.

---

## 🔑 Environment Variables

### Backend (`server/.env`)

| Variable | Description | Example / Default |
| :--- | :--- | :--- |
| `PORT` | Express server port | `5000` |
| `CLIENT_URL` | URL of the frontend client | `http://localhost:5173` |
| `JWT_SECRET` | Secret key for signing user & rider JWTs | `your_jwt_secret_key` |
| `ADMIN_EMAILS` | Comma-separated emails with admin privileges | `admin@example.com` |
| `DATABASE_URL` | PostgreSQL connection string (Neon) | `postgresql://user:pass@ep-...neon.tech/neondb` |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud account name | `your_cloud_name` |
| `CLOUDINARY_API_KEY` | Cloudinary API key | `your_api_key` |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret | `your_api_secret` |
| `INNGEST_EVENT_KEY` | Inngest event emission key | `your_inngest_event_key` |
| `INNGEST_SIGNING_KEY` | Inngest signing secret | `your_inngest_signing_key` |
| `SENDER_EMAIL` | Email address shown as sender | `notifications@yourdomain.com` |
| `SMTP_USER` | SMTP server username | `your_smtp_username` |
| `SMTP_PASS` | SMTP server password | `your_smtp_password` |
| `STRIPE_SECRET_KEY` | Stripe secret API key | `sk_test_...` |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook signing secret | `whsec_...` |

### Frontend (`client/.env`)

| Variable | Description | Example / Default |
| :--- | :--- | :--- |
| `VITE_BASE_URL` | Base endpoint for the backend API | `http://localhost:5000/api` |
| `VITE_CURRENCY_SYMBOL` | Currency symbol used in UI | `$` |

---

## 🗄️ Database Schema

The database is structured into 5 core models in Prisma:

- **User**: Customer accounts with authentication credentials, address associations, and order history.
- **Address**: Delivery addresses with city, state, zip, default flag, and geographical latitude/longitude coordinates.
- **Product**: Grocery items with category, description, unit pricing, discount rates, inventory stock counts, and organic certifications.
- **Order**: Customer purchases with embedded items JSON snapshot, shipping address, payment method, delivery fee, tax, live location coordinates, and audit history log.
- **DeliveryPartner**: Rider accounts with vehicle type (`bike`, `scooter`, `car`), active availability status, and assigned orders.

---

## 📡 API Reference

### Authentication (`/api/auth`)
- `POST /register` - Register a new customer
- `POST /login` - Customer login (returns JWT)
- `GET /me` - Fetch authenticated user profile

### Products (`/api/products`)
- `GET /` - Fetch all products (supports category, search, and sort filters)
- `GET /:id` - Fetch single product details
- `POST /` - Create product *(Admin only)*
- `PUT /:id` - Update product *(Admin only)*
- `DELETE /:id` - Delete product *(Admin only)*

### Orders (`/api/orders`)
- `POST /` - Place order & initiate Stripe session
- `GET /` - Retrieve logged-in customer's orders
- `GET /:id` - Get order details
- `GET /all` - Fetch all orders *(Admin only)*
- `PUT /:id/status` - Update fulfillment status *(Admin only)*
- `GET /:id/location` - Retrieve live rider location & status

### Delivery Logistics (`/api/delivery`)
- `POST /login` - Delivery partner login
- `GET /my-deliveries` - List assigned deliveries (active/completed)
- `GET /my-deliveries/:id` - Delivery task details
- `PUT /my-deliveries/:id/status` - Update status (`Packed`, `Out for Delivery`)
- `PUT /my-deliveries/:id/location` - Stream live GPS coordinates
- `PUT /my-deliveries/:id/complete` - Mark delivered using customer OTP
- `PUT /my-deliveries/:id/cancel` - Cancel delivery with reason

### Admin (`/api/admin`)
- `GET /stats` - Overview metrics (Orders, Users, Stock alerts)
- `GET /delivery-partners` - List all riders
- `POST /delivery-partners` - Create new rider profile
- `PUT /delivery-partners/:id` - Update rider info or toggle active status
- `POST /orders/:id/assign` - Assign rider to order

---

## ☁️ Deployment

Both `client` and `server` folders contain pre-configured `vercel.json` files for instant deployment on [Vercel](https://vercel.com/):

1. **Deploy Server:**
   - Link the `server` directory to a new Vercel project.
   - Configure the environment variables in Vercel project settings.
   - Set build command to `npm run build` or Prisma generate.

2. **Deploy Client:**
   - Link the `client` directory to a separate Vercel project.
   - Configure `VITE_BASE_URL` pointing to your deployed backend URL.

---

## 📄 License

This project is licensed under the **ISC License**.

---

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/rounak-01-one">rounak-01-one</a></sub>
</div>
