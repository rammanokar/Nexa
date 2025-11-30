# Form Module

## Overview

The Form module provides a dynamic form builder with support for various field types, validation, and conditional logic.

## Domain Models

```go
// internal/domain/form.go

type Form struct {
    ID          string       `bson:"_id"`
    ProjectID   string       `bson:"project_id"`
    ProcessID   string       `bson:"process_id"`   // Linked process
    Name        string       `bson:"name"`
    Description string       `bson:"description"`
    Fields      []Field      `bson:"fields"`
    Logic       []LogicRule  `bson:"logic"`        // Conditional logic
    Settings    FormSettings `bson:"settings"`
    Status      FormStatus   `bson:"status"`       // draft, published
    Version     int64        `bson:"version"`      // Optimistic locking
    CreatedBy   string       `bson:"created_by"`
    CreatedAt   time.Time    `bson:"created_at"`
    UpdatedAt   time.Time    `bson:"updated_at"`
}

type FormStatus string
const (
    FormStatusDraft     FormStatus = "draft"
    FormStatusPublished FormStatus = "published"
)
```

## Field Types

```go
type Field struct {
    ID           string            `bson:"id"`
    Type         FieldType         `bson:"type"`
    Name         string            `bson:"name"`         // Internal key
    Label        string            `bson:"label"`        // Display label
    Placeholder  string            `bson:"placeholder"`
    Description  string            `bson:"description"`  // Help text
    Required     bool              `bson:"required"`
    Order        int               `bson:"order"`
    Options      []FieldOption     `bson:"options"`      // For select/radio
    Validation   *FieldValidation  `bson:"validation"`
    DefaultValue interface{}       `bson:"default_value"`
    Properties   map[string]interface{} `bson:"properties"` // Type-specific
}

type FieldType string
const (
    FieldTypeText        FieldType = "text"
    FieldTypeTextarea    FieldType = "textarea"
    FieldTypeNumber      FieldType = "number"
    FieldTypeEmail       FieldType = "email"
    FieldTypePhone       FieldType = "phone"
    FieldTypeURL         FieldType = "url"
    FieldTypeDate        FieldType = "date"
    FieldTypeDatetime    FieldType = "datetime"
    FieldTypeSelect      FieldType = "select"
    FieldTypeMultiSelect FieldType = "multiselect"
    FieldTypeRadio       FieldType = "radio"
    FieldTypeCheckbox    FieldType = "checkbox"
    FieldTypeFile        FieldType = "file"
    FieldTypeUser        FieldType = "user"       // User picker
    FieldTypeCurrency    FieldType = "currency"
    FieldTypeRating      FieldType = "rating"
)

type FieldOption struct {
    Value string `bson:"value"`
    Label string `bson:"label"`
    Color string `bson:"color"`  // Optional for visual distinction
}

type FieldValidation struct {
    Min       *float64 `bson:"min"`        // Number min
    Max       *float64 `bson:"max"`        // Number max
    MinLength *int     `bson:"min_length"` // Text min length
    MaxLength *int     `bson:"max_length"` // Text max length
    Pattern   string   `bson:"pattern"`    // Regex pattern
    Message   string   `bson:"message"`    // Custom error message
}
```

## Conditional Logic

```go
type LogicRule struct {
    ID          string    `bson:"id"`
    Type        LogicType `bson:"type"`         // show, hide, require
    TargetField string    `bson:"target_field"` // Field affected
    Condition   Condition `bson:"condition"`    // When to apply
}

type LogicType string
const (
    LogicTypeShow    LogicType = "show"
    LogicTypeHide    LogicType = "hide"
    LogicTypeRequire LogicType = "require"
)

type Condition struct {
    Field    string      `bson:"field"`
    Operator Operator    `bson:"operator"`
    Value    interface{} `bson:"value"`
    Logic    string      `bson:"logic"`    // "and" or "or"
    Children []Condition `bson:"children"` // Nested conditions
}

type Operator string
const (
    OpEquals       Operator = "eq"
    OpNotEquals    Operator = "neq"
    OpGreaterThan  Operator = "gt"
    OpLessThan     Operator = "lt"
    OpContains     Operator = "contains"
    OpStartsWith   Operator = "starts_with"
    OpEndsWith     Operator = "ends_with"
    OpIsEmpty      Operator = "is_empty"
    OpIsNotEmpty   Operator = "is_not_empty"
)

type FormSettings struct {
    SubmitButtonText string `bson:"submit_button_text"`
    SuccessMessage   string `bson:"success_message"`
    CreateTicket     bool   `bson:"create_ticket"`     // Auto-create ticket
    TitleField       string `bson:"title_field"`       // Field for title
}
```

## Service Interface

```go
type FormService interface {
    // CRUD
    Create(ctx context.Context, input CreateFormInput) (*Form, error)
    Get(ctx context.Context, id string) (*Form, error)
    GetForRender(ctx context.Context, id string) (*FormRenderData, error)
    List(ctx context.Context, projectID string) ([]Form, error)
    Update(ctx context.Context, id string, input UpdateFormInput) error
    Delete(ctx context.Context, id string) error
    Publish(ctx context.Context, id string) error

    // Fields
    AddField(ctx context.Context, formID string, field Field) error
    UpdateField(ctx context.Context, formID, fieldID string, field Field) error
    RemoveField(ctx context.Context, formID, fieldID string) error
    ReorderFields(ctx context.Context, formID string, order []string) error

    // Submission
    Submit(ctx context.Context, formID string, data map[string]interface{}) (*Ticket, error)
    ValidateSubmission(ctx context.Context, form *Form, data map[string]interface{}) []ValidationError
}

type FormRenderData struct {
    Form   *Form
    Fields []FieldRenderData
}

type FieldRenderData struct {
    Field
    Visible  bool `json:"visible"`
    Required bool `json:"required"`   // Dynamic based on logic
}

type ValidationError struct {
    Field   string `json:"field"`
    Message string `json:"message"`
}
```

## Validation Engine

```go
// internal/service/form/validator.go

type Validator struct{}

func (v *Validator) Validate(form *Form,
                              data map[string]interface{}) []ValidationError {

    var errors []ValidationError

    // Apply conditional logic to determine required fields
    logicEngine := NewLogicEngine()
    dynamicState := logicEngine.Evaluate(form.Logic, data)

    for _, field := range form.Fields {
        value := data[field.Name]

        // Skip hidden fields
        if dynamicState.IsHidden(field.ID) {
            continue
        }

        // Check required
        isRequired := field.Required || dynamicState.IsRequired(field.ID)
        if isRequired && isEmpty(value) {
            errors = append(errors, ValidationError{
                Field:   field.Name,
                Message: fmt.Sprintf("%s is required", field.Label),
            })
            continue
        }

        // Type-specific validation
        if err := v.validateField(field, value); err != nil {
            errors = append(errors, *err)
        }
    }

    return errors
}

func (v *Validator) validateField(field Field,
                                   value interface{}) *ValidationError {

    switch field.Type {

    case FieldTypeEmail:
        if str, ok := value.(string); ok && str != "" {
            if !isValidEmail(str) {
                return &ValidationError{
                    Field:   field.Name,
                    Message: "Invalid email format",
                }
            }
        }

    case FieldTypeNumber:
        if num, ok := toFloat64(value); ok {
            if field.Validation != nil {
                if field.Validation.Min != nil && num < *field.Validation.Min {
                    return &ValidationError{
                        Field:   field.Name,
                        Message: fmt.Sprintf("Must be at least %v", *field.Validation.Min),
                    }
                }
                if field.Validation.Max != nil && num > *field.Validation.Max {
                    return &ValidationError{
                        Field:   field.Name,
                        Message: fmt.Sprintf("Must be at most %v", *field.Validation.Max),
                    }
                }
            }
        }

    case FieldTypeText, FieldTypeTextarea:
        if str, ok := value.(string); ok && field.Validation != nil {
            if field.Validation.MinLength != nil && len(str) < *field.Validation.MinLength {
                return &ValidationError{
                    Field:   field.Name,
                    Message: fmt.Sprintf("Must be at least %d characters", *field.Validation.MinLength),
                }
            }
            if field.Validation.MaxLength != nil && len(str) > *field.Validation.MaxLength {
                return &ValidationError{
                    Field:   field.Name,
                    Message: fmt.Sprintf("Must be at most %d characters", *field.Validation.MaxLength),
                }
            }
            if field.Validation.Pattern != "" {
                matched, _ := regexp.MatchString(field.Validation.Pattern, str)
                if !matched {
                    return &ValidationError{
                        Field:   field.Name,
                        Message: field.Validation.Message,
                    }
                }
            }
        }

    case FieldTypeSelect, FieldTypeRadio:
        // Validate value is in options
        if str, ok := value.(string); ok && str != "" {
            valid := false
            for _, opt := range field.Options {
                if opt.Value == str {
                    valid = true
                    break
                }
            }
            if !valid {
                return &ValidationError{
                    Field:   field.Name,
                    Message: "Invalid option selected",
                }
            }
        }
    }

    return nil
}
```

## Logic Engine

```go
// internal/service/form/logic.go

type LogicEngine struct{}

type LogicState struct {
    hiddenFields   map[string]bool
    requiredFields map[string]bool
}

func (e *LogicEngine) Evaluate(rules []LogicRule,
                                data map[string]interface{}) *LogicState {

    state := &LogicState{
        hiddenFields:   make(map[string]bool),
        requiredFields: make(map[string]bool),
    }

    for _, rule := range rules {
        if e.evaluateCondition(rule.Condition, data) {
            switch rule.Type {
            case LogicTypeShow:
                state.hiddenFields[rule.TargetField] = false
            case LogicTypeHide:
                state.hiddenFields[rule.TargetField] = true
            case LogicTypeRequire:
                state.requiredFields[rule.TargetField] = true
            }
        }
    }

    return state
}

func (e *LogicEngine) evaluateCondition(cond Condition,
                                         data map[string]interface{}) bool {

    // Handle nested conditions
    if len(cond.Children) > 0 {
        results := make([]bool, len(cond.Children))
        for i, child := range cond.Children {
            results[i] = e.evaluateCondition(child, data)
        }

        if cond.Logic == "and" {
            for _, r := range results {
                if !r {
                    return false
                }
            }
            return true
        } else { // "or"
            for _, r := range results {
                if r {
                    return true
                }
            }
            return false
        }
    }

    // Evaluate single condition
    fieldValue := data[cond.Field]
    return e.compare(fieldValue, cond.Operator, cond.Value)
}

func (e *LogicEngine) compare(fieldValue interface{},
                               op Operator, targetValue interface{}) bool {

    switch op {
    case OpEquals:
        return fmt.Sprintf("%v", fieldValue) == fmt.Sprintf("%v", targetValue)
    case OpNotEquals:
        return fmt.Sprintf("%v", fieldValue) != fmt.Sprintf("%v", targetValue)
    case OpContains:
        return strings.Contains(
            strings.ToLower(fmt.Sprintf("%v", fieldValue)),
            strings.ToLower(fmt.Sprintf("%v", targetValue)),
        )
    case OpIsEmpty:
        return isEmpty(fieldValue)
    case OpIsNotEmpty:
        return !isEmpty(fieldValue)
    }
    return false
}
```

## Submission Flow

```go
func (s *formService) Submit(ctx context.Context, formID string,
                              data map[string]interface{}) (*Ticket, error) {

    // 1. Get form
    form, err := s.formRepo.FindByID(ctx, formID)
    if err != nil {
        return nil, err
    }

    if form.Status != FormStatusPublished {
        return nil, ErrFormNotPublished
    }

    // 2. Validate submission
    errors := s.validator.Validate(form, data)
    if len(errors) > 0 {
        return nil, &ValidationErrors{Errors: errors}
    }

    // 3. Process file uploads (if any)
    data, err = s.processFileUploads(ctx, form, data)
    if err != nil {
        return nil, err
    }

    // 4. Create ticket if configured
    if form.Settings.CreateTicket && form.ProcessID != "" {
        title := s.extractTitle(form, data)

        ticket, err := s.ticketService.Create(ctx, CreateTicketInput{
            ProcessID: form.ProcessID,
            Title:     title,
            Data:      data,
        })
        if err != nil {
            return nil, err
        }

        // 5. Publish event
        s.eventBus.Publish(Event{
            Type:     "form.submitted",
            TicketID: ticket.ID,
            Data: map[string]interface{}{
                "form_id": formID,
                "data":    data,
            },
        })

        return ticket, nil
    }

    return nil, nil
}

func (s *formService) extractTitle(form *Form,
                                    data map[string]interface{}) string {
    if form.Settings.TitleField != "" {
        if title, ok := data[form.Settings.TitleField].(string); ok {
            return title
        }
    }
    return fmt.Sprintf("New %s", form.Name)
}
```

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/projects/:pid/forms` | Create form |
| GET | `/projects/:pid/forms` | List forms |
| GET | `/forms/:id` | Get form (builder view) |
| GET | `/forms/:id/render` | Get form (render view, with logic) |
| PATCH | `/forms/:id` | Update form |
| DELETE | `/forms/:id` | Delete form |
| POST | `/forms/:id/publish` | Publish form |
| POST | `/forms/:id/unpublish` | Unpublish form |
| POST | `/forms/:id/submit` | Submit form |
