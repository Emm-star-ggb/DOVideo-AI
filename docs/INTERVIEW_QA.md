# Project-Derived Interview Q&A

> This is not an internet question dump.
>
> Questions should originate from actual project code, design choices, experiments, resume claims, or failed oral defenses.

---

# 0. Mastery Status

```text
NEW
LEARNING
FAILED_ORAL
ORAL_PENDING
MASTERED
```

A question may be `MASTERED` only when:

- user answers in own words;
- can point to real project code when applicable;
- can explain why;
- can name at least one alternative when relevant;
- understands at least one failure scenario;
- passes closed-book oral follow-up.

---

# 1. Summary

| Category | New | Learning | Failed | Mastered |
|---|---:|---:|---:|---:|
| Architecture | 0 | 0 | 0 | 0 |
| Agent | 0 | 0 | 0 | 0 |
| RAG/Retrieval | 0 | 0 | 0 | 0 |
| Java/Spring | 0 | 0 | 0 | 0 |
| Redis | 0 | 0 | 0 | 0 |
| MySQL | 0 | 0 | 0 | 0 |
| MQ | 0 | 0 | 0 | 0 |
| System Design | 0 | 0 | 0 | 0 |

---

# 2. Question Index

| ID | Category | Question | Related Gate | Status |
|---|---|---|---|---|
| QA-001 | Architecture | | G01 | NEW |

---

# 3. QA-001 — Template

Category:

```text
Architecture / Agent / RAG / Java / Redis / MySQL / MQ / Network / System Design
```

Status:

```text
NEW
```

Created From:

```text
DXX / commit / review / benchmark / mock interview
```

Related Gate:

```text
GXX
```

Related Resume Claim:

```text
NONE / CLAIM-XXX
```

---

## Question

> 

---

## My Answer

Write from memory. Do not paste documentation.

```text

```

---

## Project Evidence

Repository:

```text

```

File:

```text

```

Class:

```text

```

Method:

```text

```

Commit:

```text

```

---

## Why This Design Exists

```text

```

---

## Alternative

```text

```

Trade-off:

```text

```

---

## Failure Scenario

```text

```

---

## Test / Metric Evidence

Test:

```text

```

Benchmark:

```text
EXP-XXX / N/A
```

---

## Follow-Up Questions

1. 
2. 
3. 

---

## ChatGPT Oral History

### Attempt 1

Date:

```text

```

Result:

```text
PASS / FAIL
```

Failure reason:

```text

```

### Attempt 2

Date:

```text

```

Result:

```text

```

---

## Final Mastery

```text
NEW
```

Reason:

```text

```

---

# 4. Required Question Families

Generate questions only as related code is learned.

## Architecture

Examples:

- Why is this processing async?
- Where is the async boundary?
- What data lives in each storage component?
- Why SSE instead of polling/WebSocket?
- What happens if dependency X is unavailable?

## Agent

Examples:

- Agent vs normal LLM call?
- Who actually executes tools?
- How is a tool result returned to the model?
- How does the loop terminate?
- What prevents infinite loops?
- What does Planner solve?
- What does Critic/validation solve?
- How do retries affect cost/latency?

## RAG / Retrieval

Examples:

- Why retrieval instead of full context?
- Vector retrieval limitations?
- Keyword retrieval limitations?
- Why hybrid retrieval?
- Why RRF/additive weighting?
- Why reranker?
- How choose Top-K?
- How prove retrieval improved?

## MQ

Examples:

- Why MQ instead of `@Async`?
- Why this MQ?
- Can a message be delivered twice?
- Consumer crashes after side effect but before ACK?
- How is idempotency implemented?
- What happens when backlog grows?

## Redis

Examples:

- What exactly is stored in Redis in this project?
- Why Lua?
- Why a distributed lock?
- What race does the lock protect?
- What happens if Redis is unavailable?
- How does cache consistency work?

## MySQL

Examples:

- What is transaction boundary?
- What index supports this query?
- Optimistic vs pessimistic lock?
- What prevents duplicate order?
- What happens on partial failure?

---

# 5. Resume Bullet Explosion Template

For every resume bullet, create questions.

Resume claim:

```text

```

Explode into:

1. Problem?
2. Why this solution?
3. Exact code?
4. Personal contribution?
5. Alternative?
6. Failure?
7. Test?
8. Metric?
9. Limitation?
10. What would you improve next?

Question IDs:

```text
QA-...
```

---

# 6. Mock Interview Set

## Primary Project — 5-Minute Drill

Start:

> Please introduce the project and your personal contribution.

Follow-up pool:

- 
- 
- 

## Secondary Project — 5-Minute Drill

Follow-up pool:

- 
- 
- 

## Random Code Drill

Ask:

> Show me the exact class/method implementing X.

Targets:

- 
- 
- 

---

# 7. Mastered Questions

Move nothing manually into this section unless oral status is `MASTERED`.

| ID | Question | Last Pass Date | Gate |
|---|---|---|---|
| | | | |


---

# V2 Question Taxonomy and Review Record (2026-11-12)

Keep existing historical questions, IDs and oral evidence unchanged. The question pool is **teaching-derived**, not an entrance exam. Add questions only after the relevant concept is taught or project evidence is discovered; an open-book classroom answer is not a closed-book Gate PASS.

## Categories

Java (collections/concurrency/JVM), Spring (MVC/DI/AOP/transactions), MySQL (SQL/indexes/transactions), Redis (cache/idempotency/locks), RocketMQ (delivery/retry/dead letter), Agent (loop/tools/context/checkpoint), RAG (retrieval/evaluation), Architecture (request flow/reliability), and Secondary Project (transactions/high concurrency).

## Additional fields per question

```text
Module: M1–M6
Project: DOVideo-AI / Second Project / General Foundation
Verified Source: repository path + class/method + commit, or NOT_VERIFIED
Teaching Status: NOT_LEARNED / LEARNING / TAUGHT
Mastery Level: L0 / L1 / L2 / L3 / L4 (evidence-based)
Question Status: NEW / LEARNING / FAILED_ORAL / ORAL_PENDING / MASTERED
Last Reviewed: YYYY-MM-DD / NONE
Next Review: YYYY-MM-DD / TBD
Last Retest: NOT_TESTED / PASS / FAIL / PARTIAL
Related Debt: DEBT-XXX / NONE
```

Mastery L3 requires actual project-code mapping and use; L4 requires personally implemented/tested/measured work with defensible trade-offs. Preserve original answer and oral history. Do not infer mastery from classroom checks or a generated model answer.


# G02-M1-SOURCE-20261215 — M1/G02 question bank

All entries: M1, DOVideo-AI, TAUGHT, L2, ORAL_PENDING; classroom retest PASS, formal oral NOT_TESTED. Review before G02 oral. Source file paths and blob SHA: M1 note section 12. No personal implementation or metric claim.

| ID | Question | Reference answer | Debt |
|---|---|---|---|
| QA-002 | HTTP 202 vs 200 and async boundary? | 202 accepted, not completed; result checkpoint hit 200; MQ separates request and execution. | DEBT-002 |
| QA-003 | Why SETNX and activeKey cleanup? | Prevent duplicate active submissions; delete on quota/send failure; retain during retry; TTL not proof of health. | DEBT-002 |
| QA-004 | Why lock before increment? | Avoid counting contention as execution entry; attempts not broker deliveries. | DEBT-003 |
| QA-005 | Who decides retry? | AiService records failure; Consumer checks classification, acquired, attempt > 0 and upper bound; MQ handles thrown retry exception. | DEBT-003 |
| QA-006 | Why persist on checkpoint hit? | Recover DB summary and invalidate cache without repeating computation. | DEBT-004 |
| QA-007 | Why two reuse levels and recheck after wait? | mediaId then contentHash; recheck both regardless of lock acquisition; build only with lock and no hit. | DEBT-005 |
| QA-008 | Why time budget and round limit? | Different dimensions; Scope auto-close; deadline internals not verified. | DEBT-006 |
| QA-009 | Why business failure can coexist with consumption success? | Budget exception handled and normal return if cleanup succeeds; no ordinary automatic retry. | DEBT-006 |
| QA-010 | Why update DB then invalidate cache? | Setter modifies object; mapper persists; invalidation reduces stale list reads, not strong consistency. | DEBT-004 |

Answer history: DAILY_LOG archive with same marker. Earlier summary counters are legacy placeholders; this is the incremental question bank.


## G02-CLOSEOUT-20261224
TAUGHT / L2 / ORAL_PENDING; classroom retests PASS, not formal oral.
| ID | Question | Reference answer | Debt |
|---|---|---|---|
| QA-011 | SSE media type and lifecycle? | produces declares text/event-stream; emitter sends; cleanup on terminal/error/timeout. | DEBT-007 |
| QA-012 | Why Pub/Sub and SSE alongside MQ? | cross-instance lightweight broadcast, local SSE, independent checkpoint recovery; alternatives Streams/MQ/Kafka/polling; no author-intent or performance claim. | DEBT-008 |
| QA-013 | Why can MQ redeliver? | send/consume acknowledgement or progress failure; no user resubmit needed. | DEBT-009 |
| QA-014 | Why lock not idempotency? | sequential duplicate after unlock; completion state/checkpoint; generic unique business record + DB update in same transaction. | DEBT-009 |
