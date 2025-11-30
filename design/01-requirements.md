# FlowPilot - Requirements

## Vision

Build an open-source (Apache 2.0) process automation tool that fills the gap between Jenkins and Jira, with Kissflow-like simplicity. Designed for startups and DevOps teams who need process automation without enterprise complexity.

## Target Users

- Startups needing lightweight process automation
- DevOps teams managing workflows
- Teams transitioning from spreadsheets to structured processes
- Organizations that can't afford Jira + separate process engines

## Core Pillars

```
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│   JENKINS     │   │    JIRA       │   │   KISSFLOW    │
│   ─────────   │   │   ─────────   │   │   ─────────   │
│ • Automation  │   │ • Tickets     │   │ • Visual      │
│ • Plugins     │   │ • Boards      │   │   Workflows   │
│ • Extensible  │   │ • Tracking    │   │ • Forms       │
└───────┬───────┘   └───────┬───────┘   └───────┬───────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │     FLOWPILOT       │
                 │    ─────────────    │
                 │  + AI-Native        │
                 │  + Self-Hosted      │
                 │  + Open Source      │
                 └─────────────────────┘
```

## MVP Features

### Included in MVP

| Feature | Description |
|---------|-------------|
| Projects | Workspaces to organize processes |
| Process Templates | Reusable process definitions with stages |
| Tickets | Instances of processes (like issues) |
| Forms | Dynamic form builder with validation |
| Visual Workflow Builder | Drag-drop workflow creation |
| Automations | Trigger-action rules |
| Scheduled Tasks | Cron-based automation |
| Comments & Activity | Collaboration on tickets |
| OIDC Auth | Google, Okta, Auth0, Keycloak |
| AI Assistant | Sidebar chat, copilot features |
| Notifications | Slack, Email via webhooks/SMTP |
| S3 Storage | File attachments |

### Excluded from MVP (Future)

| Feature | Reason |
|---------|--------|
| Agent Nodes | Simplify to single-node first |
| Plugin System | Built-in integrations first |
| Marketplace | No ecosystem yet |
| Advanced Analytics | Basic metrics sufficient |
| White-labeling | Not needed for MVP |
| CI/CD Pipelines | Use Jenkins/GitHub Actions |

## Technical Requirements

### Architecture

| Aspect | Decision |
|--------|----------|
| Deployment | Single binary, self-hosted |
| Tenancy | Single tenant |
| Database | MongoDB |
| Cache/Queue | Redis |
| Storage | S3/MinIO |
| Auth | OIDC only |

### Non-Functional

| Requirement | Target |
|-------------|--------|
| Startup Time | < 5 seconds |
| Memory Usage | < 512MB base |
| Concurrent Users | 100+ |
| API Latency | < 200ms p95 |

## Constraints

1. **Single Node MVP** - No distributed execution initially
2. **OIDC Only** - No local auth, LDAP, or SAML
3. **No CI/CD** - Focus on process automation, not builds
4. **Built-in AI Only** - Plugin system for AI comes later

## Success Metrics

1. Deploy in < 5 minutes
2. Create first process in < 10 minutes
3. No external services required beyond MongoDB + Redis
4. Community adoption and contributions
