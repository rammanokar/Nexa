# FlowPilot - High-Level Design (HLD)

## 1. Deployment Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      MVP DEPLOYMENT MODEL                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   $ ./flowpilot server --config config.yaml                                 │
│                                                                              │
│   ┌───────────────────────────────────────────────────────────────────────┐ │
│   │                    FLOWPILOT SERVER                                    │ │
│   │                    (Single Go Binary)                                  │ │
│   │                                                                        │ │
│   │   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐             │ │
│   │   │   API    │  │ Workflow │  │ Asynq    │  │    AI    │             │ │
│   │   │  Server  │  │  Engine  │  │ Workers  │  │  Engine  │             │ │
│   │   └──────────┘  └──────────┘  └──────────┘  └──────────┘             │ │
│   │                                                                        │ │
│   │   ┌──────────────────────────────────────────────────────────────┐   │ │
│   │   │              Embedded React Frontend                          │   │ │
│   │   └──────────────────────────────────────────────────────────────┘   │ │
│   └───────────────────────────────────────────────────────────────────────┘ │
│                              │                                               │
│              ┌───────────────┼───────────────┐                              │
│              │               │               │                              │
│              ▼               ▼               ▼                              │
│       ┌──────────┐    ┌──────────┐    ┌──────────┐                         │
│       │ MongoDB  │    │  Redis   │    │ S3/MinIO │                         │
│       │          │    │          │    │          │                         │
│       │ • Data   │    │ • Asynq  │    │ • Files  │                         │
│       │ • State  │    │   Queue  │    │ • Artifacts│                        │
│       │ • Txns   │    │ • Streams│    │          │                         │
│       └──────────┘    └──────────┘    └──────────┘                         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

KEY ARCHITECTURAL DECISIONS:
────────────────────────────
• Unified Workflow Engine (Automations = 2-node Workflows)
• Asynq for task queue (retries, DLQ, monitoring)
• Redis Streams for persistent events (not fire-and-forget)
• MongoDB Transactions for data integrity

FUTURE (Post-MVP)
─────────────────
• Add agent nodes for distributed execution
• Agents connect via WebSocket
• Master distributes work to agents
• Agent failover handling
```

## 2. System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       SYSTEM ARCHITECTURE                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                              USERS                                           │
│                    ┌──────────┬──────────┐                                  │
│                    │  Web UI  │   API    │                                  │
│                    │          │  Client  │                                  │
│                    └────┬─────┴────┬─────┘                                  │
│                         │          │                                         │
│                         ▼          ▼                                         │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                         API LAYER                                     │   │
│  │  ┌──────────────────────────────────────────────────────────────┐    │   │
│  │  │  HTTP Server (Chi)          │    WebSocket (Gorilla)         │    │   │
│  │  │  • REST API                 │    • Real-time updates         │    │   │
│  │  │  • Auth middleware          │    • AI streaming              │    │   │
│  │  │  • Rate limiting            │                                │    │   │
│  │  └──────────────────────────────────────────────────────────────┘    │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                      │                                       │
│  ┌───────────────────────────────────┼───────────────────────────────────┐  │
│  │                          CORE MODULES                                  │  │
│  │                                                                        │  │
│  │   ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐         │  │
│  │   │  PROJECT  │  │  TICKET   │  │  PROCESS  │  │   FORM    │         │  │
│  │   │  MODULE   │  │  MODULE   │  │  MODULE   │  │  MODULE   │         │  │
│  │   ├───────────┤  ├───────────┤  ├───────────┤  ├───────────┤         │  │
│  │   │• Projects │  │• Tickets  │  │• Process  │  │• Builder  │         │  │
│  │   │• Members  │  │• Boards   │  │  Templates│  │• Fields   │         │  │
│  │   │• Settings │  │• Comments │  │• Instances│  │• Validate │         │  │
│  │   │• Roles    │  │• Activity │  │• Stages   │  │• Submit   │         │  │
│  │   └───────────┘  └───────────┘  └───────────┘  └───────────┘         │  │
│  │                                                                        │  │
│  │   ┌─────────────────────────────────────────────────────────────────┐ │  │
│  │   │              UNIFIED WORKFLOW ENGINE                             │ │  │
│  │   │  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐       │ │  │
│  │   │  │  Triggers     │  │  Node Types   │  │  Execution    │       │ │  │
│  │   │  │               │  │               │  │               │       │ │  │
│  │   │  │ • Events      │  │ • Control     │  │ • Branching   │       │ │  │
│  │   │  │ • Schedules   │  │ • Human       │  │ • Error Hdlr  │       │ │  │
│  │   │  │ • Webhooks    │  │ • Action      │  │ • Retries     │       │ │  │
│  │   │  │ • Manual      │  │ • AI          │  │ • Timeouts    │       │ │  │
│  │   │  └───────────────┘  └───────────────┘  └───────────────┘       │ │  │
│  │   │                                                                  │ │  │
│  │   │  NOTE: "Automations" are 2-node workflows (Trigger → Action)    │ │  │
│  │   └─────────────────────────────────────────────────────────────────┘ │  │
│  │                                                                        │  │
│  │   ┌───────────┐  ┌───────────────────┐                                │  │
│  │   │    AI     │  │   NOTIFICATION    │                                │  │
│  │   │  ENGINE   │  │     SERVICE       │                                │  │
│  │   ├───────────┤  ├───────────────────┤                                │  │
│  │   │• Chat     │  │• Email (SMTP)     │                                │  │
│  │   │• Copilot  │  │• Slack Webhook    │                                │  │
│  │   │• Search   │  │• Teams Webhook    │                                │  │
│  │   │• Providers│  │                   │                                │  │
│  │   └───────────┘  └───────────────────┘                                │  │
│  │                                                                        │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                       │
│  ┌───────────────────────────────────┼───────────────────────────────────┐  │
│  │                    TASK QUEUE LAYER (Asynq)                            │  │
│  │                                                                        │  │
│  │   ┌───────────────────────────────────────────────────────────────┐   │  │
│  │   │                   Asynq Worker Pool                            │   │  │
│  │   │   • Workflow node execution     • Retries with backoff        │   │  │
│  │   │   • Scheduled tasks             • Dead-letter queue           │   │  │
│  │   │   • Concurrency control         • Priority queues             │   │  │
│  │   └───────────────────────────────────────────────────────────────┘   │  │
│  │                                                                        │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                      │                                       │
│  ┌───────────────────────────────────┼───────────────────────────────────┐  │
│  │                       DATA LAYER                                       │  │
│  │                                                                        │  │
│  │   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐              │  │
│  │   │   MongoDB    │   │    Redis     │   │   S3/MinIO   │              │  │
│  │   │              │   │              │   │              │              │  │
│  │   │ • Documents  │   │ • Asynq      │   │ • Artifacts  │              │  │
│  │   │ • Indexes    │   │   (queues)   │   │ • Uploads    │              │  │
│  │   │ • Txns       │   │ • Streams    │   │              │              │  │
│  │   │              │   │   (events)   │   │              │              │  │
│  │   │              │   │ • Sessions   │   │              │              │  │
│  │   └──────────────┘   └──────────────┘   └──────────────┘              │  │
│  │                                                                        │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 3. AI Engine Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          AI ENGINE                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                   AI PROVIDER ABSTRACTION                            │    │
│  │                                                                      │    │
│  │                    ┌───────────────────┐                            │    │
│  │                    │   AI Manager      │                            │    │
│  │                    │                   │                            │    │
│  │                    │ • Provider select │                            │    │
│  │                    │ • Fallback chain  │                            │    │
│  │                    │ • Rate limiting   │                            │    │
│  │                    └─────────┬─────────┘                            │    │
│  │                              │                                       │    │
│  │         ┌────────────────────┼────────────────────┐                 │    │
│  │         │                    │                    │                 │    │
│  │         ▼                    ▼                    ▼                 │    │
│  │  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐          │    │
│  │  │   OpenAI    │     │  Anthropic  │     │   Google    │          │    │
│  │  │             │     │             │     │             │          │    │
│  │  │ • GPT-4     │     │ • Claude 3  │     │ • Gemini    │          │    │
│  │  │ • GPT-4o    │     │ • Claude 3.5│     │ • Gemini Pro│          │    │
│  │  └─────────────┘     └─────────────┘     └─────────────┘          │    │
│  │                                                                      │    │
│  │  ┌─────────────┐     ┌─────────────┐                                │    │
│  │  │    xAI      │     │   Ollama    │                                │    │
│  │  │             │     │ (Local)     │                                │    │
│  │  │ • Grok      │     │ • Llama     │                                │    │
│  │  │ • Grok-2    │     │ • Mistral   │                                │    │
│  │  └─────────────┘     └─────────────┘                                │    │
│  │                                                                      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                      AI FEATURES                                     │    │
│  │                                                                      │    │
│  │  1. SIDEBAR ASSISTANT                                                │    │
│  │     • Always available chat                                          │    │
│  │     • Context-aware (knows current ticket, project)                  │    │
│  │     • Can execute actions (create ticket, update, etc.)              │    │
│  │                                                                      │    │
│  │  2. WORKFLOW AI NODES                                                │    │
│  │     • AI Route - Decide next path based on content                   │    │
│  │     • AI Classify - Categorize tickets                               │    │
│  │     • AI Generate - Create content                                   │    │
│  │     • AI Review - Analyze and approve                                │    │
│  │                                                                      │    │
│  │  3. AI ACTIONS (Function Calling)                                    │    │
│  │     • create_ticket, update_ticket, search_tickets                   │    │
│  │     • change_stage, assign, add_comment                              │    │
│  │     • create_workflow, send_notification                             │    │
│  │                                                                      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 4. Process & Workflow Model

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROCESS & WORKFLOW ENGINE                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │              KISSFLOW-INSPIRED PROCESS MODEL                         │    │
│  │                                                                      │    │
│  │   PROCESS = Template for repeatable workflows                        │    │
│  │   TICKET  = Single execution of a process (instance)                 │    │
│  │                                                                      │    │
│  │   ┌─────────────────────────────────────────────────────────────┐   │    │
│  │   │                    PROCESS TEMPLATE                          │   │    │
│  │   │                                                              │   │    │
│  │   │   Name: "Deployment Request"                                 │   │    │
│  │   │   Prefix: "DEP"                                              │   │    │
│  │   │                                                              │   │    │
│  │   │   STAGES:                                                    │   │    │
│  │   │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐       │   │    │
│  │   │   │Submitted│─►│ Review  │─►│ Deploy  │─►│  Done   │       │   │    │
│  │   │   └─────────┘  └─────────┘  └─────────┘  └─────────┘       │   │    │
│  │   │                     │             │                         │   │    │
│  │   │                     │             │                         │   │    │
│  │   │                  Workflow      Workflow                     │   │    │
│  │   │                  (Approval)   (Automation)                  │   │    │
│  │   │                                                              │   │    │
│  │   └─────────────────────────────────────────────────────────────┘   │    │
│  │                                                                      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    WORKFLOW NODES                                    │    │
│  │                                                                      │    │
│  │   CONTROL           HUMAN            ACTION           AI             │    │
│  │   ───────           ─────            ──────           ──             │    │
│  │   • Start           • Task           • HTTP           • AI Route     │    │
│  │   • End             • Approval       • Email          • AI Classify  │    │
│  │   • Condition       • Form Input     • Slack          • AI Generate  │    │
│  │   • Parallel        • Notify         • Shell          • AI Review    │    │
│  │   • Delay           • Assign         • Update Ticket                 │    │
│  │                                                                      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 5. Data Model Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         DATA MODEL                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  flowpilot_db/                                                               │
│  │                                                                           │
│  ├── users                    # User accounts (from OIDC)                   │
│  ├── sessions                 # Active sessions                             │
│  ├── projects                 # Projects/workspaces                         │
│  ├── project_members          # Project membership & roles                  │
│  │                                                                           │
│  ├── processes                # Process templates                           │
│  ├── tickets                  # Process instances (tickets)                 │
│  │                                                                           │
│  ├── forms                    # Form definitions                            │
│  │                                                                           │
│  ├── workflows                # Workflow definitions (includes automations) │
│  ├── workflow_executions      # Running/completed workflow executions       │
│  ├── pending_tasks            # Human tasks (approvals, etc.)               │
│  ├── scheduled_tasks          # Cron-based scheduled workflows              │
│  │                                                                           │
│  ├── comments                 # Comments on tickets                         │
│  ├── activities               # Activity feed                               │
│  │                                                                           │
│  ├── ai_conversations         # AI chat history                             │
│  │                                                                           │
│  └── settings                 # System settings                             │
│                                                                              │
│  NOTE: "Automations" are stored as workflows with type="automation"          │
│        (2-node workflows: trigger → action)                                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 6. Configuration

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
  type: s3  # s3, minio, local
  s3:
    bucket: flowpilot-files
    region: us-east-1

auth:
  oidc:
    issuer: https://accounts.google.com
    client_id: ${OIDC_CLIENT_ID}
    client_secret: ${OIDC_CLIENT_SECRET}
    redirect_uri: https://flowpilot.company.com/auth/callback

email:
  smtp:
    host: smtp.gmail.com
    port: 587
    username: ${SMTP_USER}
    password: ${SMTP_PASS}

notifications:
  slack:
    webhook_url: ${SLACK_WEBHOOK}

ai:
  default_provider: openai
  providers:
    openai:
      api_key: ${OPENAI_API_KEY}
      model: gpt-4o
    anthropic:
      api_key: ${ANTHROPIC_API_KEY}
      model: claude-3-5-sonnet-20241022
    xai:
      api_key: ${XAI_API_KEY}
      model: grok-2
    google:
      api_key: ${GOOGLE_API_KEY}
      model: gemini-pro
```

## 7. Future Enhancements (Post-MVP)

1. **Agent System** - Distributed execution across nodes
2. **Plugin System** - Jenkins-like extensibility
3. **Template Marketplace** - Share process templates
4. **Advanced Analytics** - Dashboards and reports
5. **Audit Trail** - Compliance logging
6. **Multi-tenancy** - SaaS deployment option
