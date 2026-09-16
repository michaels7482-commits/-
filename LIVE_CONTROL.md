# LIVE CONTROL — SHMIDT Portfolio

Updated: 2026-09-16 21:30 Asia/Jerusalem

This file is dynamic. It does not override project-local exact evidence.

---

## Portfolio allocation

### Priority 1 — Ramzor SOS
Resource allocation: **maximum available free execution capacity until P4 closes**.

Reason:
- emergency/safety project;
- P4 is the active bottleneck;
- downstream P5/P6 depend on the exact P4 artifact;
- Studio can remain safely checkpointed while SOS is on the critical path.

### Priority 2 — Studio Shmidt
State: preserve current project truth/checkpoint and continue only work that does not compete with SOS critical execution resources.

No Studio state/build/artifact is allowed to leak into SOS.

---

# Ramzor SOS — active control

## Current milestone

**P4 — exact verified release candidate + APK/AAB evidence**

Management target: **17.09.2026 02:00 Asia/Jerusalem**.

This is a target, not a fabricated ETA.

ETA status: **INSUFFICIENT TELEMETRY**.

Deadline risk: **RED**.

Why RED:
- exact T1 identity is locked;
- fresh exact T1 runtime preflight evidence is still missing;
- the currently available cloud execution paths are constrained by quota/runtime/first-deployment issues;
- P4 still requires integration, refreeze, canonical build and evidence after T1.

---

## Exact T1 identity

Branch:
`exec/t1-e5535c8fed8984402e19840c96571495946f0332`

Commit:
`e5535c8fed8984402e19840c96571495946f0332`

Tree:
`0403490192c27a1f6b2a5edd6d0573180b13cdc4`

Live GitHub branch lookup confirms the branch points exactly to this commit and tree.

Current commit signature state is `unsigned`; do not confuse Git commit signature with artifact provenance. P4 private-repository provenance is governed by the accepted project gates, exact SHA/tree, artifact hashes, reproducibility and no-rebuild verification.

---

## P4 measurable gate ledger

Denominator: **10 gates**.

1. **T1 exact identity locked** — VERIFIED.
2. **Fresh exact T1 `tools/preflight_all.py` PASS** — BLOCKED / NOT VERIFIED.
3. **PR16 safety lane source-level review prepared** — VERIFIED for source-level scope only.
4. **PR17 P4/provenance lane independently ready for promotion** — PARTLY_VERIFIED; implementation exists, fresh runtime preflight/integration evidence missing.
5. **Controlled PR16 + PR17 integration candidate** — NOT_STARTED.
6. **Fresh integrated preflight + independent Red Team** — NOT_STARTED.
7. **New immutable full-SHA RC freeze + ref/SHA/tree read-back** — NOT_STARTED.
8. **Canonical `ci/android_candidate_build.sh` produces APK + AAB** — NOT_STARTED.
9. **Cross-worktree reproducibility + permission surface + private-safe provenance + fresh no-rebuild verifier** — NOT_STARTED.
10. **Artifact hashes + evidence receipt accepted/retrievable** — NOT_STARTED.

Verified gate progress: **2 / 10 = 20%**.

This percentage is intentionally conservative. PARTLY_VERIFIED does not count as complete.

---

## PR lanes

### PR16
Head:
`ab6c76464d74b3024af1c7a5fbdfd19417c600c4`

State:
- open;
- draft;
- mergeable;
- isolated safety lane;
- source-level Red Team completed;
- no fresh runtime preflight attached.

Rule: do not merge/refreeze until fresh required preflight and safety review are satisfied.

### PR17
Head:
`2f7a047b142c5816e24742c2e6d44b2b6e021e7d`

State:
- open;
- draft;
- mergeable;
- P4 provenance/reproducibility hardening implemented;
- private-repository provenance path supported;
- no fresh runtime preflight attached;
- integration with PR16 still pending.

Rule: do not merge/refreeze until required runtime and integration evidence exists.

---

## Executor/resource status

### Railway
Project:
`sos-exact-rc-p4`

Current observed state:
- `sos-p4-repoless` latest deployment = SUCCESS, but runtime diagnostic shows no source bytes/source SHA, therefore **NOT T1 evidence**.
- `t1-direct-e553` exists with repository/build configuration but has no first deployment evidence.
- `t1-exact-e553-run` exists but has no deployment evidence.
- environment still has staged changes.

Classification: **INFRA/EXECUTOR BLOCK**, not product FAIL.

### GitHub Actions
Known hosted/self-hosted attempts with `runner_id=0`, empty steps/no logs are classified as infrastructure/unallocated/quota, not code failure.

Do not blind-retry without a decision-changing delta.

### Floot
Useful as a worker environment when free build actions are available. Current free build-action availability is constrained; do not wait idle for reset if another route exists.

### ChatGPT container
Observed:
- `git` available;
- `gh` CLI not installed;
- Docker not installed.

Therefore it cannot directly bootstrap ALA or inherit GitHub connector authentication as a normal local Git clone path without additional setup.

### Auto Learning Agents
Decision: ADOPT as isolated local worker/orchestration infrastructure, but **not on the immediate P4 critical path unless setup cost drops below the remaining execution benefit**.

### PaioClaw
Decision: BENCHMARK only on bounded free/no-card non-sensitive task. Not a P4 builder until proven.

### ByteLearn
Decision: learning/reference only. Not an executor.

---

## Immediate work order

1. Do not mutate the frozen/T1 branch while T1 evidence is missing.
2. Continue searching only for a real zero-cost executor path that can run exact e553 source and produce runtime preflight evidence.
3. In parallel, close non-executor-dependent review gaps for PR16/PR17 and integration planning so no time is lost after T1.
4. Once exact T1 PASS exists: create controlled integration candidate → fresh integrated preflight → independent Red Team.
5. Only after integrated PASS: freeze new immutable full-SHA RC.
6. Build only through canonical `ci/android_candidate_build.sh`.
7. Produce/verify APK+AAB, reproducibility, permission receipt, provenance, hashes and no-rebuild evidence.
8. P4 closes only when all required artifact/evidence gates are accepted.
9. Then P5 must consume the exact P4 APK, no rebuild.
10. Then P6 must consume the same APK and satisfy real physical Android + SIM/carrier acceptance.

---

## P5 target

Management target: **17.09.2026 18:00 Asia/Jerusalem**.

Blocked by P4 artifact identity.

ETA: **INSUFFICIENT TELEMETRY** until P4 artifact exists.

---

## P6 target

Management target: **18.09.2026 22:00 Asia/Jerusalem**.

Final contingency window: **19.09.2026 22:00 Asia/Jerusalem**.

P6 requires real physical-device/SIM evidence. Do not fake or infer this from emulator/controller/static evidence.

ETA: **INSUFFICIENT TELEMETRY** until exact P4/P5 artifact and physical execution path are ready.

---

# Studio Shmidt — portfolio checkpoint

Keep project-local authority in `michaels7482-commits/studio-shmidt`.

While SOS P4 is RED:
- continue only independent low-cost work that does not consume the SOS executor bottleneck;
- preserve current candidate/freeze truth;
- no cross-project code/artifact transfer;
- no speculative refreeze just to show progress.

---

# Reporting policy

Report to Michael only when one of these changes:
- a verified gate closes;
- a real artifact is produced;
- a PASS/FAIL is obtained;
- deadline risk materially changes;
- a new blocker requires his unavoidable action;
- a tool decision changes because evidence changed.

No repetitive status-only messages.
