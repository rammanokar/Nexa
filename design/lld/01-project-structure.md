# Project Structure

## Overview

FlowPilot follows a standard Go project layout with clear separation between layers. Key architectural decisions:
- **Unified Workflow Engine** - Automations are 2-node workflows (no separate automation service)
- **Asynq** - Task queue for workflow execution (replaces manual Redis queue management)
- **Redis Streams** - Persistent event bus for reliable event delivery

## Directory Structure

```
flowpilot/
│
├── cmd/
│   └── flowpilot/
│       └── main.go               # Single entry point
│
├── internal/                     # Private application code
│   │
│   ├── config/                   # Configuration
│   │   ├── config.go             # Config struct & loading
│   │   └── defaults.go           # Default values
│   │
│   ├── server/                   # HTTP server setup
│   │   ├── server.go             # Server initialization
│   │   ├── router.go             # Route definitions
│   │   └── middleware.go         # Common middleware
│   │
│   ├── domain/                   # Domain models (entities)
│   │   ├── user.go
│   │   ├── project.go
│   │   ├── process.go
│   │   ├── ticket.go             # Process instance
│   │   ├── form.go
│   │   ├── workflow.go           # Includes WorkflowType (visual/automation)
│   │   ├── execution.go          # Workflow execution state
│   │   ├── task.go               # Human pending tasks
│   │   ├── schedule.go           # Scheduled tasks
│   │   └── comment.go
│   │
│   ├── repository/               # Data access layer
│   │   ├── interfaces.go         # Repository interfaces
│   │   ├── mongo/
│   │   │   ├── client.go         # MongoDB client with transaction support
│   │   │   ├── user.go
│   │   │   ├── project.go
│   │   │   ├── process.go
│   │   │   ├── ticket.go
│   │   │   ├── form.go
│   │   │   ├── workflow.go       # Unified (visual + automation)
│   │   │   ├── execution.go
│   │   │   ├── task.go
│   │   │   └── schedule.go
│   │   └── redis/
│   │       ├── client.go         # Redis client
│   │       └── cache.go          # Caching layer
│   │
│   ├── service/                  # Business logic
│   │   ├── auth/
│   │   │   ├── service.go        # Auth service
│   │   │   ├── oidc.go           # OIDC provider
│   │   │   └── session.go        # Session management
│   │   ├── project/
│   │   │   └── service.go
│   │   ├── process/
│   │   │   └── service.go
│   │   ├── ticket/
│   │   │   ├── service.go
│   │   │   └── validator.go      # Form data validation
│   │   ├── form/
│   │   │   ├── service.go
│   │   │   ├── validator.go      # Field validation
│   │   │   └── logic.go          # Conditional logic
│   │   │
│   │   ├── workflow/             # UNIFIED WORKFLOW ENGINE
│   │   │   ├── service.go        # Workflow CRUD
│   │   │   ├── automation.go     # Automation helper (creates 2-node workflows)
│   │   │   ├── engine.go         # Execution engine
│   │   │   ├── trigger.go        # Trigger evaluator
│   │   │   ├── tasks.go          # Asynq task definitions
│   │   │   └── nodes/            # Built-in nodes
│   │   │       ├── registry.go
│   │   │       ├── start.go
│   │   │       ├── end.go
│   │   │       ├── condition.go
│   │   │       ├── delay.go
│   │   │       ├── parallel.go
│   │   │       ├── http.go
│   │   │       ├── shell.go
│   │   │       ├── email.go
│   │   │       ├── slack.go
│   │   │       ├── approval.go
│   │   │       ├── update_ticket.go
│   │   │       ├── change_stage.go
│   │   │       ├── assign_user.go
│   │   │       └── ai.go
│   │   │
│   │   ├── eventbus/             # Redis Streams event bus
│   │   │   ├── eventbus.go       # Publisher
│   │   │   ├── consumer.go       # Consumer with ACK
│   │   │   └── events.go         # Event types
│   │   │
│   │   ├── scheduler/
│   │   │   ├── service.go        # Asynq scheduler wrapper
│   │   │   └── handlers.go       # Scheduled task handlers
│   │   │
│   │   ├── ai/
│   │   │   ├── service.go        # AI service
│   │   │   ├── provider.go       # Provider interface
│   │   │   ├── openai.go
│   │   │   ├── anthropic.go
│   │   │   ├── google.go
│   │   │   ├── xai.go
│   │   │   ├── ollama.go
│   │   │   └── tools.go          # AI function calling
│   │   │
│   │   ├── notification/
│   │   │   ├── service.go
│   │   │   ├── email.go
│   │   │   └── slack.go
│   │   │
│   │   └── storage/
│   │       ├── service.go
│   │       └── s3.go
│   │
│   ├── handler/                  # HTTP handlers
│   │   ├── auth.go
│   │   ├── user.go
│   │   ├── project.go
│   │   ├── process.go
│   │   ├── ticket.go
│   │   ├── form.go
│   │   ├── workflow.go           # Visual workflows
│   │   ├── automation.go         # Simplified automation API
│   │   ├── execution.go          # Workflow execution status
│   │   ├── task.go               # Human task management
│   │   ├── schedule.go           # Scheduled task management
│   │   ├── ai.go
│   │   ├── file.go
│   │   └── websocket.go          # Real-time updates
│   │
│   ├── middleware/               # HTTP middleware
│   │   ├── auth.go               # Session validation
│   │   ├── project.go            # Project context
│   │   ├── ratelimit.go
│   │   ├── cors.go
│   │   └── logging.go
│   │
│   └── asynq/                    # Asynq worker setup
│       ├── server.go             # Asynq server config
│       ├── client.go             # Asynq client
│       └── handlers.go           # Task handlers registration
│
├── pkg/                          # Public/reusable packages
│   ├── errors/                   # Custom error types
│   │   └── errors.go
│   ├── validator/                # Input validation
│   │   └── validator.go
│   ├── logger/                   # Structured logging
│   │   └── logger.go
│   └── utils/                    # Utilities
│       ├── id.go                 # ID generation
│       ├── crypto.go             # Encryption helpers
│       ├── time.go               # Time utilities
│       └── interpolate.go        # Template variable interpolation
│
├── web/                          # Frontend (React)
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── migrations/                   # Database migrations
│   └── ...
│
├── config.example.yaml           # Example configuration
├── Dockerfile
├── docker-compose.yaml           # Local development
├── Makefile
├── go.mod
├── go.sum
├── LICENSE                       # Apache 2.0
└── README.md
```

## Key Design Principles

### 1. Clean Architecture

```
┌─────────────────────────────────────────┐
│              Handlers                    │  ← HTTP/WebSocket
├─────────────────────────────────────────┤
│              Services                    │  ← Business Logic
├─────────────────────────────────────────┤
│             Repositories                 │  ← Data Access
├─────────────────────────────────────────┤
│           Domain Models                  │  ← Entities
└─────────────────────────────────────────┘
```

### 2. Dependency Injection

Services receive their dependencies through constructors:

```go
func NewTicketService(
    ticketRepo repository.TicketRepository,
    processRepo repository.ProcessRepository,
    formRepo repository.FormRepository,
    eventBus *eventbus.EventBus,
) *ticketService {
    return &ticketService{
        ticketRepo:  ticketRepo,
        processRepo: processRepo,
        formRepo:    formRepo,
        eventBus:    eventBus,
    }
}
```

### 3. Interface-Based Design

All repositories and services are defined as interfaces:

```go
type TicketRepository interface {
    Create(ctx context.Context, ticket *Ticket) error
    FindByID(ctx context.Context, id string) (*Ticket, error)
    Update(ctx context.Context, ticket *Ticket) error
    Delete(ctx context.Context, id string) error
}
```

### 4. Error Handling

Custom error types with proper context:

```go
var (
    ErrNotFound       = errors.New("not found")
    ErrUnauthorized   = errors.New("unauthorized")
    ErrForbidden      = errors.New("forbidden")
    ErrInvalidInput   = errors.New("invalid input")
    ErrValidation     = errors.New("validation failed")
)
```

## Main Entry Point

```go
// cmd/flowpilot/main.go

import (
    "github.com/hibiken/asynq"
)

func main() {
    // Load config
    cfg, err := config.Load()
    if err != nil {
        log.Fatal(err)
    }

    // Initialize dependencies
    mongoClient := mongo.Connect(cfg.Database.MongoDB.URI)
    redisClient := redis.Connect(cfg.Database.Redis.Addr)

    // Initialize Asynq
    asynqClient := asynq.NewClient(asynq.RedisClientOpt{Addr: cfg.Database.Redis.Addr})
    defer asynqClient.Close()

    // Initialize repositories
    userRepo := mongo.NewUserRepository(mongoClient)
    ticketRepo := mongo.NewTicketRepository(mongoClient)
    workflowRepo := mongo.NewWorkflowRepository(mongoClient)
    // ... more repos

    // Initialize event bus (Redis Streams)
    eventBus := eventbus.New(redisClient)
    eventBus.Init(ctx)

    // Initialize services
    authService := auth.NewService(cfg, userRepo)
    ticketService := ticket.NewService(ticketRepo, processRepo, formRepo, eventBus)
    workflowEngine := workflow.NewEngine(workflowRepo, executionRepo, ticketRepo, asynqClient, eventBus)
    schedulerService := scheduler.NewService(cfg.Database.Redis.Addr, workflowRepo)
    // ... more services

    // Initialize trigger evaluator (listens to events)
    triggerEvaluator := workflow.NewTriggerEvaluator(workflowRepo, asynqClient)

    // Start event consumer (processes events from Redis Streams)
    go eventBus.Consume(ctx, "workflow-engine", triggerEvaluator.OnEvent)

    // Setup Asynq task handlers
    taskHandlers := workflow.NewTaskHandlers(workflowEngine)
    schedHandlers := scheduler.NewTaskHandlers(workflowEngine, scheduleRepo)

    // Start Asynq server (workers)
    asynqServer := asynq.NewServer(
        asynq.RedisClientOpt{Addr: cfg.Database.Redis.Addr},
        asynq.Config{
            Concurrency: 10,
            Queues: map[string]int{
                "critical": 6,
                "default":  3,
                "low":      1,
            },
        },
    )

    mux := asynq.NewServeMux()
    mux.HandleFunc(workflow.TaskTypeExecuteNode, taskHandlers.HandleExecuteNode)
    mux.HandleFunc(workflow.TaskTypeTriggerWorkflow, taskHandlers.HandleTriggerWorkflow)
    mux.HandleFunc(scheduler.TaskTypeScheduledRun, schedHandlers.HandleScheduledRun)
    mux.HandleFunc(scheduler.TaskTypeDueDateTrigger, schedHandlers.HandleDueDateTrigger)

    go func() {
        if err := asynqServer.Run(mux); err != nil {
            log.Fatal("Asynq server failed", "error", err)
        }
    }()

    // Start scheduler
    schedulerService.RegisterScheduledWorkflows(ctx)
    schedulerService.Start()
    defer schedulerService.Stop()

    // Initialize HTTP server
    server := server.New(cfg, authService, ticketService, workflowEngine, ...)

    // Graceful shutdown
    go func() {
        sigCh := make(chan os.Signal, 1)
        signal.Notify(sigCh, syscall.SIGINT, syscall.SIGTERM)
        <-sigCh
        log.Info("Shutting down...")
        asynqServer.Shutdown()
        schedulerService.Stop()
        server.Shutdown(ctx)
    }()

    // Start server
    log.Info("Starting FlowPilot", "port", cfg.Server.Port)
    server.Start()
}
```

## Key Dependencies

```go
// go.mod

require (
    github.com/go-chi/chi/v5 v5.0.12           // HTTP router
    github.com/gorilla/websocket v1.5.1        // WebSocket
    github.com/hibiken/asynq v0.24.1           // Task queue
    github.com/redis/go-redis/v9 v9.4.0        // Redis client
    go.mongodb.org/mongo-driver v1.14.0        // MongoDB driver
    github.com/coreos/go-oidc/v3 v3.9.0        // OIDC
    golang.org/x/oauth2 v0.17.0                // OAuth2
    github.com/aws/aws-sdk-go-v2 v1.25.0       // S3
    github.com/sashabaranov/go-openai v1.20.0  // OpenAI
    github.com/liushuangls/go-anthropic v1.5.0 // Anthropic
    github.com/robfig/cron/v3 v3.0.1           // Cron parsing
    go.uber.org/zap v1.27.0                    // Structured logging
)
```

## Configuration Example

```yaml
# config.yaml

server:
  host: 0.0.0.0
  port: 8080
  base_url: https://flowpilot.company.com

database:
  mongodb:
    uri: mongodb://localhost:27017/flowpilot
  redis:
    addr: localhost:6379

storage:
  type: s3
  s3:
    bucket: flowpilot-files
    region: us-east-1

auth:
  oidc:
    issuer: https://accounts.google.com
    client_id: ${OIDC_CLIENT_ID}
    client_secret: ${OIDC_CLIENT_SECRET}
    redirect_uri: https://flowpilot.company.com/auth/callback

asynq:
  concurrency: 10
  queues:
    critical: 6
    default: 3
    low: 1
  retry_max: 3

ai:
  default_provider: openai
  providers:
    openai:
      api_key: ${OPENAI_API_KEY}
      model: gpt-4o
    anthropic:
      api_key: ${ANTHROPIC_API_KEY}
      model: claude-3-5-sonnet-20241022
```
