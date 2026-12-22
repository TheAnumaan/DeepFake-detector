# DeepFake detector

A web app that checks text, images, audio and video for signs of AI generation or manipulation.

## What it does

- **Text analysis** (`backend/route/textAnalyzer.js`): sends text to Groq (Llama) and Gemini.
- **Image analysis** (`backend/route/imageAnalysis.js`): sends an image to Groq.
- **Audio analysis** (`backend/route/audioAnalyze.js`): transcribes audio with Groq Whisper, then analyses the transcript.
- **Video analysis** (`backend/route/videoAnalyzer.js`): analyses uploaded video.
- **History** and **sign-up / sign-in / sign-out** (`backend/route/`), stored in MongoDB.
- The React frontend in `frontend/` has pages for each analysis type, history and sign-in.

There is also `backend/main.py`, a separate Flask service that runs a Hugging Face image deepfake model on an image URL.

## Setup

Create `backend/.env` with the keys the services read (`GROQ_API_KEY`, the Gemini key, and the MongoDB connection string). Do not commit that file.

```bash
# backend (Express)
cd backend
npm install
npm start

# frontend (Vite)
cd frontend
npm install
npm run dev
```

## Stack

Express, MongoDB (Mongoose), Groq SDK, Google Gemini, React, Vite, Python (Flask, Transformers) for the image service.
