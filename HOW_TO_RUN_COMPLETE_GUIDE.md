# 🚀 Complete Guide - How to Run Andinet Equb Platform

**For New Developers & Team Members**

This guide explains how to run each part of the Andinet Equb platform from scratch.

---

## 📋 Table of Contents

1. [Prerequisites](#prerequisites)
2. [equb-backend (Backend API)](#1-equb-backend-backend-api)
3. [equb-admin-panel (Admin Dashboard)](#2-equb-admin-panel-admin-dashboard)
4. [equb-market (Marketing Website)](#3-equb-market-marketing-website)
5. [equb_mobile (Flutter Mobile App)](#4-equb_mobile-flutter-mobile-app)
6. [Quick Start - All Services](#quick-start---all-services)
7. [Stopping Services](#stopping-services)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before starting, ensure you have installed:

### Required Software:
- ✅ **Node.js** (v18.x or higher) - https://nodejs.org/
- ✅ **npm** (v9.x or higher) - comes with Node.js
- ✅ **PostgreSQL** (v14.x or higher) - https://www.postgresql.org/download/
- ✅ **Git** - https://git-scm.com/

### Optional (for mobile development):
- Flutter SDK (v3.x or higher)
- Android Studio / Xcode

### Check Installations:
```bash
# Check Node.js version
node --version
# Should show: v18.x.x or higher

# Check npm version
npm --version
# Should show: 9.x.x or higher

# Check PostgreSQL
psql --version
# Should show: psql (PostgreSQL) 14.x or higher
```

---

## 1️⃣ equb-backend (Backend API)

The backend is a NestJS application that provides the REST API for the entire platform.

### Step 1: Navigate to Backend Directory
```bash
cd andinet/equb-backend
```

### Step 2: Install Dependencies
```bash
npm install
```
**Time**: 2-3 minutes (depending on internet speed)

### Step 3: Configure Environment Variables

Create/Edit `.env` file in `equb-backend/` directory:

```env
# Database Configuration
DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@localhost:5432/equb_db?schema=public"

# Application
NODE_ENV=development
PORT=3000

# CORS (Important for Admin Panel & Mobile App)
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001,http://localhost:5173,http://localhost:5174

# JWT Configuration
JWT_SECRET=your-super-secret-key-minimum-32-characters-long
JWT_EXPIRES_IN=7d

# OTP Configuration
OTP_EXPIRY_MINUTES=10

# Payment Gateway (Chapa)
CHAPA_SECRET_KEY=CHASECK_TEST-your-test-key-here
CHAPA_WEBHOOK_SECRET=your-webhook-secret
CHAPA_CALLBACK_URL=http://localhost:3000/payments/webhook

# SMS Service (Development)
SMS_PROVIDER=mock
SMS_MAX_RETRIES=2
SMS_RETRY_DELAY_MS=5000

# Redis (Optional for development)
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
```

**Important**: Replace `YOUR_PASSWORD` with your PostgreSQL password!

### Step 4: Setup Database

#### Create Database:
```bash
# Option 1: Using psql command
psql -U postgres -c "CREATE DATABASE equb_db;"

# Option 2: Using pgAdmin
# Open pgAdmin → Right-click "Databases" → Create → Database → Name: equb_db
```

#### Generate Prisma Client:
```bash
npm run prisma:generate
```

#### Run Migrations:
```bash
npm run prisma:migrate
```

#### Seed Admin Users:
```bash
npm run seed:admin
```

This creates:
- System Admin: `+251911000001` / `Admin@123`
- Data Collector 1: `+251911000002` / `Admin@123`
- Data Collector 2: `+251911000003` / `Admin@123`

### Step 5: Start Backend Server

#### Development Mode (with hot reload):
```bash
npm run start:dev
```

#### Production Mode:
```bash
# Build first
npm run build

# Then start
npm run start:prod
```

### ✅ Verification

Backend should show:
```
[Nest] LOG [NestApplication] Nest application successfully started
[Bootstrap] LOG Application is running on: http://localhost:3000
[Bootstrap] LOG API Documentation available at: http://localhost:3000/api/docs
```

**Test it**:
- Open browser: http://localhost:3000/api/docs
- You should see Swagger API documentation

---

## 2️⃣ equb-admin-panel (Admin Dashboard)

The admin panel is a React application for system administrators and data collectors.

### Step 1: Navigate to Admin Panel Directory
```bash
cd andinet/equb-admin-panel
```

### Step 2: Install Dependencies
```bash
npm install
```
**Time**: 2-3 minutes

### Step 3: Configure Environment Variables

Create `.env.local` file in `equb-admin-panel/` directory:

```env
VITE_API_BASE_URL=http://localhost:3000
VITE_APP_NAME=Equb Admin Panel
VITE_APP_VERSION=1.0.0
VITE_ENABLE_DEVTOOLS=true
VITE_ENABLE_DARK_MODE=true
VITE_ENABLE_I18N=true
```

**Important**: Make sure backend is running on port 3000!

### Step 4: Start Admin Panel

#### Development Mode:
```bash
npm run dev
```

The admin panel will start on an available port (usually 5173 or 5174).

#### Build for Production:
```bash
# Build
npm run build

# Preview production build
npm run preview
```

### ✅ Verification

Admin panel should show:
```
VITE v7.2.2  ready in 2185 ms

➜  Local:   http://localhost:5173/
➜  Network: use --host to expose
```

**Test it**:
- Open browser: http://localhost:5173/
- You should see the login page
- Login with: `+251911000001` / `Admin@123` / Role: `SYSTEM_ADMIN`

---

## 3️⃣ equb-market (Marketing Website)

The marketing website is a React application showcasing the Equb platform.

### Step 1: Navigate to Marketing Website Directory
```bash
cd andinet/equb-market
```

### Step 2: Install Dependencies
```bash
npm install
```
**Time**: 1-2 minutes

### Step 3: Start Marketing Website

#### Development Mode:
```bash
npm run dev
```

The website will start on an available port (usually 5173).

#### Build for Production:
```bash
# Build
npm run build

# Preview production build
npm run preview
```

### ✅ Verification

Marketing website should show:
```
VITE v7.2.4  ready in 448 ms

➜  Local:   http://localhost:5173/
➜  Network: use --host to expose
```

**Test it**:
- Open browser: http://localhost:5173/
- You should see the marketing homepage
- Test language switcher (5 languages available)

---

## 4️⃣ equb_mobile (Flutter Mobile App)

The mobile app is a Flutter application for end users.

### Step 1: Navigate to Mobile App Directory
```bash
cd andinet/equb_mobile
```

### Step 2: Install Flutter Dependencies
```bash
flutter pub get
```

### Step 3: Generate Code (if needed)
```bash
# Using provided scripts
./generate.sh   # Linux/Mac
generate.bat    # Windows

# Or manually
flutter pub run build_runner build --delete-conflicting-outputs
```

### Step 4: Configure Environment

Edit `.env` file in `equb_mobile/` directory:
```env
API_BASE_URL=http://localhost:3000
APP_NAME=Andinet Equb
ENVIRONMENT=development
```

For Android emulator, use: `http://10.0.2.2:3000`
For iOS simulator, use: `http://localhost:3000`

### Step 5: Run Mobile App

#### Run on Emulator/Simulator:
```bash
# List available devices
flutter devices

# Run on specific device
flutter run -d <device-id>

# Or just run (will prompt for device)
flutter run
```

#### Run with Flavor:
```bash
# Development
flutter run --flavor dev

# Staging
flutter run --flavor staging

# Production
flutter run --flavor prod
```

### ✅ Verification

Flutter should show:
```
Launching lib/main.dart on Android SDK...
Running Gradle task 'assembleDebug'...
✓ Built build/app/outputs/flutter-apk/app-debug.apk.
```

---

## 🚀 Quick Start - All Services

Run all services at once:

### Windows (PowerShell):
Create `start-all.bat`:
```batch
@echo off
echo Starting Andinet Equb Platform...

start "Backend API" cmd /k "cd andinet/equb-backend && npm run start:dev"
timeout /t 5
start "Admin Panel" cmd /k "cd andinet/equb-admin-panel && npm run dev"
timeout /t 2
start "Marketing Site" cmd /k "cd andinet/equb-market && npm run dev"

echo All services started!
pause
```

Run: `start-all.bat`

### Linux/Mac:
Create `start-all.sh`:
```bash
#!/bin/bash
echo "Starting Andinet Equb Platform..."

# Start backend
cd andinet/equb-backend
npm run start:dev &
BACKEND_PID=$!

# Wait for backend to start
sleep 5

# Start admin panel
cd ../equb-admin-panel
npm run dev &
ADMIN_PID=$!

# Start marketing site
cd ../equb-market
npm run dev &
MARKET_PID=$!

echo "All services started!"
echo "Backend PID: $BACKEND_PID"
echo "Admin Panel PID: $ADMIN_PID"
echo "Marketing Site PID: $MARKET_PID"

# Wait for user input
read -p "Press any key to stop all services..."

# Kill all processes
kill $BACKEND_PID $ADMIN_PID $MARKET_PID
```

Make executable and run:
```bash
chmod +x start-all.sh
./start-all.sh
```

---

## 🛑 Stopping Services

### Stop Individual Services:

#### Backend:
- Go to terminal running backend
- Press `Ctrl+C`

#### Admin Panel:
- Go to terminal running admin panel
- Press `Ctrl+C`

#### Marketing Website:
- Go to terminal running marketing website
- Press `Ctrl+C`

### Stop All Services (Windows):
```powershell
# Find and kill Node.js processes
taskkill /IM node.exe /F
```

### Stop All Services (Linux/Mac):
```bash
# Kill by port
kill $(lsof -ti:3000)  # Backend
kill $(lsof -ti:5173)  # Admin/Marketing
```

### Stop PostgreSQL:
```bash
# Windows
net stop postgresql-x64-14

# Linux
sudo systemctl stop postgresql

# Mac
brew services stop postgresql
```

---

## 🔧 Troubleshooting

### Problem: "Port already in use"

**Solution**:
```bash
# Windows - Find process using port
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Linux/Mac - Kill process on port
kill $(lsof -ti:3000)
```

### Problem: "Cannot connect to PostgreSQL"

**Solution**:
1. Check if PostgreSQL is running:
   ```bash
   # Windows
   sc query postgresql-x64-14
   
   # Linux
   sudo systemctl status postgresql
   
   # Mac
   brew services list
   ```

2. Check DATABASE_URL in `.env`
3. Verify credentials:
   ```bash
   psql -U postgres -d equb_db
   ```

### Problem: "Module not found"

**Solution**:
```bash
# Delete node_modules and reinstall
rm -rf node_modules
npm install

# Or use npm ci for clean install
npm ci
```

### Problem: "Prisma Client not generated"

**Solution**:
```bash
cd andinet/equb-backend
npm run prisma:generate
```

### Problem: "CORS error" in browser

**Solution**:
1. Check backend `.env` has correct ALLOWED_ORIGINS
2. Restart backend after changing CORS settings
3. Clear browser cache

### Problem: Admin panel shows "Unable to connect"

**Solution**:
1. Verify backend is running: http://localhost:3000/api/docs
2. Check admin panel `.env.local` has correct API URL
3. Restart admin panel: Stop (Ctrl+C) and run `npm run dev` again

---

## 📊 Development Workflow

### Typical Development Session:

1. **Start PostgreSQL** (if not auto-started)
   ```bash
   net start postgresql-x64-14  # Windows
   ```

2. **Start Backend** (Terminal 1)
   ```bash
   cd andinet/equb-backend
   npm run start:dev
   ```

3. **Start Admin Panel** (Terminal 2)
   ```bash
   cd andinet/equb-admin-panel
   npm run dev
   ```

4. **Start Marketing Site** (Terminal 3) - Optional
   ```bash
   cd andinet/equb-market
   npm run dev
   ```

5. **Start Mobile App** (Terminal 4) - Optional
   ```bash
   cd andinet/equb_mobile
   flutter run
   ```

### Making Changes:

- **Backend**: Changes auto-reload (watch mode)
- **Admin Panel**: Changes auto-reload (Vite HMR)
- **Marketing Site**: Changes auto-reload (Vite HMR)
- **Mobile**: Press `r` to hot reload, `R` to hot restart

---

## 📝 Common Commands Reference

### Backend (equb-backend):
```bash
npm install              # Install dependencies
npm run start:dev        # Start development server
npm run start:prod       # Start production server
npm run build           # Build for production
npm run lint            # Run linter
npm run test            # Run tests
npm run test:e2e        # Run E2E tests
npm run prisma:generate # Generate Prisma client
npm run prisma:migrate  # Run migrations
npm run prisma:studio   # Open Prisma Studio
npm run seed:admin      # Seed admin users
```

### Admin Panel (equb-admin-panel):
```bash
npm install         # Install dependencies
npm run dev         # Start development server
npm run build       # Build for production
npm run preview     # Preview production build
npm run lint        # Run linter
npm run lint:fix    # Fix linting issues
npm run type-check  # Check TypeScript types
```

### Marketing Website (equb-market):
```bash
npm install     # Install dependencies
npm run dev     # Start development server
npm run build   # Build for production
npm run preview # Preview production build
npm run lint    # Run linter
```

### Mobile App (equb_mobile):
```bash
flutter pub get                          # Install dependencies
flutter run                              # Run app
flutter build apk                        # Build Android APK
flutter build ios                        # Build iOS
flutter test                             # Run tests
flutter pub run build_runner build       # Generate code
flutter clean                            # Clean build files
```

---

## 🎯 Quick Reference URLs

### Development:
- Backend API: http://localhost:3000
- API Docs (Swagger): http://localhost:3000/api/docs
- Admin Panel: http://localhost:5173 or 5174
- Marketing Site: http://localhost:5173

### Login Credentials:
- Phone: `+251911000001`
- Password: `Admin@123`
- Role: `SYSTEM_ADMIN`

---

## 📚 Additional Resources

### Documentation Files:
- `README.md` (in each project folder)
- `PROJECT_TEST_REPORT.md` - Complete test results
- `ALL_SYSTEMS_STATUS.md` - Current system status
- `SETUP_COMPLETE_SUCCESS.md` - Setup summary

### API Documentation:
- Swagger UI: http://localhost:3000/api/docs (when backend is running)
- API endpoints with full request/response examples

---

## 🎊 Summary

### To Run Everything:
1. Start PostgreSQL
2. Start Backend: `cd andinet/equb-backend && npm run start:dev`
3. Start Admin Panel: `cd andinet/equb-admin-panel && npm run dev`
4. Start Marketing Site: `cd andinet/equb-market && npm run dev` (optional)
5. Open: http://localhost:5173/ and login

### First Time Setup:
1. Install Node.js, npm, PostgreSQL
2. Clone repository
3. Install dependencies (`npm install` in each folder)
4. Configure `.env` files
5. Setup database (create, migrate, seed)
6. Start services

### For Your Partner:
Share this file! It has everything needed to run the platform from scratch.

---

**Created**: December 4, 2025  
**Last Updated**: December 4, 2025  
**Version**: 1.0

---

**Need Help?** Check the troubleshooting section or contact the development team! 🚀

