# 🐘 Install PostgreSQL on Windows - Quick Guide

## ❌ Current Issue

**PostgreSQL is NOT installed on your system.**

The backend requires PostgreSQL database to run. Without it, the admin panel cannot connect.

---

## ✅ Solution: Install PostgreSQL

### Option 1: Quick Install with Chocolatey (Recommended - Fastest)

If you have Chocolatey package manager:

```powershell
# Open PowerShell as Administrator
choco install postgresql14 -y

# Start PostgreSQL service
net start postgresql-x64-14

# Set password for postgres user
psql -U postgres -c "ALTER USER postgres PASSWORD 'yosef';"

# Create database
psql -U postgres -c "CREATE DATABASE equb_db;"
```

### Option 2: Official Installer (Most Common)

1. **Download PostgreSQL**
   - Visit: https://www.postgresql.org/download/windows/
   - Or direct: https://www.enterprisedb.com/downloads/postgres-postgresql-downloads
   - Download PostgreSQL 14.x or 15.x

2. **Run Installer**
   - Double-click the downloaded `.exe` file
   - Click "Next" through the wizard

3. **Important Installation Settings:**
   - **Password**: Set to `yosef` (or update `.env` file later)
   - **Port**: Keep default `5432`
   - **Locale**: Default
   - **Components**: Install all (PostgreSQL Server, pgAdmin, Command Line Tools)

4. **After Installation:**
   - PostgreSQL should start automatically
   - Find "pgAdmin 4" in Start Menu

### Option 3: Using Docker (If Docker is installed)

```bash
# Pull PostgreSQL image
docker pull postgres:14

# Run PostgreSQL container
docker run --name equb-postgres -e POSTGRES_PASSWORD=yosef -e POSTGRES_DB=equb_db -p 5432:5432 -d postgres:14

# Verify it's running
docker ps
```

---

## 🔧 After Installation - Setup Database

### Step 1: Verify PostgreSQL is Running

```powershell
# Check service status
sc query postgresql-x64-14

# Should show: STATE: 4 RUNNING
```

### Step 2: Create Database (if not exists)

**Using pgAdmin:**
1. Open pgAdmin 4 from Start Menu
2. Connect to PostgreSQL (password: yosef)
3. Right-click "Databases" → Create → Database
4. Name: `equb_db`
5. Click Save

**Using Command Line:**
```bash
# Add PostgreSQL to PATH first (if needed)
# Usually: C:\Program Files\PostgreSQL\14\bin

# Then create database
psql -U postgres -c "CREATE DATABASE equb_db;"
```

### Step 3: Update Backend Configuration

Check `andinet/equb-backend/.env` file has:
```env
DATABASE_URL="postgresql://postgres:yosef@localhost:5432/equb_db?schema=public"
```

If password is different, update `yosef` to your password.

### Step 4: Run Database Migrations

```bash
cd andinet/equb-backend
npm run prisma:generate
npm run prisma:migrate
npm run seed:admin
```

### Step 5: Start Backend

```bash
cd andinet/equb-backend
npm run start:dev
```

Wait for success message:
```
[Nest] LOG [NestApplication] Nest application successfully started
```

### Step 6: Test Backend

```bash
curl http://localhost:3000/health
```

Should return:
```json
{"status":"ok","info":{"database":{"status":"up"}}}
```

---

## 🎯 Quick Verification Checklist

After installation, verify:

- [ ] PostgreSQL service is running
- [ ] Can connect to PostgreSQL (pgAdmin or command line)
- [ ] Database `equb_db` exists
- [ ] Backend starts without errors
- [ ] Backend health check returns OK
- [ ] Admin panel can connect

---

## 🚀 Alternative: Use SQLite (Temporary Solution)

If you want to test quickly without PostgreSQL:

### 1. Update Prisma Schema

Edit `andinet/equb-backend/prisma/schema.prisma`:

```prisma
datasource db {
  provider = "sqlite"  // Changed from "postgresql"
  url      = "file:./dev.db"
}
```

### 2. Update .env

```env
DATABASE_URL="file:./dev.db"
```

### 3. Regenerate Prisma Client

```bash
cd andinet/equb-backend
npm run prisma:generate
npm run prisma:migrate
npm run seed:admin
```

**Note**: SQLite is for testing only. PostgreSQL is recommended for production.

---

## 📞 What to Do Next

### If Installing PostgreSQL:
1. Choose installation method above
2. Follow the steps
3. Come back when PostgreSQL is running
4. I'll help complete the setup

### If Using Docker:
1. Make sure Docker Desktop is running
2. Run the docker command above
3. Let me know when it's running

### If You Need Help:
- Let me know which method you prefer
- Share any error messages
- I can guide you through each step

---

## ⚡ Quick Start Script (After PostgreSQL is Installed)

Save this as `setup-backend.bat`:

```batch
@echo off
echo Setting up Equb Backend...

cd andinet\equb-backend

echo Step 1: Generate Prisma Client...
call npm run prisma:generate

echo Step 2: Run Migrations...
call npm run prisma:migrate

echo Step 3: Seed Admin Users...
call npm run seed:admin

echo Step 4: Starting Backend...
call npm run start:dev

pause
```

Then just double-click `setup-backend.bat`!

---

## 🎊 Summary

**Current Status:**
- ❌ PostgreSQL: Not installed
- ✅ Backend Code: Ready
- ✅ Admin Panel: Running
- ⏳ Waiting for: PostgreSQL installation

**Next Steps:**
1. Install PostgreSQL (10-15 minutes)
2. Create database (1 minute)
3. Run migrations (1 minute)
4. Start backend (30 seconds)
5. ✅ Login to admin panel!

---

**Total Time to Fix**: ~15-20 minutes  
**Difficulty**: Easy (just follow installer)  
**Result**: Fully working admin panel! 🎉


