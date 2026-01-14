
## Overview

## Why We Changed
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
## Local Development Notes
## References