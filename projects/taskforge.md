# TaskForge: recovering work after a process crash

[Source](https://github.com/AddysEdge/Task_forge) · [Build and integration tests](https://github.com/AddysEdge/Task_forge/actions/workflows/ci.yml)

## Problem

A job API can acknowledge a request and still lose the notification that a worker needs.
A worker can also crash after taking a job, and a message broker can deliver the same message twice.
TaskForge explores these failure cases with a Spring Boot API, independent workers and real infrastructure integration tests.

## Design

```mermaid
flowchart LR
  Client --> API
  API --> Transaction["PostgreSQL transaction: job + outbox event"]
  Transaction --> Publisher["Outbox publisher"]
  Publisher --> Kafka
  Kafka --> Worker
  Worker --> Claim["Conditional SQL claim and lease"]
  Claim --> Handler
  Worker -. "cache and heartbeat" .-> Redis
```

The job row and announcement are committed together. A separate publisher sends pending outbox events
to Kafka, so a crash between the database commit and broker publication can be retried.
The transaction boundary is visible in [JobCreator](https://github.com/AddysEdge/Task_forge/blob/c412d148994ecdfd1e7603afad0597b0ffbce918/src/main/java/com/taskforge/service/JobCreator.java).

Before running a handler, a worker attempts a SQL update conditional on the job's current state.
Duplicate delivery can reach several workers, but only the successful claimant proceeds.
Leases and recovery scans handle work abandoned while it was running. Jobs that were still waiting in a crashed
worker's memory hold no lease, so a second scan announces any job that has been queued for too long again. See
[the SQL guards](https://github.com/AddysEdge/Task_forge/blob/c412d148994ecdfd1e7603afad0597b0ffbce918/src/main/java/com/taskforge/repository/JobRepository.java)
and [lifecycle service](https://github.com/AddysEdge/Task_forge/blob/c412d148994ecdfd1e7603afad0597b0ffbce918/src/main/java/com/taskforge/service/JobLifecycleService.java).

## Trade-off

PostgreSQL owns durable state; Kafka transports notifications and Redis supports caching and liveness.
This adds operational components, but gives failures explicit recovery paths.
It does not make arbitrary handler side effects exactly-once: an external action can happen before a
worker crashes, so a real handler still needs its own idempotency strategy.

## Evidence and limits

The repository's CI runs unit tests, Testcontainers integration tests and a Docker build.
The lifecycle is enforced by the SQL guards, and a test fails the build if they drift from the documented
transition table. The [status page](https://github.com/AddysEdge/Task_forge/blob/main/docs/STATUS.md) records remaining gaps.

This is a local development platform without production authentication. No production throughput,
availability or deployment claim follows from its automated tests. The code links above point to
commit `c412d14`. Since then the project has moved to Spring Boot 4.1.4 on Java 21, and recovery has been
extended; the claim and outbox code is unchanged.

## Run it

```bash
git clone https://github.com/AddysEdge/Task_forge.git
cd Task_forge
docker compose up --build
```

The repository documents the API requests and retry/cancellation demonstrations.
A recorded worker-crash demonstration remains a useful next piece of evidence.
