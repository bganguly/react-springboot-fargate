# Job Runner — React · Spring Boot · AWS Fargate

A React UI submits jobs through **CloudFront → ALB → ECS Fargate**, where a Spring Boot service running on **JDK 29 Early-Access** writes each job to **DynamoDB** and enqueues it on **SQS**. An in-process worker loop drives the state machine: `PENDING → PROCESSING → COMPLETED`. To avoid paying for an always-on container, the Fargate service scales to zero at rest — a **Start Backend** button invokes a Lambda that calls `update-service --desired-count 1`, polls ALB target health, and reloads the UI once the container is live (~30–60 s). The same Spring Boot binary runs in `LOCAL_MEMORY` mode locally with no AWS dependencies.

> Running on **JDK 29 Early-Access (EA build 3, 2026-12-17)**. The [`jdk-21`](https://github.com/bganguly/react-springboot-fargate/tree/jdk-21) branch is the original older branch targeting Java 21. This branch will be merged once JDK 29 reaches GA (projected September 2027).

---

## Live Demo

| Endpoint | URL |
|---|---|
| **App** | available on demand |
| **API** | available on demand |
| **Portfolio** | https://bganguly.github.io/#job_runner |

> ECS Fargate scales to zero when idle; click **Start Backend** to wake it (~30–60 s).

---

## Using the App

> **First visit — "Start Backend" button**
>
> The ECS Fargate service is scaled to zero when idle to avoid paying ~$7/month for an always-on container. If you land on the page and the backend is down, a **Start Backend** button appears. Click it — the UI spins up the service via Lambda + API Gateway, polls until the ALB health check passes (~30–60 s), then reloads automatically. Once the backend is running you can submit jobs normally. The service auto-stops after 10 minutes of inactivity.

1. Click **Create Job** to submit a job — the Spring Boot API writes to DynamoDB and enqueues via SQS.
2. The UI polls `GET /jobs/{jobId}` and shows the state transition: `PENDING → PROCESSING → COMPLETED`.
3. In local mode (`LOCAL_MEMORY`) jobs complete instantly in-memory; in AWS mode (`AWS_DYNAMODB_SQS`) processing runs asynchronously via the SQS consumer.

---

## Architecture

### Job submission flow — step by step

1. **Browser → React UI** — user clicks Create Job; the UI POSTs `{ "message": "..." }` to the CloudFront-fronted API URL.
2. **CloudFront → ALB → Spring Boot** — the request reaches the ECS Fargate task; Spring Boot writes a new job record to DynamoDB (`status: PENDING`) and enqueues a message to SQS, returning `202 { jobId, status }`.
3. **SQS worker loop** — the in-process Spring Boot worker polls the SQS queue; on receipt it updates the DynamoDB record to `PROCESSING`, executes the job, then updates to `COMPLETED`.
4. **UI polling** — the React UI calls `GET /jobs/{jobId}` on a 1 s interval; when it receives `COMPLETED`, polling stops and the final state is displayed.

```mermaid
sequenceDiagram
    participant B as Browser
    participant CF as CloudFront
    participant LB as ALB
    participant SB as Spring Boot (ECS)
    participant DY as DynamoDB
    participant SQ as SQS

    B->>CF: POST /jobs { message }
    CF->>LB: forward request
    LB->>SB: POST /jobs
    SB->>DY: write job (PENDING)
    SB->>SQ: enqueue job message
    SB-->>B: 202 { jobId, status: PENDING }

    Note over SB: worker poll loop
    SB->>SQ: receive message
    SB->>DY: update status (PROCESSING)
    SB->>DY: update status (COMPLETED)

    loop every 1 s
        B->>CF: GET /jobs/{jobId}
        CF->>SB: forward
        SB->>DY: read job status
        DY-->>B: { status }
    end
```

### Key design decisions

| Concern | Approach |
|:--|:--|
| **Scale-to-zero** | ECS desired count = 0 at rest; Lambda reads the CloudFront domain from SSM and calls `update-service --desired-count 1`, then polls ALB target health — the browser only gets a response once the container is healthy |
| **Two runtime modes** | `LOCAL_MEMORY` wires an in-memory store + synchronous processor for local dev with no AWS deps; `AWS_DYNAMODB_SQS` is the production path — the same Spring Boot binary, toggled via env vars |
| **CloudFront in front of ALB** | Avoids browser mixed-content blocking (HTTPS frontend → HTTPS API) and keeps the public API URL stable across backend redeployments |
| **CodeBuild for image build** | Source zip uploaded to S3 triggers CodeBuild — no local Docker daemon needed; `deploy.sh` works from any machine |
| **SQS dead-letter queue** | Jobs that fail processing exceed the retry limit are moved to a DLQ for inspection without blocking the main queue |
| **DynamoDB key design** | Jobs keyed on UUID `jobId`; `status` is a plain string attribute — no secondary indexes needed for the single-item polling path |

---

## Architecture / Topology

```
Browser ──HTTPS──► CloudFront (CDN) ──► S3 (Vite dist)
                        │
                        └──HTTPS──► ALB ──► ECS Fargate: Spring Boot (:8080)
                                                │                │
                                                ▼                ▼
                                           DynamoDB         SQS Queue
                                          (jobs table)     (job msgs)
                               ▲──────── CloudFormation (IaC) ──────────▲
```

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              AWS Account                                │
│                                                                         │
│   ECR                                                                   │
│   ┌──────────────────┐                                                  │
│   │  backend image   │◄── CodeBuild (build + push from S3 source zip)  │
│   └──────────────────┘                                                  │
│           │ image pull                  CloudFormation (IaC)           │
│           ▼                             manages all resources below     │
│   ┌─────────────────────────────────────────────────────────────┐       │
│   │                   VPC (public subnets)                      │       │
│   │                                                             │       │
│   │   ALB ──► ECS Fargate task                                  │       │
│   │   ┌──────────────────────────────────────────────────┐      │       │
│   │   │ Spring Boot (:8080)                              │      │       │
│   │   │ • POST /jobs  → DynamoDB write + SQS enqueue     │      │       │
│   │   │ • GET  /jobs/{id} → DynamoDB read                │      │       │
│   │   │ • worker: SQS poll → PROCESSING → COMPLETED      │      │       │
│   │   └────────────────────┬───────────────┬─────────────┘      │       │
│   └────────────────────────┼───────────────┼────────────────────┘       │
│                            │               │                             │
│                 ┌──────────▼───────┐  ┌────▼─────────┐                 │
│                 │   DynamoDB       │  │  SQS Queue   │                 │
│                 │  (jobs table)    │  │  (job msgs)  │                 │
│                 │  PENDING         │  └──────────────┘                 │
│                 │  PROCESSING      │                                    │
│                 │  COMPLETED       │                                    │
│                 └──────────────────┘                                    │
│                                                                         │
│   CloudFront + S3 (frontend)                                           │
│   ┌────────────────────────────────────────────────────┐               │
│   │ CloudFront (HTTPS) ──► S3 bucket (Vite dist)       │               │
│   └────────────────────────────────────────────────────┘               │
└─────────────────────────────────────────────────────────────────────────┘

Deploy flow
───────────
local machine
  └─ artifacts/aws/deploy.sh
       ├─ upload source zip → S3
       ├─ trigger CodeBuild → build + push image → ECR
       └─ deploy infra.yaml (CloudFormation)
            ├─ VPC / subnets / security groups
            ├─ DynamoDB table
            ├─ SQS queue + dead-letter queue
            ├─ ECS cluster + Fargate task + ALB
            └─ IAM roles + CloudWatch logs

  └─ artifacts/aws/deploy-frontend.sh
       ├─ deploy frontend-infra.yaml (CloudFormation)
       │    ├─ S3 bucket (static hosting)
       │    └─ CloudFront distribution
       ├─ build React app (VITE_API_BASE_URL → ApiHttpsUrl)
       ├─ upload dist/ → S3
       └─ invalidate CloudFront cache
```

## Stack

| Component | Implementation |
|---|---|
| **Frontend** | React 18 + TypeScript + Vite; polls `GET /jobs/{id}` on a 1 s interval until terminal state |
| **Backend** | Spring Boot 4.1 · Java 29 EA on ECS Fargate (:8080); two runtime modes: `LOCAL_MEMORY` (dev) and `AWS_DYNAMODB_SQS` (prod) |
| **Job store** | DynamoDB `jobs` table keyed on `jobId`; `status` attribute drives the UI state machine |
| **Async queue** | SQS standard queue + dead-letter queue; Spring Boot worker polls and transitions `PROCESSING → COMPLETED` |
| **Scale-to-zero** | ECS desired count = 0 at rest; Lambda + API Gateway re-scales on demand and polls ALB health before returning |
| **Frontend hosting** | S3 static hosting behind CloudFront (HTTPS); Vite build with `VITE_API_BASE_URL` injected at deploy time |
| **Runtime** | JDK 29 EA (build 3) — Oracle OpenJDK Early-Access tarball fetched and sha256-verified at image build time; no Temurin 29 image exists yet |
| **Image build** | AWS CodeBuild builds and pushes the Spring Boot image to ECR from a source zip — no local Docker needed |
| **IaC** | CloudFormation — VPC, DynamoDB, SQS, ECS cluster + Fargate task, ALB, IAM, CloudWatch logs |

---

## Deployment / Running

Backend image build/push runs in AWS CodeBuild — local Docker is not required.

```bash
./artifacts/aws/deploy.sh <stack-name> <region> <account-id> <vpc-id> <subnet-a> <subnet-b>
./artifacts/aws/deploy-frontend.sh <frontend-stack-name> <region> <bucket-name> <api-url> frontend
```

`deploy.sh` uploads a source zip to S3, triggers CodeBuild to build and push the Spring Boot image to ECR, then deploys `infra.yaml` (CloudFormation: VPC, DynamoDB, SQS, ECS Fargate, ALB).
`deploy-frontend.sh` deploys `frontend-infra.yaml` (S3 + CloudFront), builds the React app with `VITE_API_BASE_URL` set to `ApiHttpsUrl`, uploads `dist/` to S3, and invalidates the CloudFront cache.

---

## JDK 29 Proof — CloudWatch Startup Log

Spring Boot logs the JVM version on startup. The screenshot below was captured live from the ECS Fargate task (`2026-12-24`) via AWS CloudWatch Logs (`/ecs/aws-springboot-jobs`):

**Terminal (AWS CLI grep):**

![CloudWatch log — terminal](assets/screenshots/cloudwatch-jdk29.jpg)

**AWS CloudWatch Console:**

![CloudWatch console — Java 29-ea startup](assets/screenshots/cloudwatch-console-jdk29.jpg)

The `using Java 29-ea` string in the startup line is the unmodified Spring Boot banner written by `ApplicationContext`, not by any application code — the JVM version comes directly from `System.getProperty("java.version")` at runtime.

---

## Screenshots

Main UI:

![Spring Boot Job Runner UI](assets/screenshots/app-ui.png)

---

## API

- `POST /jobs` -> accepts `{ "message": "..." }`, returns `202` with `{ jobId, status }`
- `GET /jobs/{jobId}` -> returns current job state
- `GET /jobs/mode` -> returns backend mode (`LOCAL_MEMORY` or `AWS_DYNAMODB_SQS`)

