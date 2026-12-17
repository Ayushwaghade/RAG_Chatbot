# RAG Chatbot

Full-stack Retrieval-Augmented Generation (RAG) chatbot for querying PDF documents using a Flask backend (`PyPDF2`, `SentenceTransformers`, `FAISS`, Google Gemini) and a React + Bootstrap frontend.

## Tech Stack

- **Backend (`backend/`):** Python, Flask, Flask-CORS, FAISS, SentenceTransformers, PyPDF2, Google Gemini (`google-generativeai`)
- **Frontend (`frontend/`):** React, Axios, Bootstrap

## Local Setup

### 1. Backend (`backend/`)

```bash
cd backend
pip install flask flask-cors pypdf2 faiss-cpu sentence-transformers numpy transformers google-generativeai
# Set GOOGLE_API_KEY in your environment
python app.py
```

### 2. Frontend (`frontend/`)

```bash
cd frontend
npm install
npm start
```