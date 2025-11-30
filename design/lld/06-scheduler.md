# Scheduler Module

## Overview

The Scheduler module handles time-based workflow triggers using Asynq's built-in scheduler. It works with the Unified Workflow Engine to execute scheduled workflows and time-delayed tasks.

**Note:** Automations are now part of the Unified Workflow Engine (see `05-workflow-engine.md`). This module focuses purely on scheduling concerns.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      SCHEDULER ARCHITECTURE                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                  Asynq Scheduler                         │   │
│   │                                                          │   │
│   │  Cron Jobs:                                              │   │
│   │  ┌─────────────────────────────────────────────────┐    │   │
│   │  │ "0 9 * * 1-5"  → Daily Standup Workflow         │    │   │
│   │  │ "0 0 * * 0"    → Weekly Report Workflow         │    │   │
│   │  │ "*/15 * * * *" → SLA Check Workflow             │    │   │
│   │  └─────────────────────────────────────────────────┘    │   │
│   │                                                          │   │
│   └──────────────────────────┬──────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                  Asynq Task Queue                        │   │
│   │                                                          │   │
│   │  • workflow:scheduled    (cron-triggered workflows)     │   │
│   │  • workflow:delayed      (time-delayed nodes)           │   │
│   │  • workflow:due_date     (due date reminders)           │   │
│   │                                                          │   │
│   └──────────────────────────┬──────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │              Unified Workflow Engine                     │   │
│   │                                                          │   │
│   │  Executes workflows triggered by scheduler              │   │
│   │                                                          │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Domain Models

### Scheduled Task

```go
// internal/domain/schedule.go

type ScheduledTask struct {
    ID           string            `bson:"_id"`
    WorkflowID   string            `bson:"workflow_id"`
    Type         ScheduleType      `bson:"type"`
    Cron         string            `bson:"cron"`           // Cron expression
    Timezone     string            `bson:"timezone"`       // IANA timezone
    NextRunAt    time.Time         `bson:"next_run_at"`
    LastRunAt    *time.Time        `bson:"last_run_at"`
    Status       ScheduleStatus    `bson:"status"`
    RunCount     int64             `bson:"run_count"`
    FailCount    int64             `bson:"fail_count"`
    LastError    string            `bson:"last_error"`
    AsynqEntryID string            `bson:"asynq_entry_id"` // Asynq scheduler entry
    CreatedAt    time.Time         `bson:"created_at"`
    UpdatedAt    time.Time         `bson:"updated_at"`
}

type ScheduleType string
const (
    ScheduleTypeCron    ScheduleType = "cron"      // Regular cron schedule
    ScheduleTypeDueDate ScheduleType = "due_date"  // Ticket due date based
    ScheduleTypeOneTime ScheduleType = "one_time"  // Single execution
)

type ScheduleStatus string
const (
    ScheduleStatusActive   ScheduleStatus = "active"
    ScheduleStatusPaused   ScheduleStatus = "paused"
    ScheduleStatusDisabled ScheduleStatus = "disabled"
)
```

### Due Date Reminder

```go
type DueDateReminder struct {
    ID          string    `bson:"_id"`
    TicketID    string    `bson:"ticket_id"`
    WorkflowID  string    `bson:"workflow_id"`
    TriggerAt   time.Time `bson:"trigger_at"`    // When to trigger
    Offset      int       `bson:"offset"`        // Hours before/after
    Before      bool      `bson:"before"`        // Before or after due date
    Status      string    `bson:"status"`        // pending, triggered, cancelled
    AsynqTaskID string    `bson:"asynq_task_id"`
    CreatedAt   time.Time `bson:"created_at"`
}
```

## Service Interface

```go
// internal/service/scheduler/service.go

type SchedulerService interface {
    // Lifecycle
    Start(ctx context.Context) error
    Stop() error

    // Scheduled workflows
    RegisterWorkflow(ctx context.Context, workflow *Workflow) error
    UnregisterWorkflow(ctx context.Context, workflowID string) error
    PauseWorkflow(ctx context.Context, workflowID string) error
    ResumeWorkflow(ctx context.Context, workflowID string) error

    // Due date reminders
    ScheduleDueDateReminder(ctx context.Context, ticket *Ticket, workflow *Workflow) error
    CancelDueDateReminder(ctx context.Context, ticketID, workflowID string) error

    // Delayed tasks (workflow delay nodes)
    ScheduleDelayedNode(ctx context.Context, executionID, nodeID string, delay time.Duration) error
    CancelDelayedNode(ctx context.Context, executionID, nodeID string) error

    // Queries
    GetScheduledTasks(ctx context.Context, projectID string) ([]ScheduledTask, error)
    GetUpcomingRuns(ctx context.Context, limit int) ([]ScheduledTask, error)
}
```

## Implementation

### Scheduler Service

```go
// internal/service/scheduler/impl.go

import "github.com/hibiken/asynq"

type schedulerService struct {
    scheduler    *asynq.Scheduler
    client       *asynq.Client
    workflowRepo repository.WorkflowRepository
    scheduleRepo repository.ScheduledTaskRepository
    reminderRepo repository.DueDateReminderRepository
}

func NewSchedulerService(
    redisAddr string,
    workflowRepo repository.WorkflowRepository,
    scheduleRepo repository.ScheduledTaskRepository,
    reminderRepo repository.DueDateReminderRepository,
) *schedulerService {
    scheduler := asynq.NewScheduler(
        asynq.RedisClientOpt{Addr: redisAddr},
        &asynq.SchedulerOpts{
            Location: time.UTC,
            Logger:   newAsynqLogger(),
        },
    )

    client := asynq.NewClient(asynq.RedisClientOpt{Addr: redisAddr})

    return &schedulerService{
        scheduler:    scheduler,
        client:       client,
        workflowRepo: workflowRepo,
        scheduleRepo: scheduleRepo,
        reminderRepo: reminderRepo,
    }
}

func (s *schedulerService) Start(ctx context.Context) error {
    // Register all active scheduled workflows
    if err := s.registerAllWorkflows(ctx); err != nil {
        return fmt.Errorf("register workflows: %w", err)
    }

    // Start the scheduler
    return s.scheduler.Start()
}

func (s *schedulerService) Stop() error {
    s.scheduler.Shutdown()
    s.client.Close()
    return nil
}

// Register all scheduled workflows on startup
func (s *schedulerService) registerAllWorkflows(ctx context.Context) error {
    workflows, err := s.workflowRepo.FindByTriggerType(ctx, TriggerScheduled)
    if err != nil {
        return err
    }

    for _, workflow := range workflows {
        if workflow.Status != WorkflowStatusPublished {
            continue
        }
        if err := s.RegisterWorkflow(ctx, &workflow); err != nil {
            log.Error("Failed to register workflow", "id", workflow.ID, "error", err)
        }
    }

    return nil
}
```

### Workflow Registration

```go
func (s *schedulerService) RegisterWorkflow(ctx context.Context, workflow *Workflow) error {
    if workflow.Trigger.Type != TriggerScheduled {
        return nil // Not a scheduled workflow
    }

    cronExpr := workflow.Trigger.Config["cron"].(string)
    timezone := workflow.Trigger.Config["timezone"]
    if timezone == nil {
        timezone = "UTC"
    }

    // Load timezone
    loc, err := time.LoadLocation(timezone.(string))
    if err != nil {
        loc = time.UTC
    }

    // Create Asynq task
    payload, _ := json.Marshal(TriggerWorkflowPayload{
        WorkflowID: workflow.ID,
    })
    task := asynq.NewTask(TaskTypeScheduledRun, payload)

    // Register with scheduler
    entryID, err := s.scheduler.Register(
        cronExpr,
        task,
        asynq.Queue("default"),
        asynq.TaskID("scheduled:"+workflow.ID),
        asynq.Timezone(loc),
    )
    if err != nil {
        return fmt.Errorf("register cron: %w", err)
    }

    // Save schedule record
    schedule := &ScheduledTask{
        ID:           utils.NewID(),
        WorkflowID:   workflow.ID,
        Type:         ScheduleTypeCron,
        Cron:         cronExpr,
        Timezone:     timezone.(string),
        NextRunAt:    calculateNextRun(cronExpr, loc),
        Status:       ScheduleStatusActive,
        AsynqEntryID: entryID,
        CreatedAt:    time.Now(),
        UpdatedAt:    time.Now(),
    }

    return s.scheduleRepo.Upsert(ctx, schedule)
}

func (s *schedulerService) UnregisterWorkflow(ctx context.Context, workflowID string) error {
    schedule, err := s.scheduleRepo.FindByWorkflowID(ctx, workflowID)
    if err != nil {
        return err
    }

    // Unregister from Asynq scheduler
    if err := s.scheduler.Unregister(schedule.AsynqEntryID); err != nil {
        log.Warn("Failed to unregister from scheduler", "error", err)
    }

    // Update status
    schedule.Status = ScheduleStatusDisabled
    return s.scheduleRepo.Update(ctx, schedule)
}

func (s *schedulerService) PauseWorkflow(ctx context.Context, workflowID string) error {
    schedule, err := s.scheduleRepo.FindByWorkflowID(ctx, workflowID)
    if err != nil {
        return err
    }

    if err := s.scheduler.Unregister(schedule.AsynqEntryID); err != nil {
        return err
    }

    schedule.Status = ScheduleStatusPaused
    schedule.UpdatedAt = time.Now()
    return s.scheduleRepo.Update(ctx, schedule)
}

func (s *schedulerService) ResumeWorkflow(ctx context.Context, workflowID string) error {
    workflow, err := s.workflowRepo.FindByID(ctx, workflowID)
    if err != nil {
        return err
    }
    return s.RegisterWorkflow(ctx, workflow)
}
```

### Due Date Reminders

```go
func (s *schedulerService) ScheduleDueDateReminder(ctx context.Context,
                                                    ticket *Ticket,
                                                    workflow *Workflow) error {
    if ticket.DueDate == nil {
        return nil // No due date
    }

    config := workflow.Trigger.Config
    offsetHours := int(config["offset"].(float64))
    before := config["when"].(string) == "before"

    // Calculate trigger time
    var triggerAt time.Time
    if before {
        triggerAt = ticket.DueDate.Add(-time.Duration(offsetHours) * time.Hour)
    } else {
        triggerAt = ticket.DueDate.Add(time.Duration(offsetHours) * time.Hour)
    }

    // Skip if already past
    if triggerAt.Before(time.Now()) {
        return nil
    }

    // Create delayed task
    payload, _ := json.Marshal(TriggerWorkflowPayload{
        WorkflowID: workflow.ID,
        TicketID:   ticket.ID,
    })

    task := asynq.NewTask(TaskTypeDueDateTrigger, payload)
    info, err := s.client.Enqueue(task,
        asynq.ProcessAt(triggerAt),
        asynq.TaskID(fmt.Sprintf("due_date:%s:%s", ticket.ID, workflow.ID)),
        asynq.Queue("default"),
    )
    if err != nil {
        return err
    }

    // Save reminder record
    reminder := &DueDateReminder{
        ID:          utils.NewID(),
        TicketID:    ticket.ID,
        WorkflowID:  workflow.ID,
        TriggerAt:   triggerAt,
        Offset:      offsetHours,
        Before:      before,
        Status:      "pending",
        AsynqTaskID: info.ID,
        CreatedAt:   time.Now(),
    }

    return s.reminderRepo.Create(ctx, reminder)
}

func (s *schedulerService) CancelDueDateReminder(ctx context.Context,
                                                  ticketID, workflowID string) error {
    reminder, err := s.reminderRepo.FindByTicketAndWorkflow(ctx, ticketID, workflowID)
    if err != nil {
        return err
    }

    // Cancel Asynq task
    if err := s.client.DeleteTask("default", reminder.AsynqTaskID); err != nil {
        log.Warn("Failed to delete Asynq task", "error", err)
    }

    reminder.Status = "cancelled"
    return s.reminderRepo.Update(ctx, reminder)
}
```

### Delayed Nodes (Workflow Delay)

```go
func (s *schedulerService) ScheduleDelayedNode(ctx context.Context,
                                                executionID, nodeID string,
                                                delay time.Duration) error {
    payload, _ := json.Marshal(ExecuteNodePayload{
        ExecutionID: executionID,
        NodeID:      nodeID,
    })

    task := asynq.NewTask(TaskTypeDelayedNode, payload)
    _, err := s.client.Enqueue(task,
        asynq.ProcessIn(delay),
        asynq.TaskID(fmt.Sprintf("delay:%s:%s", executionID, nodeID)),
        asynq.Queue("default"),
        asynq.MaxRetry(3),
    )

    return err
}

func (s *schedulerService) CancelDelayedNode(ctx context.Context,
                                              executionID, nodeID string) error {
    taskID := fmt.Sprintf("delay:%s:%s", executionID, nodeID)
    return s.client.DeleteTask("default", taskID)
}
```

## Task Handlers

```go
// internal/service/scheduler/handlers.go

type SchedulerTaskHandlers struct {
    workflowEngine *workflow.Engine
    scheduleRepo   repository.ScheduledTaskRepository
    reminderRepo   repository.DueDateReminderRepository
}

func (h *SchedulerTaskHandlers) HandleScheduledRun(ctx context.Context, t *asynq.Task) error {
    var payload TriggerWorkflowPayload
    if err := json.Unmarshal(t.Payload(), &payload); err != nil {
        return fmt.Errorf("unmarshal payload: %w", err)
    }

    // Start workflow execution
    _, err := h.workflowEngine.Start(ctx, payload.WorkflowID, payload.TicketID, &Event{
        Type: string(TriggerScheduled),
    })

    // Update schedule stats
    if schedule, _ := h.scheduleRepo.FindByWorkflowID(ctx, payload.WorkflowID); schedule != nil {
        now := time.Now()
        schedule.LastRunAt = &now
        schedule.RunCount++
        if err != nil {
            schedule.FailCount++
            schedule.LastError = err.Error()
        }
        schedule.NextRunAt = calculateNextRun(schedule.Cron,
            mustLoadLocation(schedule.Timezone))
        h.scheduleRepo.Update(ctx, schedule)
    }

    return err
}

func (h *SchedulerTaskHandlers) HandleDueDateTrigger(ctx context.Context, t *asynq.Task) error {
    var payload TriggerWorkflowPayload
    if err := json.Unmarshal(t.Payload(), &payload); err != nil {
        return fmt.Errorf("unmarshal payload: %w", err)
    }

    // Start workflow with ticket context
    _, err := h.workflowEngine.Start(ctx, payload.WorkflowID, payload.TicketID, &Event{
        Type:     string(TriggerDueDate),
        TicketID: payload.TicketID,
    })

    // Update reminder status
    if reminder, _ := h.reminderRepo.FindByTicketAndWorkflow(ctx, payload.TicketID, payload.WorkflowID); reminder != nil {
        reminder.Status = "triggered"
        h.reminderRepo.Update(ctx, reminder)
    }

    return err
}

func (h *SchedulerTaskHandlers) HandleDelayedNode(ctx context.Context, t *asynq.Task) error {
    var payload ExecuteNodePayload
    if err := json.Unmarshal(t.Payload(), &payload); err != nil {
        return fmt.Errorf("unmarshal payload: %w", err)
    }

    return h.workflowEngine.ExecuteNode(ctx, payload.ExecutionID, payload.NodeID)
}
```

## Cron Expression Examples

| Expression | Description |
|------------|-------------|
| `0 9 * * 1-5` | 9:00 AM on weekdays |
| `0 0 * * 0` | Midnight on Sunday |
| `*/15 * * * *` | Every 15 minutes |
| `0 0 1 * *` | First day of month |
| `0 8,17 * * *` | 8 AM and 5 PM daily |
| `30 4 * * 2,4` | 4:30 AM on Tue and Thu |

## Integration with Workflow Engine

The Scheduler integrates with the Unified Workflow Engine in two ways:

### 1. Scheduled Triggers
When a workflow has `trigger.type = "scheduled"`:
```go
// Workflow definition
{
    "trigger": {
        "type": "scheduled",
        "config": {
            "cron": "0 9 * * 1-5",
            "timezone": "America/New_York"
        }
    }
}
```

### 2. Delay Nodes
When a workflow contains a delay node:
```go
// Delay node in workflow
{
    "type": "delay",
    "config": {
        "duration": "2h",  // 2 hours
        "unit": "hours"
    }
}
```

The workflow engine calls `ScheduleDelayedNode()` and the node resumes after the delay.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/schedules` | List all scheduled tasks |
| GET | `/schedules/:id` | Get schedule details |
| POST | `/schedules/:id/pause` | Pause scheduled workflow |
| POST | `/schedules/:id/resume` | Resume scheduled workflow |
| GET | `/schedules/upcoming` | Get next N scheduled runs |

## Monitoring

Asynq provides a built-in web UI for monitoring:

```go
// Setup Asynq monitoring
import "github.com/hibiken/asynq/x/asynqmon"

func SetupAsynqMonitor(redisAddr string) http.Handler {
    h := asynqmon.New(asynqmon.Options{
        RootPath:     "/monitor",
        RedisConnOpt: asynq.RedisClientOpt{Addr: redisAddr},
    })
    return h
}
```

Access at: `http://localhost:8080/monitor`

Features:
- View queues and tasks
- Monitor retries and dead-letter queue
- See scheduler entries
- Real-time task processing stats
