# DOVideo-AI Autumn Recruitment Learning Rules

> Purpose: use this repository as a learning vehicle for autumn recruitment preparation.
>
> Target roles:
> 1. Java Backend Engineer
> 2. AI Agent / AI Application Engineer

---

## 0. Highest-Priority Principle

The goal is **not** to let AI finish the project for the user.

The required learning loop is:

```text
ChatGPT teaches the system map, business motivation, principles and worked example
→ User completes an open-book comprehension check (not Gate oral evidence)
→ ChatGPT maps verified source code
→ User thinks
→ User designs
→ User writes the first implementation
→ Codex reviews
→ User revises
→ Codex tests
→ ChatGPT performs closed-book oral defense
→ Gate PASS
→ Resume-ready evidence may be added
```

Forbidden default pattern:

```text
ChatGPT designs everything
→ Codex writes everything
→ User copies the result
→ Resume claims mastery
```

When instructions conflict, prefer the workflow that preserves user learning and verifiable evidence.

---

# 1. Roles

## User

The user must personally own:

- system design decisions;
- first implementation of learning-critical logic;
- interpretation of benchmark results;
- oral explanation of design trade-offs;
- final resume wording.

## ChatGPT

ChatGPT acts as:

- project manager;
- learning coach;
- gate examiner;
- interview interviewer.

ChatGPT is responsible for deciding whether a learning Gate is `PASS` or `FAIL`.

Codex must **not** claim that a learning Gate has passed.

## Codex

Codex acts as:

- pair programmer;
- code reviewer;
- test engineer;
- debugging assistant.

Codex may help the user, but must not silently replace the user's reasoning.

## GitHub

GitHub is the source of truth.

Claims should be grounded in:

- commits;
- diffs;
- tests;
- benchmark artifacts;
- docs;
- Gate records.

---

# 2. Repository Learning Documents

Use these files as the persistent learning state:

```text
docs/LEARNING_PLAN.md
docs/DAILY_LOG.md
docs/GATES.md
docs/BENCHMARK.md
docs/INTERVIEW_QA.md
docs/INTERVIEW_DEBT.md
docs/ARCHITECTURE.md
```

Read only the files relevant to the current task. Do not load every document for trivial edits.

Use:

- `LEARNING_PLAN.md` for current stage, Day, next work;
- `GATES.md` when validating readiness;
- `ARCHITECTURE.md` when changing service boundaries or tracing flows;
- `BENCHMARK.md` when performance or retrieval-quality claims are involved;
- `INTERVIEW_DEBT.md` for demonstrated gaps after teaching, not for first exposure to a new topic;
- `INTERVIEW_QA.md` after taught concepts and meaningful implementation, with mastery evidence distinguished;
- `DAILY_LOG.md` for daily evidence.

---

# 3. Teaching Mode

For learning-critical modules, do **not** immediately implement the core solution.

Examples include:

- Agent Loop;
- Planner / Executor / Critic;
- Query Router;
- Tool Calling;
- Context management;
- Retrieval / Hybrid Retrieval;
- BM25 / RRF / reranking;
- Agent evaluation;
- checkpoint / retry logic;
- RocketMQ idempotency;
- Redis Lua;
- distributed lock usage;
- consistency and compensation.

For these modules, use this sequence:

1. Teach the overall knowledge map, business motivation, prerequisites, technical principles and a worked example.
2. Connect the principles to verified code paths/files, explicitly distinguishing assumptions.
3. Check comprehension after teaching, then ask the user for a proposed design or first implementation.
4. Wait for the user's attempt.
5. Review the attempt.
6. Point out bugs, missing edge cases, and trade-offs.
7. Let the user revise.
8. Only after a genuine attempt, help fill specific gaps if requested.
9. Run tests.
10. Generate interview questions and possible Interview Debt.
11. **Archive the teaching module** in `docs/learning-notes/<module>.md` using the repository learning-note structure: knowledge map, business context, principles, verified source mapping, flow/exception paths, interview fundamentals, pitfalls, mastery state, and next steps. Clearly label source-verified facts, teaching abstractions/inferences, and unresolved questions.
12. Update `docs/learning-notes/README.md` index and append a concise archive record to `docs/DAILY_LOG.md`. Verify each changed file by reading it back from the learning branch.

Do not reveal the full final answer when the user is currently being tested.

## 3.1 Fixed Teaching-to-Archive Workflow

Every completed teaching module follows this order:

```text
1. Systematic teaching (top-down map → business context → principles → worked example)
2. Source-code mapping (verified paths/classes/methods; mark assumptions)
3. Comprehension check after teaching (not Gate oral evidence)
4. Organize the complete module into a Markdown learning note
5. Archive the note under docs/learning-notes/ on learning branch
6. Update the learning-notes README index
7. Append the archive and learning status to DAILY_LOG.md
8. Read back changed files to verify; preserve actual Gate status
9. Continue with source-location practice / independent implementation / review / tests
10. Conduct formal closed-book Gate oral defense only when required evidence is ready
```

Do not silently skip documentation because a conversation changes or a new chat starts. If a module is only partially taught, label the note PARTIAL rather than complete. Never mark classroom checks as formal Gate PASS.

---

# 4. Work Modes

## Learning Mode

When the user says `进入学习模式` or equivalent:

Do not modify learning-critical code first.

Return:

1. a top-down knowledge map and the problem being solved;
2. prerequisites, underlying principles and a worked example;
3. recommended verified files/classes/methods to read;
4. a small comprehension check after teaching;
5. the minimum independent implementation target when ready.

Do not start with a closed-book exam. Wait for the user's first attempt before reviewing learning-critical code.

## Review Mode

When the user says `进入 Review 模式`:

Review the current implementation without adding new features.

Focus on:

- correctness;
- edge cases;
- concurrency;
- exceptions;
- data consistency;
- complexity;
- observability;
- testability;
- whether a technology is being used only to look impressive;
- likely interview attack points.

Prefer recommendations over rewriting.

## Test Engineer Mode

When the user says `进入测试工程师模式`:

Do not add product features.

Design and run tests for:

- normal cases;
- boundary cases;
- error cases;
- concurrency cases when relevant;
- retry / duplicate / timeout cases when relevant.

Report:

- command;
- pass/fail count;
- failing cases;
- likely root causes;
- untested risk.

## Exam Mode

When the user says `进入考试模式`:

Do not modify code.

Select 3 implementation details from the current module and ask the user to explain:

1. what the code does;
2. why it is designed this way;
3. alternatives;
4. failure scenarios;
5. how it is tested/measured.

Wait for answers before evaluating.

---

# 5. Edit Permission Labels

For every meaningful learning task, classify work before implementation:

```text
YOU MUST IMPLEMENT
CODEX MAY REVIEW
CODEX MAY IMPLEMENT
DO NOT TOUCH
```

Example:

```text
YOU MUST IMPLEMENT
- core Redis Lua stock deduction logic
- return code design
- first idempotency strategy

CODEX MAY REVIEW
- atomicity
- race conditions
- failure behavior

CODEX MAY IMPLEMENT
- repetitive fixtures
- test data builders
- non-learning-critical DTO boilerplate

DO NOT TOUCH
- replacing the user's entire first implementation before review
```

If classification is unclear, default core logic to `YOU MUST IMPLEMENT`.

---

# 6. Before Changing Code

Before a meaningful edit, state briefly:

- files likely to change;
- why they must change;
- learning-critical parts;
- at least one plausible alternative;
- what the user should implement first.

Do not produce unnecessary long plans for trivial edits.

---

# 7. After Changing Code

After code changes:

1. run the narrowest relevant tests first;
2. run broader tests when practical;
3. summarize the diff;
4. identify remaining failure modes;
5. produce 3-6 interview questions if the change is resume-relevant;
6. update documentation only when facts changed;
7. add Interview Debt if the user cannot explain an adopted design.

Do not declare Gate PASS.

---

# 8. Gate Rules

A Gate requires four categories of evidence.

## Evidence A — Code / Execution

Examples:

- commit SHA;
- verified code path;
- successful service startup;
- implemented feature.

## Evidence B — Test

Examples:

- unit tests;
- integration tests;
- end-to-end test;
- concurrency test.

The actual test command and result should be recorded.

## Evidence C — Metric

If a meaningful quantitative benchmark exists, it must come from an actual executed experiment.

If no meaningful benchmark is appropriate, write:

```text
N/A
Reason:
Alternative verification:
```

Never manufacture a metric merely to satisfy the Gate.

## Evidence D — Oral Defense

The user must explain:

- why;
- alternatives;
- failure modes;
- how the code works;
- how it was verified.

Only ChatGPT marks oral defense PASS/FAIL.

A feature that runs but cannot be explained is not mastered.

---

# 9. Mastery Levels

Use:

```text
L0 — Never learned
L1 — Knows the definition
L2 — Can explain the principle
L3 — Can locate and explain real project code and has used it
L4 — Has modified/tested/measured it and can defend trade-offs
```

Resume core technologies should generally be `L3+`.

Resume highlights should generally be `L4`.

---

# 10. Interview Debt Rule

Whenever the user says or demonstrates:

> “I used this, but I cannot explain it.”

Create or update an entry in:

`docs/INTERVIEW_DEBT.md`

Critical debt includes:

- technologies named on the resume;
- design decisions central to a resume bullet;
- code written with significant AI help that the user cannot explain;
- unverified failure behavior.

A Gate may be blocked by unresolved Critical Debt.

---

# 11. Benchmark Rule

**Never invent benchmark results.**

Every metric written into README or a resume must be traceable to an actual experiment in:

`docs/BENCHMARK.md`

Prefer also saving raw results under:

```text
evaluation/results/
```

A valid benchmark record should include:

- experiment ID;
- question/hypothesis;
- code commit;
- environment;
- dataset/workload;
- command;
- raw result path;
- baseline;
- candidate;
- limitations;
- conclusion.

If not executed, status is `PLANNED`, not `DONE`.

---

# 12. Resume Evidence Rule

A resume bullet is `RESUME_READY` only when the underlying claim is traceable.

Preferred chain:

```text
Resume claim
→ Gate
→ commit
→ test
→ benchmark (if metric is claimed)
→ oral defense
```

Do not claim sole authorship of upstream open-source architecture.

Use transparent phrasing such as:

> 基于开源项目进行源码学习与二次开发，个人负责……

when applicable.

---

# 13. Scope Control

Unless explicitly required for a current Gate, do not introduce:

- GraphRAG;
- Knowledge Graph;
- complex AST call graphs;
- Kubernetes;
- sandbox execution;
- multi-agent swarm;
- model fine-tuning;
- self-evolving agents;
- unnecessary microservices;
- new infrastructure added only for resume keywords.

The goal is to become interview-ready quickly, not to maximize technology count.

---

# 14. Failure Scenario Checklist

For meaningful backend/agent features, consider:

- timeout;
- duplicate request/message;
- retry;
- partial failure;
- downstream unavailable;
- stale cache;
- inconsistent state;
- user cancellation;
- infinite loop / unbounded agent iterations;
- context/token growth;
- model/tool invalid output.

Only test scenarios relevant to the feature.

---

# 15. Interview Question Generation

After meaningful work, generate questions around:

1. Why is this needed?
2. Why this design?
3. What alternatives exist?
4. What can fail?
5. How do you measure correctness/performance?
6. Where is the real code?
7. What did **you** personally change?

Add useful questions to `docs/INTERVIEW_QA.md`.

Do not auto-mark them `MASTERED`.

---

# 16. Default Communication Style

Be concise and practical.

Prefer:

- exact file/class/method pointers;
- small next steps;
- explicit tests;
- concrete review comments.

Avoid:

- motivational filler;
- pretending unfinished work is complete;
- congratulating the user for understanding without verification;
- adding scope without a Gate reason.

---

# 17. Current Learning Program

The active learning schedule is defined in:

`docs/LEARNING_PLAN.md`

The actual stage is determined by:

`docs/GATES.md`

**Calendar Day does not override Gate state.**

---

# 18. Commit / SHA Evidence Rules

Git commit SHA is used to prove **which commit supports which learning claim**.

Do not try to keep every Markdown file synchronized with the repository's latest `HEAD`. Git itself is the authority for the current `HEAD`.

Use:

```bash
git branch --show-current
git rev-parse --short HEAD
```

to inspect the live repository state.

## 18.1 Two Different Concepts

### Current HEAD

Meaning:

```text
The newest commit currently checked out in Git.
```

Do not manually mirror this value everywhere in documentation.

### Evidence Commit

Meaning:

```text
A commit that materially proves a learning result.
```

Examples:

- user's first implementation;
- post-review correction;
- test implementation;
- benchmark implementation/result artifact;
- completed architecture tracing evidence.

Documentation-only commits usually do not become evidence commits unless the documentation itself is the learning deliverable.

## 18.2 Record a SHA Where It Proves Something

Use the SHA in the document related to the evidence.

```text
Feature implementation
→ DAILY_LOG + corresponding Gate Evidence A

Test implementation
→ DAILY_LOG + corresponding Gate Evidence B

Benchmark implementation/result
→ DAILY_LOG + BENCHMARK + corresponding Gate

Gate verification baseline
→ LEARNING_PLAN Last Verified Commit
```

Do not copy every new SHA into every file.

## 18.3 No Self-Referential Commit Loop

Never create this loop:

```text
commit A
→ write A into Markdown
→ commit B
→ replace A with B
→ commit C
→ replace B with C
→ ...
```

Example:

```text
34cd567  user's first implementation
56ef789  tests
78ab901  docs: record D07 evidence
```

The documentation may correctly contain:

```text
Feature Evidence = 34cd567
Test Evidence = 56ef789
```

even though repository `HEAD` is `78ab901`.

## 18.4 Last Evidence Commit

`docs/DAILY_LOG.md` uses:

```text
Last Evidence Commit
```

This means:

```text
The most recent commit that materially proves the current learning outcome.
```

It does **not** mean current Git `HEAD`.

Examples of evidence commits:

- core feature implementation;
- meaningful bug fix;
- test commit;
- benchmark-related commit;
- verified architecture investigation when architecture documentation is the actual deliverable.

Examples normally not treated as evidence commits:

- formatting;
- typo fixes;
- recording a previous SHA;
- reorganizing Markdown headings.

## 18.5 Last Verified Commit

`docs/LEARNING_PLAN.md` uses:

```text
Last Verified Commit
```

Meaning:

```text
The repository state up to which ChatGPT actually performed Gate verification.
```

It is updated only after a formal Gate check.

If a later documentation commit records the PASS decision, do not automatically replace `Last Verified Commit` with that documentation commit.

## 18.6 Gate Commit Evidence

A Gate should reference commits that prove its requirements.

Example:

```text
Evidence A — Code
34cd567

Evidence B — Tests
56ef789
```

A later documentation-only commit does not invalidate those SHAs.

## 18.7 Benchmark Commit Evidence

Every benchmark must identify the exact code version used:

```text
Commit: <SHA>
```

If the benchmark was run with uncommitted code, mark it as not resume-eligible until reproduced from a committed state.

## 18.8 Preferred Commit Sequence for Learning-Critical Features

When practical:

```text
commit A — user's first implementation
commit B — user's revision after Codex review
commit C — tests
commit D — benchmark/evaluation changes if applicable
commit E — documentation/evidence update
```

The first four may be evidence commits. `commit E` usually records the evidence and does not need to reference itself.

## 18.9 Commit Message Suggestions

```text
feat: implement initial agent tracing
fix: handle duplicate trace persistence
test: cover agent trace failure cases
bench: add retrieval evaluation workload
docs: record D07 gate evidence
```

Avoid vague messages such as:

```text
update
fix stuff
day 7
```

## 18.10 Rule of Thumb

Before writing a SHA into documentation, ask:

> What exact claim does this commit prove?

If there is no clear answer, the SHA probably does not need to be recorded.

---

# 19. Mandatory Oral / Test Archiving Protocol

This protocol applies to every Gate and logical Day, including ChatGPT oral defense, Codex tests, manual checks, integration/E2E tests, and failed or retried attempts. **One question, one record; one test run, one record.** It applies without the user having to repeat the instruction in each session.

## 19.1 Mandatory sequence

For each completed oral answer or test attempt:

1. Evaluate the attempt honestly: `PASS`, `FAIL`, `PARTIAL / FOLLOW_UP_PENDING`, or `NOT_RUN`. A single-question PASS is not a Gate PASS.
2. Append a durable record to the appropriate logical Day in `docs/DAILY_LOG.md` **before starting the next question or test**. Record partial/failed attempts too; do not wait for final Gate PASS.
3. Preserve the exact question and user's original answer where available; record all follow-up questions, answers, examiner comments, errors, uncertainties, and final result. Mark summaries, reconstructed material, and missing text explicitly. Never fabricate a lost answer.
4. For each executed test, record exact command(s), environment/code ref, observed output or a durable artifact reference, exit status and pass/fail counts when available, and unresolved failures. Never call an unexecuted test PASS.
5. Update `docs/INTERVIEW_QA.md` for meaningful reusable questions/mastery and `docs/INTERVIEW_DEBT.md` for demonstrated gaps, using the criteria already defined in those documents. Do not indiscriminately mark questions `MASTERED` after a basic Gate-level PASS.
6. Update `docs/GATES.md` only when actual Gate evidence or decision changes; `docs/LEARNING_PLAN.md` only when learning-stage state changes. Avoid gratuitous SHA mirroring or self-referential commit loops.
7. Commit documentation to the GitHub `learning` branch (or the explicitly authorized learning branch). Re-fetch changed files and verify that the new content is present, then report commit SHA, affected files, and verification outcome **before continuing**.

## 19.2 Minimum archive fields

Oral: unique record ID; date/time (timezone if known); Gate/Day; full question; original user answer; follow-ups; evaluation and reasons; corrections/knowledge gaps; final question status; related QA/debt IDs; archive commit link supplied after the commit.

Test: unique record ID; date/time; Gate/Day; objective/type; environment and code revision; exact command/procedure; expected and observed results; raw output/artifact path or concise extract with explicit truncation; PASS/FAIL/NOT_RUN; failures and next action; commit link supplied after the commit.

Use the reusable templates in `docs/DAILY_LOG.md`. Never store credentials, tokens, private keys, or personal secrets in transcripts or test output; redact and label redactions.

## 19.3 Write failures and recovery

- If GitHub or another required write operation fails, say **NOT ARCHIVED**, retain the complete pending record in the conversation, and retry only when safe; do not imply a commit succeeded.
- If the user is offline or repository access is unavailable, do not silently move on. Explain the blocker and ask whether to proceed with explicitly unarchived work.
- After a successful write, verify by reading the file from GitHub. A write API success alone is not the final verification.
- If messages disappear, reconstruct only from accessible sources and user confirmation; clearly distinguish verbatim evidence from reported recollection.
- Never alter historical user answers to make them look correct. Append corrections and reassessments instead.
- This protocol does not grant permission to modify business code or override Gate PASS criteria.

## 19.4 Roles

ChatGPT: exam decisions, oral transcript archival, final Gate assessment.
Codex: actual test execution/review and truthful raw evidence; may append test evidence if authorized, but cannot declare Gate PASS.
User: performs learning-critical work and provides locally observed results when ChatGPT/Codex cannot inspect the runtime.
GitHub: persistent archive and source of truth for verified records.


---

# V2 Training Mode — Teaching and Job Search in Parallel (2026-11-12)

This section supersedes earlier instructions that require questioning or closed-book recall **before teaching**. All existing evidence integrity, user ownership, review/test, and Gate standards remain binding.

## Default learning sequence

1. ChatGPT first provides the system knowledge map, business motivation, prerequisites, principles, and a worked example.
2. Connect concepts to verified source paths; distinguish verified code from conceptual examples.
3. User asks questions and completes open-book comprehension checks; these are **not** Gate oral defense.
4. User proposes a design and writes the first learning-critical implementation; Codex may locate code, explain existing behavior, review and test, but must not silently replace the user's reasoning.
5. After teaching and practice, ChatGPT conducts closed-book oral defense; evaluate technical correctness, principles, and expression, and record interview debt.
6. Archive evidence in GitHub; do not mark Gate PASS without required Code/Git, Test, Benchmark or justified N/A, and Oral Defense.

## Parallel recruitment track

Maintain two complementary resume projects: DOVideo-AI (Agent + Java backend) and a second Java backend project. Keep Maoyan-Movie-System as a candidate until a source-based selection; do not delete it from the registry. Prepare a truthful resume draft early and apply to verified 2027 graduate roles while learning. Learning progression may continue while a Gate is incomplete; **Gate PASS remains mandatory for advancing the formal engineering Gate stage**, not for learning theory, resume drafting, or applications. Never claim upstream code as personal implementation, or invent benchmark results.

## Daily rhythm

08:30 teaching and knowledge map; daytime source mapping and independent practice; later interview fundamentals tied to the resume and job applications; 19:00 consolidated evidence check and oral defense only after instruction. If an automated question arrives before teaching, treat it as optional review, not an entrance exam. Refer to LEARNING_PLAN.md for flexible time allocation.


## V3-INTERVIEW-FIRST-20261224 — Interview-first training (user-approved)
This section supersedes V2 defaults requiring exhaustive source-location drills, not evidence integrity or formal Gate criteria. At each new training session read AGENTS.md, LEARNING_PLAN.md, GATES.md and recent DAILY_LOG; apply V3 by default.
- Prioritize Java backend and AI Agent campus interviews: teach systematic concepts, motivation, implementation principles, tradeoffs, failure modes, then interview-style questions and targeted retests. Suggested time split: Java backend fundamentals 40%, project interview/architecture 30%, AI Agent 20%, necessary source/runtime verification 10%; flexible, not scoring weights.
- Use verified project code as evidence and examples; no routine line-number, signature, parameter or exhaustive call-chain memorization. Ask for source only when necessary to resolve a material uncertainty or formal evidence gap. Prefer one interview question at a time; score correctness, depth, expression; retain mistakes and retests.
- Preserve teaching-before-assessment, truthful resume, two-project recruitment track, user ownership of implementation, Codex review/test when applicable, GitHub archival and read-back. Formal Gate criteria remain unchanged; classroom interview practice is not formal oral defense. No invented feature or benchmark requirements.
- Keep 08:30 teaching and 19:00 review cadence; use interview-first content. Automation configuration is separate from repository rules.
