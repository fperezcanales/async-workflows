# async-workflows

> Reliable asynchronous workflows on PostgreSQL — a Java (Spring Boot) API and TypeScript workers orchestrated with [pg-boss](https://github.com/timgit/pg-boss), no extra message broker required.

![status](https://img.shields.io/badge/status-work%20in%20progress-yellow)

## Why this project

Many teams reach for Kafka or RabbitMQ the moment they need background processing. For a large share of workloads — order pipelines, notifications, scheduled jobs — **PostgreSQL is already there and is enough**. This project shows how to build multi-step, fault-tolerant workflows on top of Postgres with:

- **Exactly-once effects** through idempotent handlers and a transactional outbox
- **Retries with exponential backoff** and **dead-letter queues**
- **Scheduled and delayed jobs** (cron-like)
- **Observable workflow state** that any service can query

The example domain is a simplified **last-mile delivery pipeline**: an order is received, its address is geocoded, it is assigned to a delivery route, and the customer is notified.

## Architecture

```mermaid
flowchart LR
    C[Client] -->|POST /orders| API[orders-api<br/>Java 21 · Spring Boot 3]
    API -->|1 tx: order + outbox row| PG[(PostgreSQL)]
    R[outbox-relay<br/>TypeScript] -->|poll outbox| PG
    R -->|boss.send| Q[[pg-boss queues]]
    Q --> W1[geocode-worker]
    W1 -->|next step| Q
    Q --> W2[route-assignment-worker]
    W2 -->|next step| Q
    Q --> W3[notification-worker]
    W1 & W2 & W3 -->|update workflow_state| PG
    Q -.->|retries exhausted| DLQ[[dead-letter queue]]
    C -->|GET /orders/:id/workflow| API
```

| Component | Stack | Responsibility |
|---|---|---|
| `orders-api` | Java 21, Spring Boot 3, Gradle | Receives orders, writes the order and an outbox event in **one transaction**, exposes workflow status |
| `outbox-relay` | Node.js, TypeScript, pg-boss | Reads pending outbox rows and publishes them as pg-boss jobs |
| `workers` | Node.js, TypeScript, pg-boss | One worker per workflow step; each step enqueues the next |
| PostgreSQL | 16 | Business data, outbox, workflow state **and** the job queue |

### Why Java + TypeScript?

pg-boss is a Node.js library. Instead of re-implementing its queue protocol in Java, the Java API never talks to the queue directly: it only writes to an **outbox table**, and the TypeScript relay owns publishing. This keeps each language in its strength and makes the API immune to queue outages. See [ADR-002](docs/adr/002-transactional-outbox.md).

## Key design decisions

Decisions are documented as Architecture Decision Records in [`docs/adr`](docs/adr):

| ADR | Decision |
|---|---|
| [001](docs/adr/001-postgres-as-queue.md) | Use PostgreSQL + pg-boss instead of a dedicated broker |
| [002](docs/adr/002-transactional-outbox.md) | Transactional outbox between the Java API and the queue |
| [003](docs/adr/003-idempotent-handlers.md) | Idempotent handlers keyed by `orderId + step` |
| [004](docs/adr/004-choreography-over-orchestrator.md) | Step-to-step choreography instead of a central orchestrator |
| [005](docs/adr/005-retries-and-dead-letter.md) | Retry policy, backoff and dead-letter handling |

## Reliability guarantees

- **No lost events** — the order and its event are committed atomically (outbox pattern).
- **No duplicate side effects** — every handler checks a processed-steps table before acting; pg-boss `singletonKey` prevents duplicate jobs.
- **Safe concurrency** — pg-boss fetches jobs with `SELECT … FOR UPDATE SKIP LOCKED`, so workers scale horizontally without double-processing.
- **Failure isolation** — each step retries independently with exponential backoff; exhausted jobs go to a dead-letter queue for inspection and replay.

## Getting started

### Prerequisites

- Docker and Docker Compose
- (Optional, for local development) Java 21, Node.js 20+

### Run everything

```bash
git clone https://github.com/fperezcanales/async-workflows.git
cd async-workflows
docker compose up --build
```

### Try it

```bash
# Create an order
curl -X POST http://localhost:8080/orders \
  -H "Content-Type: application/json" \
  -d '{"customerId": "c-123", "address": "Av. Providencia 1234, Santiago"}'

# Follow its workflow
curl http://localhost:8080/orders/{orderId}/workflow
```

API documentation (OpenAPI / Swagger UI): http://localhost:8080/swagger-ui.html

## Project structure

```
async-workflows/
├── orders-api/            # Java 21 · Spring Boot 3 · Gradle
├── outbox-relay/          # TypeScript · pg-boss publisher
├── workers/               # TypeScript · one handler per step
├── db/migrations/         # Flyway SQL migrations
├── docs/
│   ├── adr/               # Architecture Decision Records
│   └── diagrams/
├── docker-compose.yml
└── .github/workflows/     # CI: build, tests, lint
```

## Testing

| Level | Tooling |
|---|---|
| Unit | JUnit 5 (API), Jest (workers) |
| Integration | Testcontainers with a real PostgreSQL |
| Failure scenarios | Tests that kill workers mid-job and assert no lost or duplicated steps |

```bash
./gradlew test          # orders-api
npm test --workspaces   # relay and workers
```

## Observability

- Structured JSON logs with a `correlationId` propagated from the API through every job
- Metrics: queue depth, job latency, retry and dead-letter counts
- Tracing with OpenTelemetry across the Java API and the TypeScript workers

## Roadmap

- [ ] `orders-api` with transactional outbox
- [ ] `outbox-relay` and pg-boss queues
- [ ] Geocode, route-assignment and notification workers
- [ ] Retries, backoff and dead-letter queue
- [ ] Scheduled job: daily cleanup of completed workflows
- [ ] Testcontainers integration and failure-scenario tests
- [ ] OpenTelemetry tracing and metrics dashboard
- [ ] Kubernetes manifests (GKE) with horizontal worker autoscaling
- [ ] ADRs 001–005

## When *not* to use this approach

Postgres as a queue works well up to thousands of jobs per second. Beyond that, or when you need event replay across many consumers, long retention, or streaming analytics, a dedicated broker such as Kafka or Pub/Sub is the better choice. This trade-off is discussed in [ADR-001](docs/adr/001-postgres-as-queue.md).

## License

MIT