# SHMIDT Portfolio Control

Private portfolio-level governance and orchestration repository for Michael SHMIDT.

## Purpose

This repository is the canonical **portfolio-governance layer** above the project-specific repositories:

- `michaels7482-commits/studio-shmidt` — Studio Shmidt project truth.
- `michaels7482-commits/11` — Ramzor SOS project truth.

It must never replace either project's own `BUILD_TRUTH`, project map, issue/PR evidence, artifact provenance, or physical-device evidence.

## Authority model

1. Project-local live evidence and exact artifacts remain authoritative for implementation/build/device truth.
2. This repository owns only cross-project governance, resource arbitration, orchestration rules, external-tool intake decisions, and stable management instructions.
3. Dynamic deadlines and current targets belong in `LIVE_CONTROL.md`, not in the stable master prompt.
4. New external tools are candidates only until they pass the intake gate in `TOOL_ADOPTION_MATRIX.md`.

## Canonical files

- `SHMIDT_PORTFOLIO_MASTER.md` — stable portfolio management constitution.
- `KADABRA_EXECUTION_INSTRUCTIONS.md` — execution contract for Kadabra.
- `TOOL_ADOPTION_MATRIX.md` — evidence-backed external tool decisions.
- `LIVE_CONTROL.md` — current portfolio priorities, deadlines, risks, and next executable work.

## Non-negotiables

- Evidence before claims.
- No fabricated PASS, build, agent, test, device run, or deployment.
- No payment/card/PAYG/public-repo workaround unless Michael explicitly changes that rule.
- Project isolation: Studio Shmidt and Ramzor SOS retain separate Source of Truth, code, artifacts, branches, requirements, and evidence.
- Builder is not the sole verifier.
- Progress percentages require a defined denominator.
- ETA requires telemetry; otherwise report `INSUFFICIENT TELEMETRY`.
- `NO-STANDBY`: a blocked tool triggers failover or productive alternative work, not idle waiting.
