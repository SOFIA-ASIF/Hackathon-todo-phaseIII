# Research: AI-Powered Todo Chatbot

**Feature**: 001-ai-chatbot
**Date**: 2026-02-03
**Status**: Complete

## Research Tasks

### 1. OpenAI Agents SDK Integration Pattern

**Question**: How to integrate OpenAI Agents SDK with MCP tools for task management?

**Decision**: Use OpenAI Agents SDK with function calling to invoke MCP tools

**Rationale**:
- OpenAI Agents SDK provides native function/tool calling capability
- MCP tools can be registered as agent functions
- Agent handles natural language interpretation automatically
- Supports streaming responses for better UX

**Alternatives Considered**:
- LangChain: More complex, unnecessary abstraction for this use case
- Direct OpenAI API: Would require manual tool orchestration
- Custom NLU: Too complex, not required for hackathon

**Implementation Pattern**:
```python
from openai import OpenAI
from agents import Agent, Tool

# Define MCP tools as Agent functions
agent = Agent(
    model="gpt-4o",
    tools=[add_task_tool, list_tasks_tool, complete_task_tool, ...],
    system_prompt="You are a helpful todo assistant..."
)

# Agent automatically routes natural language to appropriate tool
response = agent.run(user_message, conversation_history)
```

---

### 2. MCP Server Architecture

**Question**: How to structure MCP server for the todo application?

**Decision**: In-process MCP server with tool definitions

**Rationale**:
- Simpler deployment (no separate MCP process)
- Direct database access from tools
- Lower latency (no IPC overhead)
- Easier debugging

**Alternatives Considered**:
- Separate MCP server process: More complex, unnecessary for single app
- HTTP-based MCP: Added network overhead
- gRPC MCP: Overkill for this scale

**Tool Structure**:
```python
# mcp/tools.py
from mcp import Tool

@Tool(name="add_task", description="Add a new task")
async def add_task(user_id: str, title: str, description: str = "") -> dict:
    # Create task in database
    task = Task(user_id=user_id, title=title, description=description)
    session.add(task)
    session.commit()
    return {"task_id": task.id, "status": "created", "title": task.title}
```

---

### 3. Conversation Persistence Strategy

**Question**: How to persist conversation history for stateless server?

**Decision**: Store in PostgreSQL with Conversation and Message tables

**Rationale**:
- Consistent with Phase 2 database (Neon PostgreSQL)
- Enables conversation listing and history retrieval
- Supports user isolation via foreign keys
- Survives server restarts

**Alternatives Considered**:
- Redis: Good for caching but not persistent by default
- File-based: Not suitable for multi-instance deployment
- In-memory: Violates stateless requirement

**Schema Design**:
```sql
-- conversations table
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id VARCHAR NOT NULL REFERENCES users(id),
    title VARCHAR(200),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- messages table
CREATE TABLE messages (
    id SERIAL PRIMARY KEY,
    conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    role VARCHAR(20) NOT NULL CHECK (role IN ('user', 'assistant')),
    content TEXT NOT NULL,
    tool_calls JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_conversations_user ON conversations(user_id);
CREATE INDEX idx_messages_conversation ON messages(conversation_id);
```

---

### 4. OpenAI ChatKit Integration

**Question**: How to integrate ChatKit with Next.js and custom backend?

**Decision**: Use ChatKit as UI component with custom API backend

**Rationale**:
- ChatKit provides polished chat UI out of the box
- Handles message rendering, input, streaming display
- Domain allowlist ensures security
- Works with custom backend via API

**Alternatives Considered**:
- Custom chat UI: More work, less polished
- Vercel AI SDK: Tied to Vercel infrastructure
- Other chat libraries: Less integration with OpenAI ecosystem

**Integration Pattern**:
```typescript
// Frontend: Use ChatKit component
import { Chat } from '@openai/chatkit';

function ChatPage() {
  const sendMessage = async (message: string) => {
    const response = await fetch('/api/chat', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({ message, conversation_id })
    });
    return response.json();
  };

  return <Chat onSend={sendMessage} messages={messages} />;
}
```

**Domain Allowlist**:
- Add production domain to OpenAI platform settings
- Required for ChatKit to work in production

---

### 5. JWT Authentication Flow

**Question**: How to authenticate chat requests with Better Auth JWT?

**Decision**: Frontend sends JWT; backend validates and extracts user_id

**Rationale**:
- Consistent with Phase 2 authentication pattern
- Stateless authentication (no session lookup)
- User isolation via user_id from token

**Alternatives Considered**:
- Session cookies: More state to manage
- API keys: Per-user keys complex to manage
- OAuth tokens: Overkill for this use case

**Implementation**:
```python
# Backend middleware
from jose import jwt

async def get_current_user(authorization: str = Header(...)):
    token = authorization.replace("Bearer ", "")
    payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
    user_id = payload.get("sub")
    if not user_id:
        raise HTTPException(status_code=401)
    return user_id

# Route usage
@router.post("/api/chat")
async def chat(request: ChatRequest, user_id: str = Depends(get_current_user)):
    # user_id is validated and available
    ...
```

---

### 6. Error Handling Strategy

**Question**: How to handle errors gracefully in chat context?

**Decision**: Wrap errors in user-friendly messages; log details server-side

**Rationale**:
- Users should see helpful messages, not stack traces
- Errors should not break conversation flow
- Debugging info available in logs

**Error Responses**:
| Error Type | User Message |
|------------|--------------|
| Task not found | "I couldn't find that task. Would you like to see your current tasks?" |
| Auth failed | "Please log in again to continue." |
| Rate limited | "I'm a bit busy right now. Please try again in a moment." |
| Unknown | "Something went wrong. Please try again." |

---

## Dependencies Verified

| Package | Version | Purpose |
|---------|---------|---------|
| openai | ^1.0.0 | OpenAI API client |
| openai-agents-sdk | ^0.1.0 | Agent framework |
| mcp | ^1.0.0 | MCP Python SDK |
| fastapi | ^0.100.0 | Web framework |
| sqlmodel | ^0.0.14 | ORM |
| python-jose | ^3.3.0 | JWT handling |
| @openai/chatkit | ^0.1.0 | Chat UI |
| better-auth | ^0.5.0 | Authentication |

---

## Conclusion

All research questions resolved. No blockers identified. Ready for Phase 1 design and implementation.
