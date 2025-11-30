# AI Engine Module

## Overview

The AI Engine provides a unified interface for multiple AI providers (OpenAI, Anthropic, Google, xAI, Ollama). It powers the sidebar chatbot, intelligent automations, and AI-assisted workflows.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      AI Service                          │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   OpenAI    │  │  Anthropic  │  │   Google    │     │
│  │  Provider   │  │  Provider   │  │  Provider   │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │    xAI      │  │   Ollama    │  │   Plugin    │     │
│  │  Provider   │  │  Provider   │  │  Providers  │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                   Function Calling                       │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │ Create   │ │ Search   │ │ Update   │ │ Trigger  │   │
│  │ Ticket   │ │ Tickets  │ │ Ticket   │ │ Workflow │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘   │
└─────────────────────────────────────────────────────────┘
```

## Domain Models

### Provider Configuration

```go
// internal/domain/ai.go

type AIProvider struct {
    ID        string            `bson:"_id"`
    Name      string            `bson:"name"`       // "openai", "anthropic", etc.
    Type      ProviderType      `bson:"type"`
    Enabled   bool              `bson:"enabled"`
    Config    ProviderConfig    `bson:"config"`
    Models    []AIModel         `bson:"models"`
    IsDefault bool              `bson:"is_default"`
    CreatedAt time.Time         `bson:"created_at"`
    UpdatedAt time.Time         `bson:"updated_at"`
}

type ProviderType string
const (
    ProviderOpenAI    ProviderType = "openai"
    ProviderAnthropic ProviderType = "anthropic"
    ProviderGoogle    ProviderType = "google"
    ProviderXAI       ProviderType = "xai"
    ProviderOllama    ProviderType = "ollama"
    ProviderPlugin    ProviderType = "plugin"  // Custom plugins
)

type ProviderConfig struct {
    APIKey      string `bson:"api_key"`      // Encrypted
    BaseURL     string `bson:"base_url"`     // For Ollama/custom
    OrgID       string `bson:"org_id"`       // For OpenAI
    ProjectID   string `bson:"project_id"`   // For Google
    MaxTokens   int    `bson:"max_tokens"`
    Temperature float64 `bson:"temperature"`
}

type AIModel struct {
    ID           string `bson:"id"`             // "gpt-4o", "claude-3-opus"
    Name         string `bson:"name"`           // Display name
    ContextSize  int    `bson:"context_size"`   // Token limit
    InputPrice   float64 `bson:"input_price"`   // Per 1M tokens
    OutputPrice  float64 `bson:"output_price"`  // Per 1M tokens
    Capabilities []string `bson:"capabilities"` // ["chat", "vision", "function_calling"]
}
```

### Conversation

```go
type Conversation struct {
    ID        string    `bson:"_id"`
    UserID    string    `bson:"user_id"`
    ProjectID string    `bson:"project_id"`
    TicketID  string    `bson:"ticket_id"`    // Optional context
    Title     string    `bson:"title"`
    Messages  []Message `bson:"messages"`
    CreatedAt time.Time `bson:"created_at"`
    UpdatedAt time.Time `bson:"updated_at"`
}

type Message struct {
    ID          string      `bson:"id"`
    Role        MessageRole `bson:"role"`
    Content     string      `bson:"content"`
    ToolCalls   []ToolCall  `bson:"tool_calls"`
    ToolResults []ToolResult `bson:"tool_results"`
    TokensUsed  int         `bson:"tokens_used"`
    Model       string      `bson:"model"`
    CreatedAt   time.Time   `bson:"created_at"`
}

type MessageRole string
const (
    RoleUser      MessageRole = "user"
    RoleAssistant MessageRole = "assistant"
    RoleSystem    MessageRole = "system"
    RoleTool      MessageRole = "tool"
)

type ToolCall struct {
    ID       string                 `bson:"id"`
    Name     string                 `bson:"name"`
    Args     map[string]interface{} `bson:"args"`
}

type ToolResult struct {
    CallID  string      `bson:"call_id"`
    Result  interface{} `bson:"result"`
    Error   string      `bson:"error"`
}
```

## Provider Interface

```go
// internal/service/ai/provider.go

type Provider interface {
    // Core
    Name() string
    Type() ProviderType

    // Chat completion
    Chat(ctx context.Context, req ChatRequest) (*ChatResponse, error)

    // Streaming chat
    ChatStream(ctx context.Context, req ChatRequest) (<-chan StreamChunk, error)

    // Embeddings (for future RAG)
    Embed(ctx context.Context, texts []string) ([][]float64, error)

    // Health check
    Ping(ctx context.Context) error
}

type ChatRequest struct {
    Model       string    `json:"model"`
    Messages    []Message `json:"messages"`
    Temperature float64   `json:"temperature"`
    MaxTokens   int       `json:"max_tokens"`
    Tools       []Tool    `json:"tools"`
    Stream      bool      `json:"stream"`
}

type ChatResponse struct {
    ID           string    `json:"id"`
    Model        string    `json:"model"`
    Message      Message   `json:"message"`
    FinishReason string    `json:"finish_reason"`
    Usage        Usage     `json:"usage"`
}

type Usage struct {
    PromptTokens     int `json:"prompt_tokens"`
    CompletionTokens int `json:"completion_tokens"`
    TotalTokens      int `json:"total_tokens"`
}

type StreamChunk struct {
    Content      string     `json:"content"`
    ToolCall     *ToolCall  `json:"tool_call"`
    FinishReason string     `json:"finish_reason"`
    Error        error      `json:"error"`
}
```

## Provider Implementations

### OpenAI Provider

```go
// internal/service/ai/openai.go

type OpenAIProvider struct {
    client *openai.Client
    config ProviderConfig
}

func NewOpenAIProvider(config ProviderConfig) *OpenAIProvider {
    client := openai.NewClient(config.APIKey)
    return &OpenAIProvider{client: client, config: config}
}

func (p *OpenAIProvider) Name() string { return "OpenAI" }
func (p *OpenAIProvider) Type() ProviderType { return ProviderOpenAI }

func (p *OpenAIProvider) Chat(ctx context.Context,
                               req ChatRequest) (*ChatResponse, error) {

    // Convert to OpenAI format
    messages := make([]openai.ChatCompletionMessage, len(req.Messages))
    for i, msg := range req.Messages {
        messages[i] = openai.ChatCompletionMessage{
            Role:    string(msg.Role),
            Content: msg.Content,
        }
    }

    // Convert tools
    var tools []openai.Tool
    for _, t := range req.Tools {
        tools = append(tools, openai.Tool{
            Type: openai.ToolTypeFunction,
            Function: &openai.FunctionDefinition{
                Name:        t.Name,
                Description: t.Description,
                Parameters:  t.Parameters,
            },
        })
    }

    resp, err := p.client.CreateChatCompletion(ctx,
        openai.ChatCompletionRequest{
            Model:       req.Model,
            Messages:    messages,
            Temperature: float32(req.Temperature),
            MaxTokens:   req.MaxTokens,
            Tools:       tools,
        })
    if err != nil {
        return nil, err
    }

    choice := resp.Choices[0]
    return &ChatResponse{
        ID:    resp.ID,
        Model: resp.Model,
        Message: Message{
            Role:    MessageRole(choice.Message.Role),
            Content: choice.Message.Content,
            ToolCalls: convertToolCalls(choice.Message.ToolCalls),
        },
        FinishReason: string(choice.FinishReason),
        Usage: Usage{
            PromptTokens:     resp.Usage.PromptTokens,
            CompletionTokens: resp.Usage.CompletionTokens,
            TotalTokens:      resp.Usage.TotalTokens,
        },
    }, nil
}

func (p *OpenAIProvider) ChatStream(ctx context.Context,
                                     req ChatRequest) (<-chan StreamChunk, error) {

    stream, err := p.client.CreateChatCompletionStream(ctx,
        openai.ChatCompletionRequest{
            Model:    req.Model,
            Messages: convertMessages(req.Messages),
            Stream:   true,
        })
    if err != nil {
        return nil, err
    }

    chunks := make(chan StreamChunk)
    go func() {
        defer close(chunks)
        defer stream.Close()

        for {
            resp, err := stream.Recv()
            if err == io.EOF {
                return
            }
            if err != nil {
                chunks <- StreamChunk{Error: err}
                return
            }

            if len(resp.Choices) > 0 {
                chunks <- StreamChunk{
                    Content:      resp.Choices[0].Delta.Content,
                    FinishReason: string(resp.Choices[0].FinishReason),
                }
            }
        }
    }()

    return chunks, nil
}
```

### Anthropic Provider

```go
// internal/service/ai/anthropic.go

type AnthropicProvider struct {
    client *anthropic.Client
    config ProviderConfig
}

func NewAnthropicProvider(config ProviderConfig) *AnthropicProvider {
    client := anthropic.NewClient(config.APIKey)
    return &AnthropicProvider{client: client, config: config}
}

func (p *AnthropicProvider) Chat(ctx context.Context,
                                  req ChatRequest) (*ChatResponse, error) {

    // Extract system message
    var system string
    var messages []anthropic.Message
    for _, msg := range req.Messages {
        if msg.Role == RoleSystem {
            system = msg.Content
            continue
        }
        messages = append(messages, anthropic.Message{
            Role:    string(msg.Role),
            Content: msg.Content,
        })
    }

    // Convert tools
    var tools []anthropic.Tool
    for _, t := range req.Tools {
        tools = append(tools, anthropic.Tool{
            Name:        t.Name,
            Description: t.Description,
            InputSchema: t.Parameters,
        })
    }

    resp, err := p.client.CreateMessage(ctx, anthropic.MessageRequest{
        Model:       req.Model,
        System:      system,
        Messages:    messages,
        MaxTokens:   req.MaxTokens,
        Temperature: req.Temperature,
        Tools:       tools,
    })
    if err != nil {
        return nil, err
    }

    return &ChatResponse{
        ID:    resp.ID,
        Model: resp.Model,
        Message: Message{
            Role:      RoleAssistant,
            Content:   extractContent(resp.Content),
            ToolCalls: extractToolUse(resp.Content),
        },
        FinishReason: string(resp.StopReason),
        Usage: Usage{
            PromptTokens:     resp.Usage.InputTokens,
            CompletionTokens: resp.Usage.OutputTokens,
            TotalTokens:      resp.Usage.InputTokens + resp.Usage.OutputTokens,
        },
    }, nil
}
```

### Ollama Provider (Local)

```go
// internal/service/ai/ollama.go

type OllamaProvider struct {
    baseURL string
    client  *http.Client
}

func NewOllamaProvider(config ProviderConfig) *OllamaProvider {
    baseURL := config.BaseURL
    if baseURL == "" {
        baseURL = "http://localhost:11434"
    }
    return &OllamaProvider{
        baseURL: baseURL,
        client:  &http.Client{Timeout: 5 * time.Minute},
    }
}

func (p *OllamaProvider) Chat(ctx context.Context,
                               req ChatRequest) (*ChatResponse, error) {

    body := map[string]interface{}{
        "model":    req.Model,
        "messages": req.Messages,
        "stream":   false,
        "options": map[string]interface{}{
            "temperature": req.Temperature,
            "num_predict": req.MaxTokens,
        },
    }

    jsonBody, _ := json.Marshal(body)
    httpReq, _ := http.NewRequestWithContext(ctx, "POST",
        p.baseURL+"/api/chat", bytes.NewBuffer(jsonBody))
    httpReq.Header.Set("Content-Type", "application/json")

    resp, err := p.client.Do(httpReq)
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()

    var result struct {
        Model   string `json:"model"`
        Message struct {
            Role    string `json:"role"`
            Content string `json:"content"`
        } `json:"message"`
        PromptEvalCount int `json:"prompt_eval_count"`
        EvalCount       int `json:"eval_count"`
    }
    json.NewDecoder(resp.Body).Decode(&result)

    return &ChatResponse{
        Model: result.Model,
        Message: Message{
            Role:    MessageRole(result.Message.Role),
            Content: result.Message.Content,
        },
        Usage: Usage{
            PromptTokens:     result.PromptEvalCount,
            CompletionTokens: result.EvalCount,
            TotalTokens:      result.PromptEvalCount + result.EvalCount,
        },
    }, nil
}
```

## AI Service

```go
// internal/service/ai/service.go

type AIService interface {
    // Provider management
    GetProviders(ctx context.Context) ([]AIProvider, error)
    SetDefaultProvider(ctx context.Context, providerID string) error
    TestProvider(ctx context.Context, providerID string) error

    // Chat
    Chat(ctx context.Context, input ChatInput) (*ChatResponse, error)
    ChatStream(ctx context.Context, input ChatInput) (<-chan StreamChunk, error)

    // Conversations
    CreateConversation(ctx context.Context, input CreateConversationInput) (*Conversation, error)
    GetConversation(ctx context.Context, id string) (*Conversation, error)
    ListConversations(ctx context.Context, userID string) ([]Conversation, error)
    AddMessage(ctx context.Context, convID string, message Message) error

    // Function calling
    RegisterTool(name string, tool Tool, handler ToolHandler)
    ExecuteToolCall(ctx context.Context, call ToolCall) (*ToolResult, error)

    // Prebuilt actions
    Classify(ctx context.Context, text string, categories []string) (string, error)
    Summarize(ctx context.Context, text string, maxLength int) (string, error)
    Extract(ctx context.Context, text string, schema map[string]interface{}) (map[string]interface{}, error)
}

type ChatInput struct {
    ConversationID string            `json:"conversation_id"`
    Message        string            `json:"message"`
    ProviderID     string            `json:"provider_id"`    // Optional override
    Model          string            `json:"model"`          // Optional override
    Context        map[string]interface{} `json:"context"` // Additional context
}
```

## Service Implementation

```go
// internal/service/ai/impl.go

type aiService struct {
    providers      map[string]Provider
    defaultProvider string
    providerRepo   repository.AIProviderRepository
    convRepo       repository.ConversationRepository
    tools          map[string]ToolHandler
    ticketService  service.TicketService
    workflowService service.WorkflowService
}

func NewAIService(
    providerRepo repository.AIProviderRepository,
    convRepo repository.ConversationRepository,
    ticketService service.TicketService,
    workflowService service.WorkflowService,
) *aiService {
    s := &aiService{
        providers:       make(map[string]Provider),
        providerRepo:    providerRepo,
        convRepo:        convRepo,
        tools:           make(map[string]ToolHandler),
        ticketService:   ticketService,
        workflowService: workflowService,
    }

    // Register built-in tools
    s.registerBuiltinTools()

    return s
}

func (s *aiService) InitProviders(ctx context.Context) error {
    configs, err := s.providerRepo.FindAll(ctx)
    if err != nil {
        return err
    }

    for _, cfg := range configs {
        if !cfg.Enabled {
            continue
        }

        provider, err := s.createProvider(cfg)
        if err != nil {
            log.Warn("Failed to init provider", "name", cfg.Name, "error", err)
            continue
        }

        s.providers[cfg.ID] = provider
        if cfg.IsDefault {
            s.defaultProvider = cfg.ID
        }
    }

    return nil
}

func (s *aiService) createProvider(cfg AIProvider) (Provider, error) {
    switch cfg.Type {
    case ProviderOpenAI:
        return NewOpenAIProvider(cfg.Config), nil
    case ProviderAnthropic:
        return NewAnthropicProvider(cfg.Config), nil
    case ProviderGoogle:
        return NewGoogleProvider(cfg.Config), nil
    case ProviderXAI:
        return NewXAIProvider(cfg.Config), nil
    case ProviderOllama:
        return NewOllamaProvider(cfg.Config), nil
    }
    return nil, fmt.Errorf("unknown provider type: %s", cfg.Type)
}

func (s *aiService) Chat(ctx context.Context,
                          input ChatInput) (*ChatResponse, error) {

    // Get conversation for context
    var messages []Message
    if input.ConversationID != "" {
        conv, err := s.convRepo.FindByID(ctx, input.ConversationID)
        if err == nil {
            messages = conv.Messages
        }
    }

    // Add system prompt
    messages = append([]Message{{
        Role:    RoleSystem,
        Content: s.buildSystemPrompt(ctx, input.Context),
    }}, messages...)

    // Add user message
    messages = append(messages, Message{
        Role:    RoleUser,
        Content: input.Message,
    })

    // Get provider
    provider := s.getProvider(input.ProviderID)
    if provider == nil {
        return nil, ErrNoProvider
    }

    // Build tools list
    tools := s.buildToolsList()

    // Make request
    resp, err := provider.Chat(ctx, ChatRequest{
        Model:       s.getModel(input.Model),
        Messages:    messages,
        Temperature: 0.7,
        MaxTokens:   4096,
        Tools:       tools,
    })
    if err != nil {
        return nil, err
    }

    // Handle tool calls
    if len(resp.Message.ToolCalls) > 0 {
        resp, err = s.handleToolCalls(ctx, provider, messages, resp)
        if err != nil {
            return nil, err
        }
    }

    // Save to conversation
    if input.ConversationID != "" {
        s.convRepo.AddMessage(ctx, input.ConversationID, Message{
            Role:    RoleUser,
            Content: input.Message,
        })
        s.convRepo.AddMessage(ctx, input.ConversationID, resp.Message)
    }

    return resp, nil
}

func (s *aiService) handleToolCalls(ctx context.Context,
                                     provider Provider,
                                     messages []Message,
                                     resp *ChatResponse) (*ChatResponse, error) {

    // Execute each tool call
    var toolResults []ToolResult
    for _, call := range resp.Message.ToolCalls {
        result, err := s.ExecuteToolCall(ctx, call)
        if err != nil {
            result = &ToolResult{
                CallID: call.ID,
                Error:  err.Error(),
            }
        }
        toolResults = append(toolResults, *result)
    }

    // Add assistant message with tool calls
    messages = append(messages, resp.Message)

    // Add tool results
    messages = append(messages, Message{
        Role:        RoleTool,
        ToolResults: toolResults,
    })

    // Continue conversation
    return provider.Chat(ctx, ChatRequest{
        Model:       resp.Model,
        Messages:    messages,
        Temperature: 0.7,
        MaxTokens:   4096,
    })
}

func (s *aiService) buildSystemPrompt(ctx context.Context,
                                       context map[string]interface{}) string {

    prompt := `You are FlowPilot AI Assistant, helping users manage their processes, tickets, and workflows.

You have access to tools that allow you to:
- Search and retrieve tickets
- Create new tickets
- Update ticket fields and stages
- Trigger workflows
- Get project information

Always be helpful and concise. When users ask about tickets or processes, use the available tools to get accurate information.

`

    // Add context if available
    if ticketID, ok := context["ticket_id"].(string); ok {
        prompt += fmt.Sprintf("\nCurrent ticket context: %s\n", ticketID)
    }

    if projectID, ok := context["project_id"].(string); ok {
        prompt += fmt.Sprintf("Current project: %s\n", projectID)
    }

    return prompt
}
```

## Function Calling (Tools)

```go
// internal/service/ai/tools.go

type Tool struct {
    Name        string                 `json:"name"`
    Description string                 `json:"description"`
    Parameters  map[string]interface{} `json:"parameters"`
}

type ToolHandler func(ctx context.Context, args map[string]interface{}) (interface{}, error)

func (s *aiService) registerBuiltinTools() {
    // Search tickets
    s.RegisterTool("search_tickets", Tool{
        Name:        "search_tickets",
        Description: "Search for tickets by query, filters, or keywords",
        Parameters: map[string]interface{}{
            "type": "object",
            "properties": map[string]interface{}{
                "query": map[string]interface{}{
                    "type":        "string",
                    "description": "Search query",
                },
                "process_id": map[string]interface{}{
                    "type":        "string",
                    "description": "Filter by process ID",
                },
                "stage_id": map[string]interface{}{
                    "type":        "string",
                    "description": "Filter by stage",
                },
                "assignee": map[string]interface{}{
                    "type":        "string",
                    "description": "Filter by assignee ID",
                },
                "limit": map[string]interface{}{
                    "type":        "integer",
                    "description": "Max results (default 10)",
                },
            },
        },
    }, s.toolSearchTickets)

    // Get ticket
    s.RegisterTool("get_ticket", Tool{
        Name:        "get_ticket",
        Description: "Get detailed information about a specific ticket by ID or key",
        Parameters: map[string]interface{}{
            "type": "object",
            "properties": map[string]interface{}{
                "ticket_id": map[string]interface{}{
                    "type":        "string",
                    "description": "Ticket ID or key (e.g., DEP-042)",
                },
            },
            "required": []string{"ticket_id"},
        },
    }, s.toolGetTicket)

    // Create ticket
    s.RegisterTool("create_ticket", Tool{
        Name:        "create_ticket",
        Description: "Create a new ticket in a process",
        Parameters: map[string]interface{}{
            "type": "object",
            "properties": map[string]interface{}{
                "process_id": map[string]interface{}{
                    "type":        "string",
                    "description": "Process to create ticket in",
                },
                "title": map[string]interface{}{
                    "type":        "string",
                    "description": "Ticket title",
                },
                "priority": map[string]interface{}{
                    "type":        "string",
                    "enum":        []string{"low", "medium", "high", "critical"},
                    "description": "Priority level",
                },
                "data": map[string]interface{}{
                    "type":        "object",
                    "description": "Form field values",
                },
            },
            "required": []string{"process_id", "title"},
        },
    }, s.toolCreateTicket)

    // Update ticket
    s.RegisterTool("update_ticket", Tool{
        Name:        "update_ticket",
        Description: "Update a ticket's fields, stage, or assignee",
        Parameters: map[string]interface{}{
            "type": "object",
            "properties": map[string]interface{}{
                "ticket_id": map[string]interface{}{
                    "type": "string",
                },
                "stage_id": map[string]interface{}{
                    "type": "string",
                },
                "assignee_id": map[string]interface{}{
                    "type": "string",
                },
                "priority": map[string]interface{}{
                    "type": "string",
                },
                "data": map[string]interface{}{
                    "type": "object",
                },
            },
            "required": []string{"ticket_id"},
        },
    }, s.toolUpdateTicket)

    // Trigger workflow
    s.RegisterTool("trigger_workflow", Tool{
        Name:        "trigger_workflow",
        Description: "Trigger a workflow execution",
        Parameters: map[string]interface{}{
            "type": "object",
            "properties": map[string]interface{}{
                "workflow_id": map[string]interface{}{
                    "type": "string",
                },
                "ticket_id": map[string]interface{}{
                    "type":        "string",
                    "description": "Optional ticket context",
                },
                "input": map[string]interface{}{
                    "type":        "object",
                    "description": "Workflow input data",
                },
            },
            "required": []string{"workflow_id"},
        },
    }, s.toolTriggerWorkflow)
}

func (s *aiService) toolSearchTickets(ctx context.Context,
                                       args map[string]interface{}) (interface{}, error) {

    filter := TicketFilter{}
    if q, ok := args["query"].(string); ok {
        filter.Query = q
    }
    if pid, ok := args["process_id"].(string); ok {
        filter.ProcessID = pid
    }
    if limit, ok := args["limit"].(float64); ok {
        filter.Limit = int(limit)
    } else {
        filter.Limit = 10
    }

    tickets, err := s.ticketService.List(ctx, filter)
    if err != nil {
        return nil, err
    }

    // Return simplified ticket list
    var results []map[string]interface{}
    for _, t := range tickets.Items {
        results = append(results, map[string]interface{}{
            "id":       t.ID,
            "key":      t.Key,
            "title":    t.Title,
            "stage":    t.StageID,
            "priority": t.Priority,
            "assignee": t.AssigneeID,
        })
    }

    return results, nil
}

func (s *aiService) toolGetTicket(ctx context.Context,
                                   args map[string]interface{}) (interface{}, error) {

    ticketID := args["ticket_id"].(string)

    // Try by key first, then by ID
    ticket, err := s.ticketService.GetByKey(ctx, ticketID)
    if err != nil {
        ticket, err = s.ticketService.Get(ctx, ticketID)
    }
    if err != nil {
        return nil, err
    }

    return ticket, nil
}

func (s *aiService) toolCreateTicket(ctx context.Context,
                                      args map[string]interface{}) (interface{}, error) {

    input := CreateTicketInput{
        ProcessID: args["process_id"].(string),
        Title:     args["title"].(string),
    }

    if priority, ok := args["priority"].(string); ok {
        input.Priority = Priority(priority)
    }
    if data, ok := args["data"].(map[string]interface{}); ok {
        input.Data = data
    }

    ticket, err := s.ticketService.Create(ctx, input)
    if err != nil {
        return nil, err
    }

    return map[string]interface{}{
        "id":  ticket.ID,
        "key": ticket.Key,
        "message": fmt.Sprintf("Created ticket %s: %s", ticket.Key, ticket.Title),
    }, nil
}
```

## Prebuilt AI Actions

```go
// internal/service/ai/actions.go

func (s *aiService) Classify(ctx context.Context,
                              text string,
                              categories []string) (string, error) {

    prompt := fmt.Sprintf(`Classify the following text into one of these categories: %s

Text: %s

Respond with only the category name, nothing else.`, strings.Join(categories, ", "), text)

    resp, err := s.Chat(ctx, ChatInput{Message: prompt})
    if err != nil {
        return "", err
    }

    return strings.TrimSpace(resp.Message.Content), nil
}

func (s *aiService) Summarize(ctx context.Context,
                               text string,
                               maxLength int) (string, error) {

    prompt := fmt.Sprintf(`Summarize the following text in %d words or less:

%s`, maxLength, text)

    resp, err := s.Chat(ctx, ChatInput{Message: prompt})
    if err != nil {
        return "", err
    }

    return resp.Message.Content, nil
}

func (s *aiService) Extract(ctx context.Context,
                             text string,
                             schema map[string]interface{}) (map[string]interface{}, error) {

    schemaJSON, _ := json.Marshal(schema)
    prompt := fmt.Sprintf(`Extract information from the following text according to this schema:
%s

Text: %s

Respond with valid JSON matching the schema.`, schemaJSON, text)

    resp, err := s.Chat(ctx, ChatInput{Message: prompt})
    if err != nil {
        return nil, err
    }

    var result map[string]interface{}
    err = json.Unmarshal([]byte(resp.Message.Content), &result)
    return result, err
}

// For automation actions
func (s *aiService) ClassifyTicket(ctx context.Context,
                                    ticket *Ticket,
                                    config AIClassifyConfig) error {

    text := fmt.Sprintf("Title: %s\nDescription: %s", ticket.Title, ticket.Data["description"])

    category, err := s.Classify(ctx, text, config.Categories)
    if err != nil {
        return err
    }

    // Update ticket with classification
    _, err = s.ticketService.Update(ctx, ticket.ID, UpdateTicketInput{
        Data: map[string]interface{}{config.TargetField: category},
    })
    return err
}
```

## HTTP Handler

```go
// internal/handler/ai.go

type AIHandler struct {
    aiService service.AIService
}

func (h *AIHandler) RegisterRoutes(r chi.Router) {
    r.Route("/ai", func(r chi.Router) {
        r.Post("/chat", h.Chat)
        r.Post("/chat/stream", h.ChatStream)
        r.Get("/conversations", h.ListConversations)
        r.Post("/conversations", h.CreateConversation)
        r.Get("/conversations/{id}", h.GetConversation)
        r.Get("/providers", h.GetProviders)
        r.Post("/providers/test", h.TestProvider)
    })
}

func (h *AIHandler) Chat(w http.ResponseWriter, r *http.Request) {
    var input ChatInput
    json.NewDecoder(r.Body).Decode(&input)

    resp, err := h.aiService.Chat(r.Context(), input)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }

    json.NewEncoder(w).Encode(resp)
}

func (h *AIHandler) ChatStream(w http.ResponseWriter, r *http.Request) {
    var input ChatInput
    json.NewDecoder(r.Body).Decode(&input)

    // Set up SSE
    w.Header().Set("Content-Type", "text/event-stream")
    w.Header().Set("Cache-Control", "no-cache")
    w.Header().Set("Connection", "keep-alive")

    flusher, ok := w.(http.Flusher)
    if !ok {
        http.Error(w, "Streaming not supported", http.StatusInternalServerError)
        return
    }

    chunks, err := h.aiService.ChatStream(r.Context(), input)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }

    for chunk := range chunks {
        if chunk.Error != nil {
            fmt.Fprintf(w, "event: error\ndata: %s\n\n", chunk.Error.Error())
            break
        }

        data, _ := json.Marshal(chunk)
        fmt.Fprintf(w, "data: %s\n\n", data)
        flusher.Flush()
    }
}
```

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/ai/chat` | Send chat message |
| POST | `/ai/chat/stream` | Stream chat response |
| GET | `/ai/conversations` | List conversations |
| POST | `/ai/conversations` | Create conversation |
| GET | `/ai/conversations/:id` | Get conversation |
| GET | `/ai/providers` | List AI providers |
| POST | `/ai/providers/test` | Test provider connection |

## Configuration

```yaml
ai:
  default_provider: "openai"
  providers:
    openai:
      enabled: true
      api_key: ${OPENAI_API_KEY}
      default_model: "gpt-4o"
      max_tokens: 4096
      temperature: 0.7
    anthropic:
      enabled: true
      api_key: ${ANTHROPIC_API_KEY}
      default_model: "claude-3-opus-20240229"
    google:
      enabled: false
      api_key: ${GOOGLE_API_KEY}
      default_model: "gemini-1.5-pro"
    xai:
      enabled: false
      api_key: ${XAI_API_KEY}
      default_model: "grok-2"
    ollama:
      enabled: true
      base_url: "http://localhost:11434"
      default_model: "llama3.2"
```
