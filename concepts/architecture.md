# Architecture

OpsNode is built with a high-performance, distributed architecture using Go.

## Core Components

### 1. Engine

The central orchestrator that manages workflow registration, scheduling, and execution status.

### 2. Worker Pool

A scalable pool of workers that handle the actual execution of tasks. Workers subscribe to queues and process tasks concurrently.

### 3. Executor Registry

A registry that maps task `kind` identifiers to their respective Go implementations (Executors).

### 4. Context Manager

Manages the state and variable context for each workflow execution, ensuring data isolations and availability across tasks.

## Sequence Diagram

```mermaid
sequenceDiagram
    participant API as Client API
    participant Engine as OpsNode Engine
    participant Worker as Execution Worker
    participant Ext as External Service

    API->>Engine: Trigger Workflow (POST /execute)
    Engine->>Engine: Resolve Tasks & Context
    Engine->>Worker: Dispatch Task
    Worker->>Ext: Execute Action (e.g. HTTP)
    Ext-->>Worker: Response
    Worker-->>Engine: Task Result
    Engine-->>API: WebSocket Update / Final Result
```

## State Management

OpsNode uses Redis (optional) for distributed task queuing and MySQL for persistent storage of workflow definitions and execution logs.
