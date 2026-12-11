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

| Service | Why I chose it | Trade-off I considered |
| --- | --- | --- |
| **Azure Kubernetes Service** (Free tier, 2 × Standard_B2as_v2) | Required by the brief; runs all 8 containers with self-healing and rolling updates. Burstable B-series nodes suit a workload that is mostly idle between orders. | The Standard tier adds a financially backed uptime SLA for about CAD $104/month. For a prototype, the Free tier is enough; production would move to Standard. |
| **Azure Service Bus** (Basic, one queue) | Replaces the self-hosted RabbitMQ from Lab 8, which lost every queued order when its pod restarted because it had no persistent storage. Service Bus stores messages durably and is fully managed. The services already support it over AMQP, so the switch needed configuration only. | Standard tier adds topics/subscriptions but has a base charge (~CAD $14/month). One queue with one consumer does not need topics, so Basic is the cheaper fit. |
| **Azure Cosmos DB for MongoDB** (serverless) | Replaces the self-hosted MongoDB StatefulSet. makeline-service already uses the MongoDB driver, so only the connection string changes. Serverless bills per request, which costs about a dollar a month at 10,000 orders. | My Lab 8 research proposed Azure DocumentDB (vCore). Its smallest burstable 2-vCore compute is billed every hour (~CAD $104/month) even when idle. Serverless is far cheaper at this volume; DocumentDB becomes better value at sustained high traffic. |
| **Azure Event Hubs** (Basic, 1 TU) | Gives Stream Analytics a streaming input. Stream Analytics cannot read from Service Bus or Cosmos DB directly, so order-service publishes each order to Event Hubs as well. | An extra service and an extra code path in order-service. The alternative—querying Cosmos DB on a schedule—would add load to the operational database. |
| **Azure Stream Analytics** (1/3 SU V2) | Answers the manager's question with a SQL-like query over live orders, writing results to Blob Storage. | It is the largest variable cost (~CAD $136/month if it runs 24/7). Because it bills only while running, a store could run it during business hours only and roughly halve the cost. |
| **Azure Blob Storage** (Hot LRS) | Cheap, durable output for the Stream Analytics results. | Negligible cost; Power BI could replace it later for live dashboards. |

**Region.** All resources are in **Sweden Central** because my Azure for Students subscription restricts the allowed regions and Sweden Central reliably offers the AKS node size I need. For a Canadian retailer, **Canada Central** would be the production choice for lower latency to Canadian customers and to keep customer data in Canada.

**Configuration.** Non-secret settings (queue name, database name, Event Hub name, Service Bus namespace) are in the `bestbuy-config` ConfigMap. Connection strings and keys are in the `bestbuy-secrets` Secret, created from a `secrets.yaml` that is git-ignored; `Deployment Files/secrets.example.yaml` shows the required keys with placeholder values.


## Cost Estimate (10,000 orders/month, CAD)



## Business Analytics



## Deployment Instructions



## Troubleshooting



## Starter Code and What I Changed




