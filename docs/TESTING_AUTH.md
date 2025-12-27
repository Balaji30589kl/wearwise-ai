# Backend Authentication Testing Guide

## Prerequisites
1. MongoDB running on `localhost:27017`
2. Backend server running on `http://localhost:5000`
3. API testing tool (Postman, Thunder Client, or curl)

---

## Test 1: Health Check

**Endpoint:** `GET http://localhost:5000/api/health`

**Expected Response (200):**
```json
{
  "success": true,
  "backend": "healthy",
  "database": "connected",
  "aiService": "not implemented yet",
  "timestamp": "2025-12-27T10:30:00.000Z"
}
```

**cURL:**
```bash
curl http://localhost:5000/api/health
```

---

## Test 2: User Registration (Success)

**Endpoint:** `POST http://localhost:5000/api/auth/register`

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Expected Response (201):**
```json
{
  "success": true,
  "userId": "676e8f5a4d2c3b1a8c9f2e3d",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "message": "User registered successfully"
}
```

**cURL:**
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"John Doe\",\"email\":\"john@example.com\",\"password\":\"password123\"}"
```

---

## Test 3: User Registration (Validation Errors)

### 3a. Missing fields
**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john2@example.com"
}
```

**Expected Response (400):**
```json
{
  "success": false,
  "message": "Please provide name, email, and password."
}
```

### 3b. Duplicate email
**Request Body:**
```json
{
  "name": "Jane Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Expected Response (400):**
```json
{
  "success": false,
  "message": "Email already exists. Please use a different email."
}
```

### 3c. Short password
**Request Body:**
```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "password": "123"
}
```

**Expected Response (400):**
```json
{
  "success": false,
  "message": "Password must be at least 6 characters long."
}
```

### 3d. Invalid email format
**Request Body:**
```json
{
  "name": "Jane Doe",
  "email": "invalid-email",
  "password": "password123"
}
```

**Expected Response (400):**
```json
{
  "success": false,
  "message": "Please enter a valid email address"
}
```

---

## Test 4: User Login (Success)

**Endpoint:** `POST http://localhost:5000/api/auth/login`

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Expected Response (200):**
```json
{
  "success": true,
  "userId": "676e8f5a4d2c3b1a8c9f2e3d",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "name": "John Doe",
    "email": "john@example.com",
    "hasAnalysis": false
  }
}
```

**cURL:**
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"john@example.com\",\"password\":\"password123\"}"
```

**💡 Important:** Save the `token` value for subsequent authenticated requests!

---

## Test 5: User Login (Error Cases)

### 5a. Missing credentials
**Request Body:**
```json
{
  "email": "john@example.com"
}
```

**Expected Response (400):**
```json
{
  "success": false,
  "message": "Please provide email and password."
}
```

### 5b. User not found
**Request Body:**
```json
{
  "email": "nonexistent@example.com",
  "password": "password123"
}
```

**Expected Response (404):**
```json
{
  "success": false,
  "message": "User not found. Please register first."
}
```

### 5c. Wrong password
**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "wrongpassword"
}
```

**Expected Response (401):**
```json
{
  "success": false,
  "message": "Invalid credentials. Please check your password."
}
```

---

## Test 6: Token Verification (Success)

**Endpoint:** `GET http://localhost:5000/api/auth/verify`

**Headers:**
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Expected Response (200):**
```json
{
  "success": true,
  "userId": "676e8f5a4d2c3b1a8c9f2e3d",
  "email": "john@example.com"
}
```

**cURL:**
```bash
curl -X GET http://localhost:5000/api/auth/verify \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

---

## Test 7: Token Verification (Error Cases)

### 7a. No token provided
**Headers:** (none)

**Expected Response (401):**
```json
{
  "success": false,
  "message": "Access denied. No token provided."
}
```

### 7b. Invalid token format
**Headers:**
```
Authorization: InvalidTokenFormat
```

**Expected Response (401):**
```json
{
  "success": false,
  "message": "Access denied. No token provided."
}
```

### 7c. Expired or malformed token
**Headers:**
```
Authorization: Bearer invalid.jwt.token
```

**Expected Response (401):**
```json
{
  "success": false,
  "message": "Invalid or expired token"
}
```

---

## Test 8: 404 Not Found

**Endpoint:** `GET http://localhost:5000/api/nonexistent`

**Expected Response (404):**
```json
{
  "success": false,
  "message": "Route GET /api/nonexistent not found"
}
```

---

## Complete Test Workflow

### Step-by-step testing sequence:

1. **Start MongoDB**
   ```bash
   # Windows
   net start MongoDB
   
   # macOS/Linux
   sudo systemctl start mongod
   ```

2. **Start Backend Server**
   ```bash
   cd backend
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

3. **Test Health Check**
   ```bash
   curl http://localhost:5000/api/health
   ```

4. **Register User #1**
   ```bash
   curl -X POST http://localhost:5000/api/auth/register \
     -H "Content-Type: application/json" \
     -d "{\"name\":\"Alice Smith\",\"email\":\"alice@test.com\",\"password\":\"password123\"}"
   ```
   
   Save the returned token.

5. **Login with User #1**
   ```bash
   curl -X POST http://localhost:5000/api/auth/login \
     -H "Content-Type: application/json" \
     -d "{\"email\":\"alice@test.com\",\"password\":\"password123\"}"
   ```

6. **Verify Token**
   ```bash
   curl -X GET http://localhost:5000/api/auth/verify \
     -H "Authorization: Bearer YOUR_TOKEN_FROM_STEP_4"
   ```

7. **Register User #2** (to test multiple users)
   ```bash
   curl -X POST http://localhost:5000/api/auth/register \
     -H "Content-Type: application/json" \
     -d "{\"name\":\"Bob Johnson\",\"email\":\"bob@test.com\",\"password\":\"securepass456\"}"
   ```

8. **Test Duplicate Email**
   ```bash
   curl -X POST http://localhost:5000/api/auth/register \
     -H "Content-Type: application/json" \
     -d "{\"name\":\"Alice Clone\",\"email\":\"alice@test.com\",\"password\":\"password123\"}"
   ```
   
   Should return error.

9. **Test Wrong Password**
   ```bash
   curl -X POST http://localhost:5000/api/auth/login \
     -H "Content-Type: application/json" \
     -d "{\"email\":\"alice@test.com\",\"password\":\"wrongpassword\"}"
   ```
   
   Should return 401 error.

---

## Postman Collection (Import)

```json
{
  "info": {
    "name": "Dress Suggestion - Auth API",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Health Check",
      "request": {
        "method": "GET",
        "header": [],
        "url": "{{base_url}}/api/health"
      }
    },
    {
      "name": "Register User",
      "request": {
        "method": "POST",
        "header": [{"key": "Content-Type", "value": "application/json"}],
        "body": {
          "mode": "raw",
          "raw": "{\n  \"name\": \"John Doe\",\n  \"email\": \"john@example.com\",\n  \"password\": \"password123\"\n}"
        },
        "url": "{{base_url}}/api/auth/register"
      }
    },
    {
      "name": "Login User",
      "request": {
        "method": "POST",
        "header": [{"key": "Content-Type", "value": "application/json"}],
        "body": {
          "mode": "raw",
          "raw": "{\n  \"email\": \"john@example.com\",\n  \"password\": \"password123\"\n}"
        },
        "url": "{{base_url}}/api/auth/login"
      }
    },
    {
      "name": "Verify Token",
      "request": {
        "method": "GET",
        "header": [{"key": "Authorization", "value": "Bearer {{token}}"}],
        "url": "{{base_url}}/api/auth/verify"
      }
    }
  ],
  "variable": [
    {
      "key": "base_url",
      "value": "http://localhost:5000"
    },
    {
      "key": "token",
      "value": ""
    }
  ]
}
```

---

## Database Verification

### Check MongoDB directly

```bash
# Connect to MongoDB shell
mongosh

# Switch to database
use dress-suggestion

# View all users
db.users.find().pretty()

# Count users
db.users.countDocuments()

# Find specific user
db.users.findOne({ email: "john@example.com" })

# Check if password is hashed
db.users.findOne({ email: "john@example.com" }, { password: 1 })
```

Expected output should show bcrypt hash (starts with `$2a$` or `$2b$`).

---

## Troubleshooting

### Issue: MongoDB connection error
```
Solution:
1. Ensure MongoDB is running: net start MongoDB
2. Check MONGODB_URI in .env file
3. Verify MongoDB port (default: 27017)
```

### Issue: Port 5000 already in use
```
Solution:
1. Kill process using port: taskkill /F /IM node.exe
2. Change PORT in .env to 5001
```

### Issue: Token verification fails
```
Solution:
1. Check if JWT_SECRET matches in .env
2. Ensure token is not expired (default: 7 days)
3. Verify Authorization header format: "Bearer <token>"
```

---

## Success Criteria Checklist

✅ Health check returns 200  
✅ User can register with valid data  
✅ Duplicate email returns 400 error  
✅ Invalid email format returns 400 error  
✅ Short password returns 400 error  
✅ User can login with correct credentials  
✅ Wrong password returns 401 error  
✅ Non-existent user returns 404 error  
✅ Token verification succeeds with valid token  
✅ Token verification fails without token  
✅ Password is hashed in database (starts with $2a$ or $2b$)  
✅ Token contains userId and email in payload  
✅ Multiple users can register and login independently  

---

## Next Phase Preview

After authentication is tested and working, we'll implement:
1. Image upload endpoint
2. AI service integration
3. Analysis model & storage
4. Recommendation generation endpoints
