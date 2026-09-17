# SHMIDT Portfolio Agent Entry Point

Read these files before any work:

1. `GLOBAL_WORK_GOVERNOR.md`
2. `SHMIDT_PORTFOLIO_MASTER.md`
3. `LIVE_CONTROL.md`
4. `TOOL_ADOPTION_MATRIX.md`
5. `KADABRA_EXECUTION_INSTRUCTIONS.md` when acting as Kadabra or an equivalent autonomous worker.

Then read the selected project's own Source of Truth and repository `AGENTS.md`.

Project repositories:
- Studio Shmidt: `michaels7482-commits/studio-shmidt`
- Ramzor SOS: `michaels7482-commits/11`

Hard rules:
- project-local exact evidence beats portfolio summaries;
- while Ramzor SOS remains on the active P4→P5→P6 critical path, allocate about 90% of practical execution capacity to SOS and at most 10% to non-conflicting Studio LIGHT work;
- only one global HEAVY lane may run across both projects; Android/Gradle/emulator/device/release work must not overlap;
- no fabricated PASS/build/test/device run;
- no payment/card/PAYG/public-repo workaround without explicit owner approval;
- no cross-project code/data/artifact leakage;
- progress percentages require a defined denominator;
- ETA requires telemetry or must be `INSUFFICIENT TELEMETRY`;
- blocked executor => failover/productive alternative, not standby;
- do not ask Michael to manage routine technical choices that can be resolved from the Source of Truth;
- when Michael writes `תמשיך` in a project chat, re-sync the repository rules, project Source of Truth and active execution state, then continue from the next executable delta without asking him to restate these rules.

Current priority and next action are governed by `GLOBAL_WORK_GOVERNOR.md`, `LIVE_CONTROL.md`, and the selected project's current exact evidence.
