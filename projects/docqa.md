# Doc-QA Assistant: refusing an answer that can't be traced to a source

[Source](https://github.com/AddysEdge/doc-qa-assistant) · [Tests](https://github.com/AddysEdge/doc-qa-assistant/actions/workflows/ci.yml) · [Architecture](https://github.com/AddysEdge/doc-qa-assistant/blob/main/docs/ARCHITECTURE.md)

## Problem

A language model can give a wrong answer that sounds right, and a citation it adds can point at nothing.
Asking for sources in the prompt does not guarantee them. Doc-QA Assistant answers PostgreSQL 18 questions
from the official manual, and the server decides whether an answer is allowed to reach the reader.

## Design

```mermaid
flowchart LR
  Question --> Search["Vector search over the PostgreSQL docs"]
  Search --> Model["Model writes sentences with source IDs"]
  Model --> Check{"Server checks every source ID"}
  Check -->|valid| Answer["Cited answer"]
  Check -->|invalid| Refusal
  Ledger["Spending ledger"] -. "reserve, then settle" .-> Search
  Ledger -. "reserve, then settle" .-> Model
```

The model returns structured sentences, each naming the passages it used. The server holds the whole reply
back, compares every ID with the passages it offered, and sends a refusal if a check fails. The browser sees
progress and sources while it waits, never unchecked text.
The check is in [validate.ts](https://github.com/AddysEdge/doc-qa-assistant/blob/main/src/lib/citations/validate.ts).

Each paid call first reserves its estimated cost in PostgreSQL, so concurrent requests cannot all spend the
same remaining budget.

## Engineering decision: let the measurement pick the search

The app can search by vector similarity alone, or combine that with full-text ranking (hybrid search).
On 60 answerable development questions, recall@8 was 80.9% for hybrid search and 94.9% for vector-only search.
A selection rule fixed before the experiments chose vector-only, so that is what the app uses.
This measures retrieval, not whether the final answers are correct.

## A bug worth explaining

Each request used to hold a database connection from start to finish while its budget reservation waited for
a second one from the same pool of five. Five questions at once could take every connection, and none could
finish. Retrieval now borrows a connection only for each read, and a
[regression test](https://github.com/AddysEdge/doc-qa-assistant/blob/main/tests/unit/ask-deps-pool.test.ts)
fails on the original code.

## Evidence and limits

CI runs 859 unit tests and 273 integration tests against real PostgreSQL, with fake model providers and no API
keys. The stack ran once on AWS EC2 with trusted HTTPS, its database recovery was verified, and it was then
[torn down](https://github.com/AddysEdge/doc-qa-assistant/blob/main/docs/DEPLOYMENT.md). Nothing is hosted now.

- A valid citation shows which passage a sentence points to, not that the passage supports it.
- Answer quality was scored by an AI judge. Independent human validation is incomplete.
- The quality gate blocked a deliberately degraded change, but a clean run also failed it, so that milestone
  is not accepted.
- Every figure comes from development questions, and performance at scale is unmeasured.

## Try it

The repository's tests run without API keys or paid calls. Asking real questions needs Voyage and Anthropic
keys, and the
[README](https://github.com/AddysEdge/doc-qa-assistant#ask-it-a-question) shows how to set a spending cap first.
