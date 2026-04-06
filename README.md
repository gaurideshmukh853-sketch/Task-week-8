# Task-week-8
# 🛒 E-Commerce Frontend Application (React Capstone Project)

A fully functional **E-commerce Frontend Application** built using **React.js**.
This project demonstrates modern frontend development practices including **component-based architecture, state management, API integration, authentication simulation, and deployment**.

---

# 📌 Project Overview

This capstone project brings together all frontend concepts learned throughout the course. The application allows users to browse products, view product details, add items to a cart, simulate authentication, and complete a checkout process.

The project uses **FakeStoreAPI** to fetch product data and implements **local storage** for cart persistence and authentication simulation.

---

# 🚀 Features

✔️ Product Listing Page
✔️ Product Detail Page
✔️ Add / Remove items from Cart
✔️ Cart Page with total price calculation
✔️ User Login & Registration (Simulated)
✔️ Protected Routes for authenticated users
✔️ Checkout Page with Form Validation
✔️ Loading States & Error Handling
✔️ Responsive Design
✔️ Lazy Loading & Code Splitting
✔️ Deployment to Netlify / Vercel

---

# 🛠️ Technologies Used

* React.js
* React Router DOM
* Context API (State Management)
* JavaScript (ES6+)
* HTML5
* CSS3 / Tailwind / Bootstrap
* FakeStoreAPI
* Local Storage
* Netlify / Vercel (Deployment)

---

# 📂 Project Structure

```
src
│
├── components
│   ├── Navbar.js
│   ├── ProductCard.js
│   ├── CartItem.js
│
├── pages
│   ├── Home.js
│   ├── ProductDetails.js
│   ├── Cart.js
│   ├── Login.js
│   ├── Register.js
│   ├── Checkout.js
│
├── context
│   ├── CartContext.js
│   ├── AuthContext.js
│
├── services
│   ├── api.js
│
├── App.js
├── index.js
└── styles.css
```

---

# 🌐 API Used

FakeStoreAPI provides product data used in this project.

API Endpoint:

```
https://fakestoreapi.com/products
```

Documentation:
https://fakestoreapi.com/

---

# ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1️⃣ Clone the repository

```
git clone https://github.com/your-username/ecommerce-react-app.git
```

### 2️⃣ Navigate to project folder

```
cd ecommerce-react-app
```

### 3️⃣ Install dependencies

```
npm install
```

### 4️⃣ Start development server

```
npm start
```

Application will run on:

```
http://localhost:3000
```

---

# 🛒 Application Workflow

1️⃣ User visits the **Home page** to browse products.
2️⃣ Click on a product to view **Product Details**.
3️⃣ Add products to **Shopping Cart**.
4️⃣ Login/Register to continue checkout.
5️⃣ Proceed to **Checkout Page**.
6️⃣ Enter shipping details and place order.

---

# 🔐 Authentication (Simulated)

Authentication is implemented using **Local Storage**.

* User credentials are stored locally.
* Protected routes restrict access to checkout without login.

---

# ⚡ Performance Optimization

* Lazy Loading for pages
* Code Splitting
* Optimized image loading
* Efficient state management

---

# 📱 Responsive Design

The application is designed to work across:

* Desktop
* Tablet
* Mobile devices

---

# 🚀 Deployment

The application can be deployed using:

### Netlify

```
npm run build
```

Upload the **build folder** to Netlify.

### Vercel

```
vercel deploy
```

---

# 🧪 Testing Checklist

✔️ Product listing loads correctly
✔️ Product details page works
✔️ Cart adds/removes products
✔️ Login and register functionality works
✔️ Checkout form validates inputs
✔️ Application works on mobile screens

---

# 📅 Development Plan

### Day 1

Project Setup & Architecture Planning

### Day 2

Product Catalog & Filtering

### Day 3

Product Details & Cart Functionality

### Day 4

User Authentication System

### Day 5

Checkout Process & Validation

### Day 6

Performance Optimization & UI Polish

### Day 7

Deployment & Documentation

---
