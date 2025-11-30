# Unified Workflow Engine

## Overview

The Unified Workflow Engine handles both visual workflows AND automations. This design merges the previously separate "Automation Engine" into the Workflow Engine, treating automations as simple 2-node workflows (Trigger → Action).

**Key Design Decisions:**
- **Unified Engine**: One execution engine for all workflow types
- **Asynq**: Task queue with retries, DLQ, and monitoring (replaces raw Redis)
- **Redis Streams**: Persistent event bus for reliable event delivery
- **Automations = 2-Node Workflows**: Simplified UI, same execution engine

```
┌─────────────────────────────────────────────────────────────────┐
│                    UNIFIED WORKFLOW ENGINE                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   "Automation"             "Visual Workflow"                     │
│   (Simple)                 (Complex)                             │
│                                                                  │
│   ┌─────────┐              ┌─────────┐                          │
│   │ Trigger │              │ Trigger │                          │
│   └────┬────┘              └────┬────┘                          │
│        │                        │                                │
│        ▼                   ┌────┴────┐                          │
│   ┌─────────┐              │ Approve │                          │
│   │ Action  │              └────┬────┘                          │
│   └─────────┘                   │                                │
│                            ┌────┴────┐                          │
│                            │Condition│                          │
│                            └──┬───┬──┘                          │
│                               │   │                              │
│                               ▼   ▼                              │
│                          [Slack] [Email]                         │
│                                                                  │
│   BOTH use the same execution engine!                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Domain Models

### Workflow Definition

```go
// internal/domain/workflow.go

type Workflow struct {
    ID          string          `bson:"_id"`
    ProjectID   string          `bson:"project_id"`
    ProcessID   string          `bson:"process_id"`    // Optional scope
    Name        string          `bson:"name"`
    Description string          `bson:"description"`
    Type        WorkflowType    `bson:"type"`          // visual, automation
    Trigger     WorkflowTrigger `bson:"trigger"`
    Nodes       []Node          `bson:"nodes"`
    Edges       []Edge          `bson:"edges"`
    Variables   []Variable      `bson:"variables"`
    Status      WorkflowStatus  `bson:"status"`
    Version     int             `bson:"version"`
    RunCount    int64           `bson:"run_count"`
    LastRunAt   *time.Time      `bson:"last_run_at"`
    CreatedBy   string          `bson:"created_by"`
    CreatedAt   time.Time       `bson:"created_at"`
    UpdatedAt   time.Time       `bson:"updated_at"`
}

type WorkflowType string
const (
    WorkflowTypeVisual     WorkflowType = "visual"     // Complex n8n-style
    WorkflowTypeAutomation WorkflowType = "automation" // Simple 2-node
)

type WorkflowStatus string
const (
    WorkflowStatusDraft     WorkflowStatus = "draft"
    WorkflowStatusPublished WorkflowStatus = "published"
    WorkflowStatusDisabled  WorkflowStatus = "disabled"
)
```

### Unified Triggers

```go
type WorkflowTrigger struct {
    Type   TriggerType            `bson:"type"`
    Config map[string]interface{} `bson:"config"`
}

type TriggerType string
const (
    // Manual triggers
    TriggerManual   TriggerType = "manual"
    TriggerWebhook  TriggerType = "webhook"

    // Event triggers (from Redis Streams)
    TriggerTicketCreated      TriggerType = "ticket.created"
    TriggerTicketUpdated      TriggerType = "ticket.updated"
    TriggerTicketStageChanged TriggerType = "ticket.stage_changed"
    TriggerTicketAssigned     TriggerType = "ticket.assigned"
    TriggerTicketCommented    TriggerType = "ticket.commented"
    TriggerFormSubmitted      TriggerType = "form.submitted"
    TriggerWorkflowCompleted  TriggerType = "workflow.completed"
    TriggerWorkflowFailed     TriggerType = "workflow.failed"

    // Stage triggers
    TriggerStageEntry TriggerType = "stage_entry"
    TriggerStageExit  TriggerType = "stage_exit"

    // Time triggers
    TriggerScheduled TriggerType = "scheduled"  // Cron expression
    TriggerDelayed   TriggerType = "delayed"    // After X time from event
    TriggerDueDate   TriggerType = "due_date"   // Before/after due date
)

// Trigger config examples
type ScheduledConfig struct {
    Cron     string `json:"cron"`      // "0 9 * * 1-5"
    Timezone string `json:"timezone"`  // "America/New_York"
}

type StageEntryConfig struct {
    StageID string `json:"stage_id"`
}

type DueDateConfig struct {
    When   string `json:"when"`    // "before" or "after"
    Offset int    `json:"offset"`  // Hours
}
```

### Nodes and Edges

```go
type Node struct {
    ID       string                 `bson:"id"`
    Type     NodeType               `bson:"type"`
    Name     string                 `bson:"name"`
    Config   map[string]interface{} `bson:"config"`
    Position Position               `bson:"position"`
}

type NodeType string
const (
    // Control nodes
    NodeTypeStart     NodeType = "start"
    NodeTypeEnd       NodeType = "end"
    NodeTypeCondition NodeType = "condition"
    NodeTypeDelay     NodeType = "delay"
    NodeTypeParallel  NodeType = "parallel"
    NodeTypeJoin      NodeType = "join"

    // Human nodes
    NodeTypeApproval NodeType = "approval"
    NodeTypeTask     NodeType = "task"
    NodeTypeNotify   NodeType = "notify"

    // Action nodes
    NodeTypeHTTP         NodeType = "http"
    NodeTypeEmail        NodeType = "email"
    NodeTypeSlack        NodeType = "slack"
    NodeTypeShell        NodeType = "shell"
    NodeTypeUpdateTicket NodeType = "update_ticket"
    NodeTypeCreateTicket NodeType = "create_ticket"
    NodeTypeChangeStage  NodeType = "change_stage"
    NodeTypeAssignUser   NodeType = "assign_user"
    NodeTypeAddComment   NodeType = "add_comment"
    NodeTypeWebhook      NodeType = "webhook"

    // AI nodes
    NodeTypeAI         NodeType = "ai"
    NodeTypeAIRoute    NodeType = "ai_route"
    NodeTypeAIClassify NodeType = "ai_classify"
)

type Edge struct {
    ID        string                 `bson:"id"`
    Source    string                 `bson:"source"`
    Target    string                 `bson:"target"`
    Condition map[string]interface{} `bson:"condition"`
    Label     string                 `bson:"label"`
}

type Position struct {
    X float64 `bson:"x"`
    Y float64 `bson:"y"`
}

type Variable struct {
    Name         string      `bson:"name"`
    Type         string      `bson:"type"`
    DefaultValue interface{} `bson:"default_value"`
}
```

### Workflow Execution

```go
type WorkflowExecution struct {
    ID              string                 `bson:"_id"`
    WorkflowID      string                 `bson:"workflow_id"`
    WorkflowVer     int                    `bson:"workflow_version"`
    WorkflowType    WorkflowType           `bson:"workflow_type"`
    TicketID        string                 `bson:"ticket_id"`
    TriggerEvent    *Event                 `bson:"trigger_event"`
    SecurityContext *SecurityContext       `bson:"security_context"` // Permission context
    DryRun          bool                   `bson:"dry_run"`          // Skip side effects
    Status          ExecutionStatus        `bson:"status"`
    CurrentNodes    []string               `bson:"current_nodes"`
    Context         map[string]interface{} `bson:"context"`
    Input           map[string]interface{} `bson:"input"`
    NodeLogs        []NodeExecutionLog     `bson:"node_logs"`
    RetryCount      int                    `bson:"retry_count"`
    StartedAt       time.Time              `bson:"started_at"`
    CompletedAt     *time.Time             `bson:"completed_at"`
    Error           string                 `bson:"error"`
}

// SecurityContext defines the permissions for workflow execution
type SecurityContext struct {
    // InitiatorType indicates how the workflow was triggered
    InitiatorType InitiatorType `bson:"initiator_type"`

    // UserID is set when a user manually triggers or the event is user-initiated
    UserID string `bson:"user_id,omitempty"`

    // ServiceAccount is used for scheduled/system-initiated workflows
    ServiceAccount string `bson:"service_account,omitempty"`

    // Scopes define what the execution is allowed to do
    Scopes []string `bson:"scopes"`
}

type InitiatorType string
const (
    InitiatorUser   InitiatorType = "user"   // Manual trigger or user action
    InitiatorSystem InitiatorType = "system" // Scheduled, automated
)

type ExecutionStatus string
const (
    ExecutionStatusPending   ExecutionStatus = "pending"
    ExecutionStatusRunning   ExecutionStatus = "running"
    ExecutionStatusWaiting   ExecutionStatus = "waiting"   // Human task
    ExecutionStatusCompleted ExecutionStatus = "completed"
    ExecutionStatusFailed    ExecutionStatus = "failed"
    ExecutionStatusCancelled ExecutionStatus = "cancelled"
    ExecutionStatusRetrying  ExecutionStatus = "retrying"
)

type NodeExecutionLog struct {
    NodeID      string                 `bson:"node_id"`
    NodeType    NodeType               `bson:"node_type"`
    Status      string                 `bson:"status"`
    Input       map[string]interface{} `bson:"input"`
    Output      map[string]interface{} `bson:"output"`
    Error       string                 `bson:"error"`
    RetryCount  int                    `bson:"retry_count"`
    StartedAt   time.Time              `bson:"started_at"`
    CompletedAt *time.Time             `bson:"completed_at"`
}
```

### Pending Task (Human Tasks)

```go
type PendingTask struct {
    ID          string                 `bson:"_id"`
    ExecutionID string                 `bson:"execution_id"`
    NodeID      string                 `bson:"node_id"`
    Type        NodeType               `bson:"type"`
    Title       string                 `bson:"title"`
    Description string                 `bson:"description"`
    AssigneeIDs []string               `bson:"assignee_ids"`
    FormData    map[string]interface{} `bson:"form_data"`
    DueDate     *time.Time             `bson:"due_date"`
    Status      TaskStatus             `bson:"status"`
    Result      map[string]interface{} `bson:"result"`
    CompletedBy string                 `bson:"completed_by"`
    CompletedAt *time.Time             `bson:"completed_at"`
    CreatedAt   time.Time              `bson:"created_at"`
}

type TaskStatus string
const (
    TaskStatusPending   TaskStatus = "pending"
    TaskStatusCompleted TaskStatus = "completed"
    TaskStatusCancelled TaskStatus = "cancelled"
    TaskStatusExpired   TaskStatus = "expired"
)
```

## Node Interface

```go
// internal/service/workflow/nodes/registry.go

type NodeExecutor interface {
    Execute(ctx context.Context, input NodeInput) (*NodeOutput, error)
    Validate(config map[string]interface{}) error
}

type NodeInput struct {
    Node       *Node
    Execution  *WorkflowExecution
    Ticket     *Ticket
    Context    map[string]interface{}
    PrevOutput map[string]interface{}
}

type NodeOutput struct {
    Status    NodeStatus
    Data      map[string]interface{}
    NextEdges []string
    Error     error
}

type NodeStatus string
const (
    NodeStatusSuccess NodeStatus = "success"
    NodeStatusFailed  NodeStatus = "failed"
    NodeStatusWaiting NodeStatus = "waiting"
    NodeStatusRetry   NodeStatus = "retry"
)
```

## Security Context & Dry Run

### Permission Checks

Node executors check security context before performing privileged operations:

```go
// internal/service/workflow/nodes/base.go

// BaseExecutor provides common security checks for all nodes
type BaseExecutor struct {
    permissionSvc PermissionService
}

// CheckPermission validates the security context has required scope
func (b *BaseExecutor) CheckPermission(ctx context.Context,
                                        execution *WorkflowExecution,
                                        requiredScope string) error {
    if execution.SecurityContext == nil {
        return fmt.Errorf("missing security context")
    }

    sc := execution.SecurityContext

    // Check if scope is allowed
    for _, scope := range sc.Scopes {
        if scope == requiredScope || scope == "admin" {
            return nil
        }
    }

    // Check user permissions if user-initiated
    if sc.InitiatorType == InitiatorUser && sc.UserID != "" {
        hasPermission, err := b.permissionSvc.HasPermission(ctx, sc.UserID, requiredScope)
        if err != nil {
            return err
        }
        if hasPermission {
            return nil
        }
    }

    return &PermissionDeniedError{
        Scope:       requiredScope,
        InitiatorID: sc.UserID,
    }
}

// Available scopes
const (
    ScopeTicketRead    = "ticket:read"
    ScopeTicketWrite   = "ticket:write"
    ScopeTicketDelete  = "ticket:delete"
    ScopeEmailSend     = "email:send"
    ScopeSlackSend     = "slack:send"
    ScopeHTTPCall      = "http:call"
    ScopeShellExecute  = "shell:execute"
    ScopeProjectManage = "project:manage"
)
```

### Dry Run Mode

Side-effect nodes check dry-run mode and skip actual execution:

```go
// internal/service/workflow/nodes/email.go

func (e *EmailNode) Execute(ctx context.Context, input NodeInput) (*NodeOutput, error) {
    // Validate config
    recipient := interpolate(input.Node.Config["to"].(string), input.Context)
    subject := interpolate(input.Node.Config["subject"].(string), input.Context)
    body := interpolate(input.Node.Config["body"].(string), input.Context)

    // Check permission
    if err := e.CheckPermission(ctx, input.Execution, ScopeEmailSend); err != nil {
        return &NodeOutput{Status: NodeStatusFailed, Error: err}, nil
    }

    // DRY RUN: Log intent but don't send
    if input.Execution.DryRun {
        return &NodeOutput{
            Status: NodeStatusSuccess,
            Data: map[string]interface{}{
                "dry_run":   true,
                "would_send": map[string]interface{}{
                    "to":      recipient,
                    "subject": subject,
                    "body":    body,
                },
            },
        }, nil
    }

    // ACTUAL EXECUTION
    if err := e.emailSvc.Send(ctx, recipient, subject, body); err != nil {
        return &NodeOutput{Status: NodeStatusFailed, Error: err}, nil
    }

    return &NodeOutput{
        Status: NodeStatusSuccess,
        Data: map[string]interface{}{
            "sent_to": recipient,
            "subject": subject,
        },
    }, nil
}
```

### Side-Effect Nodes (Require Dry Run Check)

| Node Type | Scope Required | Side Effect |
|-----------|---------------|-------------|
| `email` | `email:send` | Sends email |
| `slack` | `slack:send` | Posts to Slack |
| `http` | `http:call` | Makes HTTP request |
| `shell` | `shell:execute` | Runs shell command |
| `update_ticket` | `ticket:write` | Updates ticket data |
| `change_stage` | `ticket:write` | Changes ticket stage |
| `assign_user` | `ticket:write` | Assigns user |
| `webhook` | `http:call` | Calls external webhook |

### Setting Security Context

```go
// When user manually triggers workflow
func (e *Engine) TriggerManual(ctx context.Context,
                                workflowID, ticketID string,
                                user *User) (*WorkflowExecution, error) {

    execution := &WorkflowExecution{
        ID:         utils.NewID(),
        WorkflowID: workflowID,
        TicketID:   ticketID,
        SecurityContext: &SecurityContext{
            InitiatorType: InitiatorUser,
            UserID:        user.ID,
            Scopes:        user.GetScopes(), // Inherits user's scopes
        },
        DryRun: false,
        // ...
    }
    return e.Start(ctx, execution)
}

// When scheduler triggers workflow
func (e *Engine) TriggerScheduled(ctx context.Context,
                                   workflowID string) (*WorkflowExecution, error) {

    execution := &WorkflowExecution{
        ID:         utils.NewID(),
        WorkflowID: workflowID,
        SecurityContext: &SecurityContext{
            InitiatorType:  InitiatorSystem,
            ServiceAccount: "scheduler-service",
            Scopes: []string{
                ScopeTicketRead,
                ScopeTicketWrite,
                ScopeEmailSend,
                ScopeSlackSend,
            }, // Limited system scopes (no shell, no admin)
        },
        DryRun: false,
        // ...
    }
    return e.Start(ctx, execution)
}

// Test mode (dry run)
func (e *Engine) TestWorkflow(ctx context.Context,
                               workflowID, ticketID string,
                               user *User) (*WorkflowExecution, error) {

    execution := &WorkflowExecution{
        ID:         utils.NewID(),
        WorkflowID: workflowID,
        TicketID:   ticketID,
        SecurityContext: &SecurityContext{
            InitiatorType: InitiatorUser,
            UserID:        user.ID,
            Scopes:        user.GetScopes(),
        },
        DryRun: true, // Skip all side effects
        // ...
    }
    return e.Start(ctx, execution)
}
```

## Asynq Task Queue Integration

```go
// internal/service/workflow/tasks.go

import "github.com/hibiken/asynq"

// Task types
const (
    TaskTypeExecuteNode     = "workflow:execute_node"
    TaskTypeTriggerWorkflow = "workflow:trigger"
    TaskTypeScheduledRun    = "workflow:scheduled"
    TaskTypeDelayedNode     = "workflow:delayed"
)

// Task payloads
type ExecuteNodePayload struct {
    ExecutionID string `json:"execution_id"`
    NodeID      string `json:"node_id"`
}

type TriggerWorkflowPayload struct {
    WorkflowID string `json:"workflow_id"`
    TicketID   string `json:"ticket_id"`
    Event      *Event `json:"event"`
}

// Task handlers
type TaskHandlers struct {
    engine *Engine
}

func NewTaskHandlers(engine *Engine) *TaskHandlers {
    return &TaskHandlers{engine: engine}
}

func (h *TaskHandlers) HandleExecuteNode(ctx context.Context, t *asynq.Task) error {
    var payload ExecuteNodePayload
    if err := json.Unmarshal(t.Payload(), &payload); err != nil {
        return fmt.Errorf("unmarshal payload: %w", err)
    }

    return h.engine.ExecuteNode(ctx, payload.ExecutionID, payload.NodeID)
}

func (h *TaskHandlers) HandleTriggerWorkflow(ctx context.Context, t *asynq.Task) error {
    var payload TriggerWorkflowPayload
    if err := json.Unmarshal(t.Payload(), &payload); err != nil {
        return fmt.Errorf("unmarshal payload: %w", err)
    }

    _, err := h.engine.Start(ctx, payload.WorkflowID, payload.TicketID, payload.Event)
    return err
}

// Setup Asynq server
func SetupAsynqServer(redisAddr string, handlers *TaskHandlers) *asynq.Server {
    srv := asynq.NewServer(
        asynq.RedisClientOpt{Addr: redisAddr},
        asynq.Config{
            Concurrency: 10,
            Queues: map[string]int{
                "critical": 6,  // High priority workflows
                "default":  3,
                "low":      1,
            },
            RetryDelayFunc: func(n int, e error, t *asynq.Task) time.Duration {
                return time.Duration(n) * time.Minute // Exponential backoff
            },
        },
    )

    mux := asynq.NewServeMux()
    mux.HandleFunc(TaskTypeExecuteNode, handlers.HandleExecuteNode)
    mux.HandleFunc(TaskTypeTriggerWorkflow, handlers.HandleTriggerWorkflow)
    mux.HandleFunc(TaskTypeScheduledRun, handlers.HandleScheduledRun)

    return srv
}

// Setup Asynq client
func NewAsynqClient(redisAddr string) *asynq.Client {
    return asynq.NewClient(asynq.RedisClientOpt{Addr: redisAddr})
}
```

## Redis Streams Event Bus

```go
// internal/service/eventbus/streams.go

import "github.com/redis/go-redis/v9"

type Event struct {
    ID        string                 `json:"id"`
    Type      string                 `json:"type"`
    TicketID  string                 `json:"ticket_id,omitempty"`
    ProjectID string                 `json:"project_id,omitempty"`
    ProcessID string                 `json:"process_id,omitempty"`
    ActorID   string                 `json:"actor_id,omitempty"`
    Data      map[string]interface{} `json:"data,omitempty"`
    Timestamp time.Time              `json:"timestamp"`
}

type EventBus struct {
    redis     *redis.Client
    streamKey string
    groupName string
}

func NewEventBus(redis *redis.Client) *EventBus {
    return &EventBus{
        redis:     redis,
        streamKey: "flowpilot:events",
        groupName: "workflow-engine",
    }
}

// Initialize consumer group
func (eb *EventBus) Init(ctx context.Context) error {
    // Create consumer group (ignore error if already exists)
    err := eb.redis.XGroupCreateMkStream(ctx, eb.streamKey, eb.groupName, "0").Err()
    if err != nil && !strings.Contains(err.Error(), "BUSYGROUP") {
        return err
    }
    return nil
}

// Publish event to stream (persistent!)
func (eb *EventBus) Publish(ctx context.Context, event Event) error {
    event.ID = utils.NewID()
    event.Timestamp = time.Now()

    data, _ := json.Marshal(event)

    return eb.redis.XAdd(ctx, &redis.XAddArgs{
        Stream: eb.streamKey,
        Values: map[string]interface{}{
            "type": event.Type,
            "data": string(data),
        },
    }).Err()
}

// Consume events (with acknowledgment)
func (eb *EventBus) Consume(ctx context.Context, consumerName string, handler func(Event) error) error {
    for {
        select {
        case <-ctx.Done():
            return ctx.Err()
        default:
            // Read from stream with consumer group
            streams, err := eb.redis.XReadGroup(ctx, &redis.XReadGroupArgs{
                Group:    eb.groupName,
                Consumer: consumerName,
                Streams:  []string{eb.streamKey, ">"},
                Count:    10,
                Block:    5 * time.Second,
            }).Result()

            if err == redis.Nil {
                continue // No new messages
            }
            if err != nil {
                log.Error("XReadGroup error", "error", err)
                time.Sleep(time.Second)
                continue
            }

            for _, stream := range streams {
                for _, message := range stream.Messages {
                    var event Event
                    json.Unmarshal([]byte(message.Values["data"].(string)), &event)

                    if err := handler(event); err != nil {
                        log.Error("Event handler failed", "event", event.Type, "error", err)
                        // Don't ACK - will be reprocessed
                        continue
                    }

                    // ACK successful processing
                    eb.redis.XAck(ctx, eb.streamKey, eb.groupName, message.ID)
                }
            }
        }
    }
}

// Catch up on missed events (after restart)
func (eb *EventBus) ProcessPending(ctx context.Context, consumerName string, handler func(Event) error) error {
    for {
        // Read pending messages that weren't ACKed
        pending, err := eb.redis.XPendingExt(ctx, &redis.XPendingExtArgs{
            Stream:   eb.streamKey,
            Group:    eb.groupName,
            Start:    "-",
            End:      "+",
            Count:    100,
            Consumer: consumerName,
        }).Result()

        if err != nil || len(pending) == 0 {
            return err
        }

        ids := make([]string, len(pending))
        for i, p := range pending {
            ids[i] = p.ID
        }

        // Claim and process pending messages
        messages, err := eb.redis.XClaim(ctx, &redis.XClaimArgs{
            Stream:   eb.streamKey,
            Group:    eb.groupName,
            Consumer: consumerName,
            MinIdle:  30 * time.Second,
            Messages: ids,
        }).Result()

        for _, msg := range messages {
            var event Event
            json.Unmarshal([]byte(msg.Values["data"].(string)), &event)

            if err := handler(event); err == nil {
                eb.redis.XAck(ctx, eb.streamKey, eb.groupName, msg.ID)
            }
        }
    }
}
```

## Observability (OpenTelemetry)

Distributed tracing propagates context through Redis Streams and Asynq:

### Trace Context Structure

```go
// internal/pkg/otel/context.go

import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/propagation"
    "go.opentelemetry.io/otel/trace"
)

// TraceContext carries trace information across boundaries
type TraceContext struct {
    TraceID  string `json:"trace_id"`
    SpanID   string `json:"span_id"`
    Sampled  bool   `json:"sampled"`
}

// Extract trace context from Go context
func ExtractTraceContext(ctx context.Context) TraceContext {
    span := trace.SpanFromContext(ctx)
    sc := span.SpanContext()
    return TraceContext{
        TraceID: sc.TraceID().String(),
        SpanID:  sc.SpanID().String(),
        Sampled: sc.IsSampled(),
    }
}

// Inject trace context into carrier (for Redis/Asynq)
func InjectTraceContext(ctx context.Context, carrier map[string]string) {
    propagator := otel.GetTextMapPropagator()
    propagator.Inject(ctx, propagation.MapCarrier(carrier))
}

// Extract trace context from carrier
func ExtractFromCarrier(carrier map[string]string) context.Context {
    propagator := otel.GetTextMapPropagator()
    return propagator.Extract(context.Background(), propagation.MapCarrier(carrier))
}
```

### Event Bus with Tracing

```go
// internal/service/eventbus/streams.go

type Event struct {
    ID           string                 `json:"id"`
    Type         string                 `json:"type"`
    TicketID     string                 `json:"ticket_id,omitempty"`
    ProjectID    string                 `json:"project_id,omitempty"`
    ProcessID    string                 `json:"process_id,omitempty"`
    ActorID      string                 `json:"actor_id,omitempty"`
    Data         map[string]interface{} `json:"data,omitempty"`
    TraceContext map[string]string      `json:"trace_context"` // NEW: OpenTelemetry
    Timestamp    time.Time              `json:"timestamp"`
}

func (eb *EventBus) Publish(ctx context.Context, event Event) error {
    tracer := otel.Tracer("eventbus")
    ctx, span := tracer.Start(ctx, "eventbus.publish",
        trace.WithAttributes(
            attribute.String("event.type", event.Type),
            attribute.String("event.id", event.ID),
        ))
    defer span.End()

    // Inject trace context into event
    event.TraceContext = make(map[string]string)
    otel.InjectTraceContext(ctx, event.TraceContext)

    event.ID = utils.NewID()
    event.Timestamp = time.Now()

    data, _ := json.Marshal(event)
    return eb.redis.XAdd(ctx, &redis.XAddArgs{...}).Err()
}

func (eb *EventBus) Consume(ctx context.Context, consumerName string, handler func(context.Context, Event) error) error {
    tracer := otel.Tracer("eventbus")

    for _, message := range messages {
        var event Event
        json.Unmarshal([]byte(message.Values["data"].(string)), &event)

        // Extract trace context from event
        eventCtx := otel.ExtractFromCarrier(event.TraceContext)
        eventCtx, span := tracer.Start(eventCtx, "eventbus.consume",
            trace.WithAttributes(
                attribute.String("event.type", event.Type),
            ),
            trace.WithLinks(trace.LinkFromContext(ctx)), // Link to original
        )

        if err := handler(eventCtx, event); err != nil {
            span.RecordError(err)
            span.SetStatus(codes.Error, err.Error())
        }
        span.End()

        eb.redis.XAck(ctx, eb.streamKey, eb.groupName, message.ID)
    }
}
```

### Asynq Task with Tracing

```go
// internal/service/workflow/tasks.go

type ExecuteNodePayload struct {
    ExecutionID  string            `json:"execution_id"`
    NodeID       string            `json:"node_id"`
    TraceContext map[string]string `json:"trace_context"` // NEW
}

func (e *Engine) EnqueueNodeExecution(ctx context.Context, executionID, nodeID string) error {
    tracer := otel.Tracer("workflow-engine")
    ctx, span := tracer.Start(ctx, "workflow.enqueue_node",
        trace.WithAttributes(
            attribute.String("execution_id", executionID),
            attribute.String("node_id", nodeID),
        ))
    defer span.End()

    // Inject trace context into payload
    traceCtx := make(map[string]string)
    otel.InjectTraceContext(ctx, traceCtx)

    payload := ExecuteNodePayload{
        ExecutionID:  executionID,
        NodeID:       nodeID,
        TraceContext: traceCtx,
    }
    data, _ := json.Marshal(payload)

    task := asynq.NewTask(TaskTypeExecuteNode, data)
    _, err := e.asynqClient.Enqueue(task)
    return err
}

func (h *TaskHandlers) HandleExecuteNode(ctx context.Context, t *asynq.Task) error {
    var payload ExecuteNodePayload
    json.Unmarshal(t.Payload(), &payload)

    // Extract trace context from payload
    ctx = otel.ExtractFromCarrier(payload.TraceContext)

    tracer := otel.Tracer("workflow-engine")
    ctx, span := tracer.Start(ctx, "workflow.execute_node",
        trace.WithAttributes(
            attribute.String("execution_id", payload.ExecutionID),
            attribute.String("node_id", payload.NodeID),
        ))
    defer span.End()

    return h.engine.ExecuteNode(ctx, payload.ExecutionID, payload.NodeID)
}
```

### Workflow Execution Spans

```go
func (e *Engine) Start(ctx context.Context, execution *WorkflowExecution) error {
    tracer := otel.Tracer("workflow-engine")
    ctx, span := tracer.Start(ctx, "workflow.execution",
        trace.WithAttributes(
            attribute.String("workflow_id", execution.WorkflowID),
            attribute.String("execution_id", execution.ID),
            attribute.String("workflow_type", string(execution.WorkflowType)),
        ))
    defer span.End()

    // ... execution logic

    // Create child span for each node
    return e.processNode(ctx, execution, startNode)
}

func (e *Engine) processNode(ctx context.Context, exec *WorkflowExecution, node *Node) error {
    tracer := otel.Tracer("workflow-engine")
    ctx, span := tracer.Start(ctx, fmt.Sprintf("node.%s", node.Type),
        trace.WithAttributes(
            attribute.String("node_id", node.ID),
            attribute.String("node_type", string(node.Type)),
        ))
    defer span.End()

    // ... node execution
}
```

### Trace Flow Example

```
┌─────────────────────────────────────────────────────────────────┐
│ trace_id: abc123                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  [API] ticket.create ──────────────────────────────────────┐    │
│     │                                                       │    │
│     └──► [EventBus] publish(ticket.created) ────────────┐  │    │
│                                                          │  │    │
│          [EventBus] consume(ticket.created) ◄───────────┘  │    │
│             │                                               │    │
│             └──► [TriggerEval] match_workflows              │    │
│                    │                                        │    │
│                    └──► [Asynq] enqueue(execute_node)       │    │
│                                                             │    │
│                         [Worker] execute_node ◄─────────────┘    │
│                            │                                     │
│                            ├──► node.start                       │
│                            ├──► node.condition                   │
│                            └──► node.slack (dry_run=false)       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### OpenTelemetry Setup

```go
// cmd/flowpilot/main.go

import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/otlp/otlptrace"
    "go.opentelemetry.io/otel/sdk/resource"
    sdktrace "go.opentelemetry.io/otel/sdk/trace"
)

func initTracer(cfg *config.Config) (*sdktrace.TracerProvider, error) {
    exporter, err := otlptrace.New(context.Background(),
        otlptrace.WithEndpoint(cfg.Tracing.OTLPEndpoint),
    )
    if err != nil {
        return nil, err
    }

    tp := sdktrace.NewTracerProvider(
        sdktrace.WithBatcher(exporter),
        sdktrace.WithResource(resource.NewWithAttributes(
            semconv.SchemaURL,
            semconv.ServiceName("flowpilot"),
            semconv.ServiceVersion(version),
        )),
        sdktrace.WithSampler(sdktrace.TraceIDRatioBased(cfg.Tracing.SampleRate)),
    )

    otel.SetTracerProvider(tp)
    otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(
        propagation.TraceContext{},
        propagation.Baggage{},
    ))

    return tp, nil
}
```

## Trigger Evaluator

```go
// internal/service/workflow/trigger.go

type TriggerEvaluator struct {
    workflowRepo repository.WorkflowRepository
    asynqClient  *asynq.Client
}

func NewTriggerEvaluator(repo repository.WorkflowRepository, client *asynq.Client) *TriggerEvaluator {
    return &TriggerEvaluator{workflowRepo: repo, asynqClient: client}
}

// Called by event bus consumer
func (e *TriggerEvaluator) OnEvent(ctx context.Context, event Event) error {
    // Find workflows triggered by this event type
    workflows, err := e.workflowRepo.FindByTriggerType(ctx, TriggerType(event.Type))
    if err != nil {
        return err
    }

    for _, workflow := range workflows {
        if workflow.Status != WorkflowStatusPublished {
            continue
        }

        // Check process scope
        if workflow.ProcessID != "" && workflow.ProcessID != event.ProcessID {
            continue
        }

        // Check trigger conditions
        if !e.evaluateConditions(workflow.Trigger, event) {
            continue
        }

        // Queue workflow execution via Asynq
        payload, _ := json.Marshal(TriggerWorkflowPayload{
            WorkflowID: workflow.ID,
            TicketID:   event.TicketID,
            Event:      &event,
        })

        task := asynq.NewTask(TaskTypeTriggerWorkflow, payload,
            asynq.MaxRetry(3),
            asynq.Queue("default"),
        )

        if _, err := e.asynqClient.EnqueueContext(ctx, task); err != nil {
            log.Error("Failed to enqueue workflow", "workflow", workflow.ID, "error", err)
        }
    }

    return nil
}

func (e *TriggerEvaluator) evaluateConditions(trigger WorkflowTrigger, event Event) bool {
    conditions, ok := trigger.Config["conditions"].([]interface{})
    if !ok || len(conditions) == 0 {
        return true // No conditions = always match
    }

    for _, cond := range conditions {
        c := cond.(map[string]interface{})
        field := c["field"].(string)
        operator := c["operator"].(string)
        value := c["value"]

        // Get actual value from event data
        actual := getNestedValue(event.Data, field)

        if !compare(actual, operator, value) {
            return false
        }
    }

    return true
}
```

## Execution Engine

```go
// internal/service/workflow/engine.go

type Engine struct {
    workflowRepo  repository.WorkflowRepository
    executionRepo repository.WorkflowExecutionRepository
    taskRepo      repository.PendingTaskRepository
    ticketRepo    repository.TicketRepository
    nodeRegistry  *NodeRegistry
    asynqClient   *asynq.Client
    eventBus      *EventBus
}

// Start a new workflow execution
func (e *Engine) Start(ctx context.Context,
                        workflowID string,
                        ticketID string,
                        triggerEvent *Event) (*WorkflowExecution, error) {

    // 1. Get workflow
    workflow, err := e.workflowRepo.FindByID(ctx, workflowID)
    if err != nil {
        return nil, err
    }

    // 2. Get ticket (if provided)
    var ticket *Ticket
    if ticketID != "" {
        ticket, err = e.ticketRepo.FindByID(ctx, ticketID)
        if err != nil {
            return nil, err
        }
    }

    // 3. Find start node
    var startNode *Node
    for _, node := range workflow.Nodes {
        if node.Type == NodeTypeStart {
            startNode = &node
            break
        }
    }

    // 4. Create execution
    execution := &WorkflowExecution{
        ID:           utils.NewID(),
        WorkflowID:   workflow.ID,
        WorkflowVer:  workflow.Version,
        WorkflowType: workflow.Type,
        TicketID:     ticketID,
        TriggerEvent: triggerEvent,
        Status:       ExecutionStatusRunning,
        CurrentNodes: []string{startNode.ID},
        Context:      e.initContext(workflow, triggerEvent, ticket),
        Input:        triggerEvent.Data,
        NodeLogs:     []NodeExecutionLog{},
        StartedAt:    time.Now(),
    }

    if err := e.executionRepo.Create(ctx, execution); err != nil {
        return nil, err
    }

    // 5. Update workflow stats
    e.workflowRepo.IncrementRunCount(ctx, workflowID)

    // 6. Queue first node execution via Asynq
    e.queueNodeExecution(execution.ID, startNode.ID, "default")

    return execution, nil
}

// Queue node for async execution via Asynq
func (e *Engine) queueNodeExecution(executionID, nodeID, queue string) error {
    payload, _ := json.Marshal(ExecuteNodePayload{
        ExecutionID: executionID,
        NodeID:      nodeID,
    })

    task := asynq.NewTask(TaskTypeExecuteNode, payload,
        asynq.MaxRetry(3),
        asynq.Queue(queue),
        asynq.Timeout(5*time.Minute),
    )

    _, err := e.asynqClient.Enqueue(task)
    return err
}

// Execute a single node
func (e *Engine) ExecuteNode(ctx context.Context,
                              executionID, nodeID string) error {

    // 1. Get execution
    execution, err := e.executionRepo.FindByID(ctx, executionID)
    if err != nil {
        return err
    }

    // 2. Get workflow
    workflow, err := e.workflowRepo.FindByIDAndVersion(
        ctx, execution.WorkflowID, execution.WorkflowVer)
    if err != nil {
        return err
    }

    // 3. Find node
    var node *Node
    for _, n := range workflow.Nodes {
        if n.ID == nodeID {
            node = &n
            break
        }
    }

    // 4. Get executor
    executor, err := e.nodeRegistry.Get(node.Type)
    if err != nil {
        return err
    }

    // 5. Get ticket
    var ticket *Ticket
    if execution.TicketID != "" {
        ticket, _ = e.ticketRepo.FindByID(ctx, execution.TicketID)
    }

    // 6. Prepare input
    input := NodeInput{
        Node:      node,
        Execution: execution,
        Ticket:    ticket,
        Context:   execution.Context,
    }

    // 7. Execute with timeout
    startTime := time.Now()
    output, execErr := executor.Execute(ctx, input)

    // 8. Log execution
    logEntry := NodeExecutionLog{
        NodeID:    nodeID,
        NodeType:  node.Type,
        Status:    string(output.Status),
        Input:     input.Context,
        Output:    output.Data,
        StartedAt: startTime,
    }
    if execErr != nil {
        logEntry.Error = execErr.Error()
    }
    now := time.Now()
    logEntry.CompletedAt = &now
    execution.NodeLogs = append(execution.NodeLogs, logEntry)

    // 9. Handle result
    switch output.Status {

    case NodeStatusSuccess:
        // Update context with output
        for k, v := range output.Data {
            execution.Context[k] = v
        }

        // Find and queue next nodes
        nextNodes := e.findNextNodes(workflow, nodeID, output.NextEdges)
        for _, nextNodeID := range nextNodes {
            if e.isEndNode(workflow, nextNodeID) {
                return e.completeExecution(ctx, execution)
            }
            e.queueNodeExecution(executionID, nextNodeID, "default")
        }

    case NodeStatusWaiting:
        // Human task - update status and wait
        execution.Status = ExecutionStatusWaiting
        execution.CurrentNodes = []string{nodeID}

    case NodeStatusRetry:
        // Will be retried by Asynq
        execution.Status = ExecutionStatusRetrying
        return fmt.Errorf("node requested retry: %w", execErr)

    case NodeStatusFailed:
        execution.Status = ExecutionStatusFailed
        execution.Error = execErr.Error()

        // Publish failure event
        e.eventBus.Publish(ctx, Event{
            Type:      string(TriggerWorkflowFailed),
            TicketID:  execution.TicketID,
            Data:      map[string]interface{}{"execution_id": executionID, "error": execErr.Error()},
        })
    }

    // 10. Save execution
    return e.executionRepo.Update(ctx, execution)
}

func (e *Engine) completeExecution(ctx context.Context, execution *WorkflowExecution) error {
    now := time.Now()
    execution.Status = ExecutionStatusCompleted
    execution.CompletedAt = &now

    // Publish completion event
    e.eventBus.Publish(ctx, Event{
        Type:     string(TriggerWorkflowCompleted),
        TicketID: execution.TicketID,
        Data:     map[string]interface{}{"execution_id": execution.ID},
    })

    return e.executionRepo.Update(ctx, execution)
}

// Resume after human task completion
func (e *Engine) Resume(ctx context.Context,
                         executionID, nodeID string,
                         result map[string]interface{}) error {

    execution, err := e.executionRepo.FindByID(ctx, executionID)
    if err != nil {
        return err
    }

    // Update context with result
    execution.Context["task_result"] = result
    execution.Status = ExecutionStatusRunning

    // Find next nodes based on result
    workflow, _ := e.workflowRepo.FindByIDAndVersion(
        ctx, execution.WorkflowID, execution.WorkflowVer)

    // Determine edge based on result (e.g., approved vs rejected)
    decision, _ := result["decision"].(string)
    nextNodes := e.findNextNodesByLabel(workflow, nodeID, decision)

    for _, nextNodeID := range nextNodes {
        e.queueNodeExecution(executionID, nextNodeID, "default")
    }

    return e.executionRepo.Update(ctx, execution)
}
```

## Automation Helper (Creates 2-Node Workflows)

```go
// internal/service/workflow/automation.go

// CreateAutomation creates a simple 2-node workflow (trigger → action)
// This provides a simplified API for the "Automation" UI
func (s *WorkflowService) CreateAutomation(ctx context.Context,
                                            input CreateAutomationInput) (*Workflow, error) {

    // Generate IDs for the 2-node workflow
    startNodeID := "start_" + utils.ShortID()
    actionNodeID := "action_" + utils.ShortID()
    endNodeID := "end_" + utils.ShortID()

    workflow := &Workflow{
        ID:          utils.NewID(),
        ProjectID:   input.ProjectID,
        ProcessID:   input.ProcessID,
        Name:        input.Name,
        Description: input.Description,
        Type:        WorkflowTypeAutomation,  // Mark as automation
        Trigger:     input.Trigger,
        Nodes: []Node{
            {
                ID:       startNodeID,
                Type:     NodeTypeStart,
                Name:     "Start",
                Position: Position{X: 100, Y: 100},
            },
            {
                ID:       actionNodeID,
                Type:     input.Action.Type,
                Name:     input.Action.Name,
                Config:   input.Action.Config,
                Position: Position{X: 300, Y: 100},
            },
            {
                ID:       endNodeID,
                Type:     NodeTypeEnd,
                Name:     "End",
                Position: Position{X: 500, Y: 100},
            },
        },
        Edges: []Edge{
            {ID: utils.ShortID(), Source: startNodeID, Target: actionNodeID},
            {ID: utils.ShortID(), Source: actionNodeID, Target: endNodeID},
        },
        Status:    WorkflowStatusDraft,
        Version:   1,
        CreatedBy: middleware.GetUserFromContext(ctx).ID,
        CreatedAt: time.Now(),
        UpdatedAt: time.Now(),
    }

    // Add condition nodes if provided
    if len(input.Conditions) > 0 {
        conditionNodeID := "condition_" + utils.ShortID()

        // Insert condition node between start and action
        workflow.Nodes = append(workflow.Nodes[:1], append([]Node{{
            ID:   conditionNodeID,
            Type: NodeTypeCondition,
            Name: "Check Conditions",
            Config: map[string]interface{}{
                "conditions": input.Conditions,
            },
            Position: Position{X: 200, Y: 100},
        }}, workflow.Nodes[1:]...)...)

        // Update edges
        workflow.Edges = []Edge{
            {ID: utils.ShortID(), Source: startNodeID, Target: conditionNodeID},
            {ID: utils.ShortID(), Source: conditionNodeID, Target: actionNodeID, Label: "match"},
            {ID: utils.ShortID(), Source: conditionNodeID, Target: endNodeID, Label: "no_match"},
            {ID: utils.ShortID(), Source: actionNodeID, Target: endNodeID},
        }
    }

    if err := s.workflowRepo.Create(ctx, workflow); err != nil {
        return nil, err
    }

    return workflow, nil
}

type CreateAutomationInput struct {
    ProjectID   string              `json:"project_id"`
    ProcessID   string              `json:"process_id"`
    Name        string              `json:"name"`
    Description string              `json:"description"`
    Trigger     WorkflowTrigger     `json:"trigger"`
    Conditions  []Condition         `json:"conditions"`
    Action      AutomationAction    `json:"action"`
}

type AutomationAction struct {
    Type   NodeType               `json:"type"`
    Name   string                 `json:"name"`
    Config map[string]interface{} `json:"config"`
}

type Condition struct {
    Field    string      `json:"field"`
    Operator string      `json:"operator"`
    Value    interface{} `json:"value"`
}
```

## Node Implementations

### Action Nodes (Used by Automations)

```go
// Update Ticket Node
type UpdateTicketNode struct {
    ticketService service.TicketService
}

func (n *UpdateTicketNode) Execute(ctx context.Context, input NodeInput) (*NodeOutput, error) {
    config := input.Node.Config

    updates := make(map[string]interface{})
    for field, value := range config["fields"].(map[string]interface{}) {
        updates[field] = interpolate(value, input.Context)
    }

    _, err := n.ticketService.Update(ctx, input.Ticket.ID, UpdateTicketInput{
        Data: updates,
    })
    if err != nil {
        return &NodeOutput{Status: NodeStatusFailed, Error: err}, nil
    }

    return &NodeOutput{
        Status: NodeStatusSuccess,
        Data:   map[string]interface{}{"updated_fields": updates},
    }, nil
}

// Change Stage Node
type ChangeStageNode struct {
    ticketService service.TicketService
}

func (n *ChangeStageNode) Execute(ctx context.Context, input NodeInput) (*NodeOutput, error) {
    config := input.Node.Config
    stageID := config["stage_id"].(string)

    _, err := n.ticketService.ChangeStage(ctx, input.Ticket.ID, stageID)
    if err != nil {
        return &NodeOutput{Status: NodeStatusFailed, Error: err}, nil
    }

    return &NodeOutput{
        Status: NodeStatusSuccess,
        Data:   map[string]interface{}{"new_stage_id": stageID},
    }, nil
}

// Assign User Node
type AssignUserNode struct {
    ticketService service.TicketService
}

func (n *AssignUserNode) Execute(ctx context.Context, input NodeInput) (*NodeOutput, error) {
    config := input.Node.Config
    userID := interpolate(config["user_id"].(string), input.Context)

    _, err := n.ticketService.Assign(ctx, input.Ticket.ID, userID)
    if err != nil {
        return &NodeOutput{Status: NodeStatusFailed, Error: err}, nil
    }

    return &NodeOutput{
        Status: NodeStatusSuccess,
        Data:   map[string]interface{}{"assigned_to": userID},
    }, nil
}

// Slack Node
type SlackNode struct {
    httpClient *http.Client
}

func (n *SlackNode) Execute(ctx context.Context, input NodeInput) (*NodeOutput, error) {
    config := input.Node.Config

    webhookURL := config["webhook_url"].(string)
    message := interpolate(config["message"].(string), input.Context)
    channel := config["channel"].(string)

    payload := map[string]interface{}{
        "channel": channel,
        "text":    message,
    }

    body, _ := json.Marshal(payload)
    resp, err := n.httpClient.Post(webhookURL, "application/json", bytes.NewBuffer(body))
    if err != nil {
        return &NodeOutput{Status: NodeStatusFailed, Error: err}, nil
    }
    defer resp.Body.Close()

    if resp.StatusCode >= 400 {
        return &NodeOutput{
            Status: NodeStatusFailed,
            Error:  fmt.Errorf("slack returned %d", resp.StatusCode),
        }, nil
    }

    return &NodeOutput{Status: NodeStatusSuccess}, nil
}
```

## Scheduler Integration

```go
// internal/service/workflow/scheduler.go

type SchedulerService struct {
    workflowRepo repository.WorkflowRepository
    asynqClient  *asynq.Client
    scheduler    *asynq.Scheduler
}

func NewSchedulerService(redisAddr string, workflowRepo repository.WorkflowRepository) *SchedulerService {
    scheduler := asynq.NewScheduler(
        asynq.RedisClientOpt{Addr: redisAddr},
        &asynq.SchedulerOpts{
            Location: time.UTC,
        },
    )

    return &SchedulerService{
        workflowRepo: workflowRepo,
        asynqClient:  asynq.NewClient(asynq.RedisClientOpt{Addr: redisAddr}),
        scheduler:    scheduler,
    }
}

// Register all scheduled workflows
func (s *SchedulerService) RegisterScheduledWorkflows(ctx context.Context) error {
    workflows, err := s.workflowRepo.FindByTriggerType(ctx, TriggerScheduled)
    if err != nil {
        return err
    }

    for _, workflow := range workflows {
        if workflow.Status != WorkflowStatusPublished {
            continue
        }

        cronExpr := workflow.Trigger.Config["cron"].(string)

        payload, _ := json.Marshal(TriggerWorkflowPayload{
            WorkflowID: workflow.ID,
        })

        task := asynq.NewTask(TaskTypeScheduledRun, payload)

        _, err := s.scheduler.Register(cronExpr, task,
            asynq.Queue("default"),
            asynq.TaskID("scheduled:"+workflow.ID),
        )
        if err != nil {
            log.Error("Failed to register scheduled workflow", "id", workflow.ID, "error", err)
        }
    }

    return nil
}

func (s *SchedulerService) Start() error {
    return s.scheduler.Start()
}

func (s *SchedulerService) Stop() {
    s.scheduler.Shutdown()
}
```

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| **Workflows (Visual)** | | |
| POST | `/projects/:pid/workflows` | Create workflow |
| GET | `/projects/:pid/workflows` | List workflows |
| GET | `/workflows/:id` | Get workflow |
| PATCH | `/workflows/:id` | Update workflow |
| DELETE | `/workflows/:id` | Delete workflow |
| POST | `/workflows/:id/publish` | Publish workflow |
| POST | `/workflows/:id/disable` | Disable workflow |
| | | |
| **Automations (Simplified)** | | |
| POST | `/projects/:pid/automations` | Create automation (2-node workflow) |
| GET | `/projects/:pid/automations` | List automations |
| GET | `/automations/:id` | Get automation |
| PATCH | `/automations/:id` | Update automation |
| DELETE | `/automations/:id` | Delete automation |
| POST | `/automations/:id/enable` | Enable (publish) |
| POST | `/automations/:id/disable` | Disable |
| | | |
| **Executions** | | |
| POST | `/workflows/:id/run` | Start execution |
| GET | `/workflows/:id/executions` | List executions |
| GET | `/executions/:id` | Get execution details |
| POST | `/executions/:id/cancel` | Cancel execution |
| | | |
| **Tasks** | | |
| GET | `/my/tasks` | Get my pending tasks |
| POST | `/tasks/:id/complete` | Complete task |
| POST | `/tasks/:id/approve` | Approve |
| POST | `/tasks/:id/reject` | Reject |
