# API Contracts

## Overview

FlowPilot uses a RESTful API with JSON payloads. All endpoints require authentication via session cookie (except auth endpoints).

## Base URL

```
http://localhost:8080/api/v1
```

## Authentication

### OIDC Login Flow

```
GET /auth/login
→ Redirects to OIDC provider

GET /auth/callback?code={code}&state={state}
→ Exchanges code for session, sets cookie, redirects to /

POST /auth/logout
→ Clears session
```

### Session Cookie

```
Cookie: session=<session_token>
```

## Common Patterns

### Response Format

```json
// Success
{
  "data": { ... },
  "meta": {
    "total": 100,
    "page": 1,
    "limit": 20
  }
}

// Error
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      { "field": "email", "message": "Invalid email format" }
    ]
  }
}
```

### Pagination

```
GET /tickets?page=1&limit=20
```

### Filtering

```
GET /tickets?stage_id=xxx&priority=high&assignee_id=xxx
```

### Sorting

```
GET /tickets?sort=created_at&order=desc
```

### Optimistic Locking (Concurrency Control)

All mutable resources (tickets, processes, forms) include a `version` field for optimistic locking to prevent "last write wins" scenarios.

**Reading Resources:**
```http
GET /tickets/123

Response Headers:
ETag: "5"

Response Body:
{
  "data": {
    "id": "ticket_123",
    "version": 5,
    ...
  }
}
```

**Updating Resources:**
```http
PATCH /tickets/123
If-Match: "5"
Content-Type: application/json

{
  "title": "Updated title"
}
```

Or include version in body:
```json
{
  "version": 5,
  "title": "Updated title"
}
```

**Conflict Response (409):**
```http
HTTP/1.1 409 Conflict
ETag: "6"

{
  "error": {
    "code": "CONFLICT",
    "message": "Resource was modified by another user",
    "details": {
      "current_version": 6,
      "your_version": 5
    }
  }
}
```

**Client Handling:**
1. Fetch latest version with GET
2. Show conflict to user or merge changes
3. Retry with new version

---

## Auth API

### Get Current User

```http
GET /auth/me
```

**Response:**
```json
{
  "data": {
    "id": "user_123",
    "email": "john@example.com",
    "name": "John Doe",
    "avatar": "https://...",
    "role": "admin"
  }
}
```

### Logout

```http
POST /auth/logout
```

---

## Projects API

### List Projects

```http
GET /projects
```

**Response:**
```json
{
  "data": [
    {
      "id": "proj_123",
      "name": "DevOps",
      "key": "DEVOPS",
      "description": "DevOps processes",
      "icon": "server",
      "color": "#3B82F6",
      "created_at": "2024-01-15T10:00:00Z"
    }
  ]
}
```

### Create Project

```http
POST /projects
Content-Type: application/json

{
  "name": "DevOps",
  "key": "DEVOPS",
  "description": "DevOps processes",
  "icon": "server",
  "color": "#3B82F6"
}
```

**Response:** `201 Created`
```json
{
  "data": {
    "id": "proj_123",
    "name": "DevOps",
    ...
  }
}
```

### Get Project

```http
GET /projects/:id
```

### Update Project

```http
PATCH /projects/:id
Content-Type: application/json

{
  "name": "New Name",
  "description": "Updated description"
}
```

### Delete Project

```http
DELETE /projects/:id
```

**Response:** `204 No Content`

### List Project Members

```http
GET /projects/:id/members
```

**Response:**
```json
{
  "data": [
    {
      "user_id": "user_123",
      "role": "admin",
      "user": {
        "id": "user_123",
        "name": "John Doe",
        "email": "john@example.com",
        "avatar": "https://..."
      },
      "joined_at": "2024-01-15T10:00:00Z"
    }
  ]
}
```

### Add Project Member

```http
POST /projects/:id/members
Content-Type: application/json

{
  "user_id": "user_456",
  "role": "member"
}
```

### Remove Project Member

```http
DELETE /projects/:id/members/:user_id
```

---

## Processes API

### List Processes

```http
GET /projects/:project_id/processes
```

**Response:**
```json
{
  "data": [
    {
      "id": "proc_123",
      "project_id": "proj_123",
      "name": "Deployment Request",
      "description": "Request a deployment",
      "prefix": "DEP",
      "icon": "rocket",
      "color": "#10B981",
      "status": "published",
      "stages": [
        {
          "id": "stage_1",
          "name": "Pending",
          "color": "#F59E0B",
          "order": 0,
          "is_initial": true,
          "is_terminal": false
        },
        {
          "id": "stage_2",
          "name": "In Progress",
          "color": "#3B82F6",
          "order": 1
        },
        {
          "id": "stage_3",
          "name": "Completed",
          "color": "#10B981",
          "order": 2,
          "is_terminal": true
        }
      ],
      "form_id": "form_123",
      "created_at": "2024-01-15T10:00:00Z"
    }
  ]
}
```

### Create Process

```http
POST /projects/:project_id/processes
Content-Type: application/json

{
  "name": "Deployment Request",
  "description": "Request a deployment",
  "prefix": "DEP",
  "icon": "rocket",
  "color": "#10B981",
  "stages": [
    { "name": "Pending", "color": "#F59E0B", "is_initial": true },
    { "name": "In Progress", "color": "#3B82F6" },
    { "name": "Completed", "color": "#10B981", "is_terminal": true }
  ]
}
```

### Get Process

```http
GET /processes/:id
```

### Update Process

```http
PATCH /processes/:id
Content-Type: application/json

{
  "name": "Updated Name",
  "stages": [...]
}
```

### Publish Process

```http
POST /processes/:id/publish
```

### Add Stage

```http
POST /processes/:id/stages
Content-Type: application/json

{
  "name": "Review",
  "color": "#8B5CF6",
  "order": 1
}
```

### Reorder Stages

```http
PUT /processes/:id/stages/order
Content-Type: application/json

{
  "order": ["stage_1", "stage_3", "stage_2"]
}
```

---

## Tickets API

### List Tickets

```http
GET /processes/:process_id/tickets?page=1&limit=20&stage_id=xxx&priority=high
```

**Response:**
```json
{
  "data": [
    {
      "id": "ticket_123",
      "project_id": "proj_123",
      "process_id": "proc_123",
      "number": 42,
      "key": "DEP-042",
      "title": "Deploy v2.1 to production",
      "stage_id": "stage_1",
      "priority": "high",
      "data": {
        "environment": "production",
        "version": "2.1.0",
        "description": "Quarterly release"
      },
      "created_by": "user_123",
      "assignee_id": "user_456",
      "watchers": ["user_123", "user_789"],
      "due_date": "2024-01-20T18:00:00Z",
      "version": 3,
      "created_at": "2024-01-15T10:00:00Z",
      "updated_at": "2024-01-15T14:30:00Z"
    }
  ],
  "meta": {
    "total": 156,
    "page": 1,
    "limit": 20
  }
}
```

### Get Kanban View

```http
GET /processes/:process_id/tickets/kanban
```

**Response:**
```json
{
  "data": {
    "columns": {
      "stage_1": {
        "stage": { "id": "stage_1", "name": "Pending", "color": "#F59E0B" },
        "tickets": [...],
        "count": 12
      },
      "stage_2": {
        "stage": { "id": "stage_2", "name": "In Progress", "color": "#3B82F6" },
        "tickets": [...],
        "count": 8
      }
    }
  }
}
```

### Create Ticket

```http
POST /processes/:process_id/tickets
Content-Type: application/json

{
  "title": "Deploy v2.1 to production",
  "priority": "high",
  "data": {
    "environment": "production",
    "version": "2.1.0",
    "description": "Quarterly release"
  },
  "assignee_id": "user_456",
  "due_date": "2024-01-20T18:00:00Z"
}
```

**Response:** `201 Created`
```json
{
  "data": {
    "id": "ticket_123",
    "key": "DEP-042",
    ...
  }
}
```

### Get Ticket

```http
GET /tickets/:id
```

### Get Ticket by Key

```http
GET /tickets/key/:key
```
Example: `GET /tickets/key/DEP-042`

### Update Ticket

Requires version for optimistic locking (via header or body).

```http
PATCH /tickets/:id
If-Match: "3"
Content-Type: application/json

{
  "title": "Updated title",
  "priority": "critical",
  "data": {
    "release_version": "2.1.1"
  }
}
```

Or with version in body:
```json
{
  "version": 3,
  "title": "Updated title"
}
```

**Response:** `200 OK`
```json
{
  "data": {
    "id": "ticket_123",
    "title": "Updated title",
    "version": 4,
    ...
  }
}
```

**Response Headers:**
```
ETag: "4"
```

**Conflict Response:** `409 Conflict` (see Optimistic Locking section)

### Change Stage

```http
POST /tickets/:id/stage
Content-Type: application/json

{
  "stage_id": "stage_2"
}
```

### Assign Ticket

```http
POST /tickets/:id/assign
Content-Type: application/json

{
  "user_id": "user_456"
}
```

### Add Watcher

```http
POST /tickets/:id/watchers
Content-Type: application/json

{
  "user_id": "user_789"
}
```

### Remove Watcher

```http
DELETE /tickets/:id/watchers/:user_id
```

### Delete Ticket

```http
DELETE /tickets/:id
```

---

## Comments API

### List Comments

```http
GET /tickets/:ticket_id/comments
```

**Response:**
```json
{
  "data": [
    {
      "id": "comment_123",
      "ticket_id": "ticket_123",
      "author": {
        "id": "user_123",
        "name": "John Doe",
        "avatar": "https://..."
      },
      "content": "Starting deployment now.",
      "is_edited": false,
      "created_at": "2024-01-15T14:30:00Z"
    }
  ]
}
```

### Add Comment

```http
POST /tickets/:ticket_id/comments
Content-Type: application/json

{
  "content": "Starting deployment now."
}
```

### Update Comment

```http
PATCH /comments/:id
Content-Type: application/json

{
  "content": "Updated comment content"
}
```

### Delete Comment

```http
DELETE /comments/:id
```

---

## Activity API

### Get Ticket Activity

```http
GET /tickets/:ticket_id/activity?limit=50
```

**Response:**
```json
{
  "data": [
    {
      "id": "activity_123",
      "ticket_id": "ticket_123",
      "actor": {
        "id": "user_123",
        "name": "John Doe"
      },
      "action": "stage_changed",
      "field": "stage_id",
      "old_value": "stage_1",
      "new_value": "stage_2",
      "metadata": {
        "old_stage_name": "Pending",
        "new_stage_name": "In Progress"
      },
      "created_at": "2024-01-15T14:30:00Z"
    }
  ]
}
```

---

## Forms API

### List Forms

```http
GET /projects/:project_id/forms
```

### Create Form

```http
POST /projects/:project_id/forms
Content-Type: application/json

{
  "name": "Deployment Request Form",
  "description": "Form for requesting deployments",
  "process_id": "proc_123",
  "fields": [
    {
      "type": "text",
      "name": "version",
      "label": "Version",
      "placeholder": "e.g., 2.1.0",
      "required": true,
      "validation": {
        "pattern": "^\\d+\\.\\d+\\.\\d+$",
        "message": "Version must be in format X.Y.Z"
      }
    },
    {
      "type": "select",
      "name": "environment",
      "label": "Environment",
      "required": true,
      "options": [
        { "value": "staging", "label": "Staging" },
        { "value": "production", "label": "Production" }
      ]
    },
    {
      "type": "textarea",
      "name": "description",
      "label": "Description",
      "placeholder": "Describe the changes",
      "validation": {
        "min_length": 10
      }
    }
  ],
  "settings": {
    "submit_button_text": "Submit Request",
    "success_message": "Your deployment request has been submitted.",
    "create_ticket": true,
    "title_field": "version"
  }
}
```

### Get Form

```http
GET /forms/:id
```

### Get Form for Rendering

```http
GET /forms/:id/render
```

Returns form with evaluated conditional logic.

### Update Form

```http
PATCH /forms/:id
Content-Type: application/json

{
  "name": "Updated Form Name",
  "fields": [...]
}
```

### Publish Form

```http
POST /forms/:id/publish
```

### Submit Form

```http
POST /forms/:id/submit
Content-Type: application/json

{
  "version": "2.1.0",
  "environment": "production",
  "description": "Quarterly release with new features"
}
```

**Response:**
```json
{
  "data": {
    "ticket": {
      "id": "ticket_123",
      "key": "DEP-042"
    },
    "message": "Your deployment request has been submitted."
  }
}
```

---

## Workflows API

> **Unified Workflow Engine**: Visual workflows and automations use the same execution engine.
> - `visual` workflows: Complex n8n-style workflows with multiple nodes
> - `automation` workflows: Simple 2-node trigger→action patterns (created via Automations API)

### List Workflows

```http
GET /projects/:project_id/workflows?type=visual
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | string | Filter by workflow type: `visual`, `automation`, or omit for all |
| `process_id` | string | Filter by associated process |
| `enabled` | boolean | Filter by enabled status |

**Response:**
```json
{
  "data": [
    {
      "id": "workflow_123",
      "project_id": "proj_123",
      "process_id": "proc_123",
      "name": "Deployment Approval",
      "description": "Approval workflow for production deployments",
      "workflow_type": "visual",
      "enabled": true,
      "trigger": {
        "type": "stage_entry",
        "process_id": "proc_123",
        "config": { "stage_id": "stage_2" }
      },
      "node_count": 4,
      "created_at": "2024-01-15T10:00:00Z",
      "updated_at": "2024-01-15T10:00:00Z"
    }
  ]
}
```

### Create Workflow (Visual)

```http
POST /projects/:project_id/workflows
Content-Type: application/json

{
  "name": "Deployment Approval",
  "description": "Approval workflow for production deployments",
  "workflow_type": "visual",
  "process_id": "proc_123",
  "trigger": {
    "type": "stage_entry",
    "config": {
      "stage_id": "stage_2"
    }
  },
  "nodes": [
    {
      "id": "start",
      "type": "start",
      "position": { "x": 100, "y": 100 }
    },
    {
      "id": "approval",
      "type": "approval",
      "config": {
        "approvers": ["user_123"],
        "timeout_hours": 24
      },
      "position": { "x": 300, "y": 100 }
    },
    {
      "id": "notify",
      "type": "slack",
      "config": {
        "channel": "#deployments",
        "message": "Deployment {{ticket.key}} approved!"
      },
      "position": { "x": 500, "y": 100 }
    },
    {
      "id": "end",
      "type": "end",
      "position": { "x": 700, "y": 100 }
    }
  ],
  "edges": [
    { "from": "start", "to": "approval" },
    { "from": "approval", "to": "notify", "condition": "approved" },
    { "from": "notify", "to": "end" }
  ]
}
```

### Get Workflow

```http
GET /workflows/:id
```

### Update Workflow

```http
PATCH /workflows/:id
Content-Type: application/json

{
  "name": "Updated Workflow",
  "nodes": [...],
  "edges": [...]
}
```

### Publish Workflow

```http
POST /workflows/:id/publish
```

### Execute Workflow Manually

```http
POST /workflows/:id/execute
Content-Type: application/json

{
  "ticket_id": "ticket_123",
  "input": {}
}
```

**Response:**
```json
{
  "data": {
    "execution_id": "exec_123",
    "status": "running"
  }
}
```

### Get Workflow Execution

```http
GET /workflows/executions/:id
```

**Response:**
```json
{
  "data": {
    "id": "exec_123",
    "workflow_id": "workflow_123",
    "workflow_type": "visual",
    "ticket_id": "ticket_456",
    "status": "completed",
    "current_node": "end",
    "trigger": {
      "type": "stage_entry",
      "event_id": "evt_789"
    },
    "node_states": {
      "start": {
        "status": "completed",
        "started_at": "2024-01-15T14:30:00Z",
        "completed_at": "2024-01-15T14:30:01Z"
      },
      "approval": {
        "status": "completed",
        "started_at": "2024-01-15T14:30:01Z",
        "completed_at": "2024-01-15T14:34:00Z",
        "output": { "approved": true, "approver_id": "user_123" }
      },
      "notify": {
        "status": "completed",
        "started_at": "2024-01-15T14:34:00Z",
        "completed_at": "2024-01-15T14:34:02Z"
      },
      "end": {
        "status": "completed",
        "completed_at": "2024-01-15T14:34:02Z"
      }
    },
    "context": {
      "ticket": { "id": "ticket_456", "key": "DEP-042" }
    },
    "error": null,
    "retry_count": 0,
    "started_at": "2024-01-15T14:30:00Z",
    "completed_at": "2024-01-15T14:34:02Z"
  }
}
```

### List Workflow Executions

```http
GET /workflows/:id/executions?status=running&limit=20
```

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | string | Filter by status: `pending`, `running`, `completed`, `failed` |
| `ticket_id` | string | Filter by ticket |
| `limit` | int | Max results (default: 20) |

**Response:**
```json
{
  "data": [
    {
      "id": "exec_123",
      "workflow_id": "workflow_123",
      "status": "completed",
      "trigger_type": "stage_entry",
      "ticket_key": "DEP-042",
      "started_at": "2024-01-15T14:30:00Z",
      "completed_at": "2024-01-15T14:34:02Z",
      "duration_ms": 242000
    }
  ],
  "meta": {
    "total": 156,
    "page": 1,
    "limit": 20
  }
}
```

### Cancel Workflow Execution

```http
POST /workflows/executions/:id/cancel
```

**Response:**
```json
{
  "data": {
    "id": "exec_123",
    "status": "cancelled",
    "cancelled_at": "2024-01-15T14:32:00Z"
  }
}
```

### Retry Failed Execution

```http
POST /workflows/executions/:id/retry
```

**Response:**
```json
{
  "data": {
    "id": "exec_456",
    "original_execution_id": "exec_123",
    "status": "running"
  }
}
```

---

## Automations API

> **Simplified Interface**: The Automations API provides a user-friendly way to create simple trigger→action rules.
> Under the hood, automations are stored as 2-node workflows (`workflow_type: "automation"`) in the unified workflow engine.

### List Automations

```http
GET /projects/:project_id/automations
```

**Response:**
```json
{
  "data": [
    {
      "id": "auto_123",
      "workflow_id": "workflow_456",
      "project_id": "proj_123",
      "process_id": "proc_456",
      "name": "Auto-assign critical bugs",
      "description": "Assign critical bugs to on-call engineer",
      "enabled": true,
      "trigger": {
        "type": "ticket.created",
        "process_id": "proc_456"
      },
      "conditions": [
        { "field": "ticket.priority", "operator": "eq", "value": "critical" }
      ],
      "actions": [
        { "type": "assign_user", "config": { "user_id": "user_oncall" } },
        { "type": "send_slack", "config": { "channel": "#critical-alerts", "message": "..." } }
      ],
      "execution_count": 42,
      "last_executed_at": "2024-01-15T14:30:00Z",
      "created_at": "2024-01-10T10:00:00Z"
    }
  ]
}
```

### Create Automation

Creates a 2-node workflow under the hood: `Trigger Node → Action Node(s)`

```http
POST /projects/:project_id/automations
Content-Type: application/json

{
  "name": "Auto-assign critical bugs",
  "description": "Assign critical bugs to on-call engineer",
  "process_id": "proc_456",
  "trigger": {
    "type": "ticket.created"
  },
  "conditions": [
    {
      "field": "ticket.priority",
      "operator": "eq",
      "value": "critical"
    }
  ],
  "actions": [
    {
      "type": "assign_user",
      "config": { "user_id": "user_oncall" },
      "order": 0
    },
    {
      "type": "send_slack",
      "config": {
        "channel": "#critical-alerts",
        "message": "Critical ticket created: {{ticket.key}} - {{ticket.title}}"
      },
      "order": 1
    }
  ]
}
```

**Response:** `201 Created`
```json
{
  "data": {
    "id": "auto_123",
    "workflow_id": "workflow_456",
    "name": "Auto-assign critical bugs",
    "enabled": true
  }
}
```

### Trigger Types

| Type | Description |
|------|-------------|
| `ticket.created` | When a ticket is created |
| `ticket.updated` | When a ticket is updated |
| `ticket.stage_changed` | When ticket moves to a stage |
| `ticket.assigned` | When ticket is assigned |
| `schedule` | Cron-based schedule |

### Action Types

| Type | Description |
|------|-------------|
| `assign_user` | Assign ticket to a user |
| `change_stage` | Move ticket to a stage |
| `update_ticket` | Update ticket fields |
| `send_email` | Send email notification |
| `send_slack` | Send Slack message |
| `http_request` | Make HTTP request |
| `ai_action` | Execute AI-powered action |

### Condition Operators

| Operator | Description |
|----------|-------------|
| `eq` | Equal to |
| `ne` | Not equal to |
| `contains` | String contains |
| `not_contains` | String does not contain |
| `gt` | Greater than |
| `lt` | Less than |
| `in` | Value in list |
| `not_in` | Value not in list |
| `is_empty` | Field is empty |
| `is_not_empty` | Field is not empty |

### Get Automation

```http
GET /automations/:id
```

### Update Automation

```http
PATCH /automations/:id
Content-Type: application/json

{
  "name": "Updated name",
  "conditions": [...],
  "actions": [...]
}
```

### Enable Automation

```http
POST /automations/:id/enable
```

### Disable Automation

```http
POST /automations/:id/disable
```

### Test Automation (Dry Run)

Test automation against a ticket without executing actions.

```http
POST /automations/:id/test
Content-Type: application/json

{
  "ticket_id": "ticket_123"
}
```

**Response:**
```json
{
  "data": {
    "would_trigger": true,
    "condition_results": [
      { "field": "ticket.priority", "value": "critical", "passed": true }
    ],
    "actions_to_execute": [
      { "type": "assign_user", "config": { "user_id": "user_oncall" } },
      { "type": "send_slack", "config": { "channel": "#critical-alerts" } }
    ]
  }
}
```

### Get Execution History

```http
GET /automations/:id/executions?limit=50
```

**Response:**
```json
{
  "data": [
    {
      "id": "exec_123",
      "automation_id": "auto_123",
      "workflow_execution_id": "wfexec_456",
      "trigger_event": {
        "type": "ticket.created",
        "ticket_id": "ticket_123",
        "ticket_key": "BUG-042"
      },
      "status": "completed",
      "actions_executed": [
        { "type": "assign_user", "status": "success", "duration_ms": 45 },
        { "type": "send_slack", "status": "success", "duration_ms": 200 }
      ],
      "duration_ms": 245,
      "executed_at": "2024-01-15T14:30:00Z"
    }
  ],
  "meta": {
    "total": 42,
    "page": 1,
    "limit": 50
  }
}
```

---

## Scheduler API

Manages scheduled workflow runs and due date triggers.

### List Scheduled Workflows

```http
GET /projects/:project_id/schedules
```

**Response:**
```json
{
  "data": [
    {
      "id": "sched_123",
      "workflow_id": "workflow_456",
      "name": "Daily SLA Check",
      "description": "Check for overdue tickets daily",
      "cron": "0 9 * * *",
      "timezone": "America/New_York",
      "enabled": true,
      "next_run": "2024-01-16T09:00:00Z",
      "last_run": "2024-01-15T09:00:00Z",
      "last_status": "completed",
      "created_at": "2024-01-10T10:00:00Z"
    }
  ]
}
```

### Create Scheduled Workflow

```http
POST /projects/:project_id/schedules
Content-Type: application/json

{
  "workflow_id": "workflow_456",
  "name": "Daily SLA Check",
  "description": "Check for overdue tickets daily",
  "cron": "0 9 * * *",
  "timezone": "America/New_York",
  "enabled": true
}
```

### Get Schedule

```http
GET /schedules/:id
```

### Update Schedule

```http
PATCH /schedules/:id
Content-Type: application/json

{
  "cron": "0 8 * * *",
  "enabled": true
}
```

### Delete Schedule

```http
DELETE /schedules/:id
```

### Trigger Schedule Manually

```http
POST /schedules/:id/trigger
```

**Response:**
```json
{
  "data": {
    "execution_id": "exec_789",
    "status": "running"
  }
}
```

### Get Schedule History

```http
GET /schedules/:id/history?limit=20
```

**Response:**
```json
{
  "data": [
    {
      "execution_id": "exec_789",
      "scheduled_time": "2024-01-15T09:00:00Z",
      "started_at": "2024-01-15T09:00:01Z",
      "completed_at": "2024-01-15T09:00:05Z",
      "status": "completed",
      "duration_ms": 4000
    }
  ]
}
```

---

## AI API

### Chat

```http
POST /ai/chat
Content-Type: application/json

{
  "conversation_id": "conv_123",
  "message": "Show me all critical tickets assigned to John",
  "context": {
    "project_id": "proj_123"
  }
}
```

**Response:**
```json
{
  "data": {
    "id": "msg_456",
    "message": {
      "role": "assistant",
      "content": "I found 3 critical tickets assigned to John:\n\n1. **DEP-042**: Deploy v2.1 to production\n2. **BUG-108**: Login button broken\n3. **INC-015**: Database connection timeout",
      "tool_calls": []
    },
    "usage": {
      "prompt_tokens": 150,
      "completion_tokens": 85,
      "total_tokens": 235
    }
  }
}
```

### Chat Stream

```http
POST /ai/chat/stream
Content-Type: application/json

{
  "message": "Summarize this ticket"
}
```

**Response:** Server-Sent Events
```
data: {"content": "This ticket "}
data: {"content": "is about "}
data: {"content": "deploying..."}
data: {"finish_reason": "stop"}
```

### List Conversations

```http
GET /ai/conversations
```

### Create Conversation

```http
POST /ai/conversations
Content-Type: application/json

{
  "project_id": "proj_123",
  "ticket_id": "ticket_123"
}
```

### Get Conversation

```http
GET /ai/conversations/:id
```

### List AI Providers

```http
GET /ai/providers
```

**Response:**
```json
{
  "data": [
    {
      "id": "provider_1",
      "name": "OpenAI",
      "type": "openai",
      "enabled": true,
      "is_default": true,
      "models": [
        { "id": "gpt-4o", "name": "GPT-4o", "context_size": 128000 },
        { "id": "gpt-4o-mini", "name": "GPT-4o Mini", "context_size": 128000 }
      ]
    }
  ]
}
```

---

## File Upload API

### Upload File

```http
POST /files/upload
Content-Type: multipart/form-data

file: <binary>
ticket_id: ticket_123
```

**Response:**
```json
{
  "data": {
    "id": "file_123",
    "name": "screenshot.png",
    "size": 245678,
    "mime_type": "image/png",
    "url": "/files/file_123/download",
    "created_at": "2024-01-15T14:30:00Z"
  }
}
```

### Download File

```http
GET /files/:id/download
```

### Delete File

```http
DELETE /files/:id
```

---

## WebSocket API

### Connection

```
ws://localhost:8080/ws?token=<session_token>
```

### Message Format

```json
{
  "type": "subscribe",
  "channel": "ticket:ticket_123"
}
```

### Event Types

```json
// Ticket updated
{
  "type": "ticket.updated",
  "data": {
    "ticket_id": "ticket_123",
    "changes": { "stage_id": "stage_2" }
  }
}

// New comment
{
  "type": "comment.created",
  "data": {
    "ticket_id": "ticket_123",
    "comment": { ... }
  }
}

// Workflow progress
{
  "type": "workflow.progress",
  "data": {
    "execution_id": "exec_123",
    "current_node": "approval",
    "status": "waiting"
  }
}
```

---

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `UNAUTHORIZED` | 401 | Missing or invalid session |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `VALIDATION_ERROR` | 400 | Input validation failed |
| `CONFLICT` | 409 | Resource conflict (duplicate key or version mismatch) |
| `VERSION_CONFLICT` | 409 | Optimistic locking failed - resource was modified |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Server error |

---

## Rate Limiting

- Default: 100 requests/minute per user
- AI endpoints: 20 requests/minute per user
- File uploads: 10 requests/minute per user

Headers:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1705330800
```
