# Implementation Plan: AI-Powered Todo Chatbot

**Branch**: `001-ai-chatbot` | **Date**: 2026-02-03 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-ai-chatbot/spec.md`

## Summary

Transform Phase 2 todo web application into an AI-powered chatbot using OpenAI Agents SDK and MCP (Model Context Protocol). The system enables natural language task management through a conversational interface, with stateless server architecture and database-persisted conversation history.

## Technical Context

**Language/Version**: Python 3.13+ (Backend), TypeScript/Next.js 16+ (Frontend)
**Primary Dependencies**:
- Backend: FastAPI, SQLModel, openai-agents-sdk, mcp (Official MCP Python SDK), python-jose (JWT)
- Frontend: Next.js 16+, OpenAI ChatKit, better-auth
**Storage**: Neon Serverless PostgreSQL (extend Phase 2 schema)
**Testing**: pytest (Backend), Jest/React Testing Library (Frontend)
**Target Platform**: Web application (modern browsers)
**Project Type**: Web (frontend + backend monorepo)
**Performance Goals**: <5s task creation, <3s task listing, 50 concurrent sessions
**Constraints**: Stateless server, JWT auth required, user isolation enforced
**Scale/Scope**: Single-tenant per user, conversation history persistence

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Requirement | Status |
|-----------|-------------|--------|
| I. MCP-First | All AI-to-app via MCP tools | ✅ PASS - 5 MCP tools defined |
| II. Stateless Server | No in-memory state | ✅ PASS - DB persistence planned |
| III. OpenAI Agents SDK | Use official SDK | ✅ PASS - openai-agents-sdk in deps |
| IV. ChatKit UI | Use OpenAI ChatKit | ✅ PASS - ChatKit in frontend deps |
| V. DB Schema Extension | Add conversations/messages | ✅ PASS - New tables planned |
| VI. Auth Continuity | Maintain Better Auth | ✅ PASS - JWT validation included |

**Gate Result**: ✅ ALL PASS - Proceed to Phase 0

## Project Structure

### Documentation (this feature)

```text
specs/001-ai-chatbot/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output (OpenAPI specs)
└── tasks.md             # Phase 2 output (/sp.tasks)
```

### Source Code (repository root)

```text
backend/
├── main.py                 # FastAPI app entry (extend from Phase 2)
├── db.py                   # Database connection (from Phase 2)
├── models.py               # SQLModel models (extend with Conversation, Message)
├── requirements.txt        # Dependencies
├── .env                    # Environment variables
├── routes/
│   ├── __init__.py
│   ├── tasks.py            # Task CRUD (from Phase 2)
│   └── chat.py             # NEW: Chat endpoint with agent
├── mcp/
│   ├── __init__.py
│   ├── server.py           # NEW: MCP server setup
│   └── tools.py            # NEW: 5 MCP tool definitions
├── agent/
│   ├── __init__.py
│   └── todo_agent.py       # NEW: OpenAI agent configuration
└── middleware/
    └── auth.py             # JWT validation (extend from Phase 2)

frontend/
├── app/
│   ├── layout.tsx          # Root layout with auth
│   ├── page.tsx            # Landing/redirect
│   ├── chat/
│   │   └── page.tsx        # NEW: Chat interface
│   ├── auth/
│   │   ├── signin/page.tsx # From Phase 2
│   │   └── signup/page.tsx # From Phase 2
│   └── api/
│       └── auth/[...all]/route.ts  # Better Auth routes
├── components/
│   ├── ChatInterface.tsx   # NEW: ChatKit wrapper
│   ├── MessageList.tsx     # NEW: Message display
│   ├── MessageInput.tsx    # NEW: Input component
│   └── AuthGuard.tsx       # Protected route wrapper
├── lib/
│   ├── api.ts              # Backend API client (extend)
│   ├── auth.ts             # Better Auth config
│   └── auth-client.ts      # Auth client instance
├── package.json
└── .env.local
```

**Structure Decision**: Web application with frontend + backend in monorepo. Extends Phase 2 structure with new MCP, agent, and chat modules.

## Complexity Tracking

> No violations - complexity justified by hackathon requirements.

| Component | Justification |
|-----------|---------------|
| MCP Server | Required by hackathon spec - standardized AI-to-app protocol |
| OpenAI Agents SDK | Required by hackathon spec - AI agent backbone |
| Conversation persistence | Required for stateless server architecture |

---

## Phase 0: Research Artifacts

See [research.md](./research.md) for detailed findings.

### Key Decisions

| Area | Decision | Rationale |
|------|----------|-----------|
| MCP Integration | In-process MCP server | Simpler than separate process; agent calls tools directly |
| Agent Framework | OpenAI Agents SDK | Hackathon requirement; native tool calling support |
| Chat UI | OpenAI ChatKit | Hackathon requirement; handles streaming, message rendering |
| Conversation Storage | PostgreSQL tables | Consistent with Phase 2; enables queries |
| JWT Flow | Backend validates | Frontend sends token; backend extracts user_id |

---

## Phase 1: Design Artifacts

### Data Model

See [data-model.md](./data-model.md) for complete schema.

**New Entities**:

```
Conversation
├── id: UUID (PK)
├── user_id: str (FK → users, indexed)
├── title: str (auto-generated from first message)
├── created_at: datetime
└── updated_at: datetime

Message
├── id: int (PK)
├── conversation_id: UUID (FK → conversations, indexed)
├── role: str ("user" | "assistant")
├── content: str
├── tool_calls: JSON (nullable)
└── created_at: datetime
```

**Existing Entity (from Phase 2)**:

```
Task
├── id: int (PK)
├── user_id: str (indexed)
├── title: str
├── description: str
├── completed: bool
├── created_at: datetime
└── updated_at: datetime
```

### API Contracts

See [contracts/](./contracts/) for OpenAPI specifications.

**Endpoints**:

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/chat` | Send message to AI agent |
| GET | `/api/conversations` | List user's conversations |
| GET | `/api/conversations/{id}` | Get conversation with messages |
| DELETE | `/api/conversations/{id}` | Delete conversation |

**MCP Tools** (internal, not HTTP):

| Tool | Parameters | Returns |
|------|------------|---------|
| `add_task` | user_id, title, description? | {task_id, status, title} |
| `list_tasks` | user_id, status? | [{id, title, completed, ...}] |
| `complete_task` | user_id, task_id | {task_id, status, title} |
| `delete_task` | user_id, task_id | {task_id, status, title} |
| `update_task` | user_id, task_id, title?, description? | {task_id, status, title} |

### Quickstart

See [quickstart.md](./quickstart.md) for developer setup guide.

---

## Implementation Phases

### Phase 2.1: Backend Foundation
1. Copy Phase 2 backend code
2. Add new models (Conversation, Message)
3. Run database migrations
4. Add conversation routes

### Phase 2.2: MCP Server
1. Create MCP tool definitions
2. Implement tool handlers (wrap existing task CRUD)
3. Test tools with mock agent

### Phase 2.3: AI Agent Integration
1. Configure OpenAI Agents SDK
2. Create todo assistant agent with system prompt
3. Wire agent to MCP tools
4. Implement chat endpoint

### Phase 2.4: Frontend Chat UI
1. Copy Phase 2 frontend auth
2. Add ChatKit integration
3. Create chat page with message list
4. Connect to backend chat endpoint

### Phase 2.5: Integration & Testing
1. End-to-end flow testing
2. User isolation verification
3. Conversation persistence testing
4. Error handling verification

---

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| OpenAI API rate limits | Implement retry with exponential backoff |
| MCP tool failures | Return user-friendly error messages |
| JWT expiration mid-chat | Frontend refreshes token before expiry |
| Conversation data loss | All messages persisted before response |

---

## Next Steps

1. Run `/sp.tasks` to generate implementation task list
2. Execute tasks in order with `/sp.implement`
3. Verify against quality gates in constitution
