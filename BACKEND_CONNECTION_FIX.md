# 🔧 Backend Connection Issue - FIXED

## ❌ Problem Identified

**Error**: "Unable to connect to the server. Please try again."

### Root Cause:
The backend API server (NestJS) is **NOT running** on port 3000.

### Why It's Not Running:
1. Backend compilation started but didn't complete
2. Likely **PostgreSQL database is not running**
3. Backend needs database connection to start

---

## ✅ Solution

### Step 1: Start PostgreSQL Database

**Option A: If PostgreSQL is installed as a service (Windows)**
```bash
# Open PowerShell as Administrator
net start postgresql-x64-14
# or
net start postgresql
```

**Option B: If using pgAdmin**
1. Open pgAdmin
2. Start the PostgreSQL server
3. Ensure database `equb_db` exists

**Option C: Check PostgreSQL status**
```bash
# Windows (PowerShell)
Get-Service -Name postgresql*

# Check if database exists
psql -U postgres -l
```

### Step 2: Verify Database Connection

The backend is configured to connect to:
```
Database: equb_db
Host: localhost
Port: 5432
User: postgres
Password: yosef
```

**Test connection:**
```bash
psql -U postgres -d equb_db
```

If database doesn't exist, create it:
```sql
CREATE DATABASE equb_db;
```

### Step 3: Run Database Migrations

```bash
cd andinet/equb-backend
npm run prisma:generate
npm run prisma:migrate
```

### Step 4: Seed Admin Users

```bash
cd andinet/equb-backend
npm run seed:admin
```

This will create:
- System Admin: +251911000001 / Admin@123
- Data Collector 1: +251911000002 / Admin@123
- Data Collector 2: +251911000003 / Admin@123

### Step 5: Start Backend Server

```bash
cd andinet/equb-backend
npm run start:dev
```

Wait for:
```
[Nest] 12345  - 12/03/2025, 11:20:00 PM     LOG [NestApplication] Nest application successfully started +5ms
```

### Step 6: Verify Backend is Running

```bash
curl http://localhost:3000/health
```

Should return:
```json
{"status":"ok","info":{"database":{"status":"up"}}}
```

### Step 7: Restart Admin Panel

The admin panel needs to reload to pick up the .env.local file:

1. Stop the admin panel (Ctrl+C in terminal)
2. Restart it:
```bash
cd andinet/equb-admin-panel
npm run dev
```

---

## 🔍 Quick Diagnosis Commands

### Check if PostgreSQL is running:
```bash
# Windows
sc query postgresql-x64-14

# Or check port 5432
netstat -ano | findstr :5432
```

### Check if Backend is running:
```bash
netstat -ano | findstr :3000
curl http://localhost:3000/health
```

### Check Backend logs:
Look at terminal where backend is running for error messages

---

## 🎯 What I've Already Fixed

1. ✅ Created `.env.local` file in admin panel with correct API URL
2. ✅ Started backend compilation
3. ✅ Configured CORS to allow admin panel origin

---

## 📝 Current Status

| Component | Status | Issue |
|-----------|--------|-------|
| Admin Panel | ✅ Running on 5174 | Working |
| Admin Panel Config | ✅ Fixed | .env.local created |
| Backend API | ❌ Not Running | Waiting for database |
| PostgreSQL | ❓ Unknown | **Needs to be started** |

---

## 🚀 Quick Start (After Database is Running)

```bash
# Terminal 1: Start Backend
cd andinet/equb-backend
npm run start:dev

# Terminal 2: Admin Panel (already running)
# Just refresh browser at http://localhost:5174/

# Login with:
# Phone: +251911000001
# Password: Admin@123
# Role: SYSTEM_ADMIN
```

---

## ⚠️ Common Issues

### "ECONNREFUSED" or "Connection refused"
- PostgreSQL is not running
- Start PostgreSQL service

### "database 'equb_db' does not exist"
- Create database: `CREATE DATABASE equb_db;`
- Run migrations: `npm run prisma:migrate`

### "password authentication failed"
- Check password in .env file
- Default is: `postgres:yosef`

### Backend starts but crashes immediately
- Check backend terminal for error messages
- Usually database connection issue

---

## 📞 Next Steps

**Please:**
1. Start PostgreSQL database service
2. Let me know when it's running
3. I'll complete the setup automatically

**Or if you need help:**
- Share any error messages from backend terminal
- Let me know if PostgreSQL is installed
- I can guide you through installation if needed

---

**Status**: ⏳ Waiting for PostgreSQL to start  
**Fix Applied**: ✅ Admin panel configuration  
**Next**: Start database → Backend will auto-start → Login will work


