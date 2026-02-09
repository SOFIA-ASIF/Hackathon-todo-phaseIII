# Phase 3: AI-Powered Todo Chatbot

## Overview

Phase 3 of the Evolution of Todo hackathon project. This phase transforms the Phase 2 full-stack web application into an AI-powered chatbot that manages todos through natural language.

## Live Demo

| Component | URL |
|-----------|-----|
| **Frontend** | [phase-3-ai-powered-todo-chatbot-1rxyx7b2w.vercel.app](https://phase-3-ai-powered-todo-chatbot-1rxyx7b2w.vercel.app) |
| **Backend API** | [phase-3-ai-powered-todo-chatbot.onrender.com](https://phase-3-ai-powered-todo-chatbot.onrender.com) |
| **API Docs** | [phase-3-ai-powered-todo-chatbot.onrender.com/docs](https://phase-3-ai-powered-todo-chatbot.onrender.com/docs) |
| **YouTube Demo** | [Watch Video Presentation](https://youtu.be/WaBkLzVXLAk) |

> **Note**: Backend is on Render free tier and may take ~30 seconds to wake up after inactivity.

## Features

- **Natural Language CRUD**: Add, view, complete, delete, and update tasks via conversation
- **MCP Server**: Model Context Protocol tools for AI-to-application interaction
- **Conversation Persistence**: Chat history stored in database, survives server restarts
- **Stateless Backend**: Horizontally scalable, no in-memory state
- **Authentication**: Better Auth JWT integration from Phase 2

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 16+, OpenAI ChatKit |
| Backend | Python FastAPI |
| AI Agent | OpenAI Agents SDK |
| MCP Server | Official MCP Python SDK |
| Database | Neon Serverless PostgreSQL |
| Auth | Better Auth (JWT) |

## Project Structure

```
phase-3-ai-powered-todo-chatbot/
├── .specify/               # Spec-Kit Plus configuration
├── specs/                  # Specifications
│   └── 001-ai-chatbot/     # Feature specification
│       ├── spec.md         # Requirements
│       ├── plan.md         # Architecture plan
│       ├── tasks.md        # Implementation tasks
│       ├── data-model.md   # Database schema
│       └── contracts/      # API contracts
├── frontend/               # Next.js application
│   ├── app/                # Pages (chat, signin)
│   ├── components/         # React components
│   └── lib/                # API client
├── backend/                # FastAPI server
│   ├── agent/              # OpenAI agent
│   ├── mcp/                # MCP tools
│   ├── middleware/         # JWT auth
│   ├── routes/             # API endpoints
│   ├── services/           # Business logic
│   └── models.py           # SQLModel models
├── history/                # PHRs and ADRs
├── CLAUDE.md               # Claude Code instructions
└── README.md
```

## API Endpoints

### Chat
- `POST /api/chat` - Send message to AI
- `GET /api/chat/conversations` - List conversations
- `GET /api/chat/conversations/{id}` - Get conversation
- `GET /api/chat/conversations/{id}/messages` - Get messages
- `DELETE /api/chat/conversations/{id}` - Delete conversation

### Tasks
- `GET /api/{user_id}/tasks` - List tasks
- `POST /api/{user_id}/tasks` - Create task
- `PUT /api/{user_id}/tasks/{id}` - Update task
- `DELETE /api/{user_id}/tasks/{id}` - Delete task
- `PATCH /api/{user_id}/tasks/{id}/complete` - Toggle completion

## MCP Tools

| Tool | Description |
|------|-------------|
| `add_task` | Create a new task |
| `list_tasks` | List user's tasks |
| `complete_task` | Mark task as done |
| `delete_task` | Remove a task |
| `update_task` | Modify task details |

## Getting Started

### Prerequisites

- Node.js 18+
- Python 3.13+
- Neon PostgreSQL database
- OpenAI API key

### Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
cp .env.example .env
# Edit .env with your credentials
uvicorn main:app --reload
```

### Frontend Setup

```bash
cd frontend
npm install
cp .env.example .env.local
# Edit .env.local with your credentials
npm run dev
```

## Example Conversations

```
User: "Add a task to buy groceries"
Bot: "I've added 'Buy groceries' to your todo list!"

User: "What's on my list?"
Bot: "You have 3 tasks:
      1. Buy groceries (pending)
      2. Call mom (pending)
      3. Review code (completed)"

User: "Mark task 1 as done"
Bot: "Done! 'Buy groceries' is now complete."
```

## Deployment

### Frontend (Vercel)
- Platform: [Vercel](https://vercel.com)
- Root Directory: `frontend`
- Framework: Next.js (auto-detected)

### Backend (Render)
- Platform: [Render](https://render.com)
- Root Directory: `backend`
- Build Command: `pip install -r requirements.txt`
- Start Command: `uvicorn main:app --host 0.0.0.0 --port $PORT`

### Environment Variables

**Frontend (Vercel):**
- `NEXT_PUBLIC_API_URL` - Backend API URL
- `BETTER_AUTH_SECRET` - Auth secret
- `DATABASE_URL` - Neon PostgreSQL connection

**Backend (Render):**
- `DATABASE_URL` - Neon PostgreSQL connection
- `BETTER_AUTH_SECRET` - Auth secret (same as frontend)
- `FRONTEND_URL` - Frontend URL for CORS
- `OPENAI_API_KEY` - OpenAI API key

## Spec-Driven Development

This project follows Spec-Driven Development (SDD) using Spec-Kit Plus:

1. `/sp.constitution` - Define principles
2. `/sp.specify` - Create specifications
3. `/sp.plan` - Generate architecture plan
4. `/sp.tasks` - Break into testable tasks
5. `/sp.implement` - Execute implementation

## License

Hackathon project for educational purposes.
