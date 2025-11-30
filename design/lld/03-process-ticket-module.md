# Process & Ticket Module

## Concept Model

```
PROCESS (Template)                 TICKET (Instance)
──────────────────                 ─────────────────
"Deployment Request"        ───►   "DEP-042: Deploy v2.1 to prod"
"Bug Report"                ───►   "BUG-108: Login button broken"
"Leave Request"             ───►   "LEA-015: Annual leave - John"

A Process defines:                 A Ticket is:
• Stages (workflow states)         • Single instance of a process
• Form fields                      • Has data from form
• Linked workflows                 • Moves through stages
• Automations                      • Tracked via comments/activity
```

## Domain Models

### Project

```go
// internal/domain/project.go

type Project struct {
    ID          string    `bson:"_id"`
    Name        string    `bson:"name"`
    Key         string    `bson:"key"`         // e.g., "DEVOPS"
    Description string    `bson:"description"`
    Icon        string    `bson:"icon"`
    Color       string    `bson:"color"`
    Version     int64     `bson:"version"`     // Optimistic locking
    CreatedBy   string    `bson:"created_by"`
    CreatedAt   time.Time `bson:"created_at"`
    UpdatedAt   time.Time `bson:"updated_at"`
}

type ProjectMember struct {
    ID        string      `bson:"_id"`
    ProjectID string      `bson:"project_id"`
    UserID    string      `bson:"user_id"`
    Role      ProjectRole `bson:"role"`        // admin, member, viewer
    JoinedAt  time.Time   `bson:"joined_at"`
}

type ProjectRole string
const (
    ProjectRoleAdmin  ProjectRole = "admin"
    ProjectRoleMember ProjectRole = "member"
    ProjectRoleViewer ProjectRole = "viewer"
)
```

### Process

```go
// internal/domain/process.go

type Process struct {
    ID          string          `bson:"_id"`
    ProjectID   string          `bson:"project_id"`
    Name        string          `bson:"name"`
    Description string          `bson:"description"`
    Prefix      string          `bson:"prefix"`     // e.g., "DEP"
    Icon        string          `bson:"icon"`
    Color       string          `bson:"color"`
    Status      ProcessStatus   `bson:"status"`     // draft, published
    Stages      []Stage         `bson:"stages"`
    FormID      string          `bson:"form_id"`    // Linked form
    Settings    ProcessSettings `bson:"settings"`
    Counter     int64           `bson:"counter"`    // Auto-increment
    Version     int64           `bson:"version"`    // Optimistic locking
    CreatedBy   string          `bson:"created_by"`
    CreatedAt   time.Time       `bson:"created_at"`
    UpdatedAt   time.Time       `bson:"updated_at"`
}

type ProcessStatus string
const (
    ProcessStatusDraft     ProcessStatus = "draft"
    ProcessStatusPublished ProcessStatus = "published"
)

type Stage struct {
    ID         string `bson:"id"`
    Name       string `bson:"name"`
    Color      string `bson:"color"`
    Order      int    `bson:"order"`
    IsInitial  bool   `bson:"is_initial"`   // Entry stage
    IsTerminal bool   `bson:"is_terminal"`  // End stage
    WorkflowID string `bson:"workflow_id"`  // Trigger workflow on entry
}

type ProcessSettings struct {
    AllowEditAfterSubmit bool `bson:"allow_edit_after_submit"`
    RequireAssignee      bool `bson:"require_assignee"`
    SLAHours             int  `bson:"sla_hours"`
}
```

### Ticket

```go
// internal/domain/ticket.go

type Ticket struct {
    ID          string                 `bson:"_id"`
    ProjectID   string                 `bson:"project_id"`
    ProcessID   string                 `bson:"process_id"`
    Number      int64                  `bson:"number"`      // 42
    Key         string                 `bson:"key"`         // "DEP-042"
    Title       string                 `bson:"title"`
    StageID     string                 `bson:"stage_id"`
    Priority    Priority               `bson:"priority"`
    Data        map[string]interface{} `bson:"data"`        // Form data
    CreatedBy   string                 `bson:"created_by"`
    AssigneeID  string                 `bson:"assignee_id"`
    Watchers    []string               `bson:"watchers"`
    DueDate     *time.Time             `bson:"due_date"`
    CompletedAt *time.Time             `bson:"completed_at"`
    Version     int64                  `bson:"version"`     // Optimistic locking
    CreatedAt   time.Time              `bson:"created_at"`
    UpdatedAt   time.Time              `bson:"updated_at"`
}

type Priority string
const (
    PriorityLow      Priority = "low"
    PriorityMedium   Priority = "medium"
    PriorityHigh     Priority = "high"
    PriorityCritical Priority = "critical"
)
```

### Comment & Activity

```go
// internal/domain/comment.go

type Comment struct {
    ID        string    `bson:"_id"`
    TicketID  string    `bson:"ticket_id"`
    ParentID  string    `bson:"parent_id"`    // For threaded replies
    AuthorID  string    `bson:"author_id"`
    Content   string    `bson:"content"`      // Markdown
    IsEdited  bool      `bson:"is_edited"`
    CreatedAt time.Time `bson:"created_at"`
    UpdatedAt time.Time `bson:"updated_at"`
}

type Activity struct {
    ID        string                 `bson:"_id"`
    TicketID  string                 `bson:"ticket_id"`
    ActorID   string                 `bson:"actor_id"`
    Action    ActivityAction         `bson:"action"`
    Field     string                 `bson:"field"`
    OldValue  interface{}            `bson:"old_value"`
    NewValue  interface{}            `bson:"new_value"`
    Metadata  map[string]interface{} `bson:"metadata"`
    CreatedAt time.Time              `bson:"created_at"`
}

type ActivityAction string
const (
    ActionCreated       ActivityAction = "created"
    ActionUpdated       ActivityAction = "updated"
    ActionStageChanged  ActivityAction = "stage_changed"
    ActionAssigned      ActivityAction = "assigned"
    ActionCommented     ActivityAction = "commented"
    ActionAttachment    ActivityAction = "attachment"
)
```

## Service Interfaces

```go
// internal/service/project/service.go

type ProjectService interface {
    Create(ctx context.Context, input CreateProjectInput) (*Project, error)
    Get(ctx context.Context, id string) (*Project, error)
    List(ctx context.Context) ([]Project, error)
    Update(ctx context.Context, id string, version int64, input UpdateProjectInput) (*Project, error)
    Delete(ctx context.Context, id string) error

    // Members
    AddMember(ctx context.Context, projectID, userID string, role ProjectRole) error
    RemoveMember(ctx context.Context, projectID, userID string) error
    UpdateMemberRole(ctx context.Context, projectID, userID string, role ProjectRole) error
    GetMembers(ctx context.Context, projectID string) ([]ProjectMember, error)
    GetUserProjects(ctx context.Context, userID string) ([]Project, error)
}

// internal/service/process/service.go

type ProcessService interface {
    Create(ctx context.Context, input CreateProcessInput) (*Process, error)
    Get(ctx context.Context, id string) (*Process, error)
    List(ctx context.Context, projectID string) ([]Process, error)
    Update(ctx context.Context, id string, version int64, input UpdateProcessInput) (*Process, error)
    Delete(ctx context.Context, id string) error
    Publish(ctx context.Context, id string, version int64) (*Process, error)

    // Stages
    AddStage(ctx context.Context, processID string, version int64, stage Stage) (*Process, error)
    UpdateStage(ctx context.Context, processID, stageID string, version int64, input UpdateStageInput) (*Process, error)
    RemoveStage(ctx context.Context, processID, stageID string, version int64) (*Process, error)
    ReorderStages(ctx context.Context, processID string, version int64, order []string) (*Process, error)
}

// internal/service/ticket/service.go

type TicketService interface {
    // CRUD
    Create(ctx context.Context, input CreateTicketInput) (*Ticket, error)
    Get(ctx context.Context, id string) (*Ticket, error)
    GetByKey(ctx context.Context, key string) (*Ticket, error)
    Update(ctx context.Context, id string, version int64, input UpdateTicketInput) (*Ticket, error)
    Delete(ctx context.Context, id string) error

    // Queries
    List(ctx context.Context, filter TicketFilter) (*TicketPage, error)
    GetKanban(ctx context.Context, processID string) (*KanbanView, error)
    Search(ctx context.Context, projectID, query string) ([]Ticket, error)

    // Actions (return updated ticket with new version)
    ChangeStage(ctx context.Context, id, stageID string, version int64) (*Ticket, error)
    Assign(ctx context.Context, id, userID string, version int64) (*Ticket, error)
    AddWatcher(ctx context.Context, id, userID string) error
    RemoveWatcher(ctx context.Context, id, userID string) error

    // Comments
    AddComment(ctx context.Context, ticketID string, input CommentInput) (*Comment, error)
    UpdateComment(ctx context.Context, commentID, content string) error
    DeleteComment(ctx context.Context, commentID string) error
    GetComments(ctx context.Context, ticketID string) ([]Comment, error)

    // Activity
    GetActivity(ctx context.Context, ticketID string, limit int) ([]Activity, error)
}
```

## Repository Interfaces

Repository methods accept `context.Context` which can carry `mongo.SessionContext` for transactions:

```go
// internal/repository/interfaces.go

// TicketRepository defines ticket data access methods
type TicketRepository interface {
    // Create inserts a new ticket (uses session from context if present)
    Create(ctx context.Context, ticket *Ticket) error

    // FindByID retrieves ticket by ID
    FindByID(ctx context.Context, id string) (*Ticket, error)

    // Update updates ticket (standard update without version check)
    Update(ctx context.Context, ticket *Ticket) error

    // UpdateWithVersion performs optimistic locking update
    UpdateWithVersion(ctx context.Context, ticket *Ticket, expectedVersion int64) error

    // Delete removes a ticket
    Delete(ctx context.Context, id string) error

    // Query methods
    FindByProcess(ctx context.Context, processID string, opts QueryOptions) ([]*Ticket, int64, error)
    FindByKey(ctx context.Context, key string) (*Ticket, error)
    Aggregate(ctx context.Context, pipeline mongo.Pipeline) (*mongo.Cursor, error)
}

// ProcessRepository defines process data access methods
type ProcessRepository interface {
    Create(ctx context.Context, process *Process) error
    FindByID(ctx context.Context, id string) (*Process, error)
    Update(ctx context.Context, process *Process) error
    UpdateWithVersion(ctx context.Context, process *Process, expectedVersion int64) error
    Delete(ctx context.Context, id string) error

    // IncrementCounter atomically increments and returns the next ticket number
    IncrementCounter(ctx context.Context, processID string) (int64, error)

    // FindByProject returns all processes for a project
    FindByProject(ctx context.Context, projectID string) ([]*Process, error)
}

// ActivityRepository defines activity log data access
type ActivityRepository interface {
    Create(ctx context.Context, activity *Activity) error
    FindByTicket(ctx context.Context, ticketID string, limit int) ([]*Activity, error)
}
```

### Transactional Repository Implementation

```go
// internal/repository/mongo/ticket.go

type ticketRepo struct {
    collection *mongo.Collection
}

// Create leverages session from context if available (for transactions)
func (r *ticketRepo) Create(ctx context.Context, ticket *Ticket) error {
    ticket.Version = 1  // Initialize version
    ticket.CreatedAt = time.Now()
    ticket.UpdatedAt = time.Now()

    // If ctx is a mongo.SessionContext, this runs within the transaction
    _, err := r.collection.InsertOne(ctx, ticket)
    return err
}

// UpdateWithVersion performs optimistic locking
func (r *ticketRepo) UpdateWithVersion(ctx context.Context,
                                        ticket *Ticket,
                                        expectedVersion int64) error {

    // Uses ctx which may be a SessionContext for transactions
    result, err := r.collection.UpdateOne(
        ctx,
        bson.M{
            "_id":     ticket.ID,
            "version": expectedVersion,
        },
        bson.M{
            "$set": bson.M{
                "title":       ticket.Title,
                "stage_id":    ticket.StageID,
                "priority":    ticket.Priority,
                "data":        ticket.Data,
                "assignee_id": ticket.AssigneeID,
                "due_date":    ticket.DueDate,
                "updated_at":  time.Now(),
            },
            "$inc": bson.M{"version": 1},
        },
    )

    if err != nil {
        return err
    }
    if result.MatchedCount == 0 {
        return ErrVersionConflict
    }

    ticket.Version = expectedVersion + 1
    return nil
}
```

### Transaction Helper

```go
// internal/repository/mongo/transaction.go

// WithTransaction executes fn within a MongoDB transaction
func WithTransaction(ctx context.Context, client *mongo.Client, fn func(ctx mongo.SessionContext) error) error {
    session, err := client.StartSession()
    if err != nil {
        return err
    }
    defer session.EndSession(ctx)

    _, err = session.WithTransaction(ctx, func(sessionCtx mongo.SessionContext) (interface{}, error) {
        return nil, fn(sessionCtx)
    })
    return err
}

// Usage in service layer:
func (s *ticketService) Create(ctx context.Context, input CreateTicketInput) (*Ticket, error) {
    // ... validation ...

    var ticket *Ticket
    err := mongo.WithTransaction(ctx, s.mongoClient, func(sessionCtx mongo.SessionContext) error {
        // All repository calls use sessionCtx - they run in the transaction
        number, err := s.processRepo.IncrementCounter(sessionCtx, process.ID)
        if err != nil {
            return err
        }

        ticket = &Ticket{...}
        if err := s.ticketRepo.Create(sessionCtx, ticket); err != nil {
            return err
        }

        activity := &Activity{...}
        return s.activityRepo.Create(sessionCtx, activity)
    })

    if err != nil {
        return nil, err
    }

    // Publish event outside transaction (best effort)
    s.eventBus.Publish(ctx, eventbus.Event{...})

    return ticket, nil
}
```

## Implementation

### Optimistic Locking

Prevents "last write wins" scenarios where concurrent edits overwrite each other:

```go
// internal/repository/interfaces.go

// ErrVersionConflict is returned when optimistic locking fails
var ErrVersionConflict = errors.New("version conflict: resource was modified")

// internal/repository/mongo/ticket.go

func (r *ticketRepo) UpdateWithVersion(ctx context.Context,
                                        ticket *Ticket,
                                        expectedVersion int64) error {

    result, err := r.collection.UpdateOne(
        ctx,
        bson.M{
            "_id":     ticket.ID,
            "version": expectedVersion,  // Only update if version matches
        },
        bson.M{
            "$set": bson.M{
                "title":       ticket.Title,
                "stage_id":    ticket.StageID,
                "priority":    ticket.Priority,
                "data":        ticket.Data,
                "assignee_id": ticket.AssigneeID,
                "due_date":    ticket.DueDate,
                "updated_at":  time.Now(),
            },
            "$inc": bson.M{
                "version": 1,  // Increment version on successful update
            },
        },
    )

    if err != nil {
        return err
    }

    if result.MatchedCount == 0 {
        return ErrVersionConflict
    }

    ticket.Version = expectedVersion + 1
    return nil
}
```

**Service Layer Usage:**

```go
func (s *ticketService) Update(ctx context.Context,
                                id string,
                                version int64,
                                input UpdateTicketInput) (*Ticket, error) {

    ticket, err := s.ticketRepo.FindByID(ctx, id)
    if err != nil {
        return nil, err
    }

    // Apply updates
    if input.Title != nil {
        ticket.Title = *input.Title
    }
    if input.Priority != nil {
        ticket.Priority = *input.Priority
    }
    // ... other fields

    // Validate against form schema
    if err := s.validator.ValidateTicketData(ctx, process.FormID, ticket.Data); err != nil {
        return nil, err
    }

    // Update with optimistic locking
    if err := s.ticketRepo.UpdateWithVersion(ctx, ticket, version); err != nil {
        if errors.Is(err, repository.ErrVersionConflict) {
            return nil, &ConflictError{
                Message: "Ticket was modified by another user",
                CurrentVersion: ticket.Version,
            }
        }
        return nil, err
    }

    return ticket, nil
}
```

**Handler Layer (HTTP):**

```go
// internal/handler/ticket.go

func (h *TicketHandler) Update(w http.ResponseWriter, r *http.Request) {
    id := chi.URLParam(r, "id")

    // Version can come from header or body
    version, err := strconv.ParseInt(r.Header.Get("If-Match"), 10, 64)
    if err != nil {
        // Fallback to body
        var input struct {
            Version  int64 `json:"version"`
            // ... other fields
        }
        // ...
        version = input.Version
    }

    ticket, err := h.ticketService.Update(r.Context(), id, version, input)
    if err != nil {
        var conflictErr *ConflictError
        if errors.As(err, &conflictErr) {
            w.Header().Set("ETag", fmt.Sprintf("%d", conflictErr.CurrentVersion))
            respondError(w, http.StatusConflict, "CONFLICT", err.Error())
            return
        }
        // ... handle other errors
    }

    // Return new version in response
    w.Header().Set("ETag", fmt.Sprintf("%d", ticket.Version))
    respondJSON(w, http.StatusOK, ticket)
}
```

### Schema-First Validation

Before creating or updating tickets, validate the `Data` field against the linked Form schema:

```go
// internal/service/ticket/validator.go

type TicketValidator struct {
    formRepo repository.FormRepository
}

// ValidateTicketData validates ticket data against form schema
func (v *TicketValidator) ValidateTicketData(ctx context.Context,
                                              formID string,
                                              data map[string]interface{}) error {

    form, err := v.formRepo.FindByID(ctx, formID)
    if err != nil {
        return fmt.Errorf("form not found: %w", err)
    }

    var errors []ValidationError

    for _, field := range form.Fields {
        value := data[field.Name]

        // Check required
        if field.Required && isEmpty(value) {
            errors = append(errors, ValidationError{
                Field:   field.Name,
                Message: fmt.Sprintf("%s is required", field.Label),
            })
            continue
        }

        // Type validation
        if err := v.validateFieldType(field, value); err != nil {
            errors = append(errors, *err)
        }

        // Custom validation rules
        if field.Validation != nil {
            if err := v.validateFieldRules(field, value); err != nil {
                errors = append(errors, *err)
            }
        }
    }

    if len(errors) > 0 {
        return &ValidationErrors{Errors: errors}
    }

    return nil
}

func (v *TicketValidator) validateFieldType(field Field, value interface{}) *ValidationError {
    if value == nil {
        return nil
    }

    switch field.Type {
    case FieldTypeEmail:
        if str, ok := value.(string); ok && str != "" {
            if !isValidEmail(str) {
                return &ValidationError{Field: field.Name, Message: "Invalid email format"}
            }
        }
    case FieldTypeNumber:
        if _, ok := toFloat64(value); !ok {
            return &ValidationError{Field: field.Name, Message: "Must be a number"}
        }
    case FieldTypeSelect, FieldTypeRadio:
        if str, ok := value.(string); ok {
            valid := false
            for _, opt := range field.Options {
                if opt.Value == str {
                    valid = true
                    break
                }
            }
            if !valid {
                return &ValidationError{Field: field.Name, Message: "Invalid option"}
            }
        }
    }
    return nil
}
```

### Create Ticket (with Transaction & Validation)

```go
func (s *ticketService) Create(ctx context.Context,
                                input CreateTicketInput) (*Ticket, error) {

    // 1. Get process
    process, err := s.processRepo.FindByID(ctx, input.ProcessID)
    if err != nil {
        return nil, err
    }

    // 2. SCHEMA-FIRST VALIDATION: Validate data against form
    if process.FormID != "" {
        if err := s.validator.ValidateTicketData(ctx, process.FormID, input.Data); err != nil {
            return nil, err
        }
    }

    // 3. Find initial stage
    var initialStage *Stage
    for _, stage := range process.Stages {
        if stage.IsInitial {
            initialStage = &stage
            break
        }
    }

    user := middleware.GetUserFromContext(ctx)

    // 4. USE MONGODB TRANSACTION for atomic operations
    var ticket *Ticket
    err = s.mongoClient.UseSession(ctx, func(sessionCtx mongo.SessionContext) error {
        // Start transaction
        if err := sessionCtx.StartTransaction(); err != nil {
            return err
        }

        // Generate ticket number (atomic increment within transaction)
        number, err := s.processRepo.IncrementCounter(sessionCtx, process.ID)
        if err != nil {
            sessionCtx.AbortTransaction(sessionCtx)
            return err
        }

        // Create ticket
        ticket = &Ticket{
            ID:        utils.NewID(),
            ProjectID: process.ProjectID,
            ProcessID: process.ID,
            Number:    number,
            Key:       fmt.Sprintf("%s-%d", process.Prefix, number),
            Title:     input.Title,
            StageID:   initialStage.ID,
            Priority:  input.Priority,
            Data:      input.Data,
            CreatedBy: user.ID,
            Watchers:  []string{user.ID},
            CreatedAt: time.Now(),
            UpdatedAt: time.Now(),
        }

        if err := s.ticketRepo.Create(sessionCtx, ticket); err != nil {
            sessionCtx.AbortTransaction(sessionCtx)
            return err
        }

        // Create activity record (within same transaction)
        activity := &Activity{
            ID:        utils.NewID(),
            TicketID:  ticket.ID,
            ActorID:   user.ID,
            Action:    ActionCreated,
            CreatedAt: time.Now(),
        }
        if err := s.activityRepo.Create(sessionCtx, activity); err != nil {
            sessionCtx.AbortTransaction(sessionCtx)
            return err
        }

        // Commit transaction
        return sessionCtx.CommitTransaction(sessionCtx)
    })

    if err != nil {
        return nil, err
    }

    // 5. Publish event to Redis Streams (outside transaction - best effort)
    s.eventBus.Publish(ctx, Event{
        Type:      "ticket.created",
        TicketID:  ticket.ID,
        ProjectID: ticket.ProjectID,
        ProcessID: ticket.ProcessID,
        ActorID:   user.ID,
        Data:      map[string]interface{}{"ticket": ticket},
    })

    return ticket, nil
}
```

### Change Stage (with Transaction)

```go
func (s *ticketService) ChangeStage(ctx context.Context,
                                     id, stageID string) (*Ticket, error) {

    // 1. Get ticket and process (reads can be outside transaction)
    ticket, err := s.ticketRepo.FindByID(ctx, id)
    if err != nil {
        return nil, err
    }

    oldStageID := ticket.StageID

    process, err := s.processRepo.FindByID(ctx, ticket.ProcessID)
    if err != nil {
        return nil, err
    }

    // 2. Validate stage exists
    var newStage *Stage
    for _, stage := range process.Stages {
        if stage.ID == stageID {
            newStage = &stage
            break
        }
    }
    if newStage == nil {
        return nil, ErrInvalidStage
    }

    user := middleware.GetUserFromContext(ctx)

    // 3. USE MONGODB TRANSACTION for atomic update + activity
    err = s.mongoClient.UseSession(ctx, func(sessionCtx mongo.SessionContext) error {
        if err := sessionCtx.StartTransaction(); err != nil {
            return err
        }

        // Update ticket
        ticket.StageID = stageID
        ticket.UpdatedAt = time.Now()

        if newStage.IsTerminal {
            now := time.Now()
            ticket.CompletedAt = &now
        }

        if err := s.ticketRepo.Update(sessionCtx, ticket); err != nil {
            sessionCtx.AbortTransaction(sessionCtx)
            return err
        }

        // Create activity record (within same transaction)
        activity := &Activity{
            ID:        utils.NewID(),
            TicketID:  ticket.ID,
            ActorID:   user.ID,
            Action:    ActionStageChanged,
            OldValue:  oldStageID,
            NewValue:  stageID,
            CreatedAt: time.Now(),
        }
        if err := s.activityRepo.Create(sessionCtx, activity); err != nil {
            sessionCtx.AbortTransaction(sessionCtx)
            return err
        }

        return sessionCtx.CommitTransaction(sessionCtx)
    })

    if err != nil {
        return nil, err
    }

    // 4. Publish event to Redis Streams (outside transaction - best effort)
    s.eventBus.Publish(ctx, eventbus.Event{
        Type:      eventbus.EventTicketStageChanged,
        TicketID:  ticket.ID,
        ProjectID: ticket.ProjectID,
        ProcessID: ticket.ProcessID,
        ActorID:   user.ID,
        Data: map[string]interface{}{
            "old_stage": oldStageID,
            "new_stage": stageID,
        },
    })

    // Note: Stage workflow triggers are handled by the Trigger Evaluator
    // which listens to ticket.stage_changed events. No need to publish
    // a separate workflow.trigger event.

    return ticket, nil
}
```

### Kanban View Query

```go
func (s *ticketService) GetKanban(ctx context.Context,
                                   processID string) (*KanbanView, error) {

    // Aggregate tickets grouped by stage
    pipeline := mongo.Pipeline{
        {{"$match", bson.M{"process_id": processID}}},
        {{"$group", bson.M{
            "_id":     "$stage_id",
            "tickets": bson.M{"$push": "$$ROOT"},
            "count":   bson.M{"$sum": 1},
        }}},
    }

    cursor, err := s.ticketRepo.Aggregate(ctx, pipeline)
    if err != nil {
        return nil, err
    }

    var results []struct {
        StageID string   `bson:"_id"`
        Tickets []Ticket `bson:"tickets"`
        Count   int      `bson:"count"`
    }
    cursor.All(ctx, &results)

    // Build kanban view
    kanban := &KanbanView{
        Columns: make(map[string]KanbanColumn),
    }
    for _, r := range results {
        kanban.Columns[r.StageID] = KanbanColumn{
            Tickets: r.Tickets,
            Count:   r.Count,
        }
    }

    return kanban, nil
}
```

## Event Bus Integration

The Ticket service publishes events to the **Redis Streams Event Bus** (see [Workflow Engine LLD](./05-workflow-engine.md#redis-streams-event-bus) for full implementation).

### Event Types Published by Ticket Service

```go
// Event types (defined in internal/service/eventbus/events.go)
const (
    EventTicketCreated      = "ticket.created"
    EventTicketUpdated      = "ticket.updated"
    EventTicketStageChanged = "ticket.stage_changed"
    EventTicketAssigned     = "ticket.assigned"
    EventTicketDeleted      = "ticket.deleted"
)
```

### Publishing Pattern

Events are published **outside** the MongoDB transaction to ensure:
1. Database writes are committed before events are sent
2. Event failures don't rollback successful DB operations
3. Events can be retried independently

```go
// Pattern used in service methods:

// 1. Execute MongoDB transaction
err = s.mongoClient.UseSession(ctx, func(sessionCtx mongo.SessionContext) error {
    // ... atomic operations ...
    return sessionCtx.CommitTransaction(sessionCtx)
})

if err != nil {
    return nil, err
}

// 2. Publish event AFTER transaction succeeds (best effort)
s.eventBus.Publish(ctx, eventbus.Event{
    Type:      eventbus.EventTicketCreated,
    TicketID:  ticket.ID,
    ProjectID: ticket.ProjectID,
    ProcessID: ticket.ProcessID,
    ActorID:   user.ID,
    Data:      map[string]interface{}{"ticket": ticket},
})
```

### Event Flow

```
┌─────────────────┐     ┌──────────────────┐     ┌───────────────────┐
│  Ticket Service │────►│  Redis Streams   │────►│ Trigger Evaluator │
│  (Publisher)    │     │  (flowpilot:     │     │ (Consumer)        │
│                 │     │   events)        │     │                   │
└─────────────────┘     └──────────────────┘     └─────────┬─────────┘
                                                           │
                                                           ▼
                                               ┌───────────────────┐
                                               │ Asynq Task Queue  │
                                               │ (Workflow Exec)   │
                                               └───────────────────┘
```

The **Trigger Evaluator** (part of the Unified Workflow Engine) listens to ticket events and triggers matching workflows based on their configured triggers.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/projects` | Create project |
| GET | `/projects` | List projects |
| GET | `/projects/:id` | Get project |
| PATCH | `/projects/:id` | Update project |
| DELETE | `/projects/:id` | Delete project |
| GET | `/projects/:id/members` | List members |
| POST | `/projects/:id/members` | Add member |
| DELETE | `/projects/:id/members/:uid` | Remove member |
| | | |
| POST | `/projects/:pid/processes` | Create process |
| GET | `/projects/:pid/processes` | List processes |
| GET | `/processes/:id` | Get process |
| PATCH | `/processes/:id` | Update process |
| POST | `/processes/:id/publish` | Publish process |
| | | |
| POST | `/processes/:pid/tickets` | Create ticket |
| GET | `/processes/:pid/tickets` | List tickets |
| GET | `/processes/:pid/tickets/kanban` | Get kanban view |
| GET | `/tickets/:id` | Get ticket |
| PATCH | `/tickets/:id` | Update ticket |
| DELETE | `/tickets/:id` | Delete ticket |
| POST | `/tickets/:id/stage` | Change stage |
| POST | `/tickets/:id/assign` | Assign user |
| | | |
| GET | `/tickets/:id/comments` | Get comments |
| POST | `/tickets/:id/comments` | Add comment |
| PATCH | `/comments/:id` | Update comment |
| DELETE | `/comments/:id` | Delete comment |
| GET | `/tickets/:id/activity` | Get activity feed |
