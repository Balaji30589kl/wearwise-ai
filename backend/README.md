# Dress Suggestion Backend - MVP

## Setup Instructions

### 1. Install Dependencies
```bash
cd backend
npm install
```

### 2. Configure Environment
Copy `.env.example` to `.env` and update if needed:
```bash
cp .env.example .env
```

### 3. Start MongoDB
Ensure MongoDB is running locally:
```bash
# Windows (if installed as service)
net start MongoDB

# macOS/Linux
sudo systemctl start mongod
# or
mongod --dbpath /path/to/data
```

### 4. Start Backend Server
```bash
npm run dev
```

Server will start on: http://localhost:5000

## Implemented Features (Phase 1)

✅ Express server setup  
✅ MongoDB connection  
✅ User model with password hashing  
✅ User registration endpoint  
✅ User login endpoint  
✅ JWT token generation  
✅ Authentication middleware  
✅ Token verification endpoint  
✅ Error handling  
✅ CORS configuration  

## API Endpoints

### Health Check
```
GET /api/health
```

### Authentication
```
POST /api/auth/register
POST /api/auth/login
GET /api/auth/verify (requires Bearer token)
```

## Folder Structure

```
backend/
├── src/
│   ├── config/
│   │   └── database.js       # MongoDB connection
│   ├── controllers/
│   │   └── authController.js # Auth logic
│   ├── middleware/
│   │   └── auth.js           # JWT authentication
│   ├── models/
│   │   └── User.js           # User schema
│   ├── routes/
│   │   └── auth.js           # Auth routes
│   ├── utils/
│   │   └── jwt.js            # JWT utilities
│   └── server.js             # Express app
├── uploads/                   # Image storage (future)
├── .env                       # Environment variables
├── .env.example               # Environment template
├── package.json
└── README.md
```

## Testing

See "How to Test" section in project docs for sample API requests.

## Next Steps

- [ ] Image upload endpoint
- [ ] AI service integration
- [ ] Analysis model
- [ ] Recommendation model
- [ ] Recommendation endpoints
- [ ] User profile endpoints
