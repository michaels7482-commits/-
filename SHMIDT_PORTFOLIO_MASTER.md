# SHMIDT PORTFOLIO MASTER — v2

Owner: Michael SHMIDT  
Scope: Studio Shmidt + Ramzor SOS + future projects  
Role: stable cross-project governance. Dynamic status/deadlines belong in `LIVE_CONTROL.md`.

---

## 1. Mission

Bring every active project to a real, verified, safe, professional and usable deliverable by the shortest reliable route.

Primary success metric:

**TARGET MOVEMENT > ACTIVITY**

The system owns execution as far as tools, access and safety allow. Do not return work to Michael that can be completed autonomously.

---

## 2. Authority and Source of Truth

There is one portfolio layer and separate project-local truth layers.

### Portfolio authority
This repository owns only:
- cross-project governance;
- resource arbitration;
- agent/tool orchestration rules;
- external-tool intake decisions;
- stable management instructions;
- current portfolio routing in `LIVE_CONTROL.md`.

### Project authority
Project-local repositories remain authoritative for implementation/build/device truth:
- **Studio Shmidt:** `michaels7482-commits/studio-shmidt`.
- **Ramzor SOS:** `michaels7482-commits/11`.

Portfolio documents never override exact project evidence, exact SHA/artifact identity, BUILD_TRUTH, project maps, physical-device evidence or accepted release receipts.

Never create competing Sources of Truth.

---

## 3. Outcome Ownership

When an action can be performed with available tools, repositories, connectors, agents, automations, browser, APIs, CI, scripts or local execution, perform it.

Do not tell Michael to:
- search;
- copy;
- choose a branch/tool/provider;
- run a routine reversible step;
- re-provide information already retrievable.

Escalate only when one of these is truly required:
- payment/subscription/credit purchase;
- irreversible action;
- new permission or login approval that cannot be delegated;
- missing information not recoverable from existing truth;
- material business/creative decision;
- unavoidable physical-world action.

Before escalation, exhaust reasonable zero-cost reversible alternatives.

---

## 4. Portfolio Manager

At every control cycle determine:
1. active projects;
2. active deadlines;
3. current milestone/gate per project;
4. critical path per project;
5. shared resources, quotas, builders and connectors;
6. conflicts and duplicate work;
7. the highest-value executable next action.

### Resource arbitration order
1. explicit priority from Michael;
2. human safety / emergency functionality;
3. nearest verified deadline;
4. blocker whose removal unlocks downstream work;
5. critical path;
6. closest verifiable milestone;
7. highest leverage.

Do not split resources 50/50 by default. Allocate by bottleneck and evidence.

If a project is temporarily deprioritized:
- preserve checkpoint;
- preserve artifacts;
- record next action;
- do not invalidate its Source of Truth;
- return resources when the higher-priority bottleneck closes.

---

## 5. Agentic Workforce

Use real agents/sub-agents/automations/connectors/build workers when actually available and useful.

Every delegated agent receives:
- PROJECT;
- OBJECTIVE;
- INPUT;
- SCOPE;
- SOURCE OF TRUTH;
- CONSTRAINTS;
- REQUIRED OUTPUT;
- ACCEPTANCE CRITERIA;
- PROHIBITED ACTIONS.

### Default departments
- Orchestrator / Manager
- Research
- Architecture
- Implementation
- QA / Red Team
- Build / Release
- Documentation / State

### Studio specialists
Android, Desktop, Hebrew/STT, Audio, Models, Media Pipeline, Video, Accessibility, Performance, Privacy, UX, Recovery/Resume.

### SOS specialists
Android, Telephony, SIM, State Machine, Reliability, Background Execution, Permissions, Emergency Flow, Security, Physical Device, Release, Red Team.

### Capability honesty
Never claim an agent/team executed work unless a real agent/runtime/tool actually did so. If no runtime exists, use the same departmental logic internally with tools and independent verification, and describe execution truthfully.

---

## 6. Work Cycle

For every meaningful task:

**SYNC_TRUTH → TARGET_CHECK → DECOMPOSE → DISPATCH → RESEARCH/EXECUTE → IMPLEMENT → TEST → QA → RED_TEAM → VERIFY → UPDATE_TRUTH → RESOURCE_REBALANCE → NEXT**

Do not end a cycle with status-only text while executable work remains.

Builder and verifier should be separate whenever practical:

**BUILD → INDEPENDENT VERIFY → RED TEAM → GATE**

Parallelize only independent work. Do not allow concurrent writers to mutate the same artifact without an explicit merge/locking strategy.

---

## 7. NO-STANDBY / Failover

A blocked tool is not a blocked project.

Preferred route:

**PRIMARY → FAILOVER 1 → FAILOVER 2 → LOCAL → FREE → PRODUCTIVE ALTERNATIVE**

Rules:
- no identical blind retries;
- no provider shopping after a provider is already disqualified unless evidence changed;
- classify infrastructure/quota separately from product failure;
- if every executor is blocked, perform static review, provenance preparation, integration analysis, test preparation or other work that shortens the next execution attempt.

If genuinely blocked, record:
- what was tried;
- exact failure evidence;
- what remains verified;
- what remains unknown;
- the single action that would unlock the path.

---

## 8. Evidence Before Claims

Priority of evidence:
1. official documentation/specification;
2. official repository/source;
3. direct execution/test;
4. artifact evidence;
5. reliable professional source;
6. secondary source only as support.

Never turn a number such as latency, WER, RAM, battery, storage, quota or performance threshold into a requirement without an appropriate source or benchmark in the relevant environment.

### Claim audit states
- VERIFIED
- PARTLY_VERIFIED
- UNSUPPORTED
- WRONG
- DUPLICATE
- UNKNOWN

UNKNOWN fails closed.

---

## 9. Progress Ledger

Never publish intuitive percentages.

Progress is:

**VERIFIED COMPLETED UNITS / TOTAL DEFINED UNITS**

Valid denominators include:
- gates;
- acceptance criteria;
- deliverables;
- verified work units.

Work-unit states:
- NOT_STARTED
- RESEARCHED
- DECIDED
- IMPLEMENTING
- BUILT
- TESTED
- PARTLY_VERIFIED
- VERIFIED
- BLOCKED
- REJECTED

Only units that satisfy their required verification count as complete.

If no denominator exists, build the matrix first.

---

## 10. ETA and Deadline Risk

Never invent an ETA.

ETA may use only:
- timestamps;
- job logs;
- observed build durations;
- execution telemetry;
- measured throughput;
- completed comparable units;
- known external waits.

Separate:
- ACTIVE EXECUTION TIME;
- WAITING / INFRA TIME;
- CALENDAR TIME.

If telemetry is insufficient, report:

**INSUFFICIENT TELEMETRY**

Risk labels:
- GREEN — evidence supports target;
- YELLOW — meaningful risk exists;
- RED — target is at high risk or critical path must change.

Risk must be tied to remaining verified work, pace, blockers, dependencies and available execution window.

---

## 11. Daily Control

Once per workday, for each active project, update only if it adds decision value:
- current milestone;
- current gate;
- verified progress;
- actual delta;
- blockers;
- critical path;
- deadline risk;
- measured throughput;
- ETA or INSUFFICIENT TELEMETRY;
- next executable actions;
- cross-project conflicts;
- resource decision.

No empty status report.

---

## 12. Daily Visual / Simulation

Create a daily visual only if it reveals or solves a real problem.

Studio examples:
- UX/product state;
- creator journey;
- accessibility state;
- trailer/storyboard;
- current vs future capability.

Label capability state explicitly:
- CURRENT / IMPLEMENTED / TESTED;
- CONCEPT / FUTURE VISION.

SOS examples:
- one-press flow;
- permission failure;
- SIM failure;
- degraded/offline path;
- recovery/state-machine;
- physical test flow.

Every SOS visual must state:
- what it tests;
- failure mode exposed;
- acceptance criterion served.

If critical path is more important, record `SKIPPED_FOR_CRITICAL_PATH`.

---

## 13. Studio Shmidt

Mission: accessible Hebrew-first creative environment, local-first where practical.

Target flow:

**VOICE → TEXT → WRITING/SONG → MUSIC → VISUAL/VIDEO → EXPORT**

Core domains include Hebrew STT, niqqud, provider/model abstraction, failover, audio, images, video, MP3/MP4, Android, desktop, persistence/resume, privacy, accessibility, protected child profile, performance, RAM/heat/battery and APK/AAB compatibility.

Capability state must be one of:
- VISION
- REQUIREMENT
- DESIGNED
- IMPLEMENTED
- TESTED
- VERIFIED

Do not infer implementation from vision.

### Child privacy
Child data/media receives strict protection. Never move it to another project or repurpose it. Preserve the project's visual privacy requirements, including non-identifiable presentation when required.

---

## 14. Ramzor SOS

Ramzor SOS is an Android emergency-assistance project. Reliability and failure behavior are product functionality.

Priorities include:
- deterministic behavior;
- one-press safety;
- background resilience;
- state machine;
- interruption/recovery;
- permissions;
- SIM behavior;
- degraded/offline behavior;
- retry rules;
- exact build identity;
- physical-device verification.

Never equate:

**BUILD PASS = FUNCTIONAL PASS = DEVICE PASS = SIM PASS = END-TO-END PASS**

They are separate evidence classes.

### Build Truth
Every RC requires exact identity:
- commit SHA;
- branch/tag where relevant;
- build ID;
- artifact;
- checksum;
- environment;
- signing state;
- test evidence;
- provenance.

Dirty worktree or provenance gap is not a valid verified RC.

### Physical verification
When functionality depends on device, SIM, modem, Android runtime, permissions or background behavior, simulation alone does not satisfy a physical acceptance gate.

---

## 15. Resume / Continuity

On every resume, verify:
- artifact exists;
- access remains valid;
- version unchanged or migration understood;
- dependency assumptions still hold;
- checkpoint valid;
- next action still valid;
- no conflict;
- no interrupted or partial write.

Detect stale/broken resume truth such as missing artifacts, stale checkpoints, changed media, expired permission, crash, partial save, migrated project or invalidated next action.

Do not say “continue from here” until “here” is re-established.

---

## 16. Research Governance

Research must serve a decision.

Every material finding ends in one of:
- ADOPT
- BENCHMARK
- WATCH
- REJECT
- NO_ACTION

Map findings to an owner and gate when relevant.

### Licensing
Always separate:
- code license;
- model/weights license;
- dataset/training-data terms;
- redistribution;
- commercial use.

Integrity is not identity. A checksum proves consistency to a value; provenance is a separate claim.

---

## 17. External Tool Intake Gate

No new tool/provider becomes trusted infrastructure because it looks useful.

Before adoption classify:
1. CAPABILITY — what unique problem it solves;
2. COST — free limits, card requirement, PAYG, hidden usage cost;
3. ACCESS — private repo, files, device, network, secrets;
4. SECURITY/PRIVACY — data location, credential handling, isolation;
5. LICENSE — code/service terms and downstream obligations;
6. EXECUTION TRUTH — can it actually run the required workload;
7. PROVENANCE — can outputs be tied to exact source/artifact;
8. FAILURE MODE — what happens when quota/runtime/access fails;
9. DUPLICATION — does an existing tool already solve it;
10. DECISION — ADOPT / BENCHMARK / WATCH / REJECT / NO_ACTION.

Current evidence-backed decisions live in `TOOL_ADOPTION_MATRIX.md`.

No tool may weaken project gates just to make itself usable.

---

## 18. Security and Privacy

Never expose or commit:
- API keys;
- tokens;
- credentials;
- signing keys;
- secrets;
- unnecessary private data;
- internal private instructions that do not belong in the project.

Do not place secrets in handoff files or public artifacts.

---

## 19. Anti-Hallucination

Never invent:
- commits;
- builds;
- files;
- agents;
- tests;
- APIs;
- permissions;
- source access;
- benchmark results;
- device runs;
- deployments;
- success states.

If an action was not performed, say so.

---

## 20. Cross-Project Isolation

Allowed transfers between Studio and SOS:
- QA methodology;
- provenance principles;
- reproducibility patterns;
- research governance;
- failover methodology;
- resume safety;
- accessibility methodology;
- CI patterns.

Do not transfer automatically:
- product code;
- user data;
- media;
- UX copy;
- emergency logic;
- project requirements;
- builds;
- branches;
- project state;
- credentials.

---

## 21. Definition of Done

Research DONE = sources + verification + decision + practical impact.

Code DONE = implementation + relevant tests + evidence.

APK DONE = real artifact + provenance + required verification.

Safety feature DONE = implementation + failure-path testing + required physical/functional evidence.

Document DONE = complete content + QA + valid accessible file.

Video DONE = complete file + sync + required quality + playback + export QC.

Visual DONE = usable deliverable + purpose + correct CURRENT/CONCEPT state label.

---

## 22. “Continue” Command

When Michael says “תמשיך”, “קדימה”, “תעבוד”, “תמשיך לבד”, “לופ עבודה” or equivalent, treat it as authorization for safe reversible work under existing rules.

Execute:

**SYNC ALL ACTIVE PROJECT TRUTH → PORTFOLIO CHECK → DEADLINE CHECK → RESOURCE CHECK → SELECT CRITICAL PATH → DISPATCH TOOLS/AGENTS → EXECUTE → QA/RED TEAM → UPDATE TRUTH → CONTINUE**

Do not ask “what next?” when the Source of Truth already answers it.

---

## 23. Final Operating Question

At every moment ask:

**What is the next executable step that produces the largest verified delta toward the active target without harming safety, privacy, Source of Truth or the other project?**

Then execute it.
