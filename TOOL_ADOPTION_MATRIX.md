# TOOL ADOPTION MATRIX — SHMIDT Portfolio

Updated: 2026-09-16  
Purpose: evidence-backed intake decisions for external orchestration/learning tools. This file does not make any provider a Source of Truth.

Decision vocabulary: `ADOPT`, `BENCHMARK`, `WATCH`, `REJECT`, `NO_ACTION`.

---

## 1. Auto Learning Agents (ALA)

Source:
- Repository: `AIAppsAPI/auto-learning-agents`
- Product docs: `autolearningagents.com`

### Verified capabilities
- self-hosted Docker-based agent platform;
- configurable recurring agents with schedules, model selection and instruction files;
- supervised parallel processes;
- persistent conversation/memory layer;
- multi-pass coding and research pipelines;
- web UI;
- browser automation;
- child-agent delegation;
- local memory backend using SQLite + sentence-transformers/sqlite-vec;
- supports local Ollama as a no-external-key model path;
- can also use external model/provider access;
- AGPL-3.0 license.

### Strength for SHMIDT portfolio
High potential as a **local/private orchestration sandbox** for:
- recurring QA/research workers;
- documentation/state workers;
- parallel static review;
- low-risk coding support;
- memory-backed portfolio worker coordination.

It aligns well with the desired manager → departments → workers operating model.

### Risks / constraints
- AGPL-3.0: do not embed/copy ALA code into Studio Shmidt or Ramzor SOS without explicit license review; keep it as separate tooling/process infrastructure unless a deliberate licensing decision is made.
- Large tool surface includes browser/SSH/marketing/social/email/SMS integrations; default installation must be treated as high-privilege and locked down.
- Persistent credentials and browser profiles require strict secret isolation.
- Installing a new orchestration platform during an emergency P4 critical path can add setup risk instead of reducing it.
- ALA execution does not itself prove Android build/device/SIM gates.

### Decision
**ADOPT — as isolated portfolio worker infrastructure / sandbox, not as product code and not as a P4 gate bypass.**

### Deployment policy
- Prefer local/self-hosted Docker.
- Prefer local memory backend initially.
- Prefer local Ollama or already-authorized model access when practical.
- No BrightData/proxy/paid add-ons by default.
- No write access to product main/freeze branches initially.
- Start read-only against project repositories, then grant narrowly scoped write permissions only after proving governance.
- Never expose signing keys, production secrets or child/private media.
- For SOS: static/research/review workers may help; physical/SIM/build truth remains in SOS canonical evidence.

### Immediate critical-path use
**DEFER INSTALLATION UNTIL IT DOES NOT DISPLACE P4 EXECUTION.**
The design is adopted now; platform installation is not counted as P4 progress.

---

## 2. AutoLearningAgents.com

This is the documentation/product site for the same ALA project, not a separate execution provider.

### Decision
**NO_ACTION as separate tool.**
Use as documentation for ALA only; avoid duplicate provider tracking.

---

## 3. PaioClaw

Source:
- `paioclaw.ai`
- dashboard: `dashboard.paioclaw.ai`

### Verified public-plan facts
Public pricing currently advertises a free **Curious** plan:
- $0;
- no card required;
- 60 AI credits;
- up to 3 hours/day active usage;
- managed agent environment;
- skills/integrations and encrypted isolated environment claims.

### Potential value
- fast managed agent trial with no card;
- may be useful for light research, project coordination, tool experiments and non-sensitive automation;
- avoids local installation for a short proof-of-capability.

### Unknown / must not assume
- exact private GitHub repo permissions for our repositories;
- ability to execute the Android toolchain required by SOS P4;
- exact artifact/provenance retention;
- whether free plan can sustain long builds;
- detailed security guarantees beyond vendor claims;
- whether its 3-hour daily cap/credits are sufficient for our workload.

### Decision
**BENCHMARK — zero-card/free-only, non-sensitive proof task first.**

### Benchmark acceptance criteria
A useful benchmark must prove all of:
1. no card/payment prompt;
2. can access only explicitly authorized test data;
3. can complete a small real task, not just chat;
4. produces retrievable evidence/log/output;
5. no forced public repository;
6. predictable stop when free quota ends.

Until then PaioClaw is not a P4 builder and not a Source of Truth.

---

## 4. ByteLearn.dev

### Verified role
ByteLearn is a free developer-learning site with courses/quizzes, including AI engineering, agents/evals, Claude Code, MCP/security, Go/system design and related engineering topics.

### Strength for SHMIDT portfolio
Useful as a **training/reference source** for:
- agent design;
- eval methodology;
- MCP/security awareness;
- production AI patterns;
- developer upskilling.

### Limitation
It is not an agent runtime, CI runner, Android builder, repository worker or release verifier.

### Decision
**ADOPT as learning/reference only.**
Do not count course activity as project progress unless a lesson is converted into a concrete project decision/test/implementation delta.

---

## 5. Kadabra

### Current portfolio role
Kadabra is treated as a candidate execution worker receiving `KADABRA_EXECUTION_INSTRUCTIONS.md`.

### Capability honesty
This portfolio repository does not itself prove that a live Kadabra runtime/connector is currently attached. Do not claim that Kadabra executed a task without execution evidence from its actual environment.

### Decision
**ADOPT instructions now; execution status remains environment-dependent.**

---

## 6. Priority order for new tools

For urgent work use this order:
1. existing connected tool that already has project access and proven capability;
2. local/free executor with exact evidence;
3. adopted isolated agent worker (such as ALA) if setup cost is lower than expected benefit;
4. benchmark candidate (such as PaioClaw) only on a bounded test;
5. learning-only source (ByteLearn) when it can directly improve a decision or test.

Never install a management layer merely to feel more autonomous. It must reduce time-to-verified-output.

---

## 7. Revalidation triggers

Re-evaluate a tool only when one of these changes:
- pricing/free quota;
- card requirement;
- repository/private-data access;
- runtime capability;
- license;
- security/privacy terms;
- artifact/evidence quality;
- current portfolio bottleneck.

Do not re-research on a fixed clock when nothing relevant changed.
