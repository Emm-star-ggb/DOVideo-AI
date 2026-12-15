# Architecture Knowledge Base

> Record only architecture that has been verified through source code, runtime behavior, or official project configuration.
>
> README claims may be noted as hypotheses, but should not be marked VERIFIED until checked.

---

# 0. Verification Legend

```text
HYPOTHESIS
Inferred from README/config but not yet traced.

PARTIALLY_VERIFIED
Some code/runtime evidence exists.

VERIFIED
Real code path and/or runtime evidence has been checked.

STALE
Was verified on an older commit and needs re-checking.
```

Last Verified Project Commit:

```text
<SHA>
```

Last Updated:

```text
YYYY-MM-DD
```

---

# 1. System Context

Project:

```text
DOVideo-AI
```

Primary user problem:

```text
<Fill after reading/running the project>
```

Main external dependencies:

```text
<LLM provider>
<ASR/OCR dependencies>
<object/vector/database/message services>
```

Status:

```text
HYPOTHESIS
```

---

# 2. High-Level Architecture

Do not treat this sketch as truth until components are verified.

```text
User
 │
 ▼
Frontend
 │
 ▼
Spring Boot / API
 │
 ├──────────────┬──────────────┬──────────────┐
 ▼              ▼              ▼              ▼
MySQL?         Redis?         Object Store?   MQ?
                                  │             │
                                  └──────┬──────┘
                                         ▼
                                    Processing
                                  /      |      \
                                ASR?    OCR?    Other?
                                  \      |      /
                                   Structured Context
                                         │
                                         ▼
                                   Vector Store?
                                         │
                                         ▼
                                      Retrieval
                                         │
                                         ▼
                                     Agent Flow
                                         │
                                         ▼
                                    Result / SSE?
```

Verified components:

- [ ] 
- [ ] 

Unverified:

- [ ] 
- [ ] 

---

# 3. ARCH-001 — Startup Architecture

Status:

```text
HYPOTHESIS
```

## Services Required

| Service | Why Needed | Config File | Runtime Evidence | Status |
|---|---|---|---|---|
| Backend | | | | |
| Frontend | | | | |
| MySQL | | | | |
| Redis | | | | |
| MQ | | | | |
| Object Storage | | | | |
| Vector Store | | | | |

## Startup Dependency Order

```text

```

## Failure Notes

What happens when each service is missing?

```text

```

---

# 4. ARCH-002 — End-to-End Request Flow

Status:

```text
IN_PROGRESS
```

Use one specific request.

Request:

```text
用户对已上传视频提交 AI 分析任务
```

## Entry

```text
HTTP method/path: POST /analysis/ai
File: DOVideo-AI/server/src/main/java/com/example/server/controller/AnalysisController.java
Class: AnalysisController
Method: aiAnalyze()
```

## Call Chain

```text
1.
2.
3.
4.
5.
```

For every step:

| Step | File/Class/Method | Input | Output | Sync/Async | Verified |
|---|---|---|---|---|---|
| 1 | AnalysisController.aiAnalyze() | AI分析HTTP请求 | 调用AnalysisDispatchService.submit()方法 | Sync | Source checked |
| 2 | dispatchService.submit() | mediaFile, normalizedGoal, null, analysisMode | 任务提交结果 | Async | Source checked |
| 3 | | | | | |
| 4 | VideoAnalysisConsumer.onMessage() | msg | 调用aiService.asyncAnalyze()方法 | Async | |
| 5 | aiService.asyncAnalyze() | mediaId, msg.getUserGoal(), mode | 调用agentLoopService.run() | | |
|  | agentLoopService.run() | mediaId, videoContext, modeRegistry.of(resolvedMode) | 调用AgentLoop的状态 | | |
|  | | | | | |
|  | | | | | |
|  | | | | | |

## Runtime Evidence

Logs / debugger / request ID:

```text

```

## Open Questions

- 
- 

---

# 5. ARCH-003 — Asynchronous Processing

Status:

```text
HYPOTHESIS
```

## Async Boundary

Producer:

```text
File:
Class:
Method:
```

Message/event type:

```text

```

Consumer:

```text
File:
Class:
Method:
```

ACK / retry behavior:

```text

```

## Why Async?

Project-specific reason:

```text

```

Alternatives:

### Thread Pool / `@Async`

Pros:

```text

```

Cons:

```text

```

### Other MQ

Pros/cons:

```text

```

## Failure Scenarios

### Duplicate delivery

Current behavior:

```text

```

Tested?

```text
YES / NO
```

### Consumer crashes after side effect but before acknowledgement

Expected behavior:

```text

```

Observed behavior:

```text

```

### Queue unavailable

```text

```

---

# 6. ARCH-004 — Storage Responsibility

Status:

```text
HYPOTHESIS
```

| Component | Actual Data | Real Caller | Consistency Concern | Failure Impact | Status |
|---|---|---|---|---|---|
| MySQL | | | | | |
| Redis | | | | | |
| MinIO/Object Store | | | | | |
| Qdrant/Vector Store | | | | | |

Do not write generic definitions such as “Redis stores cache” unless the project really does so and the data is identified.

---

# 7. ARCH-005 — Video / Document Processing Pipeline

Status:

```text
HYPOTHESIS
```

Input:

```text

```

Pipeline:

```text
raw media
→ extraction
→ ASR/OCR
→ segmentation
→ structured representation
→ embedding/index
```

For each stage:

| Stage | Code Location | Input | Output | Failure Behavior | Verified |
|---|---|---|---|---|---|
| | | | | | |

---

# 8. ARCH-006 — Retrieval

Status:

```text
HYPOTHESIS
```

## Indexing

Chunk/segment unit:

```text

```

Metadata:

```text

```

Embedding model:

```text

```

Storage:

```text

```

## Query

Query transformation:

```text

```

Vector retrieval:

```text

```

Keyword/BM25:

```text

```

Fusion/RRF:

```text

```

Reranker:

```text

```

Final context construction:

```text

```

## Retrieval Questions

- What relevant evidence can be missed?
- What irrelevant evidence can be retrieved?
- How is Top-K selected?
- Is latency measured?
- Is Recall@K measurable with current data?

---

# 9. ARCH-007 — Agent Execution

Status:

```text
HYPOTHESIS
```

Do not force the project into this conceptual shape if actual code differs.

Possible conceptual view:

```text
User Goal
   │
   ▼
Planner?
   │
   ▼
Retrieval / Tools
   │
   ▼
Executor?
   │
   ▼
Critic / Validation?
   │
   ├── PASS → Final
   └── RETRY → Additional work
```

## Actual Entry

```text
File:
Class:
Method:
```

## State

What persistent/in-memory state exists?

```text

```

## Planner

Exists?

```text
YES / NO / PARTIAL
```

Input:

```text

```

Output:

```text

```

## Tool Calling

Tool registry:

```text

```

Tool execution:

```text

```

Tool result returned to model:

```text

```

## Critic / Validation

Exists?

```text

```

Decision structure:

```text

```

## Termination

Maximum iterations:

```text

```

Other termination conditions:

```text

```

Failure handling:

```text

```

## Checkpoint / Recovery

```text

```

---

# 10. ARCH-008 — Result Delivery

Status:

```text
HYPOTHESIS
```

Mechanism:

```text
SSE / WebSocket / polling / other
```

Server code:

```text

```

Client code:

```text

```

Reconnect behavior:

```text

```

Failure behavior:

```text

```

Why this mechanism:

```text

```

Alternative:

```text

```

---

# 11. Data Flow

Create one real example.

```text
Input
→ persisted metadata
→ processing artifact
→ searchable unit
→ retrieved evidence
→ Agent context
→ output
```

Example IDs/fields:

```text

```

Sensitive data considerations:

```text

```

---

# 12. Failure Map

| Failure | Expected System Behavior | Actual Code | Tested | Debt |
|---|---|---|---|---|
| Redis unavailable | | | | |
| MQ unavailable | | | | |
| DB slow/unavailable | | | | |
| Object store unavailable | | | | |
| Vector store unavailable | | | | |
| LLM timeout | | | | |
| invalid tool/model output | | | | |
| duplicate message | | | | |
| user repeats request | | | | |

---

# 13. Architecture Trade-Off Log

## ADR-LITE-001 — <Decision>

Problem:

```text

```

Current solution:

```text

```

Alternative A:

```text

```

Alternative B:

```text

```

Why current solution:

```text

```

Evidence:

```text

```

Uncertainty:

```text

```

---

# 14. Open Architecture Questions

## ARCH-Q001

Question:

```text

```

Why it matters:

```text

```

Status:

```text
OPEN
```

Answer/evidence when resolved:

```text

```

## ARCH-Q002

Question:

```text

```

Status:

```text
OPEN
```

---

# 15. Interview Map

For each important architecture component:

```text
Component:
Why:
Code:
Alternative:
Failure:
Test:
Metric:
Personal contribution:
```

This section should become the 5-minute project deep-dive outline.


# G02-M1-SOURCE-20261215 — G02 source-verified request flow
HTTP POST → Controller（权限、结果命中200，否则提交）→ Dispatch（activeKey、限流、MQ）→ RocketMQ 异步边界 → Consumer（结构校验、锁、尝试次数、completedKey）→ AiService（结果Checkpoint）→ resolveContext（自身→内容级→等待内容锁后重查两级；无锁无命中抛异常）→ AgentLoop（预算作用域、Planner/Executor/Critic、结果校验和Checkpoint）→ persistResult（非空检查、Markdown、MySQL、用户列表缓存失效）→ Consumer完成状态。
普通异常：AiService尝试saveFailure，保留预算异常类型，其余包装；Consumer综合 !permanent && acquired && attempt>0 && attempt<MAX_DELIVERY_ATTEMPTS 决定重试，重试保留activeKey并抛异常；永久/达上限路径记录失败台账、转投失败主题。预算超限单独捕获并标记BUDGET_EXHAUSTED/FAILED后正常返回（清理正常时），业务失败不等于消费失败。
结果Checkpoint有效时可跳过ASR/OCR和Agent，重试persistResult。内容级复用重建当前userGoal，非复用旧目标。锁互斥与二次检查分别防止并发与串行重复构建。maxRounds不等于deadline；try-with-resources在Scope成功初始化后自动尝试close。缓存失效不保证强一致性。
未验证：客户端进度/最终结果接收完整链、运行日志关联、Broker ACK配置、预算Scope底层实现、故障注入及并发一致性；不声称已测试或个人实现。

源码快照（learning 分支只读核对，以下为文件 blob SHA，非 commit SHA；根路径 server/src/main/java/com/example/server/）：
- controller/AnalysisController.java: aiAnalyze 101–114; submissionResponse 275; blob 1d706ce8737591558edda44b68dc44ac6d83c358
- service/AnalysisDispatchService.java: submit 59起，SETNX 72，MQ 83，事件94；blob 71905acd7c14fa6317c430fc179496e89ef61708
- consumer/VideoAnalysisConsumer.java: onMessage 83起，asyncAnalyze 141，预算157，重试168，失败主题188；blob 1cd4fd1adeb46e09202308f5ea0a395bf2c127d6
- service/AiService.java: asyncAnalyze 79，resolveContext 144，reuseContentContext 194，buildContext 216，persistResult 396；blob f8c5d1860a66f27536843b4f6ff7534887c30cdc
- service/AgentLoopService.java: run 75，runWithinBudget 89，循环138，校验149，saveResult150；blob 43bebfd5388c1b30247b3e278a1ff6800e17fe13

Evidence level: SOURCE_VERIFIED, runtime correlation NOT_RUN in this round. This supplement supersedes blank hypothesis fields only for the specific verified paths; other architecture hypotheses remain unverified.
