# FlowPilot - Design Documentation

> **Open Source Process Automation for DevOps Teams**
>
> *The missing bridge between Jenkins and Jira, with Kissflow simplicity*

## Overview

FlowPilot is an AI-native, self-hosted process automation tool designed for startups and DevOps teams. It combines:

- **Jenkins-like** automation and extensibility
- **Jira-like** ticket/issue management
- **Kissflow-like** visual workflow creation
- **AI-centric** assistance throughout

## Project Philosophy

- **KISS** - Keep It Simple, Stupid
- **Single Binary** - Easy deployment
- **Self-Hosted** - Full control
- **Open Source** - Apache 2.0 License
- **Startup-Friendly** - Minimal infrastructure

## Tech Stack

| Component | Technology |
|-----------|------------|
| Backend | Golang (single binary) |
| Frontend | React (embedded) |
| Database | MongoDB |
| Queue/Cache | Redis |
| Storage | S3/MinIO |
| Auth | OIDC |
| AI | Multi-provider (OpenAI, Claude, Gemini, xAI) |

## Documentation Structure

```
design/
├── README.md                    # This file
├── 01-requirements.md           # Consolidated requirements
├── 02-hld.md                    # High-Level Design
├── lld/                         # Low-Level Design
│   ├── 01-project-structure.md
│   ├── 02-auth-module.md
│   ├── 03-process-ticket-module.md
│   ├── 04-form-module.md
│   ├── 05-workflow-engine.md
│   ├── 06-automation-scheduler.md
│   └── 07-ai-engine.md
└── 03-api-contracts.md          # API specifications
```

## Quick Start (Future)

```bash
# Download binary
curl -L https://github.com/flowpilot/flowpilot/releases/latest/download/flowpilot-linux-amd64 -o flowpilot
chmod +x flowpilot

# Run server
./flowpilot server --config config.yaml
```

## License

Apache 2.0
