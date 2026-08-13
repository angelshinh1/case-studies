<div align="center">

# Fragments

**A cloud microservice on AWS**

![Node.js](https://img.shields.io/badge/Node.js-FF9900?style=flat-square)
![Express 5](https://img.shields.io/badge/Express%205-FF9900?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-FF9900?style=flat-square)
![AWS ECS Fargate](https://img.shields.io/badge/AWS%20ECS%20Fargate-FF9900?style=flat-square)
![Amazon ECR](https://img.shields.io/badge/Amazon%20ECR-FF9900?style=flat-square)
![DynamoDB](https://img.shields.io/badge/DynamoDB-FF9900?style=flat-square)
![Amazon S3](https://img.shields.io/badge/Amazon%20S3-FF9900?style=flat-square)
![Amazon Cognito](https://img.shields.io/badge/Amazon%20Cognito-FF9900?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-FF9900?style=flat-square)
![Jest](https://img.shields.io/badge/Jest-FF9900?style=flat-square)
![Hurl](https://img.shields.io/badge/Hurl-FF9900?style=flat-square)
![sharp](https://img.shields.io/badge/sharp-FF9900?style=flat-square)

</div>

| Year | Role | Team | Category |
| --- | --- | --- | --- |
| 2026 | Solo Developer | Seneca Polytechnic · CCP555 | Cloud · Backend |

> Coursework project — the repository is private and the AWS resources have been torn down.

---

> Fragments is a cloud microservice built over a semester for a fictional manufacturing company: IoT devices, mobile apps, and assembly-line cameras all need to store small pieces of text and images, in a dozen formats, and read them back in whichever format the consumer happens to want.

## The problem it solves

A fragment is smaller than a document — a sensor reading in CSV, a status update in Markdown, a photo of a damaged part. The requirement that shaped the whole design was conversion: a Markdown fragment has to be retrievable as HTML, a JPEG as a PNG, a CSV as JSON — without storing a second copy. Conversion therefore happens on read, from the single stored original, and costs nothing in storage.

| Supported fragment types | Auth strategies, one codebase | Unit test coverage | Hurl integration suites |
| :---: | :---: | :---: | :---: |
| **11** | **2** | **80%+** | **14** |

---

## How it runs on AWS

The service runs as a Fargate task behind an Application Load Balancer. Requests carry a Cognito identity token that the server verifies itself with aws-jwt-verify, so there's no session state to keep anywhere. Storage is deliberately split: fragment metadata — id, owner, type, size, timestamps — goes to DynamoDB keyed by owner and id, while the actual bytes go to S3 under an owner-scoped key. Metadata queries stay fast and cheap, and the blobs live somewhere built to hold them.

```mermaid
flowchart LR
    UI["fragments-ui<br/>browser client"]
    COG["Amazon Cognito<br/>user pool + hosted UI"]
    ALB["Application<br/>Load Balancer"]
    APP["ECS Fargate<br/>fragments container<br/>Express · Node 24 alpine"]
    DDB["DynamoDB<br/>fragment metadata"]
    S3["S3<br/>fragment blobs"]
    LOGS["CloudWatch Logs<br/>pino to awslogs driver"]

    UI -->|"1 · sign in"| COG
    UI -->|"2 · Bearer token"| ALB
    ALB -->|"3"| APP
    APP -.->|"verify JWT"| COG
    APP -->|"metadata"| DDB
    APP -->|"data"| S3
    APP -.-> LOGS
```

*The request path. Sign-in happens against Cognito before the API is touched; the container verifies the token itself rather than delegating to the load balancer.*

---

## One codebase, two backends

The data layer sits behind six functions — read and write for metadata, read and write for data, list, and delete. One implementation talks to DynamoDB and S3; another keeps everything in memory. Which one loads is decided by environment variables at startup, so the same server runs locally with no AWS account at all, and the model code above it never knows the difference.

That indirection is what makes the tests honest. Integration tests run the real container against DynamoDB Local and a MiniStack S3 stand-in via Docker Compose, exercising the actual AWS code paths — the SDK calls, the key layout, the error handling — without a single real AWS resource or a cent of spend.

---

## Shipping it

- Every push to main runs ESLint, hadolint against the Dockerfile, Jest and Supertest unit tests above 80% coverage, and the full Hurl integration suite against the composed stack.
- The image is a multi-stage build on node:24-alpine — production dependencies installed in a throwaway stage, only the resulting node_modules and source copied into the final layer, with a HEALTHCHECK hitting the service's own health route.
- Deployment is gated on intent, not on merging: only pushing a v* git tag triggers CD, which builds the image, pushes it to ECR under both the version tag and latest, renders the ECS task definition with secrets injected from GitHub, and rolls the service — waiting for stability before it reports success.

```mermaid
flowchart LR
    subgraph CI["CI · on every push to main"]
        direction LR
        LINT["ESLint<br/>+ Prettier"]
        HAD["hadolint<br/>Dockerfile lint"]
        JEST["Jest + Supertest<br/>unit tests · 80%+"]
        HURL["Hurl<br/>integration tests"]
        COMPOSE["docker compose<br/>DynamoDB Local +<br/>MiniStack (S3)"]
        HURL --> COMPOSE
    end

    subgraph CD["CD · only on a v* git tag"]
        direction LR
        BUILD["docker buildx<br/>multi-stage build"]
        ECR["Amazon ECR<br/>tagged + latest"]
        TASKDEF["Task definition<br/>rendered with secrets"]
        DEPLOY["ECS service deploy<br/>waits for stability"]
        BUILD --> ECR --> TASKDEF --> DEPLOY
    end
```

*CI on every push, CD only on a version tag. Tagging an already-tested commit is what makes a deploy a decision rather than an accident.*

---

## Conversion

Every supported type declares which extensions it can be read as, in one table. A request for a fragment with an extension looks up that table, and either runs the conversion — markdown-it for Markdown to HTML, js-yaml for JSON to YAML, csv-parse for CSV to JSON, sharp for anything image to anything image — or returns a 415 explaining that the conversion isn't possible. Adding a format later means adding a row, not rewriting the route.

---

## What I took from it

The interesting part of this project was never the API surface — CRUD over text is not hard. It was everything around it: making a service that behaves identically on a laptop and on Fargate, proving it with tests that don't need the cloud to run, and building a pipeline where the risky step is the one you have to opt into. Those constraints are what the AWS parts were really teaching.

---

<div align="center">

[← All case studies](../README.md)

</div>
