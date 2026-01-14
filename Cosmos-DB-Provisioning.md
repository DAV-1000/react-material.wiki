
## Overview
Details how and why the provisioning of the CosmosDB schema changed
## Why Changed
In the previous implementation there was no single source of truth for the db schema. Production deployment was in a yaml script which could not be used to stand up the db locally.
With the decision to try and implement integration testing entirely within GitHub using the CosmosDB emulator it was decided refactor this out both to have a single source of truth for the schema and also to be more in line with industry best practice
## Provisioning Model (diagram)
```mermaid
---
title: "Before: Imperative Provisioning"
---
flowchart LR
    subgraph Imperative[" "]
        A1[GitHub Actions YAML] --> A2[Bash / Script Logic]
        A2 --> A3[Azure CLI Commands]
        A3 --> A4[Cosmos DB]
        A2 -. conditional checks and loops .- A3
    end
```
```mermaid
---
title: "After: Declarative Provisioning"
---
flowchart LR
    subgraph Declarative[" "]
        B1[GitHub Actions YAML] --> B2["Bicep Templates
(Desired State)"]
        B2 --> B3[Azure Resource Manager]
        B3 --> B4[Cosmos DB]
        B3 --> B5[What-If and Validation]
    end
```
## Environment Strategy

This project uses a **single declarative Cosmos DB schema** and applies it consistently across **local**, **staging**, and **production** environments.  
Environment-specific differences are handled through **parameters and deployment context**, not through divergent provisioning logic.

### Principles

- **Single Source of Truth**  
  Cosmos DB databases and containers are defined once and reused across all environments.

- **Declarative, Idempotent Provisioning**  
  Infrastructure is described as desired state. Deployments are safe to re-run and converge on the declared configuration.

- **Environment Parity**  
  All environments use the same database and container definitions. Differences are limited to scale, names, and connectivity.

- **Separation of Concerns**  
  Application deployment and infrastructure definition are independent but coordinated.

---

### Environment Breakdown

#### Local (Cosmos DB Emulator)

- Uses the **Cosmos DB Emulator** for local development.
- Database and containers are created at runtime using the shared schema definition.
- No Azure resources are created or modified.
- Enables offline development and rapid iteration.

**Purpose:** Developer productivity and schema validation without cloud dependency.

---

#### Staging

- Cosmos DB resources are provisioned using **Bicep templates**.
- Uses the same schema as production.
- Throughput and autoscale settings may be reduced.
- Deployed automatically from the main branch or staging pipeline.

**Purpose:** Pre-production validation of schema, provisioning, and application behavior.

---

#### Production

- Cosmos DB resources are provisioned using the same **Bicep templates**.
- Parameters control production-grade throughput and naming.
- Changes are previewed using **ARM what-if** before deployment.
- Schema changes are deliberate, reviewed, and traceable.

**Purpose:** Stable, auditable, and repeatable infrastructure provisioning.

---

### What Changes Between Environments

| Aspect               | Local            | Staging          | Production       |
|---------------------|------------------|------------------|------------------|
| Provisioning Method | Emulator init    | Bicep + ARM      | Bicep + ARM      |
| Cosmos Account      | Emulator         | Azure Cosmos DB  | Azure Cosmos DB  |
| Schema Definition   | Shared           | Shared           | Shared           |
| Throughput          | N/A              | Reduced          | Production-grade |
| Cost Impact         | None             | Controlled       | Managed          |

---

### What Does *Not* Change

- Database names (logical)
- Container names (logical)
- Partition key definitions
- Indexing policies
- Overall data model

This ensures **behavioral consistency** across environments and prevents schema drift.

---

### Why This Strategy

This approach:

- Eliminates imperative provisioning logic from CI pipelines
- Prevents environment-specific schema divergence
- Enables previewable and auditable infrastructure changes
- Supports local development without Azure dependencies

## Implementation

The Cosmos DB provisioning model is implemented using a **single shared schema definition**, **environment-specific parameter files**, and **YAML workflows for orchestration**.  
This structure ensures consistency across environments while allowing safe, controlled variation where required.

---

### Implementation Overview

Provisioning logic is divided into three distinct responsibilities:

1. **Schema definition** — what exists  
2. **Parameters** — how it differs per environment  
3. **Orchestration** — when and where it is applied  
```mermaid
flowchart TB
    SCHEMA[cosmos.schema.json Single Source of Truth]

    PARAMS[Environment Parameter Files]
    PARAMS --> PL[params.local.json]
    PARAMS --> PS[params.staging.json]
    PARAMS --> PP[params.prod.json]

    SCHEMA --> BICEP[Bicep Template]
    PL --> BICEP
    PS --> BICEP
    PP --> BICEP

    YAML[GitHub Actions YAML] --> ARM[Azure Resource Manager]
    BICEP --> ARM

    ARM --> COSMOS[Cosmos DB]
```

---

### Schema Definition

The **Cosmos DB schema** (databases, containers, partition keys, indexing policies) is defined once in a dedicated schema file.

- This file contains **no environment-specific values**
- It is shared by:
  - Azure deployments (via Bicep)
  - Local emulator initialization
- Changes to schema are explicit, version-controlled, and reviewable

**Benefit:** Prevents schema drift across environments.

---

### Environment-Specific Parameters

Each environment provides its own parameter file to control values that legitimately differ:

- Throughput / autoscale
- Resource naming
- Feature flags
- Connection endpoints

[Diagram: Environment to Parameter File Mapping]

Parameter files are:
- Checked into source control
- Reviewed alongside schema changes
- Selected at deployment time

**Benefit:** Safe customization without logic duplication.

---

### Role of Bicep

Bicep acts as the **binding layer** between schema and parameters.

- Consumes the shared schema
- Applies environment parameters
- Declares the desired state for Cosmos DB
- Delegates enforcement to Azure Resource Manager

Bicep contains:
- No conditional existence checks
- No imperative loops
- No environment branching logic

**Benefit:** Predictable, idempotent deployments.

---

### Role of YAML (Orchestration Only)

YAML workflows are responsible for **orchestration**, not provisioning logic.

Responsibilities include:
- Selecting the target environment
- Authenticating with Azure
- Invoking Bicep deployments with the correct parameter file
- Running validation or what-if previews

```mermaid
flowchart LR
    DEV[Code Change]
    DEV --> PR[Pull Request]

    PR --> YAML[GitHub Actions YAML]
    YAML --> AUTH[Azure Login]
    AUTH --> SELECT[Select Environment
and Parameter File]
    SELECT --> DEPLOY[Invoke Bicep Deployment]
    DEPLOY --> ARM[Azure Resource Manager]
    ARM --> COSMOS[Cosmos DB]
```

YAML **does not**:
- Define Cosmos DB structure
- Perform existence checks
- Create resources imperatively

**Benefit:** CI/CD remains simple, readable, and low-risk.

---

### Local Development Path

Local development uses the **same schema definition**, applied outside of Azure.
```mermaid
flowchart LR
    SCHEMA[cosmos.schema.json
Single Source of Truth]
    SCHEMA --> EMULATOR[Cosmos DB Emulator]
    EMULATOR --> APP[Local Application Runtime]
```

- No Azure credentials required
- No Bicep deployment
- Schema parity with cloud environments

---

### Summary

This implementation ensures:

- One schema, many environments
- Declarative provisioning with preview and drift detection
- YAML used only for orchestration
- Reduced operational complexity and risk

The result is a clean separation of concerns and a provisioning model that scales with the application.


## Local Development Notes
## References