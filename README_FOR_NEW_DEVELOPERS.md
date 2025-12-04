# 👋 Welcome to Andinet Equb Platform

**Quick guide for new developers and partners**

---

## 📖 Documentation Files Created

I've created comprehensive guides for running the platform:

### 🌟 **Main Guides** (Start Here!)

1. **`HOW_TO_RUN_COMPLETE_GUIDE.md`** ⭐ **START HERE**
   - Complete step-by-step guide
   - All commands explained
   - Troubleshooting included
   - Perfect for first-time setup

2. **`QUICK_START_COMMANDS.md`** ⚡ **Quick Reference**
   - One-page command reference
   - Copy-paste ready commands
   - Keep open while working

### 📊 **Status & Reports**

3. **`ALL_SYSTEMS_STATUS.md`**
   - Current running services
   - System health check
   - Port assignments

4. **`PROJECT_TEST_REPORT.md`**
   - Complete test results
   - Code quality metrics
   - Issues found and fixed

5. **`SETUP_COMPLETE_SUCCESS.md`**
   - Setup summary
   - What was configured
   - Login credentials

---

## 🚀 Quick Start (3 Steps)

### 1. Start Backend
```bash
cd andinet/equb-backend
npm run start:dev
```

### 2. Start Admin Panel
```bash
cd andinet/equb-admin-panel
npm run dev
```

### 3. Login
- Open: http://localhost:5173/
- Phone: `+251911000001`
- Password: `Admin@123`
- Role: `SYSTEM_ADMIN`

---

## 📁 Project Structure

```
andinet/
├── equb-backend/           # NestJS Backend API
│   ├── src/               # Source code
│   ├── prisma/            # Database schema & migrations
│   ├── .env               # Environment variables
│   └── README.md          # Backend documentation
│
├── equb-admin-panel/      # React Admin Dashboard
│   ├── src/               # Source code
│   ├── .env.local         # Environment variables
│   └── README.md          # Admin panel documentation
│
├── equb-market/           # React Marketing Website
│   ├── src/               # Source code
│   └── README.md          # Marketing site documentation
│
├── equb_mobile/           # Flutter Mobile App
│   ├── lib/               # Dart source code
│   ├── .env               # Environment variables
│   └── README.md          # Mobile app documentation
│
└── Documentation Files:
    ├── HOW_TO_RUN_COMPLETE_GUIDE.md    ⭐ Main guide
    ├── QUICK_START_COMMANDS.md         ⚡ Quick reference
    ├── ALL_SYSTEMS_STATUS.md           📊 System status
    ├── PROJECT_TEST_REPORT.md          🧪 Test results
    └── SETUP_COMPLETE_SUCCESS.md       ✅ Setup summary
```

---

## 🎯 What Each Part Does

### 🔧 **equb-backend** (Port 3000)
- **Technology**: NestJS (Node.js + TypeScript)
- **Purpose**: REST API for all operations
- **Features**:
  - User authentication & management
  - Group (Equb) management
  - Payment processing (Chapa integration)
  - Wallet operations
  - Lottery system
  - Admin operations

### 💼 **equb-admin-panel** (Port 5173)
- **Technology**: React 19 + TypeScript + Vite
- **Purpose**: Web dashboard for administrators
- **Features**:
  - User management
  - Group oversight
  - Verification approvals
  - Payment monitoring
  - Fraud report handling
  - System configuration

### 🌐 **equb-market** (Port 5173)
- **Technology**: React 19 + TypeScript + Vite
- **Purpose**: Public marketing website
- **Features**:
  - Platform information
  - How it works
  - 5 languages (EN, AM, OM, SO, TI)
  - FAQ & testimonials
  - Terms & Privacy pages

### 📱 **equb_mobile**
- **Technology**: Flutter (Dart)
- **Purpose**: Mobile app for end users
- **Features**:
  - User registration & login
  - Join/create Equb groups
  - Make contributions
  - Wallet management
  - Lottery participation
  - Biometric authentication

---

## 🔑 Important Information

### Default Login Credentials:
```
System Admin:
  Phone:    +251911000001
  Password: Admin@123
  Role:     SYSTEM_ADMIN

Data Collectors:
  Phone:    +251911000002 or +251911000003
  Password: Admin@123
  Role:     DATA_COLLECTOR
```

⚠️ **Change these passwords after first login!**

### Database Configuration:
```
Database: equb_db
Host:     localhost
Port:     5432
User:     postgres
Password: (your PostgreSQL password)
```

### API Endpoints:
```
Backend:     http://localhost:3000
API Docs:    http://localhost:3000/api/docs
Admin Panel: http://localhost:5173
Marketing:   http://localhost:5173
```

---

## 📚 Learning Path

### For Backend Developers:
1. Read `equb-backend/README.md`
2. Check `HOW_TO_RUN_COMPLETE_GUIDE.md` - Backend section
3. Explore API docs: http://localhost:3000/api/docs
4. Review source code in `equb-backend/src/`

### For Frontend Developers:
1. Read `equb-admin-panel/README.md`
2. Check `HOW_TO_RUN_COMPLETE_GUIDE.md` - Admin Panel section
3. Explore components in `equb-admin-panel/src/components/`
4. Review pages in `equb-admin-panel/src/pages/`

### For Mobile Developers:
1. Read `equb_mobile/README.md`
2. Check `HOW_TO_RUN_COMPLETE_GUIDE.md` - Mobile section
3. Explore `equb_mobile/lib/` structure
4. Review feature modules

---

## 🆘 Need Help?

### Common Issues:

**"Port already in use"**
- See troubleshooting in `HOW_TO_RUN_COMPLETE_GUIDE.md`

**"Cannot connect to database"**
- Verify PostgreSQL is running
- Check `.env` file configuration

**"Module not found"**
- Run `npm install` or `flutter pub get`

**Login not working**
- Check backend is running (http://localhost:3000/api/docs)
- Verify admin panel `.env.local` has correct API URL
- Clear browser cache and try again

### Documentation:
- **Full Guide**: `HOW_TO_RUN_COMPLETE_GUIDE.md`
- **Quick Ref**: `QUICK_START_COMMANDS.md`
- **Test Report**: `PROJECT_TEST_REPORT.md`

---

## 🎓 Development Workflow

### Daily Development:
1. Start PostgreSQL (if not auto-start)
2. Start Backend: `npm run start:dev`
3. Start Admin Panel: `npm run dev`
4. Make your changes
5. Test your changes
6. Commit & push

### Before Committing:
```bash
# Backend
npm run lint
npm run test

# Admin Panel
npm run lint
npm run type-check

# Mobile
flutter test
```

---

## 🤝 Team Collaboration

### Sharing with Partners:
1. Share this file: `README_FOR_NEW_DEVELOPERS.md`
2. Share: `HOW_TO_RUN_COMPLETE_GUIDE.md`
3. Share: `QUICK_START_COMMANDS.md`

### For Code Reviews:
- Backend API docs: http://localhost:3000/api/docs
- Test reports: `PROJECT_TEST_REPORT.md`
- System status: `ALL_SYSTEMS_STATUS.md`

### For Deployment:
- Check `equb-backend/DEPLOYMENT.md`
- Review environment configurations
- Update security settings

---

## ✅ Checklist for New Developers

### Setup (First Time):
- [ ] Install Node.js (v18+)
- [ ] Install npm (v9+)
- [ ] Install PostgreSQL (v14+)
- [ ] Clone repository
- [ ] Install dependencies (npm install in each folder)
- [ ] Configure .env files
- [ ] Create database (equb_db)
- [ ] Run migrations
- [ ] Seed admin users
- [ ] Start backend
- [ ] Start admin panel
- [ ] Login successfully

### Understanding the System:
- [ ] Read `HOW_TO_RUN_COMPLETE_GUIDE.md`
- [ ] Explore API docs (Swagger)
- [ ] Test login functionality
- [ ] Create a test group
- [ ] Review code structure
- [ ] Understand authentication flow
- [ ] Review database schema

---

## 🎊 You're Ready!

Once you complete the setup checklist above, you're ready to:
- Start developing features
- Fix bugs
- Add improvements
- Deploy to production

**Welcome to the team!** 🚀

---

## 📞 Support

### Documentation:
- Main Guide: `HOW_TO_RUN_COMPLETE_GUIDE.md`
- Quick Ref: `QUICK_START_COMMANDS.md`
- Each project has its own `README.md`

### Code:
- Backend: Well-documented with JSDoc
- Admin Panel: TypeScript with type safety
- Mobile: Flutter best practices

### Testing:
- Unit tests: `npm run test`
- E2E tests: `npm run test:e2e`
- Test report: `PROJECT_TEST_REPORT.md`

---

**Created**: December 4, 2025  
**For**: New developers and partners  
**Status**: ✅ Complete and tested

---

**Happy Coding!** 💻🎉

