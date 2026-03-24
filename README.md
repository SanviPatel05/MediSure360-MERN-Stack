# 💊 MediSure360 — MERN Stack Medical Store Management System

A complete, production-ready Medical Store Management System built with **MongoDB Atlas + Express + React (Vite) + Node.js**.

---

## 📁 Project Structure

```
medical-mern/
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── authController.js       # Login / Register / Me
│   │   │   ├── medicineController.js   # Full CRUD + search + stats
│   │   │   ├── saleController.js       # POS billing & history
│   │   │   └── analyticsController.js  # All charts & KPIs
│   │   ├── middleware/
│   │   │   └── authMiddleware.js       # JWT protect + adminOnly
│   │   ├── models/
│   │   │   ├── Medicine.js             # Medicine schema w/ virtuals
│   │   │   ├── Sale.js                 # Sale + SaleItem embedded
│   │   │   └── User.js                 # Auth user model
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   ├── medicineRoutes.js
│   │   │   ├── saleRoutes.js
│   │   │   └── analyticsRoutes.js
│   │   ├── seed/
│   │   │   └── seedData.js             # 25 medicines + 6 months sales
│   │   └── server.js                   # Express entry point
│   ├── .env.example
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   └── Sidebar.jsx             # Navigation sidebar
    │   ├── context/
    │   │   └── AuthContext.jsx         # Global auth state
    │   ├── pages/
    │   │   ├── LoginPage.jsx           # Auth screen
    │   │   ├── DashboardPage.jsx       # Overview + quick stats
    │   │   ├── InventoryPage.jsx       # Full medicine list + filters
    │   │   ├── AddMedicinePage.jsx     # Add / Edit medicine
    │   │   ├── POSPage.jsx             # Billing / Point of Sale
    │   │   ├── ReceiptPage.jsx         # Printable bill receipt
    │   │   ├── ExpiryAlertPage.jsx     # Expired / Expiring soon
    │   │   ├── SalesHistoryPage.jsx    # All transactions
    │   │   └── AnalyticsPage.jsx       # Charts & analysis
    │   ├── utils/
    │   │   └── api.js                  # Axios instance with JWT
    │   ├── App.jsx                     # Router + protected routes
    │   ├── main.jsx
    │   └── index.css                   # Full dark theme design system
    ├── index.html
    ├── vite.config.js
    └── package.json
```

---

## 🚀 Setup Instructions

### 1. MongoDB Atlas Setup
1. Go to [mongodb.com/atlas](https://mongodb.com/atlas) and create a free cluster
2. Create a database user (username + password)
3. Whitelist your IP (or use `0.0.0.0/0` for development)
4. Copy your connection string: `mongodb+srv://<user>:<pass>@<cluster>.mongodb.net/`

---

### 2. Backend Setup

```bash
cd backend
npm install

# Create your .env file
cp .env.example .env
```

Edit `.env`:
```env
PORT=5000
MONGODB_URI=mongodb+srv://youruser:yourpass@yourcluster.mongodb.net/medical_store?retryWrites=true&w=majority
JWT_SECRET=your_long_random_secret_key_here
NODE_ENV=development
```

**Seed the database** (25 medicines + 6 months of realistic sales):
```bash
npm run seed
```

**Start the backend:**
```bash
npm run dev      # Development (nodemon)
npm start        # Production
```

Backend runs on: **http://localhost:5000**

---

### 3. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on: **http://localhost:5173**

---

## 🔐 Demo Login Credentials

| Role  | Email                  | Password   |
|-------|------------------------|------------|
| Admin | admin@medstore.com     | admin123   |
| Staff | staff@medstore.com     | staff123   |

---

## ✨ Features

### 📊 Dashboard
- Live KPI cards: total medicines, stock value, low stock count, expiring count
- Recent transactions list
- Low stock alert list

### 💊 Inventory
- Full medicine list with search (name, batch, manufacturer)
- Filter by category, low stock, expiring, expired
- Edit / Delete medicines
- Color-coded stock and expiry status badges

### ➕ Add / Edit Medicine
- Complete form: name, manufacturer, batch, location, category
- Pricing with live profit margin calculator
- Stock quantity and expiry date

### 🧾 Point of Sale (Billing)
- Live search — type to find medicines instantly
- Add to cart, adjust quantities, remove items
- Customer name, payment method (Cash/Card/UPI/Other)
- Apply discount
- Finalize and generate printable receipt
- Auto stock deduction on sale

### 📋 Sales History
- Paginated list of all transactions
- Filter by date range
- View individual receipts
- Running total for filtered period

### ⚠️ Expiry Alerts
- Three tabs: Expiring Soon / Expired / All
- Color-coded urgency (red/yellow)
- Sorted by days remaining

### 📈 Analytics (6 Charts + Tables)
- **Revenue & Profit Over Time** — line chart (daily/monthly)
- **Top Selling Medicines** — horizontal bar chart by units sold
- **Sales by Category** — donut chart by revenue share
- **Daily Transactions** — bar chart of bill counts
- **Payment Methods** — donut chart breakdown
- **Stock Expiry Health** — donut with medicine expiry grouping
- **Top Medicines Table** — with revenue share progress bars
- Period filter: 7D / 30D / 90D / 1Y
- KPI cards with % change vs previous period

---

## 🔌 API Endpoints

### Auth
| Method | Endpoint         | Description        |
|--------|------------------|--------------------|
| POST   | /api/auth/login  | Login              |
| POST   | /api/auth/register | Register         |
| GET    | /api/auth/me     | Get current user   |

### Medicines
| Method | Endpoint                    | Description             |
|--------|-----------------------------|-------------------------|
| GET    | /api/medicines              | List (search/filter)    |
| GET    | /api/medicines/search       | Live POS search         |
| GET    | /api/medicines/stats        | Dashboard stats         |
| POST   | /api/medicines              | Add medicine            |
| PUT    | /api/medicines/:id          | Update medicine         |
| DELETE | /api/medicines/:id          | Delete medicine         |

### Sales
| Method | Endpoint       | Description        |
|--------|----------------|--------------------|
| POST   | /api/sales     | Create sale (POS)  |
| GET    | /api/sales     | List all sales     |
| GET    | /api/sales/:id | Get receipt        |

### Analytics
| Method | Endpoint                       | Description            |
|--------|--------------------------------|------------------------|
| GET    | /api/analytics/summary         | KPI summary + changes  |
| GET    | /api/analytics/revenue         | Revenue over time      |
| GET    | /api/analytics/top-medicines   | Top sellers            |
| GET    | /api/analytics/category-sales  | Sales by category      |
| GET    | /api/analytics/transactions    | Daily transaction count|
| GET    | /api/analytics/payment-methods | Payment breakdown      |
| GET    | /api/analytics/stock-health    | Expiry health          |

---

## 🛠️ Tech Stack

| Layer     | Technology                            |
|-----------|---------------------------------------|
| Database  | MongoDB Atlas (Cloud)                 |
| Backend   | Node.js + Express.js                  |
| Auth      | JWT (jsonwebtoken) + bcryptjs         |
| Frontend  | Vite + React 18                       |
| Charts    | Chart.js + react-chartjs-2            |
| Routing   | React Router v6                       |
| HTTP      | Axios (with interceptors)             |
| Toasts    | react-hot-toast                       |
| Icons     | react-icons                           |
| Fonts     | Plus Jakarta Sans + JetBrains Mono    |

---

## 🌙 Design System

Dark theme inspired by GitHub's dark mode:
- Background: `#0d1117` / `#161b22` / `#1c2333`
- Green accent: `#2ea043`
- Blue accent: `#388bfd`
- Typography: Plus Jakarta Sans (UI) + JetBrains Mono (numbers/code)
