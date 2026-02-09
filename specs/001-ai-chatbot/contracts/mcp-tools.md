# MCP Tools Contract

**Feature**: 001-ai-chatbot
**Protocol**: Model Context Protocol (MCP)
**Date**: 2026-02-03

## Overview

These tools are exposed via the MCP server and invoked by the OpenAI agent to manage tasks. They are NOT HTTP endpoints - they are internal functions called by the agent.

---

## Tool Definitions

### 1. add_task

**Purpose**: Create a new task for the user

**Parameters**:
| Name | Type | Required | Description |
|------|------|----------|-------------|
| user_id | string | Yes | Authenticated user ID |
| title | string | Yes | Task title (1-200 chars) |
| description | string | No | Task description (0-1000 chars) |

**Returns**:
```json
{
  "task_id": 5,
  "status": "created",
  "title": "Buy groceries"
}
```

**Error Cases**:
- Title empty → `{"error": "Title is required"}`
- Title too long → `{"error": "Title must be under 200 characters"}`

**Example Agent Usage**:
```
User: "Remind me to call mom"
Agent: Invokes add_task(user_id="u123", title="Call mom")
Agent Response: "I've added 'Call mom' to your todo list!"
```

---

### 2. list_tasks

**Purpose**: Retrieve user's tasks with optional status filter

**Parameters**:
| Name | Type | Required | Description |
|------|------|----------|-------------|
| user_id | string | Yes | Authenticated user ID |
| status | string | No | Filter: "all", "pending", "completed" (default: "all") |

**Returns**:
```json
[
  {
    "id": 1,
    "title": "Buy groceries",
    "description": "Milk, eggs, bread",
    "completed": false,
    "created_at": "2026-02-03T10:00:00Z"
  },
  {
    "id": 2,
    "title": "Call mom",
    "description": "",
    "completed": true,
    "created_at": "2026-02-03T09:00:00Z"
  }
]
```

**Returns (empty)**:
```json
[]
```

**Example Agent Usage**:
```
User: "What's on my list?"
Agent: Invokes list_tasks(user_id="u123", status="all")
Agent Response: "You have 2 tasks:
1. Buy groceries (pending)
2. Call mom (completed)"
```

---

### 3. complete_task

**Purpose**: Mark a task as complete

**Parameters**:
| Name | Type | Required | Description |
|------|------|----------|-------------|
| user_id | string | Yes | Authenticated user ID |
| task_id | integer | Yes | Task ID to complete |

**Returns**:
```json
{
  "task_id": 3,
  "status": "completed",
  "title": "Buy groceries"
}
```

**Error Cases**:
- Task not found → `{"error": "Task not found", "task_id": 99}`
- Task belongs to another user → `{"error": "Task not found", "task_id": 5}`
- Task already completed → `{"task_id": 3, "status": "already_completed", "title": "..."}`

**Example Agent Usage**:
```
User: "Mark task 3 as done"
Agent: Invokes complete_task(user_id="u123", task_id=3)
Agent Response: "Done! 'Buy groceries' is now complete."
```

---

### 4. delete_task

**Purpose**: Remove a task from the user's list

**Parameters**:
| Name | Type | Required | Description |
|------|------|----------|-------------|
| user_id | string | Yes | Authenticated user ID |
| task_id | integer | Yes | Task ID to delete |

**Returns**:
```json
{
  "task_id": 2,
  "status": "deleted",
  "title": "Old meeting"
}
```

**Error Cases**:
- Task not found → `{"error": "Task not found", "task_id": 99}`
- Task belongs to another user → `{"error": "Task not found", "task_id": 5}`

**Example Agent Usage**:
```
User: "Delete task 2"
Agent: Invokes delete_task(user_id="u123", task_id=2)
Agent Response: "I've removed 'Old meeting' from your list."
```

---

### 5. update_task

**Purpose**: Modify task title and/or description

**Parameters**:
| Name | Type | Required | Description |
|------|------|----------|-------------|
| user_id | string | Yes | Authenticated user ID |
| task_id | integer | Yes | Task ID to update |
| title | string | No | New title (if provided) |
| description | string | No | New description (if provided) |

**Returns**:
```json
{
  "task_id": 1,
  "status": "updated",
  "title": "Call mom tonight"
}
```

**Error Cases**:
- Task not found → `{"error": "Task not found", "task_id": 99}`
- No updates provided → `{"error": "No updates provided"}`
- Title too long → `{"error": "Title must be under 200 characters"}`

**Example Agent Usage**:
```
User: "Change task 1 to 'Call mom tonight'"
Agent: Invokes update_task(user_id="u123", task_id=1, title="Call mom tonight")
Agent Response: "Updated! Task 1 is now 'Call mom tonight'."
```

---

## MCP Tool Registration

```python
from mcp import Tool, Server

server = Server("todo-mcp")

@server.tool("add_task")
async def add_task(user_id: str, title: str, description: str = "") -> dict:
    """Add a new task to the user's todo list."""
    ...

@server.tool("list_tasks")
async def list_tasks(user_id: str, status: str = "all") -> list:
    """Get the user's tasks, optionally filtered by status."""
    ...

@server.tool("complete_task")
async def complete_task(user_id: str, task_id: int) -> dict:
    """Mark a task as complete."""
    ...

@server.tool("delete_task")
async def delete_task(user_id: str, task_id: int) -> dict:
    """Delete a task from the user's list."""
    ...

@server.tool("update_task")
async def update_task(user_id: str, task_id: int, title: str = None, description: str = None) -> dict:
    """Update a task's title or description."""
    ...
```

---

## Agent System Prompt

```
You are a helpful todo assistant. You help users manage their tasks through natural conversation.

Available actions:
- Add tasks: When users mention adding, creating, or remembering something
- List tasks: When users ask to see, show, or list their tasks
- Complete tasks: When users say done, finished, or completed
- Delete tasks: When users want to remove or delete tasks
- Update tasks: When users want to change or rename tasks

Always confirm actions with a friendly message. If you can't find a task, offer to show the current list.
```
