# Nexa - Project Memory

## Project Name
**Nexa** - Open-source process automation platform for DevOps teams

## Repository
- Git Remote: `git@github.com-personal:rammanokar/Nexa.git`
- License: Apache 2.0

## Project Vision
AI-native platform for building internal tools, dashboards, business applications, and workflows.
Helps startups build process creation and workflow management with KISS philosophy.

## Tech Stack (Finalized)
- **Frontend**: React
- **Backend**: Golang (single binary, self-hosted)
- **Database**: MongoDB (with transactions)
- **Cache**: Redis
- **Task Queue**: Asynq (Redis-based)
- **Event Bus**: Redis Streams
- **Storage**: S3-compatible
- **Auth**: OIDC (Google, Okta, etc.)
- **Tracing**: OpenTelemetry

## Architecture Decisions
1. **Unified Workflow Engine** - Automations are 2-node workflows (no separate engine)
2. **Asynq** - Task queue with retries, DLQ, monitoring
3. **Redis Streams** - Persistent event bus with consumer groups
4. **MongoDB Transactions** - Atomic multi-document operations
5. **Optimistic Locking** - Version field on all mutable entities
6. **Security Context** - Permission scoping for workflow execution
7. **Dry Run Mode** - Test workflows without side effects

## Design Principles
- KISS philosophy - less moving components
- Event-driven architecture
- Clean architecture (Handlers → Services → Repositories → Domain)
- Single binary deployment
- Workflow designer like n8n
- Forms like Kissflow
- Jira-like interface with less complexity
- AI-centric with sidebar chatbot

## Design Documents
- `design/README.md` - Overview
- `design/01-requirements.md` - Requirements
- `design/02-hld.md` - High-level design
- `design/03-api-contracts.md` - API contracts
- `design/lld/01-project-structure.md` - Project structure
- `design/lld/02-auth-module.md` - Auth module
- `design/lld/03-process-ticket-module.md` - Process & ticket module
- `design/lld/04-form-module.md` - Form module
- `design/lld/05-workflow-engine.md` - Unified workflow engine
- `design/lld/06-scheduler.md` - Scheduler module
- `design/lld/07-ai-engine.md` - AI engine

## GitHub Setup
- Use `GH_TOKEN` from `.env` for GitHub API operations
- Create milestones, issues, and projects to track progress

## Git Commit Preferences
- Do NOT include `Co-Authored-By: Claude <noreply@anthropic.com>` in commits
- Do NOT include `🤖 Generated with [Claude Code]` footer
- Keep commit messages clean and professional
