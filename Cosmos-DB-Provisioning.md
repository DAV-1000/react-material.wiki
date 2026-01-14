
Overview
Why We Changed
Provisioning Model (diagram)
flowchart LR
    subgraph Imperative["Before: Imperative Provisioning"]
        A1[GitHub Actions<br/>YAML] --> A2[Bash / Script Logic]
        A2 --> A3[Azure CLI Commands]
        A3 --> A4[Cosmos DB]
        A2 -. conditional checks & loops .- A3
    end

    subgraph Declarative["After: Declarative Provisioning"]
        B1[GitHub Actions<br/>YAML] --> B2[Bicep Templates<br/>(Desired State)]
        B2 --> B3[Azure Resource Manager]
        B3 --> B4[Cosmos DB]
        B3 --> B5[What-If / Validation]
    end
Environment Strategy
Local Development Notes
References