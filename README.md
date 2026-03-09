# Tikkie-clone

This project is a cloud-native payment request application inspired by [Tikkie](https://www.tikkie.me/), built on AWS.

It relies on a fully serverless stack (Lambda, API Gateway, Aurora Serverless v2) to handle payment requests with high peaks.

> **Note:** This is a Proof of Concept designed to practice my architectural skills. It is not intended for production use :)

## Architecture

### Architecture diagram

```mermaid
flowchart LR
    subgraph Client [Client]
        UI@{ icon: "logos:react", form: "circle", label: "React Frontend" }
    end

    subgraph External_Systems [External Systems]
        Provider@{ icon: "fa:credit-card", form: "rounded", label: "Payment Provider (Adyen / Mollie)" }
        Admin@{ icon: "fa:user", form: "rounded", label: "DevOps Team" }
    end

    subgraph AWS_Cloud [AWS Cloud]
        Cognito@{ icon: "aws:arch-amazon-cognito", form: "rounded", label: "Amazon Cognito\nAuth & JWTs" }
        CloudWatch@{ icon: "aws:arch-amazon-cloudwatch", form: "rounded", label: "Amazon CloudWatch\nAlarms & Logs" }

        subgraph API_Layer [API Layer]
            HttpAPI@{ icon: "aws:arch-amazon-api-gateway", form: "rounded", label: "API Gateway\nHTTP API" }
            WebhookAPI@{ icon: "aws:arch-amazon-api-gateway", form: "rounded", label: "API Gateway\nWebhook Endpoint" }
        end

        subgraph Compute_Messaging [Compute & Messaging]
            CrudLambda@{ icon: "aws:arch-aws-lambda", form: "rounded", label: "Lambda\nPayment Request Logic" }
            SQS@{ icon: "aws:arch-amazon-simple-queue-service", form: "rounded", label: "Amazon SQS\nWebhook Queue" }
            DLQ@{ icon: "aws:arch-amazon-simple-queue-service", form: "rounded", label: "Amazon SQS\nDead Letter Queue" }
            WorkerLambda@{ icon: "aws:arch-aws-lambda", form: "rounded", label: "Lambda\nWebhook Worker" }
        end

        subgraph Data_Layer [Data Layer]
            RDSProxy@{ icon: "aws:res-amazon-rds-proxy-instance", form: "rounded", label: "Amazon RDS Proxy\nConnection Pool" }
            Aurora@{ icon: "aws:arch-amazon-aurora", form: "rounded", label: "Aurora Serverless v2\nPostgreSQL" }
            Redis@{ icon: "aws:arch-amazon-elasticache", form: "rounded", label: "Amazon ElastiCache\nRedis (TTL 24h)" }
        end
    end

    %% Client / Auth Flow
    UI -->|"Login / Get Token"| Cognito

    %% Synchronous REST Flow
    UI -->|"Create / Fetch / Delete"| HttpAPI
    HttpAPI -. "Validates JWT" .-> Cognito
    HttpAPI -->|"Invokes"| CrudLambda

    %% Cache Logic Crud
    CrudLambda -->|"Read/Write"| Redis
    CrudLambda --"Invalidate on Delete"--> Redis
    CrudLambda -->|"Queries via Pool"| RDSProxy

    %% Asynchronous Webhook Flow
    Provider -->|"Payment Success Webhook"| WebhookAPI
    WebhookAPI -->|"Service Proxy"| SQS
    SQS -->|"Triggers & Batches"| WorkerLambda
    SQS -->|"On Failure"| DLQ
    DLQ -. "Triggers Alarm" .-> CloudWatch
    CloudWatch -. "Alerts" .-> Admin
    Admin -. "Manual Redrive" .-> DLQ

    %% Cache Logic Worker
    WorkerLambda -->|"Updates Payment Status"| RDSProxy
    WorkerLambda --"Refresh TTL (1 Day)"--> Redis

    %% Database connections
    RDSProxy == "Multiplexes Connections" ==> Aurora
```

### Architectural choices

#### Aurora Serverless v2 (PostgreSQL) with RDS Proxy

Financial data strictly requires ACID compliance to prevent race conditions (specifically lost updates on the total balance). PostgreSQL provides these relational guarantees. However, serverless compute (Lambda) can scale instantly to thousands of concurrent executions, which would traditionally crash a relational database via connection exhaustion. RDS Proxy sits in front of Aurora, pooling and multiplexing these connections, protecting the database during viral traffic spikes.

#### Amazon ElastiCache (Redis)

A payment request app is heavily read-skewed. A link might be clicked 100 times in a group chat, but only paid 5 times. By introducing Redis, the CrudLambda serves read requests directly from the cache in milliseconds. The database is only queried for writes or cache misses.

**Caching Strategy:**

- **Sliding TTL:** The cache duration is set to 24 hours. Every time a payment is received, the timer resets to a full day. This keeps active requests "hot" while allowing dormant ones to expire.
- **Explicit Invalidation:** If a user deletes their request, the cache entry is immediately removed to prevent serving stale data.

#### Decoupled Webhooks (API Gateway -> SQS -> Lambda)

When a payment provider (like Adyen or Mollie) sends a webhook confirming a payment, dropping that event is catastrophic. Instead of routing webhooks directly to a compute instance that might fail, API Gateway drops the payload directly into an Amazon SQS queue. The WorkerLambda pulls from this queue at a controlled pace.

#### Dead Letter Queue (DLQ) & CloudWatch Alerting

If the WorkerLambda fails to process a webhook (e.g., a temporary database lock or a malformed payload), the message isn't lost. It is automatically routed to a Dead Letter Queue (DLQ). This triggers an Amazon CloudWatch alarm, alerting the DevOps team. Once the underlying issue is resolved, the team can use SQS Redrive to push the messages back through the worker. Result: Zero lost payments.

#### Serverless Compute (HTTP APIs + Lambda)

Using API Gateway HTTP APIs paired with AWS Lambda provides infinite, automated scaling. The system scales to zero during the night (costing almost nothing) but instantly spins up compute power to handle hundreds of requests per second during peak hours.

#### Amazon Cognito

Offloads the complexity of secure user authentication. API Gateway uses native Cognito authorizers to validate JSON Web Tokens (JWTs) at the edge. If an invalid or expired token is sent, API Gateway rejects it instantly, meaning our backend Lambdas never execute, saving compute costs and preventing unauthorized access.
