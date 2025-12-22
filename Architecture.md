# Architecture

## System Overview

Apache TacticalMesh uses a hub-and-spoke architecture with these components:

### Mesh Controller (Backend)
- **Technology**: Python/FastAPI
- **Purpose**: Central C2, node registry, command dispatch
- **Database**: PostgreSQL

### Web Console (Frontend)
- **Technology**: React/TypeScript/Material UI
- **Purpose**: Operator interface for management

### Node Agent
- **Technology**: Python
- **Purpose**: Runs on edge devices, reports to controller

## Communication Flow

1. Agent registers with Controller
2. Agent sends periodic heartbeats with telemetry
3. Controller dispatches commands during heartbeat response
4. Agent executes commands and reports results

## Technology Stack

| Component | Technology |
|-----------|------------|
| Backend | Python / FastAPI |
| Database | PostgreSQL |
| Frontend | React / TypeScript |
| Agent | Python |
| Deployment | Docker / Kubernetes |