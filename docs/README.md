# Dress Suggestion - MVP Project

## Project Overview
A simple full-stack AI application that recommends dress styles and colors based on user's skin tone and body type.

## Tech Stack
- **Frontend**: React + Vite
- **Backend**: Node.js + Express + MongoDB
- **AI Service**: Python + Flask + OpenCV

## Quick Start (Later)
```bash
# Frontend
cd frontend
npm install
npm run dev

# Backend
cd backend
npm install
npm run dev

# AI Service
cd ai-service
pip install -r requirements.txt
python app/main.py
```

## Folder Structure
- `frontend/` - React UI application
- `backend/` - Express API & database
- `ai-service/` - Python ML inference service
- `docs/` - Project documentation

## Features (MVP)
- User registration & login
- Image upload & re-run
- AI inference (skin tone & body type detection)
- Store & update one recommendation per category (formal/casual/party)

## API Contract
See API_SPEC.md for detailed endpoints.

## Next Steps
1. Set up development environment
2. Configure MongoDB connection
3. Implement frontend pages
4. Build backend API
5. Train AI models (skin tone, body type classifiers)
