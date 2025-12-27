# Backend API Specification - Dress Suggestion MVP

## Base URL
```
Development: http://localhost:5000/api
```

All authenticated endpoints require:
```
Headers: { Authorization: "Bearer <jwt_token>" }
```

---

## 1. Authentication Endpoints

### 1.1 Register New User
```
POST /api/auth/register

Body:
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "securePassword123"
}

Response (201):
{
  "success": true,
  "userId": "507f1f77bcf86cd799439011",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "message": "User registered successfully"
}

Errors:
- 400: Email already exists
- 400: Invalid email format
- 400: Password too weak (min 6 chars)
```

### 1.2 Login User
```
POST /api/auth/login

Body:
{
  "email": "john@example.com",
  "password": "securePassword123"
}

Response (200):
{
  "success": true,
  "userId": "507f1f77bcf86cd799439011",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "name": "John Doe",
    "email": "john@example.com",
    "hasAnalysis": true  // true if user has uploaded image before
  }
}

Errors:
- 401: Invalid credentials
- 404: User not found
```

### 1.3 Verify Token (Optional - for frontend token validation)
```
GET /api/auth/verify

Headers: { Authorization: "Bearer <token>" }

Response (200):
{
  "success": true,
  "userId": "507f1f77bcf86cd799439011",
  "email": "john@example.com"
}

Errors:
- 401: Invalid or expired token
```

---

## 2. Image Upload & AI Analysis Endpoints

### 2.1 Upload Image & Trigger AI Analysis
```
POST /api/analysis/upload

Headers: 
  - Authorization: Bearer <token>
  - Content-Type: multipart/form-data

Body (FormData):
{
  "image": <File>,  // JPEG/PNG, max 5MB
  "overrideSkinTone": "fair" | "medium" | "dark" (optional),
  "overrideBodyType": "slim" | "average" | "curvy" (optional)
}

Purpose:
- Uploads image to backend
- Calls AI service for analysis
- Stores/updates analysis result
- Returns detected skin tone & body type

Response (200):
{
  "success": true,
  "analysisId": "507f1f77bcf86cd799439012",
  "imageUrl": "/uploads/507f1f77bcf86cd799439011_1703635200000.jpg",
  "analysis": {
    "skinTone": "medium",
    "bodyType": "average",
    "confidence": {
      "skinTone": 0.89,
      "bodyType": 0.76
    },
    "analyzedAt": "2025-12-27T10:30:00.000Z"
  },
  "message": "Image analyzed successfully"
}

Errors:
- 400: No image provided
- 400: Invalid file type (only JPEG/PNG)
- 400: File too large (max 5MB)
- 401: Unauthorized
- 500: AI service unavailable
```

### 2.2 Get Current Analysis
```
GET /api/analysis/current

Headers: { Authorization: "Bearer <token>" }

Purpose:
- Retrieves the latest analysis result for the authenticated user

Response (200):
{
  "success": true,
  "hasAnalysis": true,
  "analysis": {
    "analysisId": "507f1f77bcf86cd799439012",
    "imageUrl": "/uploads/507f1f77bcf86cd799439011_1703635200000.jpg",
    "skinTone": "medium",
    "bodyType": "average",
    "analyzedAt": "2025-12-27T10:30:00.000Z"
  }
}

Response (200 - No analysis yet):
{
  "success": true,
  "hasAnalysis": false,
  "message": "No analysis found. Please upload an image."
}

Errors:
- 401: Unauthorized
```

---

## 3. Recommendation Endpoints

### 3.1 Generate/Update Recommendation for Specific Category
```
POST /api/recommendations/:category

Headers: { Authorization: "Bearer <token>" }

Path Parameters:
  category: "formal" | "casual" | "party"

Body (Optional - for manual override):
{
  "useSkinTone": "fair" | "medium" | "dark",
  "useBodyType": "slim" | "average" | "curvy"
}

Purpose:
- Generates dress recommendations for specified category
- If analysis doesn't exist, returns error
- UPDATES existing recommendation if already present (only ONE per category)

Response (200):
{
  "success": true,
  "category": "formal",
  "recommendation": {
    "colors": ["navy", "charcoal", "cream", "burgundy"],
    "styles": ["fitted blazer", "A-line dress", "tailored trousers"],
    "description": "For medium skin tone and average body type, opt for rich, structured pieces.",
    "updatedAt": "2025-12-27T10:35:00.000Z"
  },
  "basedOn": {
    "skinTone": "medium",
    "bodyType": "average"
  }
}

Errors:
- 400: Invalid category (must be formal/casual/party)
- 400: No analysis found - upload image first
- 401: Unauthorized
```

### 3.2 Get All Recommendations for User
```
GET /api/recommendations

Headers: { Authorization: "Bearer <token>" }

Purpose:
- Retrieves all recommendations (formal, casual, party) for the user

Response (200):
{
  "success": true,
  "hasAnalysis": true,
  "basedOn": {
    "skinTone": "medium",
    "bodyType": "average",
    "analyzedAt": "2025-12-27T10:30:00.000Z"
  },
  "recommendations": {
    "formal": {
      "colors": ["navy", "charcoal", "cream"],
      "styles": ["fitted blazer", "A-line dress"],
      "description": "Rich, structured pieces for professional settings.",
      "updatedAt": "2025-12-27T10:35:00.000Z"
    },
    "casual": {
      "colors": ["white", "denim", "olive"],
      "styles": ["relaxed fit", "cotton tees"],
      "description": "Comfortable everyday wear.",
      "updatedAt": "2025-12-27T10:36:00.000Z"
    },
    "party": null  // Not generated yet
  }
}

Errors:
- 401: Unauthorized
```

### 3.3 Get Recommendation for Specific Category
```
GET /api/recommendations/:category

Headers: { Authorization: "Bearer <token>" }

Path Parameters:
  category: "formal" | "casual" | "party"

Response (200):
{
  "success": true,
  "category": "formal",
  "recommendation": {
    "colors": ["navy", "charcoal", "cream"],
    "styles": ["fitted blazer", "A-line dress"],
    "description": "Rich, structured pieces.",
    "updatedAt": "2025-12-27T10:35:00.000Z"
  }
}

Response (404 - Not generated yet):
{
  "success": false,
  "message": "No recommendation found for category: formal"
}

Errors:
- 400: Invalid category
- 401: Unauthorized
```

### 3.4 Delete Recommendation for Specific Category
```
DELETE /api/recommendations/:category

Headers: { Authorization: "Bearer <token>" }

Path Parameters:
  category: "formal" | "casual" | "party"

Purpose:
- Deletes the recommendation for the specified category
- Allows user to re-generate fresh recommendation

Response (200):
{
  "success": true,
  "message": "Recommendation for 'formal' deleted successfully"
}

Errors:
- 400: Invalid category
- 401: Unauthorized
- 404: No recommendation found
```

---

## 4. User Profile Endpoints

### 4.1 Get User Profile
```
GET /api/user/profile

Headers: { Authorization: "Bearer <token>" }

Response (200):
{
  "success": true,
  "user": {
    "userId": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "createdAt": "2025-12-20T08:00:00.000Z",
    "hasAnalysis": true,
    "lastAnalyzedAt": "2025-12-27T10:30:00.000Z"
  }
}

Errors:
- 401: Unauthorized
```

### 4.2 Update User Profile
```
PUT /api/user/profile

Headers: { Authorization: "Bearer <token>" }

Body:
{
  "name": "John Updated" (optional),
  "email": "newmail@example.com" (optional),
  "currentPassword": "oldPassword" (required if updating email),
  "newPassword": "newPassword123" (optional)
}

Response (200):
{
  "success": true,
  "message": "Profile updated successfully",
  "user": {
    "name": "John Updated",
    "email": "newmail@example.com"
  }
}

Errors:
- 400: Email already in use
- 401: Current password incorrect
- 401: Unauthorized
```

---

## 5. Health Check Endpoint

### 5.1 Check Backend & AI Service Status
```
GET /api/health

No authentication required

Response (200):
{
  "success": true,
  "backend": "healthy",
  "database": "connected",
  "aiService": "reachable",
  "timestamp": "2025-12-27T10:30:00.000Z"
}
```

---

# MongoDB Schema Design

## Collection 1: `users`

**Purpose**: Store user account information and authentication credentials

```
{
  _id: ObjectId (auto-generated),
  name: String (required, min 2 chars),
  email: String (required, unique, lowercase, valid email),
  password: String (required, bcrypt hashed, min 6 chars),
  createdAt: Date (default: current timestamp),
  updatedAt: Date (updated on modification)
}

Indexes:
- email (unique)

Notes:
- Password must be hashed using bcrypt before storing
- Email is case-insensitive (store as lowercase)
```

---

## Collection 2: `analyses`

**Purpose**: Store the AI analysis results (skin tone & body type) for each user

```
{
  _id: ObjectId (auto-generated),
  userId: ObjectId (required, ref: 'users', unique),
  imageUrl: String (required, relative path to uploaded image),
  skinTone: String (required, enum: ["fair", "medium", "dark"]),
  bodyType: String (required, enum: ["slim", "average", "curvy"]),
  confidence: {
    skinTone: Number (0.0 to 1.0),
    bodyType: Number (0.0 to 1.0)
  },
  analyzedAt: Date (default: current timestamp),
  updatedAt: Date (updated when user re-uploads image)
}

Indexes:
- userId (unique)

Notes:
- Each user can have ONLY ONE analysis document
- Re-uploading image UPDATES this existing document (upsert operation)
- imageUrl stores relative path like: "/uploads/userId_timestamp.jpg"
```

---

## Collection 3: `recommendations`

**Purpose**: Store dress recommendations per category for each user (ONE per category)

```
{
  _id: ObjectId (auto-generated),
  userId: ObjectId (required, ref: 'users', unique),
  basedOn: {
    skinTone: String (required, snapshot at generation time),
    bodyType: String (required, snapshot at generation time)
  },
  formal: {
    colors: [String] (array of color names),
    styles: [String] (array of style suggestions),
    description: String (brief explanation),
    updatedAt: Date (timestamp of generation/update)
  } or null,
  casual: {
    colors: [String],
    styles: [String],
    description: String,
    updatedAt: Date
  } or null,
  party: {
    colors: [String],
    styles: [String],
    description: String,
    updatedAt: Date
  } or null,
  createdAt: Date (first time recommendation generated),
  updatedAt: Date (last modification time)
}

Indexes:
- userId (unique)

Notes:
- Each user has ONLY ONE document in this collection
- Each category (formal/casual/party) can be null if not generated yet
- When generating recommendation for a category, UPDATE only that field
- basedOn stores snapshot of skin tone & body type used for generation
- When user re-analyzes image, recommendations should be regenerated or basedOn updated
```

---

## Collection 4: `images` (Optional - for history tracking)

**Purpose**: Keep history of all uploaded images (optional MVP feature)

```
{
  _id: ObjectId (auto-generated),
  userId: ObjectId (required, ref: 'users'),
  imageUrl: String (required, relative path),
  analysisId: ObjectId (ref: 'analyses'),
  uploadedAt: Date (default: current timestamp),
  fileSize: Number (bytes),
  mimeType: String (e.g., "image/jpeg")
}

Indexes:
- userId
- uploadedAt (descending)

Notes:
- This collection is OPTIONAL for MVP
- Useful for showing upload history
- Can be added in future iterations
```

---

# Data Flow Summary

## Flow 1: User Registration & Login
```
1. User submits registration form
2. Backend hashes password → saves to `users` collection
3. Backend generates JWT token → returns to frontend
4. Frontend stores token in localStorage/sessionStorage
```

## Flow 2: Image Upload & Analysis
```
1. User uploads image (POST /api/analysis/upload)
2. Backend saves image to disk (/uploads/)
3. Backend calls AI Service with image path
4. AI Service returns { skinTone, bodyType, confidence }
5. Backend UPSERTS (insert or update) `analyses` collection
6. Backend returns analysis result to frontend
```

## Flow 3: Generate Recommendation
```
1. User clicks "Get Formal Recommendations" (POST /api/recommendations/formal)
2. Backend fetches analysis from `analyses` collection
3. Backend generates color/style suggestions based on skinTone + bodyType
4. Backend UPDATES `recommendations.formal` field (or inserts if first time)
5. Backend returns recommendation to frontend
6. Frontend displays colors, styles, description
```

## Flow 4: Re-run Analysis (Update Scenario)
```
1. User uploads new image
2. Backend UPDATES existing analysis in `analyses` (upsert by userId)
3. Old analysis is overwritten
4. Recommendations remain unchanged (user can regenerate if needed)
5. Frontend shows new analysis result
```

---

# Status Codes Reference

| Code | Meaning | Usage |
|------|---------|-------|
| 200 | OK | Successful GET/PUT/DELETE request |
| 201 | Created | Successful POST (registration, first-time creation) |
| 400 | Bad Request | Invalid input, validation errors |
| 401 | Unauthorized | Missing/invalid JWT token, wrong credentials |
| 404 | Not Found | Resource doesn't exist |
| 500 | Internal Server Error | Server/database/AI service errors |

---

# Authentication Flow

## JWT Token Structure
```json
Payload:
{
  "userId": "507f1f77bcf86cd799439011",
  "email": "john@example.com",
  "iat": 1703635200,  // Issued at
  "exp": 1704240000   // Expires in 7 days
}
```

## Protected Routes
All endpoints except these require JWT:
- POST /api/auth/register
- POST /api/auth/login
- GET /api/health

## Token Validation
Backend middleware checks:
1. Token exists in Authorization header
2. Token is valid and not expired
3. User exists in database
4. Attach userId to request object for downstream use
