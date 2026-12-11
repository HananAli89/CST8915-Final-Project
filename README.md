# CST8915 Final Project – Cloud-Native Best Buy Store on AKS

**Student:** Hanan Ali
**Student ID:** 041153451
**Course:** CST8915 Full-stack Cloud-native Development
**Semester:** Fall 2026

## Manager Pitch Video



## Architecture

```mermaid
flowchart LR
    subgraph Users
        C[Customer browser]
        E[Employee browser]
    end

    subgraph AKS["AKS cluster (Sweden Central)"]
        SF[store-front<br/>Vue.js]
        SA[store-admin<br/>Vue.js]
        OS[order-service<br/>Node.js]
        PS[product-service<br/>Rust]
        MS[makeline-service<br/>Go]
        AI[ai-service<br/>Python]
        VC[virtual-customer<br/>Rust]
        VW[virtual-worker<br/>Rust]
    end

    subgraph Azure["Azure managed services"]
        SB[(Service Bus<br/>queue: orders)]
        DB[(Cosmos DB for MongoDB<br/>serverless)]
        EH[(Event Hubs<br/>orders-analytics)]
        ASA[Stream Analytics<br/>1/3 SU V2]
        BLOB[(Blob Storage<br/>analytics results)]
    end

    C --> SF
    E --> SA
    SF --> PS
    SF --> OS
    VC --> OS
    OS -->|order message| SB
    OS -->|order event| EH
    SB --> MS
    MS -->|orders + status| DB
    SA --> MS
    VW --> MS
    SA --> PS
    SA --> AI
    AI -.-> OPENAI[OpenAI API]
    EH --> ASA --> BLOB

    GH[GitHub Actions] -->|build + push| DH[Docker Hub]
    GH -->|kubectl set image| AKS

    classDef users fill:#FFF4CC,stroke:#C9A400,color:#3D3200
    classDef frontend fill:#DCE8FF,stroke:#0046BE,color:#0B2A66
    classDef backend fill:#CDEFE3,stroke:#13896B,color:#0B3D30
    classDef sim fill:#EDE3FF,stroke:#7A4DD8,color:#2E1A5C
    classDef managed fill:#FFE0CC,stroke:#E0661A,color:#5C2400
    classDef analytics fill:#FFD6E5,stroke:#D6336C,color:#5C0F2B
    classDef cicd fill:#E2F5D0,stroke:#4C9A1F,color:#1F3D0B
    classDef external fill:#EEEEEE,stroke:#888888,color:#333333,stroke-dasharray: 4 3

    class C,E users
    class SF,SA frontend
    class OS,PS,MS,AI backend
    class VC,VW sim
    class SB,DB managed
    class EH,ASA,BLOB analytics
    class GH,DH cicd
    class OPENAI external

    style Users fill:#FFFBEA,stroke:#C9A400
    style AKS fill:#F3F7FF,stroke:#0046BE,stroke-width:2px
    style Azure fill:#FFF6F0,stroke:#E0661A,stroke-width:2px
```


**Order flow.** A customer places an order in store-front. order-service sends the order to the Service Bus `orders` queue and publishes a copy to Event Hubs for analytics. makeline-service reads the queue and saves the order in Cosmos DB with status *pending*. An employee completes the order in store-admin, and makeline-service updates its status in Cosmos DB. virtual-customer and virtual-worker generate the same traffic automatically, which provides realistic data for the analytics.

## Application Components

| Component | Source Code | Docker Hub Image | Successful CI/CD Run |
| --- | --- | --- | --- |

## Azure Services and Design Rationale



## Cost Estimate (10,000 orders/month, CAD)



## Business Analytics



## Deployment Instructions



## Troubleshooting



## Starter Code and What I Changed




