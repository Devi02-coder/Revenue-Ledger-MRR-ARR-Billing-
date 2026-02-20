# StartupOS — AI Revenue Intelligence Platform

A full-stack ERP-lite application for managing startup MRR/ARR, billing, subscriptions, and revenue cohort analysis — built to feed high-fidelity data into AI agents.

## 🏗️ Architecture

```
startupos/
├── server/                 # Node.js + Express + Sequelize Backend
│   ├── server.js           # Entry point
│   ├── db.js               # MySQL connection
│   ├── seed.js             # Database seeder
│   ├── middleware/
│   │   └── authMiddleware.js   # JWT + RBAC
│   ├── models/             # Sequelize models
│   │   ├── Role.js
│   │   ├── User.js
│   │   ├── Startup.js
│   │   ├── Subscription.js
│   │   ├── Invoice.js
│   │   ├── RevenueLedger.js
│   │   └── index.js        # Associations
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── revenueController.js
│   │   └── startupController.js
│   └── routes/
│       ├── auth.js
│       ├── revenue.js
│       └── startups.js
├── client/                 # React + Vite + Tailwind Frontend
│   └── src/
│       ├── context/
│       │   ├── AuthContext.jsx
│       │   └── RoleContext.jsx
│       ├── components/
│       │   └── Sidebar.jsx
│       └── pages/
│           ├── Login.jsx
│           ├── Dashboard.jsx       # KPI cards + charts
│           ├── RevenueLedger.jsx   # MRR/ARR + cohort table
│           ├── Subscriptions.jsx   # All subscription records
│           ├── Invoices.jsx        # Invoice management
│           ├── StartupManager.jsx  # CRUD for startups
│           ├── AIFeed.jsx          # Raw JSON AI endpoint viewer
│           └── Settings.jsx        # RBAC matrix + config
└── schema.sql              # Database schema init script
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- MySQL database running at `88.150.227.117` (or update `.env`)

### 1. Initialize Database
```bash
# Run schema.sql in your MySQL client
mysql -h 88.150.227.117 -u startup_os_row_delete -p startup_os < schema.sql
```

### 2. Backend Setup
```bash
cd server
npm install
npm run seed    # Seeds demo data + creates admin user
npm run dev     # Starts on port 3001
```

### 3. Frontend Setup
```bash
cd client
npm install
npm run dev     # Starts on port 5173
```

### 4. Login
Open `http://localhost:5173` and use:
- **Admin:** `admin@startupos.io` / `admin123`
- **Finance:** `finance@startupos.io` / `finance123`

## 🔐 RBAC Access Matrix

| Role | Dashboard | Revenue | Subs | Invoices | Startups | AI Feed | Settings |
|------|-----------|---------|------|----------|----------|---------|----------|
| Admin | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Finance Manager | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| Growth Analyst | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ |
| Ops Lead | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| AI Agent | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |

## 📊 AI Revenue API

### GET `/api/ai/revenue-metrics`
Requires: `Bearer JWT` (Admin, Finance_Manager, Growth_Analyst, or AI_Agent role)

```json
{
  "success": true,
  "metrics": {
    "mrr": 7700,
    "arr": 92400,
    "churnRate": 20.00,
    "activeSubscriptions": 3,
    "churnedLast30Days": 1,
    "cohortData": [
      {
        "month": "2025-10",
        "new_biz": 5000,
        "expansion": 0,
        "churn": 0,
        "contraction": 0,
        "netNewMRR": 5000
      }
    ],
    "planBreakdown": [
      { "plan": "Enterprise Plan", "mrr": 6500, "count": 1 }
    ]
  }
}
```

### Revenue Cohort Logic
- **Net New MRR** = `(new_biz + expansion) − (churn + contraction)`
- **Expansion Trigger** = `revenue_ledger` event where `amount_change > 0` and `event_type = 'expansion'`
- **Churn Trigger** = `subscription.status = 'churned'` or `event_type = 'churn'`

## 🛠️ Environment Variables

```env
# server/.env
DB_HOST=88.150.227.117
DB_PORT=3306
DB_USER=startup_os_row_delete
DB_PASS=JYTUHygfuy76764&^&^*
DB_NAME=startup_os
JWT_SECRET=your_secret_key_here
PORT=3001
```

## 🔄 API Endpoints

| Method | Endpoint | Role Required |
|--------|----------|---------------|
| POST | `/api/auth/login` | Public |
| POST | `/api/auth/register` | Public |
| GET | `/api/ai/revenue-metrics` | Finance+, AI_Agent |
| GET | `/api/revenue/subscriptions` | Finance+, AI_Agent |
| GET | `/api/revenue/invoices` | Finance+ |
| POST | `/api/revenue/invoices/:id/pay` | Admin, Finance |
| GET | `/api/startups` | All roles |
| POST | `/api/startups` | Admin, Ops_Lead |
| PUT | `/api/startups/subscriptions/:id` | Admin, Ops_Lead |
| DELETE | `/api/startups/:id` | Admin only |

## 📦 Tech Stack

**Backend:** Node.js · Express · Sequelize ORM · MySQL · JWT · bcryptjs

**Frontend:** React 18 · Vite · Tailwind CSS · Recharts · Axios · Lucide Icons
