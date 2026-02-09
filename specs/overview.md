# Phase 3: AI-Powered Todo Chatbot - Overview

## Purpose

Transform the Phase 2 full-stack todo application into an AI-powered chatbot that manages todos through natural language conversations.

## Current Phase

**Phase III: AI-Powered Todo Chatbot** (200 points)

## Context

- **Phase 1:** Console app with in-memory storage ✅ Completed
- **Phase 2:** Full-stack web app with Neon DB + Better Auth ✅ Completed
- **Phase 3:** AI chatbot with MCP tools ← Current
- **Phase 4:** Local Kubernetes deployment (Minikube)
- **Phase 5:** Cloud deployment with Kafka/Dapr

## Features

| Feature | Description | Status |
|---------|-------------|--------|
| MCP Server | 5 tools for todo CRUD operations | Pending |
| OpenAI Agent | Natural language understanding | Pending |
| ChatKit UI | Conversational interface | Pending |
| Conversation Persistence | DB-stored chat history | Pending |
| Auth Integration | Better Auth JWT continuity | Pending |

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 16+ (App Router), OpenAI ChatKit |
| Backend | Python FastAPI |
| AI Agent | OpenAI Agents SDK |
| MCP Server | Official MCP Python SDK |
| ORM | SQLModel |
| Database | Neon Serverless PostgreSQL |
| Authentication | Better Auth (JWT) |

## Success Criteria

- [ ] Natural language CRUD operations working
- [ ] Conversation history persists across sessions
- [ ] User isolation enforced
- [ ] Deployed to Vercel (frontend) + cloud backend
- [ ] Demo video under 90 seconds
