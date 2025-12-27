# Folder Structure Explanation

## `frontend/`
React application for user interface.

```
frontend/
├── src/
│   ├── components/        → Reusable UI components (Button, Form, ImageUpload, etc.)
│   ├── pages/            → Full page components (Login, Dashboard, Results)
│   ├── services/         → API calls to backend (authService, imageService, etc.)
│   ├── styles/           → CSS files
│   ├── App.jsx           → Main app component
│   └── main.jsx          → Entry point
├── public/               → Static assets (images, favicon)
├── package.json          → Dependencies
├── vite.config.js        → Vite configuration
└── index.html            → HTML template
```

**Responsibility**: User interface for login, image upload, and viewing recommendations.

---

## `backend/`
Express server handling authentication, image storage, and API orchestration.

```
backend/
├── src/
│   ├── routes/           → API route definitions (auth, images, recommendations)
│   ├── controllers/       → Request handlers & business logic
│   ├── models/           → MongoDB schemas (User, Image, Recommendation)
│   ├── middleware/       → Auth middleware, error handling
│   ├── utils/            → JWT, file handling, validators
│   ├── config/           → Database & environment config
│   └── server.js         → Express app setup & startup
├── uploads/              → Temporary image storage (before AI processing)
├── package.json          → Dependencies
├── .env.example          → Environment variables template
└── README.md             → Backend setup guide
```

**Responsibility**: 
- User authentication (register/login)
- Image upload handling
- MongoDB operations (store user data, recommendations)
- Forward image to AI service
- Cache and return AI results

---

## `ai-service/`
Python Flask server for ML inference (skin tone detection, body type classification).

```
ai-service/
├── app/
│   ├── services/         → Core AI logic (image processing, predictions)
│   ├── routes/           → Flask endpoints (/inference, /predict)
│   ├── utils.py          → Helper functions
│   └── main.py           → Flask app setup & startup
├── models/               → Pre-trained ML models (saved .pkl, .h5, etc.)
├── requirements.txt      → Python dependencies
├── .env.example          → Environment variables template
└── README.md             → AI service setup guide
```

**Responsibility**:
- Receive image from backend
- Extract features (OpenCV)
- Run ML models (skin tone, body type classification)
- Generate dress recommendations (color, style)
- Return predictions to backend

---

## `docs/`
Project documentation.

```
docs/
├── README.md             → Project overview & quick start
├── FOLDER_STRUCTURE.md   → This file
├── API_SPEC.md           → Backend API endpoints & payloads
└── ARCHITECTURE.md       → Data flow & communication design
```

---

## Communication Flow

```
Frontend ──HTTP─→ Backend ──HTTP─→ AI Service
   (Login, Upload)    (Orchestrate)   (Inference)
                ───────MongoDB──────
              (Store users, images, results)
```

1. **Frontend → Backend**: User logs in, uploads image
2. **Backend**: Stores image, calls AI service
3. **AI Service**: Processes image, returns predictions
4. **Backend**: Stores results in MongoDB
5. **Backend → Frontend**: Returns recommendations to display

---

## Key MVP Constraints

✅ **Keep it simple** - No Docker, no Kubernetes, no CI/CD  
✅ **One recommendation per category** - Formal, Casual, Party  
✅ **Basic ML** - Skin tone & body type detection only  
✅ **Local development** - MongoDB runs locally  
✅ **Stateless services** - Can scale later with load balancer  

---

## Development Workflow

1. Start MongoDB (local or Atlas)
2. Run backend: `npm run dev` (port 5000)
3. Run AI service: `python app/main.py` (port 5001)
4. Run frontend: `npm run dev` (port 5173)
5. Open http://localhost:5173
