# Data Model: AI-Powered Todo Chatbot

**Feature**: 001-ai-chatbot
**Date**: 2026-02-03
**Database**: Neon Serverless PostgreSQL

## Entity Relationship Diagram

```
┌─────────────────┐       ┌─────────────────────┐       ┌─────────────────┐
│     users       │       │    conversations    │       │    messages     │
│ (Better Auth)   │       │                     │       │                 │
├─────────────────┤       ├─────────────────────┤       ├─────────────────┤
│ id (PK)         │──────▶│ id (PK, UUID)       │──────▶│ id (PK)         │
│ email           │   1:N │ user_id (FK)        │   1:N │ conversation_id │
│ name            │       │ title               │       │ role            │
│ ...             │       │ created_at          │       │ content         │
└─────────────────┘       │ updated_at          │       │ tool_calls      │
        │                 └─────────────────────┘       │ created_at      │
        │                                               └─────────────────┘
        │
        │         ┌─────────────────┐
        │     1:N │     tasks       │
        └────────▶│ (from Phase 2)  │
                  ├─────────────────┤
                  │ id (PK)         │
                  │ user_id (FK)    │
                  │ title           │
                  │ description     │
                  │ completed       │
                  │ created_at      │
                  │ updated_at      │
                  └─────────────────┘
```

## Entities

### 1. Conversation (NEW)

Represents a chat session between a user and the AI assistant.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK, default gen_random_uuid() | Unique conversation identifier |
| user_id | VARCHAR | FK → users.id, NOT NULL, INDEX | Owner of the conversation |
| title | VARCHAR(200) | NULLABLE | Auto-generated from first message |
| created_at | TIMESTAMP | DEFAULT NOW() | When conversation started |
| updated_at | TIMESTAMP | DEFAULT NOW() | Last activity timestamp |

**Validation Rules**:
- user_id must exist in users table
- title truncated to 200 chars if auto-generated

**State Transitions**: N/A (no status field)

**SQLModel Definition**:
```python
from uuid import uuid4
from datetime import datetime
from sqlmodel import SQLModel, Field

class Conversation(SQLModel, table=True):
    id: str = Field(default_factory=lambda: str(uuid4()), primary_key=True)
    user_id: str = Field(index=True, foreign_key="user.id")
    title: str | None = Field(default=None, max_length=200)
    created_at: datetime = Field(default_factory=datetime.utcnow)
    updated_at: datetime = Field(default_factory=datetime.utcnow)
```

---

### 2. Message (NEW)

Represents a single message in a conversation (user or assistant).

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | INTEGER | PK, AUTOINCREMENT | Unique message identifier |
| conversation_id | UUID | FK → conversations.id, NOT NULL, INDEX | Parent conversation |
| role | VARCHAR(20) | NOT NULL, CHECK IN ('user', 'assistant') | Message sender |
| content | TEXT | NOT NULL | Message text content |
| tool_calls | JSONB | NULLABLE | Array of tool invocations (assistant only) |
| created_at | TIMESTAMP | DEFAULT NOW() | When message was created |

**Validation Rules**:
- role must be exactly 'user' or 'assistant'
- content cannot be empty
- tool_calls only populated for assistant messages

**Tool Calls JSON Schema**:
```json
[
  {
    "tool": "add_task",
    "input": {"user_id": "...", "title": "Buy groceries"},
    "output": {"task_id": 1, "status": "created", "title": "Buy groceries"}
  }
]
```

**SQLModel Definition**:
```python
class Message(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    conversation_id: str = Field(index=True, foreign_key="conversation.id")
    role: str = Field(max_length=20)  # 'user' or 'assistant'
    content: str
    tool_calls: str | None = Field(default=None)  # JSON serialized
    created_at: datetime = Field(default_factory=datetime.utcnow)
```

---

### 3. Task (FROM PHASE 2)

Represents a todo item owned by a user.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | INTEGER | PK, AUTOINCREMENT | Unique task identifier |
| user_id | VARCHAR | NOT NULL, INDEX | Task owner |
| title | VARCHAR(200) | NOT NULL | Task title |
| description | VARCHAR(1000) | DEFAULT '' | Task description |
| completed | BOOLEAN | DEFAULT FALSE | Completion status |
| created_at | TIMESTAMP | DEFAULT NOW() | Creation timestamp |
| updated_at | TIMESTAMP | DEFAULT NOW() | Last update timestamp |

**State Transitions**:
```
pending (completed=false) ──complete──▶ completed (completed=true)
completed (completed=true) ──uncomplete──▶ pending (completed=false)
```

**SQLModel Definition** (existing):
```python
class Task(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    user_id: str = Field(index=True)
    title: str = Field(max_length=200)
    description: str = Field(default="", max_length=1000)
    completed: bool = Field(default=False)
    created_at: datetime = Field(default_factory=datetime.utcnow)
    updated_at: datetime = Field(default_factory=datetime.utcnow)
```

---

## Database Indexes

| Table | Index Name | Columns | Purpose |
|-------|------------|---------|---------|
| conversations | idx_conversations_user | user_id | Filter by user |
| messages | idx_messages_conversation | conversation_id | Filter by conversation |
| tasks | idx_tasks_user | user_id | Filter by user (Phase 2) |

---

## Migration SQL

```sql
-- Phase 3 Migration: Add conversation and message tables

-- Conversations table
CREATE TABLE IF NOT EXISTS conversation (
    id VARCHAR(36) PRIMARY KEY,
    user_id VARCHAR NOT NULL,
    title VARCHAR(200),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_conversations_user ON conversation(user_id);

-- Messages table
CREATE TABLE IF NOT EXISTS message (
    id SERIAL PRIMARY KEY,
    conversation_id VARCHAR(36) NOT NULL REFERENCES conversation(id) ON DELETE CASCADE,
    role VARCHAR(20) NOT NULL CHECK (role IN ('user', 'assistant')),
    content TEXT NOT NULL,
    tool_calls TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_messages_conversation ON message(conversation_id);
```

---

## Query Patterns

### 1. Get User's Conversations
```sql
SELECT id, title, created_at, updated_at
FROM conversation
WHERE user_id = :user_id
ORDER BY updated_at DESC;
```

### 2. Get Conversation with Messages
```sql
SELECT m.id, m.role, m.content, m.tool_calls, m.created_at
FROM message m
WHERE m.conversation_id = :conversation_id
ORDER BY m.created_at ASC;
```

### 3. Get User's Tasks (for MCP tools)
```sql
SELECT id, title, description, completed, created_at
FROM task
WHERE user_id = :user_id
AND (:status IS NULL OR completed = :completed)
ORDER BY created_at DESC;
```

### 4. Create Message
```sql
INSERT INTO message (conversation_id, role, content, tool_calls)
VALUES (:conversation_id, :role, :content, :tool_calls)
RETURNING id;

-- Also update conversation updated_at
UPDATE conversation SET updated_at = NOW() WHERE id = :conversation_id;
```
