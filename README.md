# CST8915 Final Project – Cloud-Native Best Buy Store on AKS

**Student:** Hanan Ali

**Student ID:** 041153451

**Course:** CST8915 Full-stack Cloud-native Development

**Semester:** Fall 2026

## Manager Pitch Video
[Watch the manager pitch on YouTube](https://youtu.be/B1xNOpHvS28)


## Architecture

```mermaid
flowchart LR
    subgraph Users
        C[Customer browser]
        E[Employee browser]
        M[Manager browser]
    end

    subgraph AKS["AKS cluster (Sweden Central)"]
        SF[store-front<br/>Vue.js]
        SA[store-admin<br/>Vue.js]
        OS[order-service<br/>Node.js · HPA 1–3 pods]
        PS[product-service<br/>Rust]
        MS[makeline-service<br/>Go]
        AI[ai-service<br/>Python]
        VC[virtual-customer<br/>Rust]
        VW[virtual-worker<br/>Rust]
        DASH[analytics-dashboard<br/>Node.js]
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
    M -.->|kubectl port-forward| DASH
    BLOB --> DASH
    DB --> DASH
    DASH --> PS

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

    class C,E,M users
    class SF,SA frontend
    class OS,PS,MS,AI,DASH backend
    class VC,VW sim
    class SB,DB managed
    class EH,ASA,BLOB analytics
    class GH,DH cicd
    class OPENAI external

    style Users fill:#FFFBEA,stroke:#C9A400
    style AKS fill:#F3F7FF,stroke:#0046BE,stroke-width:2px
    style Azure fill:#FFF6F0,stroke:#E0661A,stroke-width:2px
```


**Order flow.** A customer places an order in store-front. order-service sends the order to the Service Bus `orders` queue and publishes a copy to Event Hubs for analytics. makeline-service reads the queue and saves the order in Cosmos DB with status *pending*. An employee completes the order in store-admin, and makeline-service updates its status in Cosmos DB. virtual-customer and virtual-worker generate the same traffic automatically, which provides realistic data for the analytics. The analytics-dashboard service combines the Stream Analytics results with live order data from Cosmos DB for the store manager.

## Application Components

| Component | Source Code | Docker Hub Image | Successful CI/CD Run |
| --- | --- | --- | --- |
| store-front | [store-front-L8](https://github.com/HananAli89/store-front-L8) | [hananali89/store-front:lab8](https://hub.docker.com/r/hananali89/store-front) | [Run](https://github.com/HananAli89/store-front-L8/actions/runs/49045670868) |
| store-admin | [store-admin-L8](https://github.com/HananAli89/store-admin-L8) | [hananali89/store-admin:lab8](https://hub.docker.com/r/hananali89/store-admin) | [Run](https://github.com/HananAli89/store-admin-L8/actions/runs/48917988439) |
| order-service | [order-service-L8](https://github.com/HananAli89/order-service-L8) | [hananali89/order-service:lab8](https://hub.docker.com/r/hananali89/order-service) | [Run](https://github.com/HananAli89/order-service-L8/actions/runs/48917970779) |
| product-service | [product-service-L8](https://github.com/HananAli89/product-service-L8) | [hananali89/product-service:lab8](https://hub.docker.com/r/hananali89/product-service) | [Run](https://github.com/HananAli89/product-service-L8/actions/runs/48917979567) |
| makeline-service | [makeline-service-L8](https://github.com/HananAli89/makeline-service-L8) | [hananali89/makeline-service:lab8](https://hub.docker.com/r/hananali89/makeline-service) | [Run](https://github.com/HananAli89/makeline-service-L8/actions/runs/48917962507) |
| ai-service | [ai-service-L8](https://github.com/HananAli89/ai-service-L8) | [hananali89/ai-service:lab8](https://hub.docker.com/r/hananali89/ai-service) | [Run](https://github.com/HananAli89/ai-service-L8/actions/runs/48917955845) |
| virtual-customer | [virtual-customer-L8](https://github.com/HananAli89/virtual-customer-L8) | [hananali89/virtual-customer:lab8](https://hub.docker.com/r/hananali89/virtual-customer) | [Run](https://github.com/HananAli89/virtual-customer-L8/actions/runs/48918021078) |
| virtual-worker | [virtual-worker-L8](https://github.com/HananAli89/virtual-worker-L8) | [hananali89/virtual-worker:lab8](https://hub.docker.com/r/hananali89/virtual-worker) | [Run](https://github.com/HananAli89/virtual-worker-L8/actions/runs/48918032451) |
| analytics-dashboard | [analytics-dashboard](https://github.com/HananAli89/analytics-dashboard) | [hananali89/analytics-dashboard:latest](https://hub.docker.com/r/hananali89/analytics-dashboard) | [Run](https://github.com/HananAli89/analytics-dashboard/actions/runs/49034159512) |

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

**Assumptions**
- Region: **Sweden Central**. Pay-as-you-go list prices **before student credits**, in **CAD**.
- 730 hours/month; every service runs 24/7.
- 10,000 orders/month, 2–3 line items per order, about 1 KB per order document.
- Service Bus: about 3 operations per order (send, receive, complete) plus queue polling by makeline-service, estimated at 3 million operations/month.
- Cosmos DB: about 2 million request units/month (insert and status update per order, plus store-admin and the dashboard reading orders), 1 GB of storage.
- Event Hubs: one event per order (0.01 million events/month).
- AKS creates one outbound public IP plus one public IP each for store-front and store-admin.
- OpenAI usage by ai-service is billed outside Azure and is excluded.

**Estimate from the Azure Pricing Calculator** ([shared estimate](https://azure.com/e/aed7e3ee6c5c410ea921663dfc322512), exported to [`docs/azure-pricing-estimate.xlsx`](docs/azure-pricing-estimate.xlsx), created Dec 12, 2026)

| Service | Tier / configuration | Monthly (CAD) |
| --- | --- | ---: |
| Azure Kubernetes Service | Free tier control plane; 2 × B2as v2 (2 vCPU, 8 GB) Linux nodes × 730 h; 2 × Premium SSD P10 OS disks | 224.67 |
| Load Balancer | Standard, 5 rules, 1 GB processed | 26.13 |
| Public IP addresses | 3 × Standard static IPv4 × 730 h | 15.67 |
| Service Bus | Basic, 3 million operations | 0.21 |
| Azure Cosmos DB for MongoDB (RU) | Serverless, 2 million RUs, 1 GB storage | 1.23 |
| Event Hubs | Basic, 1 throughput unit × 730 h, 0.01 million events | 15.68 |
| Azure Stream Analytics | Standard V2, 1/3 streaming unit × 730 h | 136.30 |
| Storage account (Blob) | General Purpose v2, Hot, LRS, 1 GB plus operations | 1.52 |
| **Total** | | **421.42** |

![Azure Pricing Calculator total](screenshots/cost-pricing-calculator.png)

**Cross-check.** Before using the calculator, I priced each meter with the Azure Retail Prices API (`currencyCode='CAD'`). It gave about CAD $420/month, within $2 of the calculator. Microsoft prices Azure in USD; the calculator converts at 1 USD = 1.43 CAD.

**What drives the cost.** About 63% is the always-on AKS footprint (nodes, disks, load balancer, IPs) and about 32% is Stream Analytics. The per-order services (Service Bus, Cosmos DB and Event Hubs ingress) cost under CAD $2 combined, so the bill barely changes if orders grow tenfold. The analytics dashboard runs on the existing nodes and uses no public IP, so it adds no cost.

**Options I compared**
- **AKS Standard tier** (uptime SLA): about CAD $104/month more. Recommended before going live; not needed for a prototype.
- **Service Bus Standard**: about CAD $14/month base charge for topics, which one queue with one consumer doesn't need.
- **Azure DocumentDB (vCore)** instead of Cosmos DB serverless: the smallest burstable cluster bills about CAD $104/month even when idle, versus about CAD $1 for serverless at this volume.

**How it could be cheaper.** Smaller node OS disks (32 GB instead of the 128 GB default) would save about CAD $50/month, and running Stream Analytics only during store hours would save about CAD $68/month.

**Sources**
- Azure Pricing Calculator: https://azure.microsoft.com/pricing/calculator/
- Azure Retail Prices API: https://learn.microsoft.com/rest/api/cost-management/retail-prices/azure-retail-prices
- AKS tiers: https://prices.azure.com/api/retail/prices?currencyCode='CAD'&$filter=serviceName eq 'Azure Kubernetes Service' and armRegionName eq 'swedencentral'
- Service Bus: https://prices.azure.com/api/retail/prices?currencyCode='CAD'&$filter=serviceName eq 'Service Bus' and armRegionName eq 'swedencentral'
- Cosmos DB and DocumentDB: https://prices.azure.com/api/retail/prices?currencyCode='CAD'&$filter=serviceName eq 'Azure Cosmos DB' and armRegionName eq 'swedencentral'
- Stream Analytics streaming units: https://learn.microsoft.com/azure/stream-analytics/stream-analytics-streaming-unit-consumption

## Business Analytics

**Manager's question:** *Which product categories bring in the most revenue, and how many units of each are we selling?*

**How the data flows.** order-service publishes every accepted order to the Event Hubs hub `orders-analytics` (in addition to the Service Bus queue). An Azure Stream Analytics job reads the hub, splits each order into line items, maps each product to a category, and writes units sold and revenue per category every 5 minutes to the Blob container `analytics-results`. Products are grouped by ID: 1–2 Computers, 3–4 TVs, 5–6 Audio, 7–8 Phones & Tablets, 9–10 Gaming.

**Stream Analytics query** (input `orders-input`, output `results-output`):

```sql
WITH Items AS (
    SELECT
        CAST(i.ArrayValue.productId AS bigint) AS productId,
        CAST(i.ArrayValue.quantity AS bigint) AS quantity,
        CAST(i.ArrayValue.price AS float) AS price
    FROM [orders-input] o TIMESTAMP BY EventEnqueuedUtcTime
    CROSS APPLY GetArrayElements(o.items) AS i
),
Categorized AS (
    SELECT
        CASE
            WHEN productId <= 2 THEN 'Computers'
            WHEN productId <= 4 THEN 'TVs'
            WHEN productId <= 6 THEN 'Audio'
            WHEN productId <= 8 THEN 'Phones & Tablets'
            ELSE 'Gaming'
        END AS category,
        quantity,
        price
    FROM Items
)
SELECT
    System.Timestamp() AS windowEnd,
    category,
    SUM(quantity) AS unitsSold,
    SUM(quantity * price) AS revenue
INTO [results-output]
FROM Categorized
GROUP BY category, TumblingWindow(minute, 5)
```

### How I know the result is correct

I stopped the order generator and placed orders by hand, so I knew the expected totals before looking at any results. Then I compared three independent answers: my hand calculation, an aggregation run directly against Cosmos DB, and the Stream Analytics output.

**Expected totals for the 4 orders in the database** (calculated by hand from the product prices)

| Category | Units | Revenue (CAD) |
| --- | ---: | ---: |
| TVs | 2 | 2,649.98 |
| Phones & Tablets | 2 | 1,799.98 |
| Computers | 1 | 1,099.99 |
| Audio | 3 | 939.97 |
| Gaming | 2 | 729.98 |
| **Total** | **10** | **7,219.90** |

**1. Cosmos DB aggregation (all 4 orders).** Matches the hand calculation exactly:

![Cosmos DB aggregation of all orders](screenshots/analytics-cosmos-all-orders.png)

**2. Stream Analytics output.** Total $4,459.93, which is lower by exactly **$2,759.97**. That is order 8971 (1 OLED TV + 2 headphones), which I placed *before* the job's start time, so Stream Analytics correctly did not count it:

![Stream Analytics output for the 5-minute window](screenshots/analytics-stream-analytics-output.png)

**3. Cosmos DB aggregation without order 8971.** Matches the Stream Analytics output row for row, to the cent:

![Cosmos DB aggregation matching the Stream Analytics window](screenshots/analytics-cosmos-matching-orders.png)

| Category | Hand calculation (3 orders) | Cosmos DB | Stream Analytics |
| --- | ---: | ---: | ---: |
| Phones & Tablets | 2 / $1,799.98 | 2 / $1,799.98 | 2 / $1,799.98 |
| Computers | 1 / $1,099.99 | 1 / $1,099.99 | 1 / $1,099.99 |
| Gaming | 2 / $729.98 | 2 / $729.98 | 2 / $729.98 |
| TVs | 1 / $649.99 | 1 / $649.99 | 1 / $649.99 |
| Audio | 1 / $179.99 | 1 / $179.99 | 1 / $179.99 |

**Result:** in this test, Phones & Tablets brought in the most revenue. With continuous traffic from virtual-customer, the same query keeps the answer up to date every 5 minutes.

### Live analytics dashboard (beyond the brief)

I added an `analytics-dashboard` service (Node.js/Express + Chart.js) that reads the Stream Analytics results from Blob Storage and live orders from Cosmos DB. It shows revenue by category, revenue per 5-minute window, the order pipeline (pending → fulfilled), top products, recent customers and orders of $1,500 or more. It runs in AKS with its own CI/CD pipeline and is kept internal (ClusterIP), so managers open it with `kubectl port-forward` instead of a public IP.

![Analytics dashboard](screenshots/analytics-dashboard.png)

## Deployment Instructions

All commands are run from PowerShell with the Azure CLI, `kubectl` and the GitHub CLI installed. Replace the `<...>` values with your own names.

### 1. Create the Azure resources (Sweden Central)

```powershell
az group create --name bestbuy-rg --location swedencentral
```
```powershell
az aks create --resource-group bestbuy-rg --name bestbuy-aks --tier free --node-count 2 --node-vm-size Standard_B2as_v2 --generate-ssh-keys
```
```powershell
az aks get-credentials --resource-group bestbuy-rg --name bestbuy-aks
```

**Service Bus** (Basic) with an `orders` queue and a Send/Listen policy:
```powershell
az servicebus namespace create --resource-group bestbuy-rg --name <servicebus-namespace> --sku Basic
az servicebus queue create --resource-group bestbuy-rg --namespace-name <servicebus-namespace> --name orders
az servicebus namespace authorization-rule create --resource-group bestbuy-rg --namespace-name <servicebus-namespace> --name bestbuy-app --rights Send Listen
```

**Cosmos DB for MongoDB** (serverless), then database `orderdb` and collection `orders`:
```powershell
az cosmosdb create --resource-group bestbuy-rg --name <cosmos-account> --kind MongoDB --capabilities EnableServerless EnableMongo
az cosmosdb mongodb database create --resource-group bestbuy-rg --account-name <cosmos-account> --name orderdb
az cosmosdb mongodb collection create --resource-group bestbuy-rg --account-name <cosmos-account> --database-name orderdb --name orders
```
In the portal, open the Cosmos DB account → **Features** → **Upgrade MongoDB server version** → **6.0** (makeline-service's Go driver needs wire version 9 or later; see Troubleshooting).

**Event Hubs** (Basic) with hub `orders-analytics` and two policies:
```powershell
az eventhubs namespace create --resource-group bestbuy-rg --name <eventhubs-namespace> --sku Basic
az eventhubs eventhub create --resource-group bestbuy-rg --namespace-name <eventhubs-namespace> --name orders-analytics --partition-count 1
az eventhubs eventhub authorization-rule create --resource-group bestbuy-rg --namespace-name <eventhubs-namespace> --eventhub-name orders-analytics --name order-service-send --rights Send
az eventhubs eventhub authorization-rule create --resource-group bestbuy-rg --namespace-name <eventhubs-namespace> --eventhub-name orders-analytics --name asa-listen --rights Listen
```

**Storage account** with container `analytics-results`:
```powershell
az storage account create --resource-group bestbuy-rg --name <storage-account> --sku Standard_LRS
az storage container create --account-name <storage-account> --name analytics-results --auth-mode login
```

**Stream Analytics** (portal): create a job with **Standard V2, 1/3 streaming unit**. Add input `orders-input` (Event Hub `orders-analytics`, consumer group `$Default`, policy `asa-listen`, JSON). Add output `results-output` (Blob container `analytics-results`, path pattern `{date}/{time}`, JSON, line separated). Paste the query from [Business Analytics](#business-analytics), save it and start the job.

### 2. Create the Kubernetes Secrets

Values come from the Azure resources above (Service Bus policy key, Cosmos DB connection string, Event Hubs `order-service-send` connection string, storage connection string). They are created directly with `kubectl` and never committed.

```powershell
kubectl create secret generic bestbuy-secrets --from-literal=ORDER_QUEUE_USERNAME=bestbuy-app --from-literal=ORDER_QUEUE_PASSWORD="<servicebus-policy-key>" --from-literal=ORDER_DB_URI="<cosmos-connection-string>" --from-literal=EVENTHUB_CONNECTION_STRING="<eventhub-send-connection-string>"
```
```powershell
kubectl create secret generic analytics-secrets --from-literal=STORAGE_CONNECTION_STRING="<storage-connection-string>"
```
ai-service also needs the OpenAI secret: copy `Deployment Files/secrets.example.yaml` to a git-ignored `secrets.yaml`, fill in the OpenAI values and apply it.

### 3. Deploy the application

Update `Deployment Files/config-maps.yaml` with your Service Bus host name, then:
```powershell
kubectl apply -f "Deployment Files\config-maps.yaml"
kubectl apply -f "Deployment Files\bestbuy-all-in-one.yaml"
kubectl apply -f "Deployment Files\admin-tasks.yaml"
kubectl apply -f "Deployment Files\hpa-order-service.yaml"
kubectl apply -f "Deployment Files\analytics-dashboard.yaml"
```
```powershell
kubectl get pods
kubectl get svc
```
- **Store:** `http://<store-front EXTERNAL-IP>`
- **Employee portal:** `http://<store-admin EXTERNAL-IP>`
- **Analytics dashboard** (internal): `kubectl port-forward svc/analytics-dashboard 8080:80`, then http://localhost:8080
- **Simulated traffic:** `kubectl scale deployment virtual-customer --replicas=1` (and `virtual-worker` to fulfil orders automatically)

### 4. Set up CI/CD

Each service repository has `.github/workflows/ci_cd.yaml`, which runs on every push to `main`: **Build** (build and push a test image) → **Test** → **Release** (tag and push the image to Docker Hub) → **Deploy** (`kubectl set image` and `rollout restart` on AKS). In each repository, set:

| Type | Name | Value |
| --- | --- | --- |
| Secret | `DOCKER_USERNAME` | Docker Hub username |
| Secret | `DOCKER_PASSWORD` | Docker Hub access token |
| Secret | `KUBE_CONFIG_DATA` | Base64-encoded kubeconfig |
| Variable | `DOCKER_IMAGE_NAME` | e.g. `store-front:lab8` |
| Variable | `DEPLOYMENT_NAME` | e.g. `store-front` |
| Variable | `CONTAINER_NAME` | e.g. `store-front` |

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("$HOME\.kube\config")) | gh secret set KUBE_CONFIG_DATA -R <owner>/<repo>
```

### 5. Autoscaling test (optional)

```powershell
kubectl apply -f "Deployment Files\load-generator.yaml"
kubectl get hpa -w
kubectl delete -f "Deployment Files\load-generator.yaml"
```

### 6. Clean up

```powershell
az group delete --name bestbuy-rg --yes --no-wait
```

## Troubleshooting

**1. makeline-service crashed after moving to Cosmos DB.**
The pod restarted in a loop. Its log said the server spoke MongoDB **wire version 8**, but the Go driver requires **at least 9** (MongoDB 4.4). That told me the problem was the database version, not my code or connection string. From the CLI I could only raise the account to 4.2 (with `az resource update`); it rejected 5.0 and 6.0. So I used the portal (**Features → Upgrade MongoDB server version**) to upgrade to **6.0**. After the upgrade finished and I restarted makeline-service, it connected and orders flowed into Cosmos DB.

**2. The analytics dashboard's first pipeline run failed in 11 seconds.**
I reused the workflow from product-service. Its Build step runs `docker pull` on the existing image to use as a build cache. That works for the Lab 8 services because their images already exist on Docker Hub, but `analytics-dashboard:latest` did not exist yet, so the pull failed and stopped the job. I changed the line to `docker pull "$LAB8_IMAGE" || true` so a missing image is skipped. The next run passed all four stages.

**3. The dashboard's public IP stayed `<pending>`.**
`kubectl describe svc analytics-dashboard` showed `PublicIPCountLimitReached: Cannot create more than 3 public IP addresses for this subscription in this region`. Azure for Students allows three, and the cluster already used them (outbound, store-front and store-admin). I changed the Service to **ClusterIP** and open the dashboard with `kubectl port-forward`. This is also the better design: a sales dashboard is an internal tool and should not be on the public internet.

**4. A second Stream Analytics query for high-value order alerts would not compile.**
I tried adding a query that flagged orders of $1,500 or more. The Input preview showed that order events contain only `customerId` and `items`; the order ID is assigned later by makeline-service. I rewrote the query to group by customer ID instead, but the portal still reported "Query not compiling" without a specific error, and the job refused to start. Rather than risk the verified analytics, I restored the original query and moved high-value order detection to the dashboard, which reads Cosmos DB. That source has the real order IDs and fulfilment status, so the result is more useful to a manager. The exact compile error remains unresolved.

## Starter Code and What I Changed

**Starter code reused**
- The **Algonquin Pet Store (On Steroids)** services from Lab 8 (forks of store-front, store-admin, order-service, product-service, makeline-service, ai-service, virtual-customer and virtual-worker).
- The Lab 8 Kubernetes manifests (`bestbuy-all-in-one.yaml`, `admin-tasks.yaml`, `config-maps.yaml`) and the Lab 9 GitHub Actions workflow (`ci_cd.yaml`).

**What I built or changed**
- **Managed services:** replaced the self-hosted RabbitMQ and MongoDB StatefulSets with Azure Service Bus and Cosmos DB for MongoDB. Settings moved into the `bestbuy-config` ConfigMap and the `bestbuy-secrets` Secret.
- **order-service:** added an Event Hubs plugin (`plugins/eventhub.js`) that publishes each accepted order for analytics. A failure there is logged and never blocks the order.
- **product-service:** replaced the pet catalog with 10 Best Buy electronics products and new product images.
- **store-front:** Best Buy branding, prices in dollars, a homepage banner, category labels, a product quick-view modal (keyboard accessible, closes with Esc), a fix that keeps the top navigation above product images, and yellow Add to Cart buttons (deployed live through CI/CD in the pitch).
- **store-admin:** rebranded as the Best Buy Employee Portal with the new product images.
- **virtual-customer:** orders the 10 new products at their real prices.
- **virtual-customer and virtual-worker:** added the CI/CD workflow.
- **Analytics:** Event Hubs, a Stream Analytics query and Blob output, verified against Cosmos DB.
- **New service, analytics-dashboard:** Node.js/Express + Chart.js, with its own repository, Dockerfile, CI/CD pipeline and manifest.
- **Autoscaling:** `hpa-order-service.yaml` (1–3 pods at 50% CPU), `load-generator.yaml`, a realistic CPU request for order-service, and removed the fixed replica count so the HPA controls it.
- **Cost estimate** with the Azure Pricing Calculator.

## Generative AI Disclosure

I used **Claude** (claude.ai) as an assistant throughout this project. I used it to:
- plan the work and the architecture;
- write and debug code: the Event Hubs plugin, the analytics dashboard, the store-front banner and quick-view modal, the Kubernetes manifests and the Stream Analytics query;
