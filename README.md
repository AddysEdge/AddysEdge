# Hi, I'm Aditya

**CS @ California State University, Long Beach · May 2028**

**Seeking Summer 2027 software engineering internships**

I build backend systems and tools for testing how they behave when things fail.
I'm also an undergraduate research assistant working on multithreaded performance in Java and C++.

### Selected projects

| Project | Problem and implementation | Stack |
|---|---|---|
| [**Doc-QA Assistant**](https://github.com/AddysEdge/doc-qa-assistant) | Answers PostgreSQL questions from the official docs, checks every citation on the server and refuses when a check fails. On 60 answerable development questions, vector-only search raised Recall@8 from 80.9% (hybrid) to 94.9%. Over 1,000 tests run in [CI](https://github.com/AddysEdge/doc-qa-assistant/actions/workflows/ci.yml), and it was [deployed once on AWS EC2](https://github.com/AddysEdge/doc-qa-assistant/blob/main/docs/DEPLOYMENT.md). | TypeScript, Next.js, PostgreSQL, pgvector, Docker, AWS EC2 |
| [**TaskForge**](https://github.com/AddysEdge/Task_forge) | Distributed job execution with a transactional outbox, atomic claims, worker leases, retries and [crash recovery you can watch](https://github.com/AddysEdge/Task_forge#watch-it-recover-from-a-crash). A [load test](https://github.com/AddysEdge/Task_forge/blob/main/docs/LOAD_TEST.md) found a bottleneck, and fixing it raised the limit from about 255 to 525 jobs per second on one laptop. 123 unit and 50 Testcontainers integration tests run in [CI](https://github.com/AddysEdge/Task_forge/actions/workflows/ci.yml) against real PostgreSQL, Kafka and Redis. | Java 21, Spring Boot 4, PostgreSQL, Kafka, Redis, Docker |
| [**DeployGuard**](https://github.com/AddysEdge/deployguard) | Replays one API workload against baseline and candidate releases, then blocks behavioral or repeated p95 latency regressions. Matches all 14 seeded release scenarios in [CI](https://github.com/AddysEdge/deployguard/actions/workflows/ci.yml) and ships [checksummed binaries](https://github.com/AddysEdge/deployguard/releases/latest) for Linux, macOS and Windows. | Go, HTTP, GitHub Actions |
| [**AI Face Authentication**](https://github.com/AddysEdge/ai-face-auth) | Offline CPU face-authentication research prototype: frame-quality checks, blink liveness and encrypted templates. A network audit found the bundled MediaPipe runtime sending usage telemetry, so it was replaced. [Tests](https://github.com/AddysEdge/ai-face-auth/actions/workflows/ci.yml) and [security analysis](https://github.com/AddysEdge/ai-face-auth/actions/workflows/codeql.yml). | Python, OpenCV, ONNX Runtime, LiteRT |

### Engineering case studies

- [Doc-QA Assistant: refusing an answer that can't be traced to a source](projects/docqa.md)
- [TaskForge: recovering work after a process crash](projects/taskforge.md)
- [DeployGuard: making an API regression block a release](projects/deployguard.md)
- [AI Face Authentication: checking privacy boundaries in a local prototype](projects/faceauth.md)

### Try a project

[Download DeployGuard](https://github.com/AddysEdge/deployguard/releases/latest) for Linux,
macOS or Windows. Each bundle includes the CLI, a fixture server and a sample workload;
no Go installation, API key or database is needed.

To build and run the demo from source, use Go 1.27+, Bash and curl:

```bash
git clone https://github.com/AddysEdge/deployguard.git
cd deployguard
bash scripts/release-gate.sh
bash scripts/release-gate.sh regressed   # expected: regression detected, exit 1
```

AI Face Authentication is a research prototype with documented spoofing limitations; it does not replace Windows sign-in.
Each repository documents its setup, current scope and engineering trade-offs.

### Tools I use

Java · Go · Python · TypeScript · JavaScript · SQL · C++ · Spring Boot · React · Next.js · PostgreSQL · Kafka · Redis · Docker · AWS (EC2) · GitHub Actions

### Contact

[LinkedIn](https://www.linkedin.com/in/adityarana07) · [GitHub projects](https://github.com/AddysEdge?tab=repositories)
