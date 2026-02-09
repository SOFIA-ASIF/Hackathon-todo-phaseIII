# Quickstart: AI-Powered Todo Chatbot

**Feature**: 001-ai-chatbot
**Date**: 2026-02-03

## Prerequisites

- Python 3.13+
- Node.js 18+
- Neon PostgreSQL database (from Phase 2)
- OpenAI API key
- Phase 2 codebase (for copying auth and task code)

## 1. Project Setup

### Clone and Setup Structure

```bash
# Navigate to phase-3 directory
cd phase-3-ai-powered-todo-chatbot

# Directory structure should already exist:
# backend/
# frontend/
# specs/
```

### Copy Phase 2 Code

```bash
# Copy backend foundation
cp -r ../phase-2-web-todo/backend/* ./backend/

# Copy frontend foundation
cp -r ../phase-2-web-todo/frontend/* ./frontend/
```

## 2. Backend Setup

### Install Dependencies

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate (Windows PowerShell)
.\venv\Scripts\Activate.ps1

# Activate (Unix/Mac)
source venv/bin/activate

# Install dependencies
pip install fastapi uvicorn sqlmodel python-dotenv python-jose openai mcp
```

### Environment Variables

Create `backend/.env`:

```env
# Database (from Phase 2)
DATABASE_URL=postgresql://user:pass@host.neon.tech/neondb?sslmode=require

# Authentication
BETTER_AUTH_SECRET=your-secret-from-phase-2

# OpenAI
OPENAI_API_KEY=sk-your-openai-api-key

# Frontend URL
FRONTEND_URL=http://localhost:3000
```

### Run Database Migrations

```bash
# The new models (Conversation, Message) will be created on first run
# SQLModel handles table creation automatically
python -c "from db import create_db_and_tables; create_db_and_tables()"
```

### Start Backend

```bash
uvicorn main:app --reload --port 8000
```

Backend will be available at `http://localhost:8000`

## 3. Frontend Setup

### Install Dependencies

```bash
cd frontend
npm install
```

### Additional Dependencies for Phase 3

```bash
npm install @openai/chatkit
```

### Environment Variables

Create `frontend/.env.local`:

```env
# Backend API
NEXT_PUBLIC_API_URL=http://localhost:8000

# Better Auth
BETTER_AUTH_SECRET=your-secret-from-phase-2
BETTER_AUTH_URL=http://localhost:3000

# OpenAI ChatKit (for production)
NEXT_PUBLIC_OPENAI_DOMAIN_KEY=your-domain-key
```

### Start Frontend

```bash
npm run dev
```

Frontend will be available at `http://localhost:3000`

## 4. Verify Setup

### Health Check

```bash
# Backend health
curl http://localhost:8000/health
# Expected: {"status": "healthy"}
```

### Test Authentication

1. Open `http://localhost:3000`
2. Sign up or sign in
3. You should be redirected to the chat page

### Test Chat

1. Navigate to `/chat`
2. Type: "Add a task to test the chatbot"
3. Expected: AI confirms task creation
4. Type: "Show my tasks"
5. Expected: AI lists the task you just created

## 5. Development Workflow

### File Structure After Setup

```
backend/
├── main.py                 # FastAPI entry (extended)
├── db.py                   # Database connection
├── models.py               # SQLModel models (extended)
├── routes/
│   ├── tasks.py            # From Phase 2
│   └── chat.py             # NEW: Chat endpoint
├── mcp/
│   ├── server.py           # NEW: MCP server
│   └── tools.py            # NEW: 5 MCP tools
├── agent/
│   └── todo_agent.py       # NEW: AI agent config
└── requirements.txt

frontend/
├── app/
│   ├── chat/
│   │   └── page.tsx        # NEW: Chat page
│   └── ...
├── components/
│   ├── ChatInterface.tsx   # NEW: ChatKit wrapper
│   └── ...
└── lib/
    └── api.ts              # Extended with chat methods
```

### Key Implementation Files

| Priority | File | Description |
|----------|------|-------------|
| 1 | `backend/models.py` | Add Conversation, Message models |
| 2 | `backend/mcp/tools.py` | Implement 5 MCP tools |
| 3 | `backend/agent/todo_agent.py` | Configure OpenAI agent |
| 4 | `backend/routes/chat.py` | Chat endpoint |
| 5 | `frontend/app/chat/page.tsx` | Chat UI with ChatKit |
| 6 | `frontend/components/ChatInterface.tsx` | ChatKit wrapper |

## 6. Common Issues

### "OPENAI_API_KEY not set"
- Ensure `.env` file exists in backend directory
- Check the key starts with `sk-`

### "Cannot connect to database"
- Verify `DATABASE_URL` in `.env`
- Check Neon database is active
- Ensure `?sslmode=require` is in URL

### "401 Unauthorized" on chat
- Sign in first
- Check JWT token is being sent
- Verify `BETTER_AUTH_SECRET` matches Phase 2

### ChatKit not loading
- Add domain to OpenAI allowlist for production
- Check `NEXT_PUBLIC_OPENAI_DOMAIN_KEY` is set

## 7. Testing Commands

```bash
# Backend tests
cd backend
pytest

# Frontend tests
cd frontend
npm test

# End-to-end (manual)
# 1. Sign in
# 2. Send chat message
# 3. Verify task created
# 4. Verify conversation persisted
```

## 8. Deployment Notes

### Backend (Railway/Render)

- Set all environment variables
- Use `uvicorn main:app --host 0.0.0.0 --port $PORT`

### Frontend (Vercel)

- Set environment variables in Vercel dashboard
- Add production domain to OpenAI ChatKit allowlist
- Update `NEXT_PUBLIC_API_URL` to production backend URL

---

**Next Step**: Run `/sp.tasks` to generate detailed implementation tasks.
