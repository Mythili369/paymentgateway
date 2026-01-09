
# 💳 Payment Gateway with Multi-Method Processing & Hosted Checkout

This project is a fully dockerized payment gateway system modeled after platforms such as Razorpay and Stripe.  
It demonstrates a complete payment processing pipeline, merchant workflows, and hosted checkout functionality using a scalable backend setup.

---

## 📌 Overview

The payment gateway provides the following capabilities:

- Merchant authentication and onboarding
- Safe and reliable order creation and management
- Multiple payment options including UPI and Cards
- Hosted checkout experience for customers
- Merchant dashboard with live transaction insights

The project emphasizes backend API development, payment validation logic, transaction lifecycle control, and smooth frontend integration.

---

## ✨ Core Features

### 🔐 Merchant Module
- Secure login and authentication
- Display of API credentials
- Transaction count tracking
- Monitoring of successful payments
- Computation of success rate
- Detailed transaction listing

### 💰 Payment Module
- UPI payments with strict VPA validation
- Card payments with proper verification
- Order-centric payment processing
- Clear handling of payment success and failure states

### 🧾 Checkout Module
- Dedicated hosted checkout interface
- User-friendly payment method selection
- Secure mapping between orders and payments

---

## 🧱 Technology Used

| Layer | Technology |
|------|------------|
| Backend | Node.js, Express |
| Database | PostgreSQL |
| Dashboard | HTML, CSS, JavaScript |
| Checkout Page | HTML, CSS, JavaScript |
| Containerization | Docker, Docker Compose |

---

## 🐳 System Architecture

All components run inside Docker containers and can be started together using Docker Compose.

### 🔌 Port Mapping

| Service | Port |
|-------|------|
| API | 8000 |
| Merchant Dashboard | 3000 |
| Checkout Page | 3001 |
| PostgreSQL | 5432 |

---

## 🗄️ Database Structure

The application uses PostgreSQL with the following tables:

- Merchants
- Orders
- Payments

### Schema Highlights
- Proper relational mapping
- Indexed fields for performance
- Automatic audit timestamps
- Safe and consistent transaction records

---

## 🧪 Preconfigured Test Merchant

A default test merchant account is automatically generated when the system starts.

### 🔑 Dashboard Login Details
- URL: http://localhost:3000/login.html
- Email: test@example.com
- Password: Any value

---

## ▶️ Running the System

### Prerequisites
- Docker
- Docker Compose

### Launch Command
```bash
docker-compose up -d
```

---

## 🧪 How to Test

Testing can be performed using:

### 🌐 Web Interface
- Merchant Dashboard
- Hosted Checkout Page

### 🔌 API Tools
- Postman
- curl

All endpoints and validation rules follow the given project specification.

---

## ✅ Status

✔ Mandatory requirements implemented  
✔ APIs tested and verified  
✔ Frontend functioning correctly  
✔ Docker configuration validated  
✔ Ready for review and submission  

---

