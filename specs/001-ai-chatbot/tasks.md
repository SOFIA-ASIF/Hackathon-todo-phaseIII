# Tasks: AI-Powered Todo Chatbot

**Input**: Design documents from `/specs/001-ai-chatbot/`
**Prerequisites**: plan.md ✅, spec.md ✅, research.md ✅, data-model.md ✅, contracts/ ✅

**Tests**: Not explicitly requested - implementation tasks only.

**Organization**: Tasks grouped by user story for independent implementation and testing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Backend**: `backend/` (Python FastAPI)
- **Frontend**: `frontend/` (Next.js TypeScript)

---

## Phase 1: Setup (Project Initialization)

**Purpose**: Copy Phase 2 code and initialize Phase 3 structure

- [x] T001 Copy Phase 2 backend code to `backend/` directory
- [x] T002 Copy Phase 2 frontend code to `frontend/` directory
- [x] T003 [P] Update `backend/requirements.txt` with new dependencies (openai, mcp, python-jose)
- [x] T004 [P] Update `frontend/package.json` with ChatKit dependency (@openai/chatkit)
- [x] T005 [P] Create `backend/.env.example` with OPENAI_API_KEY placeholder
- [x] T006 [P] Create `frontend/.env.example` with NEXT_PUBLIC_OPENAI_DOMAIN_KEY placeholder
- [x] T007 Install backend dependencies: `pip install -r requirements.txt`
- [x] T008 Install frontend dependencies: `npm install`

**Checkpoint**: Project structure ready, dependencies installed

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

### Database Schema

- [x] T009 Add Conversation model to `backend/models.py` per data-model.md
- [x] T010 Add Message model to `backend/models.py` per data-model.md
- [x] T011 Update `backend/db.py` to include new models in table creation
- [x] T012 Run database migration to create conversation and message tables

### MCP Server Infrastructure

- [x] T013 Create `backend/mcp/__init__.py` with module exports
- [x] T014 Create `backend/mcp/server.py` with MCP server setup
- [x] T015 Create `backend/mcp/tools.py` with 5 tool stubs (add_task, list_tasks, complete_task, delete_task, update_task)

### Agent Infrastructure

- [x] T016 Create `backend/agent/__init__.py` with module exports
- [x] T017 Create `backend/agent/todo_agent.py` with OpenAI agent configuration and system prompt

### Authentication Middleware

- [x] T018 Update `backend/middleware/auth.py` with JWT token extraction for chat endpoint
- [x] T019 Create get_current_user dependency that extracts user_id from JWT

### Chat Route Infrastructure

- [x] T020 Create `backend/routes/chat.py` with chat endpoint stub
- [x] T021 Register chat router in `backend/main.py`
- [x] T022 Add CORS configuration for frontend URL in `backend/main.py`

### Frontend Infrastructure

- [x] T023 Create `frontend/components/ChatInterface.tsx` component stub
- [x] T024 Create `frontend/components/MessageList.tsx` component stub
- [x] T025 Create `frontend/components/MessageInput.tsx` component stub
- [x] T026 Create `frontend/app/chat/page.tsx` with auth guard wrapper
- [x] T027 Update `frontend/lib/api.ts` with sendChatMessage function stub

**Checkpoint**: Foundation ready - user story implementation can begin

---

## Phase 3: User Story 7 - Authentication for Chat (Priority: P1) 🔒

**Goal**: Ensure users must log in before accessing chat; protect chat endpoints

**Independent Test**: Try to access /chat without login → redirected to signin

### Implementation for User Story 7

- [x] T028 [US7] Create `frontend/components/AuthGuard.tsx` that redirects unauthenticated users
- [x] T029 [US7] Wrap chat page with AuthGuard in `frontend/app/chat/page.tsx`
- [x] T030 [US7] Implement JWT validation in `backend/middleware/auth.py` for chat routes
- [x] T031 [US7] Add 401 response handling in `frontend/lib/api.ts` to redirect to login
- [x] T032 [US7] Test: Verify unauthenticated requests to `/api/chat` return 401

**Checkpoint**: Authentication enforced for chat - users must log in

---

## Phase 4: User Story 1 - Add Task via Natural Language (Priority: P1) 🎯 MVP

**Goal**: Users can add tasks by typing naturally ("Remind me to buy groceries")

**Independent Test**: Send "Add a task to call mom" → task created in database with correct title

### Implementation for User Story 1

- [x] T033 [US1] Implement `add_task` MCP tool in `backend/mcp/tools.py` that creates task in database
- [x] T034 [US1] Add add_task tool to agent configuration in `backend/agent/todo_agent.py`
- [x] T035 [US1] Update system prompt in `backend/agent/todo_agent.py` to handle task creation intents
- [x] T036 [US1] Implement chat endpoint logic in `backend/routes/chat.py` to invoke agent
- [x] T037 [US1] Store user message in database before agent call in `backend/routes/chat.py`
- [x] T038 [US1] Store assistant response in database after agent call in `backend/routes/chat.py`
- [x] T039 [US1] Implement sendChatMessage in `frontend/lib/api.ts` with JWT header
- [x] T040 [US1] Implement MessageInput component in `frontend/components/MessageInput.tsx`
- [x] T041 [US1] Implement MessageList component in `frontend/components/MessageList.tsx`
- [x] T042 [US1] Wire ChatInterface in `frontend/components/ChatInterface.tsx` to send messages and display responses
- [x] T043 [US1] Add loading indicator during AI processing in `frontend/components/ChatInterface.tsx`
- [x] T044 [US1] Test: Verify "Add a task to buy groceries" creates task and returns confirmation

**Checkpoint**: MVP complete - users can add tasks via natural language

---

## Phase 5: User Story 2 - View Tasks via Natural Language (Priority: P1)

**Goal**: Users can ask about their tasks ("What's on my list?")

**Independent Test**: Ask "Show my tasks" → response lists all user's tasks with status

### Implementation for User Story 2

- [x] T045 [US2] Implement `list_tasks` MCP tool in `backend/mcp/tools.py` with status filter
- [x] T046 [US2] Add list_tasks tool to agent configuration in `backend/agent/todo_agent.py`
- [x] T047 [US2] Update system prompt to handle task listing intents (pending, completed, all)
- [x] T048 [US2] Format task list response in agent to be human-readable
- [x] T049 [US2] Handle empty task list case with helpful response
- [x] T050 [US2] Test: Verify "What's pending?" returns only pending tasks

**Checkpoint**: Users can add AND view tasks via natural language

---

## Phase 6: User Story 3 - Complete Task via Natural Language (Priority: P1)

**Goal**: Users can mark tasks done ("Mark task 3 as done")

**Independent Test**: Say "Complete task 1" → task's completed status changes to true

### Implementation for User Story 3

- [x] T051 [US3] Implement `complete_task` MCP tool in `backend/mcp/tools.py`
- [x] T052 [US3] Add complete_task tool to agent configuration in `backend/agent/todo_agent.py`
- [x] T053 [US3] Update system prompt to handle completion intents
- [x] T054 [US3] Handle task not found error with helpful message
- [x] T055 [US3] Validate task ownership before completing in MCP tool
- [x] T056 [US3] Test: Verify "Mark task 3 as done" completes task and confirms

**Checkpoint**: Full P1 task lifecycle complete (add → view → complete)

---

## Phase 7: User Story 4 - Delete Task via Natural Language (Priority: P2)

**Goal**: Users can remove tasks ("Delete the groceries task")

**Independent Test**: Say "Remove task 2" → task deleted from database

### Implementation for User Story 4

- [x] T057 [US4] Implement `delete_task` MCP tool in `backend/mcp/tools.py`
- [x] T058 [US4] Add delete_task tool to agent configuration in `backend/agent/todo_agent.py`
- [x] T059 [US4] Update system prompt to handle deletion intents
- [x] T060 [US4] Handle task not found error with helpful message
- [x] T061 [US4] Validate task ownership before deleting in MCP tool
- [x] T062 [US4] Test: Verify "Delete task 2" removes task and confirms

**Checkpoint**: Users can add, view, complete, AND delete tasks

---

## Phase 8: User Story 5 - Update Task via Natural Language (Priority: P2)

**Goal**: Users can modify tasks ("Change task 1 to call mom tonight")

**Independent Test**: Say "Rename task 1 to 'Updated title'" → title changes in database

### Implementation for User Story 5

- [x] T063 [US5] Implement `update_task` MCP tool in `backend/mcp/tools.py`
- [x] T064 [US5] Add update_task tool to agent configuration in `backend/agent/todo_agent.py`
- [x] T065 [US5] Update system prompt to handle update intents (title, description)
- [x] T066 [US5] Handle task not found and no updates provided errors
- [x] T067 [US5] Validate task ownership before updating in MCP tool
- [x] T068 [US5] Test: Verify "Change task 1 to call mom tonight" updates title

**Checkpoint**: All 5 MCP tools functional (add, list, complete, delete, update)

---

## Phase 9: User Story 6 - Persistent Conversation History (Priority: P2)

**Goal**: Chat history persists across browser sessions

**Independent Test**: Have conversation, close browser, reopen → see previous messages

### Implementation for User Story 6

- [x] T069 [US6] Create conversation on first message in `backend/routes/chat.py`
- [x] T070 [US6] Implement GET `/api/conversations` endpoint in `backend/routes/chat.py`
- [x] T071 [US6] Implement GET `/api/conversations/{id}` endpoint in `backend/routes/chat.py`
- [x] T072 [US6] Implement DELETE `/api/conversations/{id}` endpoint in `backend/routes/chat.py`
- [x] T073 [US6] Add getConversations function to `frontend/lib/api.ts`
- [x] T074 [US6] Add getConversationMessages function to `frontend/lib/api.ts`
- [x] T075 [US6] Create conversation list sidebar in `frontend/components/ConversationList.tsx`
- [x] T076 [US6] Load conversation history on page load in `frontend/app/chat/page.tsx`
- [x] T077 [US6] Store conversation_id in state and send with messages
- [x] T078 [US6] Test: Verify conversation persists after page refresh

**Checkpoint**: Full conversation persistence working

---

## Phase 10: Polish & Cross-Cutting Concerns

**Purpose**: Error handling, edge cases, and final improvements

### Error Handling

- [x] T079 [P] Add error boundary in `frontend/components/ChatInterface.tsx`
- [x] T080 [P] Add user-friendly error messages for API failures in `frontend/lib/api.ts`
- [x] T081 [P] Add retry with exponential backoff for OpenAI API calls in `backend/agent/todo_agent.py`
- [x] T082 [P] Handle rate limiting with appropriate error message

### Edge Cases

- [x] T083 Add handling for gibberish/unrelated input in agent system prompt
- [x] T084 Add handling for ambiguous task references (multiple matches)
- [x] T085 Add message length validation (1000 char limit) in `backend/routes/chat.py`
- [x] T086 Handle empty task list gracefully in all MCP tools

### Final Verification

- [x] T087 Verify user isolation: User A cannot see User B's tasks or conversations
- [x] T088 Verify stateless server: Restart server, verify conversations persist
- [x] T089 Run quickstart.md validation steps
- [x] T090 Update README.md with Phase 3 setup instructions

---

## Dependencies & Execution Order

### Phase Dependencies

```
Phase 1 (Setup) → Phase 2 (Foundational) → [User Stories can run in parallel]
                                          ↓
                  ┌─────────────────────────────────────────────────────┐
                  │  Phase 3: US7 (Auth) ─── BLOCKS ALL OTHER STORIES   │
                  └─────────────────────────────────────────────────────┘
                                          ↓
     ┌────────────────┬────────────────┬────────────────┐
     ↓                ↓                ↓                ↓
  Phase 4         Phase 5         Phase 6         (can parallel)
   US1 (Add)      US2 (View)      US3 (Complete)
     ↓                ↓                ↓
     └────────────────┴────────────────┘
                      ↓
          ┌──────────────────────┐
          ↓                      ↓
       Phase 7               Phase 8
       US4 (Delete)          US5 (Update)
          ↓                      ↓
          └──────────────────────┘
                      ↓
                  Phase 9
                  US6 (History)
                      ↓
                  Phase 10
                  (Polish)
```

### User Story Dependencies

| Story | Depends On | Can Parallel With |
|-------|------------|-------------------|
| US7 (Auth) | Foundation | None (blocks all) |
| US1 (Add) | US7 | US2, US3 |
| US2 (View) | US7 | US1, US3 |
| US3 (Complete) | US7 | US1, US2 |
| US4 (Delete) | US1, US2, US3 | US5 |
| US5 (Update) | US1, US2, US3 | US4 |
| US6 (History) | All above | None |

### Within Each User Story

1. Backend MCP tool implementation
2. Agent configuration update
3. System prompt update
4. Frontend integration
5. Testing/verification

### Parallel Opportunities

```bash
# Phase 1 parallel tasks:
T003, T004, T005, T006 (different files)

# Phase 2 parallel tasks:
T013-T015 (MCP module), T016-T017 (Agent module), T023-T027 (Frontend components)

# US1-US3 can run in parallel after US7 completes
```

---

## Parallel Example: Foundation Phase

```bash
# Launch MCP infrastructure:
Task: "Create backend/mcp/__init__.py with module exports"
Task: "Create backend/mcp/server.py with MCP server setup"
Task: "Create backend/mcp/tools.py with 5 tool stubs"

# Launch Agent infrastructure (parallel):
Task: "Create backend/agent/__init__.py with module exports"
Task: "Create backend/agent/todo_agent.py with OpenAI agent configuration"

# Launch Frontend components (parallel):
Task: "Create frontend/components/ChatInterface.tsx stub"
Task: "Create frontend/components/MessageList.tsx stub"
Task: "Create frontend/components/MessageInput.tsx stub"
```

---

## Implementation Strategy

### MVP First (User Stories 1-3 + Auth)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational
3. Complete Phase 3: US7 (Auth) - CRITICAL
4. Complete Phase 4: US1 (Add Task)
5. **STOP and VALIDATE**: Test adding tasks via chat
6. Complete Phase 5: US2 (View Tasks)
7. Complete Phase 6: US3 (Complete Tasks)
8. **MVP COMPLETE**: Full task lifecycle working

### Incremental Delivery

| Milestone | User Stories | Capability |
|-----------|--------------|------------|
| MVP | US7 + US1 | Add tasks via chat |
| Core | + US2, US3 | Full CRUD minus delete/update |
| Complete | + US4, US5 | All 5 MCP tools |
| Polished | + US6 | Conversation persistence |

### Suggested Checkpoint Demos

1. **After Phase 4**: "Add a task to buy groceries" works
2. **After Phase 6**: Full add → view → complete cycle works
3. **After Phase 8**: All 5 operations work
4. **After Phase 9**: Conversation history persists

---

## Summary

| Metric | Count |
|--------|-------|
| Total Tasks | 90 |
| Setup Tasks | 8 |
| Foundational Tasks | 19 |
| User Story Tasks | 51 |
| Polish Tasks | 12 |
| Parallelizable Tasks | 23 |

| User Story | Task Count |
|------------|------------|
| US7 (Auth) | 5 |
| US1 (Add) | 12 |
| US2 (View) | 6 |
| US3 (Complete) | 6 |
| US4 (Delete) | 6 |
| US5 (Update) | 6 |
| US6 (History) | 10 |

**MVP Scope**: Phase 1 + Phase 2 + Phase 3 (US7) + Phase 4 (US1) = 44 tasks

**Notes**:
- [P] tasks can run in parallel within their phase
- [Story] labels map tasks to user stories for traceability
- Commit after each task or logical group
- Each user story checkpoint = independently testable increment
