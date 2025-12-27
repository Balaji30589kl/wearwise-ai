# Quick Start Guide - Backend Authentication

## 🚀 Start the Backend (3 steps)

### Step 1: Start MongoDB
```powershell
net start MongoDB
```

### Step 2: Install Dependencies
```powershell
cd backend
npm install
```

### Step 3: Start Server
```powershell
npm run dev
```

Expected output:
```
==================================================
🚀 Server running on port 5000
📍 Environment: development
🔗 API Base: http://localhost:5000/api
==================================================
✓ MongoDB Connected: localhost
✓ Database Name: dress-suggestion
```

---

## 🧪 Quick Test Commands (PowerShell)

### 1. Health Check
```powershell
curl http://localhost:5000/api/health
```

### 2. Register User
```powershell
curl -X POST http://localhost:5000/api/auth/register `
  -H "Content-Type: application/json" `
  -d '{\"name\":\"Alice Smith\",\"email\":\"alice@test.com\",\"password\":\"password123\"}'
```

### 3. Login User
```powershell
curl -X POST http://localhost:5000/api/auth/login `
  -H "Content-Type: application/json" `
  -d '{\"email\":\"alice@test.com\",\"password\":\"password123\"}'
```

**💡 Save the token from response!**

### 4. Verify Token
```powershell
# Replace YOUR_TOKEN with actual token from login
curl -X GET http://localhost:5000/api/auth/verify `
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

## 📖 Full Testing Guide

See [TESTING_AUTH.md](./TESTING_AUTH.md) for comprehensive test cases and expected responses.

---

## 🐛 Common Issues

### MongoDB not starting?
```powershell
# Check if MongoDB is installed
mongod --version

# Manual start
mongod --dbpath C:\data\db
```

### Port 5000 already in use?
```powershell
# Change port in .env file
PORT=5001
```

### Dependencies not installing?
```powershell
# Clear cache and retry
npm cache clean --force
npm install
```

---

## ✅ Success Checklist

After running the commands above, you should see:

✅ Server starts without errors  
✅ MongoDB connection successful  
✅ Health check returns JSON response  
✅ User registration returns token  
✅ Login returns token and user data  
✅ Token verification succeeds with valid token  

---

## 📚 Next Steps

1. ✅ Test all authentication endpoints
2. ⏭️ Implement image upload (Phase 2)
3. ⏭️ Integrate AI service (Phase 2)
4. ⏭️ Build recommendation system (Phase 3)

---

**Need detailed testing?** → See [TESTING_AUTH.md](./TESTING_AUTH.md)  
**Need code explanation?** → See [IMPLEMENTATION_SUMMARY.md](./IMPLEMENTATION_SUMMARY.md)  
**Need API reference?** → See [API_SPEC.md](./API_SPEC.md)
