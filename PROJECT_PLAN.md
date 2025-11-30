# Nexa - Project Plan

## Milestones Overview

| # | Milestone | Description | Est. Duration |
|---|-----------|-------------|---------------|
| 0 | Foundation | Project setup, CI/CD, base infrastructure | 2 weeks |
| 1 | Core Infrastructure | Database clients, HTTP server, middleware | 2 weeks |
| 2 | Auth & Users | OIDC, sessions, user management | 2 weeks |
| 3 | Projects & Processes | Project/process CRUD, stages | 2 weeks |
| 4 | Tickets | Ticket lifecycle, comments, activity | 3 weeks |
| 5 | Forms | Form builder, validation, submission | 2 weeks |
| 6 | Workflow Engine | Unified engine, nodes, execution | 4 weeks |
| 7 | Scheduler | Cron jobs, due date triggers | 1 week |
| 8 | AI Integration | Multi-provider AI, chat, tools | 2 weeks |
| 9 | Frontend Foundation | React setup, design system, auth | 3 weeks |
| 10 | Frontend Features | All UI components and views | 5 weeks |
| 11 | Polish & Launch | Docs, testing, release | 2 weeks |

---

## Phase 0: Foundation

### Issues

#### NEXA-001: Initialize Go module and project structure
**Labels:** `setup`, `priority:high`
**Description:**
- Initialize Go module `github.com/rammanokar/nexa`
- Create directory structure per LLD:
  ```
  cmd/nexa/main.go
  internal/config/
  internal/domain/
  internal/repository/
  internal/service/
  internal/handler/
  internal/middleware/
  pkg/errors/
  pkg/logger/
  pkg/utils/
  ```
- Add `.gitignore`, `LICENSE` (Apache 2.0)

#### NEXA-002: Setup configuration management
**Labels:** `setup`, `priority:high`
**Description:**
- Create `internal/config/config.go` with Config struct
- Support YAML config file loading
- Support environment variable overrides
- Create `config.example.yaml`

#### NEXA-003: Setup structured logging
**Labels:** `setup`, `priority:high`
**Description:**
- Integrate `go.uber.org/zap` for structured logging
- Create `pkg/logger/logger.go`
- Support log levels (debug, info, warn, error)
- JSON format for production, console for dev

#### NEXA-004: Create custom error types
**Labels:** `setup`, `priority:medium`
**Description:**
- Create `pkg/errors/errors.go`
- Define error types: `ErrNotFound`, `ErrUnauthorized`, `ErrForbidden`, `ErrValidation`, `ErrVersionConflict`
- Error wrapping with context

#### NEXA-005: Create utility packages
**Labels:** `setup`, `priority:medium`
**Description:**
- `pkg/utils/id.go` - ID generation (ULID or UUID)
- `pkg/utils/crypto.go` - Encryption helpers
- `pkg/utils/time.go` - Time utilities
- `pkg/utils/interpolate.go` - Template variable interpolation

#### NEXA-006: Setup Docker and docker-compose
**Labels:** `setup`, `devops`, `priority:high`
**Description:**
- Create `Dockerfile` (multi-stage build)
- Create `docker-compose.yaml` with:
  - MongoDB
  - Redis
  - MinIO (S3)
  - Nexa app
- Create `docker-compose.dev.yaml` for hot reload

#### NEXA-007: Setup GitHub Actions CI
**Labels:** `setup`, `devops`, `priority:high`
**Description:**
- `.github/workflows/ci.yaml`:
  - Run on push to main and PRs
  - Go build and test
  - Lint with golangci-lint
  - Security scan with gosec
- `.github/workflows/release.yaml`:
  - Build binaries for linux/mac/windows
  - Create GitHub release

#### NEXA-008: Create Makefile
**Labels:** `setup`, `priority:medium`
**Description:**
- Targets: `build`, `test`, `lint`, `run`, `docker-build`, `docker-up`, `migrate`

---

## Phase 1: Core Infrastructure

### Issues

#### NEXA-009: Implement MongoDB client with transaction support
**Labels:** `backend`, `database`, `priority:high`
**Description:**
- Create `internal/repository/mongo/client.go`
- Connection pooling and retry logic
- Transaction helper: `WithTransaction(ctx, fn)`
- Health check method
- Index creation utilities

#### NEXA-010: Implement Redis client
**Labels:** `backend`, `cache`, `priority:high`
**Description:**
- Create `internal/repository/redis/client.go`
- Connection with retry logic
- Health check method
- Cache utilities (get, set, delete with TTL)

#### NEXA-011: Setup HTTP server with Chi router
**Labels:** `backend`, `api`, `priority:high`
**Description:**
- Create `internal/server/server.go`
- Chi router setup
- Graceful shutdown
- CORS configuration
- Request ID middleware

#### NEXA-012: Implement common middleware
**Labels:** `backend`, `api`, `priority:high`
**Description:**
- `internal/middleware/logging.go` - Request/response logging
- `internal/middleware/recovery.go` - Panic recovery
- `internal/middleware/ratelimit.go` - Rate limiting (Redis-based)
- `internal/middleware/cors.go` - CORS handling

#### NEXA-013: Create health check endpoints
**Labels:** `backend`, `api`, `priority:medium`
**Description:**
- `GET /health` - Basic health
- `GET /health/ready` - Readiness (DB + Redis connected)
- `GET /health/live` - Liveness probe

#### NEXA-014: Setup OpenTelemetry tracing
**Labels:** `backend`, `observability`, `priority:medium`
**Description:**
- Create `internal/pkg/otel/` package
- OTLP exporter configuration
- Trace context propagation helpers
- Middleware for HTTP tracing

---

## Phase 2: Auth & Users

### Issues

#### NEXA-015: Implement OIDC authentication
**Labels:** `backend`, `auth`, `priority:high`
**Description:**
- Create `internal/service/auth/oidc.go`
- Support Google, Okta, Auth0, Keycloak
- OIDC discovery and validation
- Token exchange flow

#### NEXA-016: Implement session management
**Labels:** `backend`, `auth`, `priority:high`
**Description:**
- Create `internal/service/auth/session.go`
- Redis-based session storage
- Session creation, validation, refresh, logout
- Secure cookie handling

#### NEXA-017: Create User domain model and repository
**Labels:** `backend`, `auth`, `priority:high`
**Description:**
- `internal/domain/user.go` - User struct
- `internal/repository/mongo/user.go` - CRUD operations
- User roles: admin, member
- Profile fields: name, email, avatar

#### NEXA-018: Implement auth middleware
**Labels:** `backend`, `auth`, `priority:high`
**Description:**
- `internal/middleware/auth.go`
- Session validation
- Inject user into context
- Handle unauthorized responses

#### NEXA-019: Create auth API endpoints
**Labels:** `backend`, `auth`, `api`, `priority:high`
**Description:**
- `GET /auth/login` - Redirect to OIDC
- `GET /auth/callback` - Handle OIDC callback
- `POST /auth/logout` - Clear session
- `GET /auth/me` - Get current user

---

## Phase 3: Projects & Processes

### Issues

#### NEXA-020: Create Project domain model
**Labels:** `backend`, `domain`, `priority:high`
**Description:**
- `internal/domain/project.go`
- Fields: ID, Name, Key, Description, Icon, Color, Version
- ProjectMember: UserID, Role, JoinedAt
- ProjectRole enum: admin, member, viewer

#### NEXA-021: Implement Project repository
**Labels:** `backend`, `repository`, `priority:high`
**Description:**
- `internal/repository/mongo/project.go`
- CRUD with optimistic locking
- Member management methods
- Indexes on key and members

#### NEXA-022: Implement Project service
**Labels:** `backend`, `service`, `priority:high`
**Description:**
- `internal/service/project/service.go`
- Business logic for project management
- Member invitation and role management
- Validation rules

#### NEXA-023: Create Project API endpoints
**Labels:** `backend`, `api`, `priority:high`
**Description:**
- `POST /projects` - Create project
- `GET /projects` - List user's projects
- `GET /projects/:id` - Get project
- `PATCH /projects/:id` - Update (with version)
- `DELETE /projects/:id` - Delete
- `GET/POST/DELETE /projects/:id/members` - Manage members

#### NEXA-024: Create Process domain model
**Labels:** `backend`, `domain`, `priority:high`
**Description:**
- `internal/domain/process.go`
- Fields: ID, ProjectID, Name, Prefix, Stages, FormID, Settings, Version
- Stage struct: ID, Name, Color, Order, IsInitial, IsTerminal, WorkflowID
- ProcessSettings: AllowEditAfterSubmit, RequireAssignee, SLAHours

#### NEXA-025: Implement Process repository
**Labels:** `backend`, `repository`, `priority:high`
**Description:**
- `internal/repository/mongo/process.go`
- CRUD with optimistic locking
- Counter increment for ticket numbers
- Find by project

#### NEXA-026: Implement Process service
**Labels:** `backend`, `service`, `priority:high`
**Description:**
- `internal/service/process/service.go`
- Process CRUD with validation
- Stage management (add, update, remove, reorder)
- Publish/draft status management

#### NEXA-027: Create Process API endpoints
**Labels:** `backend`, `api`, `priority:high`
**Description:**
- `POST /projects/:pid/processes` - Create
- `GET /projects/:pid/processes` - List
- `GET /processes/:id` - Get
- `PATCH /processes/:id` - Update
- `POST /processes/:id/publish` - Publish
- `POST/PATCH/DELETE /processes/:id/stages` - Manage stages

#### NEXA-028: Implement project context middleware
**Labels:** `backend`, `middleware`, `priority:medium`
**Description:**
- `internal/middleware/project.go`
- Extract project from URL
- Verify user membership
- Inject project into context

---

## Phase 4: Tickets

### Issues

#### NEXA-029: Create Ticket domain model
**Labels:** `backend`, `domain`, `priority:high`
**Description:**
- `internal/domain/ticket.go`
- Fields: ID, Key, Number, Title, StageID, Priority, Data, AssigneeID, Watchers, DueDate, Version
- Priority enum: low, medium, high, critical

#### NEXA-030: Create Comment and Activity models
**Labels:** `backend`, `domain`, `priority:high`
**Description:**
- `internal/domain/comment.go` - Threaded comments
- `internal/domain/activity.go` - Activity log
- ActivityAction enum: created, updated, stage_changed, assigned, commented

#### NEXA-031: Implement Ticket repository
**Labels:** `backend`, `repository`, `priority:high`
**Description:**
- `internal/repository/mongo/ticket.go`
- CRUD with optimistic locking
- FindByKey, FindByProcess
- Aggregation for kanban view

#### NEXA-032: Implement schema-first validation
**Labels:** `backend`, `service`, `priority:high`
**Description:**
- `internal/service/ticket/validator.go`
- Validate ticket.Data against Form schema
- Field type validation
- Required field checks
- Custom validation rules

#### NEXA-033: Implement Ticket service
**Labels:** `backend`, `service`, `priority:high`
**Description:**
- `internal/service/ticket/service.go`
- Create with transaction (increment counter + insert + activity)
- Update with optimistic locking
- ChangeStage with transaction
- Assign, AddWatcher, RemoveWatcher

#### NEXA-034: Implement Comment service
**Labels:** `backend`, `service`, `priority:medium`
**Description:**
- `internal/service/ticket/comment.go`
- Add, update, delete comments
- Threaded replies
- Activity logging for comments

#### NEXA-035: Create Ticket API endpoints
**Labels:** `backend`, `api`, `priority:high`
**Description:**
- `POST /processes/:pid/tickets` - Create
- `GET /processes/:pid/tickets` - List with filters
- `GET /processes/:pid/tickets/kanban` - Kanban view
- `GET /tickets/:id` - Get by ID
- `GET /tickets/key/:key` - Get by key
- `PATCH /tickets/:id` - Update
- `POST /tickets/:id/stage` - Change stage
- `POST /tickets/:id/assign` - Assign

#### NEXA-036: Create Comments API endpoints
**Labels:** `backend`, `api`, `priority:medium`
**Description:**
- `GET /tickets/:id/comments` - List
- `POST /tickets/:id/comments` - Add
- `PATCH /comments/:id` - Update
- `DELETE /comments/:id` - Delete

#### NEXA-037: Create Activity API endpoint
**Labels:** `backend`, `api`, `priority:medium`
**Description:**
- `GET /tickets/:id/activity` - Get activity feed

#### NEXA-038: Implement Redis Streams event bus
**Labels:** `backend`, `events`, `priority:high`
**Description:**
- `internal/service/eventbus/streams.go`
- Publish events to Redis Stream
- Consumer group setup
- Event acknowledgment
- Pending message recovery

#### NEXA-039: Publish ticket events
**Labels:** `backend`, `events`, `priority:high`
**Description:**
- Emit events from ticket service:
  - ticket.created
  - ticket.updated
  - ticket.stage_changed
  - ticket.assigned
  - ticket.deleted
- Include trace context in events

---

## Phase 5: Forms

### Issues

#### NEXA-040: Create Form domain model
**Labels:** `backend`, `domain`, `priority:high`
**Description:**
- `internal/domain/form.go`
- Fields: ID, ProjectID, ProcessID, Name, Fields, Logic, Settings, Version
- Field struct with all field types
- FieldValidation rules
- LogicRule for conditional visibility

#### NEXA-041: Implement Form repository
**Labels:** `backend`, `repository`, `priority:high`
**Description:**
- `internal/repository/mongo/form.go`
- CRUD with optimistic locking
- Find by process

#### NEXA-042: Implement field validation logic
**Labels:** `backend`, `service`, `priority:high`
**Description:**
- `internal/service/form/validator.go`
- Validate all field types
- Pattern matching, min/max, required
- Email, URL, phone validation

#### NEXA-043: Implement conditional logic evaluator
**Labels:** `backend`, `service`, `priority:medium`
**Description:**
- `internal/service/form/logic.go`
- Evaluate show/hide conditions
- Field dependency resolution
- Expression parser

#### NEXA-044: Implement Form service
**Labels:** `backend`, `service`, `priority:high`
**Description:**
- `internal/service/form/service.go`
- Form CRUD
- Field management
- Publish/draft status
- Form submission → Ticket creation

#### NEXA-045: Create Form API endpoints
**Labels:** `backend`, `api`, `priority:high`
**Description:**
- `POST /projects/:pid/forms` - Create
- `GET /projects/:pid/forms` - List
- `GET /forms/:id` - Get
- `GET /forms/:id/render` - Get with evaluated logic
- `PATCH /forms/:id` - Update
- `POST /forms/:id/publish` - Publish
- `POST /forms/:id/submit` - Submit form data

---

## Phase 6: Workflow Engine

### Issues

#### NEXA-046: Create Workflow domain model
**Labels:** `backend`, `workflow`, `domain`, `priority:high`
**Description:**
- `internal/domain/workflow.go`
- WorkflowType: visual, automation
- WorkflowTrigger with TriggerType enum
- Node and Edge structs
- WorkflowExecution with SecurityContext and DryRun

#### NEXA-047: Implement Workflow repository
**Labels:** `backend`, `workflow`, `repository`, `priority:high`
**Description:**
- `internal/repository/mongo/workflow.go`
- CRUD for Workflow
- Find by trigger type
- Find by process

#### NEXA-048: Implement Execution repository
**Labels:** `backend`, `workflow`, `repository`, `priority:high`
**Description:**
- `internal/repository/mongo/execution.go`
- Create, update execution
- Update node status
- Find pending/running executions

#### NEXA-049: Create Node registry and interface
**Labels:** `backend`, `workflow`, `priority:high`
**Description:**
- `internal/service/workflow/nodes/registry.go`
- NodeExecutor interface
- Node registration and lookup
- BaseExecutor with permission checks

#### NEXA-050: Implement control nodes
**Labels:** `backend`, `workflow`, `nodes`, `priority:high`
**Description:**
- `nodes/start.go` - Start node
- `nodes/end.go` - End node
- `nodes/condition.go` - Conditional branching
- `nodes/delay.go` - Delay/wait node
- `nodes/parallel.go` - Parallel execution
- `nodes/join.go` - Join parallel branches

#### NEXA-051: Implement action nodes
**Labels:** `backend`, `workflow`, `nodes`, `priority:high`
**Description:**
- `nodes/http.go` - HTTP request
- `nodes/email.go` - Send email
- `nodes/slack.go` - Send Slack message
- `nodes/update_ticket.go` - Update ticket fields
- `nodes/change_stage.go` - Move ticket to stage
- `nodes/assign_user.go` - Assign ticket

#### NEXA-052: Implement human task nodes
**Labels:** `backend`, `workflow`, `nodes`, `priority:high`
**Description:**
- `nodes/approval.go` - Approval task
- `nodes/task.go` - Generic human task
- Create PendingTask records
- Handle task completion callbacks

#### NEXA-053: Setup Asynq task queue
**Labels:** `backend`, `workflow`, `priority:high`
**Description:**
- `internal/asynq/server.go` - Server setup
- `internal/asynq/client.go` - Client setup
- Queue configuration (critical, default, low)
- Retry and dead letter queue

#### NEXA-054: Implement workflow task handlers
**Labels:** `backend`, `workflow`, `priority:high`
**Description:**
- `internal/service/workflow/tasks.go`
- TaskTypeExecuteNode handler
- TaskTypeTriggerWorkflow handler
- Trace context propagation in payloads

#### NEXA-055: Implement workflow execution engine
**Labels:** `backend`, `workflow`, `priority:high`
**Description:**
- `internal/service/workflow/engine.go`
- Start execution
- Execute node with context
- Handle node transitions
- Track execution state

#### NEXA-056: Implement trigger evaluator
**Labels:** `backend`, `workflow`, `priority:high`
**Description:**
- `internal/service/workflow/trigger.go`
- Listen to Redis Streams events
- Match events to workflow triggers
- Evaluate trigger conditions
- Enqueue workflow execution

#### NEXA-057: Implement dry-run mode
**Labels:** `backend`, `workflow`, `priority:medium`
**Description:**
- Check DryRun flag in all side-effect nodes
- Return "would do" output instead of executing
- Full execution path without side effects

#### NEXA-058: Implement security context checks
**Labels:** `backend`, `workflow`, `security`, `priority:high`
**Description:**
- Scope-based permission checking
- User-initiated vs system-initiated contexts
- Service account for scheduled workflows

#### NEXA-059: Create Workflow API endpoints
**Labels:** `backend`, `workflow`, `api`, `priority:high`
**Description:**
- `POST /projects/:pid/workflows` - Create
- `GET /projects/:pid/workflows` - List
- `GET /workflows/:id` - Get
- `PATCH /workflows/:id` - Update
- `POST /workflows/:id/publish` - Publish
- `POST /workflows/:id/execute` - Manual trigger
- `POST /workflows/:id/test` - Dry run

#### NEXA-060: Create Execution API endpoints
**Labels:** `backend`, `workflow`, `api`, `priority:high`
**Description:**
- `GET /workflows/:id/executions` - List
- `GET /workflows/executions/:id` - Get details
- `POST /workflows/executions/:id/cancel` - Cancel
- `POST /workflows/executions/:id/retry` - Retry failed

#### NEXA-061: Implement Automation helper
**Labels:** `backend`, `workflow`, `priority:medium`
**Description:**
- `internal/service/workflow/automation.go`
- Create 2-node workflows from simple trigger+action
- Simplified automation API

#### NEXA-062: Create Automation API endpoints
**Labels:** `backend`, `api`, `priority:medium`
**Description:**
- `POST /projects/:pid/automations` - Create (simple API)
- `GET /projects/:pid/automations` - List
- `GET /automations/:id` - Get
- `PATCH /automations/:id` - Update
- `POST /automations/:id/enable` - Enable
- `POST /automations/:id/disable` - Disable
- `POST /automations/:id/test` - Test with ticket

---

## Phase 7: Scheduler

### Issues

#### NEXA-063: Create Schedule domain model
**Labels:** `backend`, `scheduler`, `priority:high`
**Description:**
- `internal/domain/schedule.go`
- Fields: ID, WorkflowID, Name, Cron, Timezone, Enabled
- NextRun, LastRun, LastStatus

#### NEXA-064: Implement Schedule repository
**Labels:** `backend`, `scheduler`, `repository`, `priority:high`
**Description:**
- `internal/repository/mongo/schedule.go`
- CRUD operations
- Find enabled schedules
- Update run status

#### NEXA-065: Implement Scheduler service
**Labels:** `backend`, `scheduler`, `priority:high`
**Description:**
- `internal/service/scheduler/service.go`
- Asynq scheduler integration
- Register/unregister scheduled tasks
- Handle due date triggers

#### NEXA-066: Create Scheduler API endpoints
**Labels:** `backend`, `scheduler`, `api`, `priority:high`
**Description:**
- `POST /projects/:pid/schedules` - Create
- `GET /projects/:pid/schedules` - List
- `GET /schedules/:id` - Get
- `PATCH /schedules/:id` - Update
- `DELETE /schedules/:id` - Delete
- `POST /schedules/:id/trigger` - Manual trigger
- `GET /schedules/:id/history` - Run history

---

## Phase 8: AI Integration

### Issues

#### NEXA-067: Create AI provider interface
**Labels:** `backend`, `ai`, `priority:high`
**Description:**
- `internal/service/ai/provider.go`
- Provider interface with Chat, ChatStream methods
- Message, Role, Tool types
- Usage tracking

#### NEXA-068: Implement OpenAI provider
**Labels:** `backend`, `ai`, `priority:high`
**Description:**
- `internal/service/ai/openai.go`
- Chat completion API
- Streaming support
- Function calling
- Model selection (gpt-4o, gpt-4o-mini)

#### NEXA-069: Implement Anthropic provider
**Labels:** `backend`, `ai`, `priority:high`
**Description:**
- `internal/service/ai/anthropic.go`
- Messages API
- Streaming support
- Tool use
- Model selection (claude-3-5-sonnet, etc.)

#### NEXA-070: Implement AI service
**Labels:** `backend`, `ai`, `priority:high`
**Description:**
- `internal/service/ai/service.go`
- Provider selection and fallback
- Conversation management
- Context building from tickets/processes

#### NEXA-071: Implement AI tools
**Labels:** `backend`, `ai`, `priority:high`
**Description:**
- `internal/service/ai/tools.go`
- search_tickets tool
- get_ticket_details tool
- create_ticket tool
- update_ticket tool
- get_process_info tool

#### NEXA-072: Create AI API endpoints
**Labels:** `backend`, `ai`, `api`, `priority:high`
**Description:**
- `POST /ai/chat` - Chat completion
- `POST /ai/chat/stream` - Streaming chat
- `GET /ai/conversations` - List
- `POST /ai/conversations` - Create
- `GET /ai/conversations/:id` - Get
- `GET /ai/providers` - List configured providers

#### NEXA-073: Implement AI workflow node
**Labels:** `backend`, `ai`, `workflow`, `priority:medium`
**Description:**
- `nodes/ai.go` - AI text generation
- `nodes/ai_route.go` - AI-based routing
- `nodes/ai_classify.go` - AI classification

---

## Phase 9: Frontend Foundation

### Issues

#### NEXA-074: Initialize React project
**Labels:** `frontend`, `setup`, `priority:high`
**Description:**
- Create React app with Vite
- TypeScript configuration
- ESLint and Prettier setup
- Directory structure

#### NEXA-075: Setup design system
**Labels:** `frontend`, `design`, `priority:high`
**Description:**
- Choose and configure UI library (Shadcn/Radix)
- Theme configuration (light/dark)
- Color palette, typography, spacing
- Base component styles

#### NEXA-076: Create base components
**Labels:** `frontend`, `components`, `priority:high`
**Description:**
- Button, Input, Select, Checkbox
- Card, Modal, Drawer
- Table, Pagination
- Toast, Alert, Badge
- Avatar, Dropdown

#### NEXA-077: Setup routing and layouts
**Labels:** `frontend`, `routing`, `priority:high`
**Description:**
- React Router setup
- Auth layout (login page)
- App layout (sidebar, header)
- Nested routing for projects

#### NEXA-078: Implement auth flow UI
**Labels:** `frontend`, `auth`, `priority:high`
**Description:**
- Login page with OIDC redirect
- Callback handling
- Auth context/store
- Protected route wrapper
- Logout functionality

#### NEXA-079: Setup API client
**Labels:** `frontend`, `api`, `priority:high`
**Description:**
- Axios/Fetch client setup
- Request/response interceptors
- Error handling
- Auth token management
- Type-safe API hooks

---

## Phase 10: Frontend Features

### Issues

#### NEXA-080: Implement dashboard
**Labels:** `frontend`, `feature`, `priority:high`
**Description:**
- Project list view
- Quick stats
- Recent activity
- Quick actions

#### NEXA-081: Implement project management UI
**Labels:** `frontend`, `feature`, `priority:high`
**Description:**
- Project list page
- Create/edit project modal
- Project settings page
- Member management UI

#### NEXA-082: Implement process management UI
**Labels:** `frontend`, `feature`, `priority:high`
**Description:**
- Process list within project
- Create/edit process
- Stage management (drag-drop reorder)
- Process settings

#### NEXA-083: Implement ticket list view
**Labels:** `frontend`, `feature`, `priority:high`
**Description:**
- Table view with filters
- Column sorting
- Bulk actions
- Pagination
- Search

#### NEXA-084: Implement kanban board
**Labels:** `frontend`, `feature`, `priority:high`
**Description:**
- Drag-drop columns
- Card rendering
- Quick edit
- Stage filtering
- Swimlanes option

#### NEXA-085: Implement ticket detail view
**Labels:** `frontend`, `feature`, `priority:high`
**Description:**
- Ticket header with key, title
- Form data display/edit
- Stage selector
- Assignee picker
- Priority, due date
- Watchers

#### NEXA-086: Implement comments and activity
**Labels:** `frontend`, `feature`, `priority:medium`
**Description:**
- Comment list
- Add/edit/delete comments
- Activity feed
- Real-time updates (WebSocket)

#### NEXA-087: Implement form builder
**Labels:** `frontend`, `feature`, `priority:high`
**Description:**
- Drag-drop field palette
- Field configuration panel
- Validation rules UI
- Conditional logic builder
- Preview mode

#### NEXA-088: Implement workflow designer
**Labels:** `frontend`, `feature`, `priority:high`
**Description:**
- React Flow integration
- Node palette
- Drag-drop nodes
- Edge connections
- Node configuration panel
- Zoom/pan controls

#### NEXA-089: Implement workflow execution view
**Labels:** `frontend`, `feature`, `priority:medium`
**Description:**
- Execution list
- Execution detail with node states
- Visual progress on workflow graph
- Logs viewer

#### NEXA-090: Implement AI chat sidebar
**Labels:** `frontend`, `feature`, `ai`, `priority:high`
**Description:**
- Collapsible sidebar
- Chat message list
- Streaming responses
- Tool call visualization
- Context awareness (current ticket/process)

#### NEXA-091: Implement automation builder
**Labels:** `frontend`, `feature`, `priority:medium`
**Description:**
- Trigger selection
- Condition builder
- Action configuration
- Enable/disable toggle
- Test functionality

#### NEXA-092: Implement settings pages
**Labels:** `frontend`, `feature`, `priority:medium`
**Description:**
- User profile settings
- Project settings
- AI provider configuration
- Notification preferences

---

## Phase 11: Polish & Launch

### Issues

#### NEXA-093: Write API documentation
**Labels:** `docs`, `priority:high`
**Description:**
- OpenAPI/Swagger spec
- API reference documentation
- Authentication guide
- Code examples

#### NEXA-094: Write user documentation
**Labels:** `docs`, `priority:high`
**Description:**
- Getting started guide
- Process creation tutorial
- Workflow building tutorial
- Form builder guide
- AI features guide

#### NEXA-095: Write developer documentation
**Labels:** `docs`, `priority:medium`
**Description:**
- Architecture overview
- Contributing guide
- Local development setup
- Node development guide

#### NEXA-096: Implement unit tests
**Labels:** `testing`, `priority:high`
**Description:**
- Service layer tests
- Repository tests (with testcontainers)
- Node executor tests
- Validation tests

#### NEXA-097: Implement integration tests
**Labels:** `testing`, `priority:high`
**Description:**
- API endpoint tests
- Workflow execution tests
- Event flow tests
- Auth flow tests

#### NEXA-098: Implement E2E tests
**Labels:** `testing`, `priority:medium`
**Description:**
- Playwright/Cypress setup
- Core user flows
- Form submission
- Workflow execution

#### NEXA-099: Create Docker production image
**Labels:** `devops`, `priority:high`
**Description:**
- Optimized multi-stage build
- Security hardening
- Health checks
- Docker Hub publishing

#### NEXA-100: Create release binaries
**Labels:** `devops`, `priority:high`
**Description:**
- Cross-compilation (linux, darwin, windows)
- ARM64 support
- Checksums
- GitHub Release automation

#### NEXA-101: Write README and landing page
**Labels:** `docs`, `priority:high`
**Description:**
- Comprehensive README
- Features overview
- Screenshots/GIFs
- Quick start instructions
- Roadmap

---

## Labels

| Label | Color | Description |
|-------|-------|-------------|
| `priority:high` | #d73a4a | High priority |
| `priority:medium` | #fbca04 | Medium priority |
| `priority:low` | #0e8a16 | Low priority |
| `backend` | #1d76db | Backend work |
| `frontend` | #5319e7 | Frontend work |
| `setup` | #c5def5 | Project setup |
| `devops` | #f9d0c4 | DevOps/CI/CD |
| `api` | #bfdadc | API endpoints |
| `domain` | #d4c5f9 | Domain models |
| `repository` | #fef2c0 | Data access |
| `service` | #c2e0c6 | Business logic |
| `workflow` | #e99695 | Workflow engine |
| `scheduler` | #bfd4f2 | Scheduler |
| `ai` | #f9e79f | AI integration |
| `auth` | #d1d1d1 | Authentication |
| `docs` | #0075ca | Documentation |
| `testing` | #7057ff | Testing |
| `bug` | #d73a4a | Bug fix |
| `enhancement` | #a2eeef | Enhancement |
