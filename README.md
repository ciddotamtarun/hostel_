# 🏨 HostelPro — Industry-Level Hostel Management System

A production-ready, full-stack hostel management system built with Node.js, Express, MySQL, Prisma ORM, Socket.io, and React-compatible frontend.

## 🚀 Quick Start (Demo Mode)

Open `frontend/index.html` in any browser. Login with:
- Email: `admin@demo.com`
- Password: `demo123456`

All features work locally using localStorage in demo mode.

## 🔧 Full Backend Setup

### Prerequisites
- Node.js 18+
- MySQL 8+ (XAMPP / standalone) or Docker MySQL
- Redis (optional, for job queues)

**XAMPP + MySQL:** see `MYSQL_XAMPP.md`

### Installation
```bash
cd backend
npm install
cp .env.example .env     # Fill in your values
npx prisma db push       # Create database tables
npm run dev              # Start server on port 5000
```

### InsForge Setup
For InsForge deployment and DB/table provisioning, follow:

- `INSFORGE_SETUP.md`

### With Docker
```bash
docker-compose up -d     # Starts MySQL + Redis + Backend
```

## 📁 Project Structure
```
hostelpro/
├── frontend/           # Static HTML/CSS/JS frontend
│   ├── index.html      # Login page
│   ├── css/            # Stylesheets
│   ├── js/             # API client, layout, utilities
│   └── pages/          # All app pages
│       ├── dashboard.html
│       ├── students.html
│       ├── staff.html
│       ├── rooms.html
│       ├── fees.html
│       ├── maintenance.html
│       ├── visitors.html
│       ├── complaints.html
│       ├── ai.html
│       ├── laundry.html
│       └── notices.html
└── backend/            # Node.js + Express API
    ├── src/
    │   ├── server.js         # Main server + Socket.io
    │   ├── routes/           # All API routes
    │   ├── middleware/       # Auth, error handler, audit
    │   └── utils/            # Logger, notifications
    └── prisma/
        └── schema.prisma     # Full DB schema
```

## 🌟 Features

### Core
- ✅ Student CRUD with room assignment & capacity validation
- ✅ Staff management with salary tracking
- ✅ Room management — grid view, bed visualizer, occupancy
- ✅ Fee tracking — PDF receipts, collection analytics
- ✅ Maintenance ticket system with priority & status
- ✅ Visitor gate pass system with OTP verification
- ✅ Complaint management with AI auto-classification
- ✅ Laundry slot booking system
- ✅ Notice board with AI notice generator
- ✅ Real-time dashboard with charts

### AI (Gemini API)
- 🤖 Student chatbot — answers hostel queries
- 🧠 Fee defaulter prediction — ML risk scoring
- 🏷️ Complaint auto-categorization
- 📌 AI notice generator

### Backend (when connected)
- 🔐 JWT auth with refresh tokens + RBAC
- 📱 WhatsApp notifications via Twilio
- 📄 PDF receipt generation (pdfkit)
- 🏢 Multi-tenant architecture (hostel_id scoped)
- ⚡ Real-time updates with Socket.io
- 📋 Full audit logging
- 🛡️ Helmet, rate limiting, CORS, Zod validation

## 🔑 API Routes
- `POST /api/v1/auth/login`
- `GET  /api/v1/dashboard`
- `GET  /api/v1/students?search=&page=&limit=`
- `POST /api/v1/fees` — creates fee + sends WhatsApp
- `GET  /api/v1/fees/:id/receipt` — downloads PDF
- `POST /api/v1/fees/bulk-reminder` — WhatsApp to all pending
- `POST /api/v1/visitors/verify-otp` — gate pass verification
- `POST /api/v1/ai/chat` — Gemini chatbot
- `POST /api/v1/ai/predict-defaulters` — ML risk prediction
- `POST /api/v1/ai/classify-complaint` — auto-categorize

## 💡 Monetization
- **Free**: 1 hostel, 50 students
- **Pro**: ₹2,999/month — unlimited + AI features
- **Enterprise**: ₹9,999/month — multi-campus + custom domain

## 🛠️ Tech Stack
- **Frontend**: Vanilla HTML/CSS/JS (easily migrated to React)
- **Backend**: Node.js + Express + Prisma ORM
- **Database**: MySQL
- **Auth**: JWT + bcrypt
- **Real-time**: Socket.io
- **Files**: Cloudinary
- **Notifications**: Twilio WhatsApp + Nodemailer
- **AI**: Google Gemini API
- **PDF**: pdfkit
- **Queue**: Bull + Redis
- **Deploy**: Docker + Railway/Render
