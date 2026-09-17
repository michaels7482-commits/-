# SHMIDT Global Work Governor

Effective: 2026-09-17 (Asia/Jerusalem)

This is portfolio execution policy. Project-local exact evidence remains authoritative for product/build truth.

## Resource law

Until Ramzor SOS completes its active release path through P4 → P5 → P6, allocate approximately **90% of practical execution capacity to Ramzor SOS** and at most **10% to Studio Shmidt**.

Studio must stay checkpointed and may continue only LIGHT work that does not compete with the SOS critical path. No Studio Android/Gradle/emulator/device/release Heavy work while SOS is RED unless the SOS Source of Truth explicitly says the bottleneck is cleared.

## Four project lanes

The recurring control cadence is staggered in Asia/Jerusalem time:

- `:05` — SOS Critical Path
- `:20` — SOS Evidence / Red Team
- `:35` — Studio Light Lane
- `:50` — SOS Release Queue

These are control/watch cycles, not proof that work executed. GitHub evidence remains required for claims.

## Global execution classes

- **LIGHT** — research, static review, docs/evidence reconciliation, issue/PR inspection, small contract checks.
- **MEDIUM** — bounded core/browser/lint work that does not monopolize the shared machine.
- **HEAVY** — Android/Gradle build, emulator, APK reproducibility, physical-device/S22, release artifact production.

Only **one HEAVY execution may be active globally across Studio + SOS**. If a worker cannot prove the shared Heavy lane is free, it must not start Heavy work; it should switch to useful LIGHT/MEDIUM work.

## Queue / no-standby law

SYNC → CLASSIFY → SELECT CRITICAL DELTA → EXECUTE → VERIFY → RECORD → NEXT.

Blocked executor/provider/quota/runner is not permission to idle. Classify the blocker, avoid blind retries, and move to the next safe task that advances the same project. No provider-shopping loops and no activity generated merely to look busy.

## GitHub timing rule

Do not rely on GitHub `schedule` as a precise clock for critical execution. Scheduled Actions may be delayed or dropped under load. Prefer event/manual dispatch plus exact evidence. If repository-level concurrency is used, development checks may cancel obsolete work; release/evidence work must queue rather than lose an in-progress canonical run.

## Cross-project isolation

Allowed transfer: generic engineering methodology only (exact-SHA evidence, reproducibility, CI/failover patterns, Android platform hardening, accessibility/testing methods).

Forbidden transfer: product code, runtime truth, user data, emergency policy, copy, private contacts, artifacts, freezes, PASS state or Source of Truth.

## Truth / safety boundaries

- private repositories stay private;
- no payment/card/PAYG/paid-credit workaround;
- no fabricated PASS;
- exact-SHA + same-artifact + gate-appropriate evidence before promotion;
- physical/device claims require physical/device evidence;
- project-local Source of Truth outranks this portfolio policy on product facts.

## Human interface

Michael should be able to write only `תמשיך` in the Studio or SOS project chat. The worker must then read the repository `AGENTS.md`, this policy (directly or through the project-local mirror), current Source of Truth and active PR/Issue state, and continue without asking Michael to re-manage routine technical choices.
