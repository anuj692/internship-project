# PDF RAG Chatbot

A full-stack Retrieval-Augmented Generation (RAG) application that lets users upload PDF documents and ask natural-language questions answered from document content. The backend uses hybrid search (BM25 + FAISS) with LLM-powered query expansion and answer generation via Groq. The frontend is a React + Vite chat interface with session management.

## Overview

Users upload a PDF, the backend extracts and chunks the text, builds searchable indexes, and answers questions by retrieving relevant passages and generating grounded responses with an LLM. Each uploaded document gets its own session with independent chat history and source chunk visibility.

## Features

- PDF upload with automatic text extraction and chunking
- Hybrid retrieval: BM25 keyword search + FAISS semantic search
- LLM query expansion for improved recall
- Context-grounded answers via Groq (Llama 3.1 8B Instant)
- Multi-document sessions with per-session chat history
- Source chunk transparency in the UI
- Deployable split architecture (Netlify frontend + Render backend)

## Architecture

```
User
  ↓
React (Vite) — upload, chat, sessions
  ↓
FastAPI — REST API, CORS, session routing
  ↓
RAG Engine (rag_engine.py)
  ├── PyPDF2          → text extraction
  ├── RecursiveCharacterTextSplitter → chunking
  ├── BM25 + FAISS    → hybrid retrieval
  └── Groq LLM        → query expansion + answer generation
  ↓
In-memory sessions (RAM)
```

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| Frontend | React 19, Vite 8, lucide-react |
| Backend | FastAPI, Uvicorn / Gunicorn, Python 3.11 |
| RAG | LangChain, PyPDF2, FAISS, BM25, sentence-transformers |
| LLM | Groq API (Llama 3.1 8B Instant) |

## Folder Structure

```
chatbot1.0/
├── backend/
│   ├── main.py              # FastAPI app and API routes
│   ├── rag_engine.py        # RAG pipeline and session store
│   ├── requirements.txt     # Python dependencies
│   ├── runtime.txt          # Python version for Render
│   ├── render.yaml          # Render deployment config
│   ├── render_build.sh      # Build script (pip + frontend build)
│   └── .env.example         # Backend environment template
├── frontend/
│   ├── src/
│   │   ├── App.jsx          # Main UI (upload, chat, sessions)
│   │   ├── App.css          # Application styles
│   │   └── main.jsx         # React entry point
│   ├── vite.config.js       # Vite configuration
│   ├── package.json         # Frontend dependencies
│   └── .env.example         # Frontend environment template
├── Procfile                 # Gunicorn production start command
├── netlify.toml             # Netlify frontend deployment
├── PRODUCTION_DEPLOYMENT.md # Extended deployment notes
└── README.md
```

## Prerequisites

- Python 3.11+
- Node.js 18+
- Groq API key — get one at [console.groq.com](https://console.groq.com)

## Environment Variables

### Backend (`backend/.env`)

Copy `backend/.env.example` to `backend/.env` and fill in your values.

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `GROQ_API_KEY` | **Yes** | — | Groq API key for LLM inference |
| `CORS_ORIGINS` | No | Netlify + localhost origins | Comma-separated allowed origins |
| `PORT` | No | `8000` | Backend server port |
| `EMBEDDING_MODEL` | No | `sentence-transformers/all-MiniLM-L6-v2` | Embedding model for FAISS |
| `LLM_MODEL` | No | `llama-3.1-8b-instant` | Groq model name |
| `LLM_TEMPERATURE` | No | `0.1` | LLM temperature (0 = deterministic) |
| `CHUNK_SIZE` | No | `500` | Text chunk size in characters |
| `CHUNK_OVERLAP` | No | `100` | Overlap between chunks |
| `TOP_K_FINAL` | No | `5` | Number of chunks retrieved per query |

### Frontend

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `VITE_API_BASE_URL` | Yes (production) | `http://localhost:8000` | Backend API URL |

> **Note:** Set `VITE_API_BASE_URL` at build time for production. The app reads this variable in `frontend/src/App.jsx`.

## Setup Instructions

### 1. Backend

```bash
cd backend
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env   # Add your GROQ_API_KEY
python main.py
```

Backend runs at `http://localhost:8000`.

### 2. Frontend

```bash
cd frontend
npm install

# Windows (PowerShell)
$env:VITE_API_BASE_URL="http://localhost:8000"

# macOS / Linux
export VITE_API_BASE_URL=http://localhost:8000

npm run dev
```

Frontend runs at `http://localhost:5173`.

## Running the Project

| Service | URL |
|---------|-----|
| Frontend (dev) | `http://localhost:5173` |
| Backend API | `http://localhost:8000` |
| API docs (Swagger) | `http://localhost:8000/docs` |

### Quick test flow

1. Start backend and frontend.
2. Upload a PDF from the sidebar.
3. Wait for processing to complete (chunk count shown in toast).
4. Ask a question in the chat input.
5. View the answer, expanded query, and source chunks.

## API Documentation

| Method | Endpoint | Description | Request Body |
|--------|----------|-------------|--------------|
| `POST` | `/upload` | Upload PDF, create session | `multipart/form-data` — field `file` (PDF) |
| `POST` | `/ask` | Ask a question | `{"session_id": "...", "question": "..."}` |
| `GET` | `/sessions` | List active sessions | — |
| `DELETE` | `/session/{session_id}` | Delete a session | — |
| `GET` | `/history/{session_id}` | Get chat history | — |
| `GET` | `/` | Serve built frontend (if `frontend/dist` exists) | — |

### Example: Upload

```bash
curl -X POST http://localhost:8000/upload \
  -F "file=@document.pdf"
```

Response:

```json
{
  "session_id": "a1b2c3d4",
  "filename": "document.pdf",
  "total_chunks": 42,
  "total_pages": 10,
  "message": "PDF processed via LangChain + LangGraph! Created 42 chunks."
}
```

### Example: Ask

```bash
curl -X POST http://localhost:8000/ask \
  -H "Content-Type: application/json" \
  -d '{"session_id": "a1b2c3d4", "question": "What is the main topic?"}'
```

Response:

```json
{
  "answer": "...",
  "source_chunks": [{"text": "...", "score": "N/A", "source": "EnsembleRetriever", "chunk_index": 0}],
  "expanded_query": "alternative phrasing 1 | alternative phrasing 2",
  "session_id": "a1b2c3d4",
  "graph_metadata": {}
}
```

## Database Design

This project does **not** use a persistent database. All state is stored in an in-memory Python dictionary (`sessions` in `rag_engine.py`):

```
sessions[session_id] = {
  filename, chunks, retriever, chat_history,
  created_at, total_chunks, total_pages
}
```

| Property | Implication |
|----------|-------------|
| No persistence | Data is lost on server restart |
| Single-process | Use 1 Gunicorn worker; multiple workers split session state |
| No user isolation | Any client with a `session_id` can access that session |

For production persistence, consider PostgreSQL (metadata + history) and a vector store (Pinecone, pgvector, or Weaviate).

## Deployment Instructions

### Backend — Render

1. Connect your GitHub repository to Render.
2. Use `backend/render.yaml` or configure manually:
   - **Build command:** `bash render_build.sh`
   - **Start command:** `gunicorn -w 1 -k uvicorn.workers.UvicornWorker backend.main:app --timeout 300`
3. Set environment variables:
   - `GROQ_API_KEY` (required)
   - `CORS_ORIGINS` — include your Netlify frontend URL
4. Deploy.

### Frontend — Netlify

1. Base directory: `frontend`
2. Build command: `npm ci && npm run build`
3. Publish directory: `dist`
4. Set build environment variable:
   - `VITE_API_BASE_URL=https://your-render-backend.onrender.com`

See [PRODUCTION_DEPLOYMENT.md](PRODUCTION_DEPLOYMENT.md) for additional deployment notes.

## Screenshots

_Add screenshots here:_

- Welcome screen with feature cards
- PDF upload and processing
- Chat interface with answer and source chunks
- Session sidebar with multiple documents

## Challenges Faced

- **Chunk size tuning** — balancing retrieval precision vs. LLM context window limits
- **Hybrid retrieval** — combining BM25 and FAISS results without true rank fusion
- **Cold-start latency** — ML dependencies (embeddings, FAISS) load lazily on first request
- **In-memory sessions** — simple for demos but limits horizontal scaling and persistence
- **Free-tier hosting** — memory and timeout constraints on Render's free plan

## Future Enhancements

- [ ] Persistent storage (PostgreSQL + vector database)
- [ ] Authentication (Clerk dependency is present but not yet integrated)
- [ ] Rate limiting and health check endpoints
- [ ] Streaming LLM responses (SSE / WebSocket)
- [ ] OCR support for scanned PDFs
- [ ] True Reciprocal Rank Fusion for retrieval scoring
- [ ] Session TTL and automatic cleanup
- [ ] File size limits and upload validation

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `/ask` returns error | Verify `GROQ_API_KEY` is set in `backend/.env` |
| CORS errors in browser | Add your frontend URL to `CORS_ORIGINS` and restart backend |
| Frontend can't reach API | Confirm `VITE_API_BASE_URL` matches backend URL (default port `8000`) |
| "Session not found" | Session was deleted or server restarted (in-memory state lost) |
| Slow first request | Expected — embedding model loads on first upload/ask |

## License

MIT — or specify your preferred license.
