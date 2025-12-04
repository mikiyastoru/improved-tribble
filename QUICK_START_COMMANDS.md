# ⚡ Quick Start Commands - Andinet Equb Platform

**One-page reference for running the platform**

---

## 🎯 Prerequisites

```bash
# Verify installations
node --version    # Should be v18+
npm --version     # Should be v9+
psql --version    # Should be PostgreSQL 14+
```

---

## 1️⃣ Backend API (equb-backend)

```bash
# Navigate
cd andinet/equb-backend

# First time only
npm install
npm run prisma:generate
npm run prisma:migrate
npm run seed:admin

# Run
npm run start:dev

# Verify: http://localhost:3000/api/docs
```

**Login Created**: `+251911000001` / `Admin@123` / `SYSTEM_ADMIN`

---

## 2️⃣ Admin Panel (equb-admin-panel)

```bash
# Navigate
cd andinet/equb-admin-panel

# First time only
npm install
echo "VITE_API_BASE_URL=http://localhost:3000" > .env.local

# Run
npm run dev

# Access: http://localhost:5173/
```

---

## 3️⃣ Marketing Website (equb-market)

```bash
# Navigate
cd andinet/equb-market

# First time only
npm install

# Run
npm run dev

# Access: http://localhost:5173/
```

---

## 4️⃣ Mobile App (equb_mobile)

```bash
# Navigate
cd andinet/equb_mobile

# First time only
flutter pub get

# Run
flutter run

# Choose device from prompt
```

---

## 🚀 Start All (Windows)

```batch
@echo off
start cmd /k "cd andinet\equb-backend && npm run start:dev"
timeout /t 5
start cmd /k "cd andinet\equb-admin-panel && npm run dev"
start cmd /k "cd andinet\equb-market && npm run dev"
```

---

## 🚀 Start All (Linux/Mac)

```bash
#!/bin/bash
cd andinet/equb-backend && npm run start:dev &
sleep 5
cd andinet/equb-admin-panel && npm run dev &
cd andinet/equb-market && npm run dev &
```

---

## 🛑 Stop All

**Windows**: `taskkill /IM node.exe /F`

**Linux/Mac**: `killall node`

---

## 🔧 Troubleshooting

```bash
# Port in use?
netstat -ano | findstr :3000        # Windows
lsof -ti:3000                       # Mac/Linux

# Database not working?
net start postgresql-x64-14         # Windows
sudo systemctl start postgresql     # Linux

# Module not found?
rm -rf node_modules && npm install

# Prisma issues?
npm run prisma:generate
```

---

## 📝 Environment Files

### Backend `.env`:
```env
DATABASE_URL="postgresql://postgres:PASSWORD@localhost:5432/equb_db?schema=public"
PORT=3000
JWT_SECRET=your-32-char-secret-here
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173
```

### Admin Panel `.env.local`:
```env
VITE_API_BASE_URL=http://localhost:3000
```

---

## 🎯 Access Points

- **Backend API**: http://localhost:3000
- **API Docs**: http://localhost:3000/api/docs
- **Admin Panel**: http://localhost:5173
- **Marketing**: http://localhost:5173

---

## 🔑 Default Login

```
Phone:    +251911000001
Password: Admin@123
Role:     SYSTEM_ADMIN
```

---

## 📚 Full Guide

See `HOW_TO_RUN_COMPLETE_GUIDE.md` for detailed instructions.

---

**Quick tip**: Keep this file open in a separate window while developing! 💡

