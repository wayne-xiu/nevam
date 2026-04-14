# NEVAM Session Prompts

Use these prompts to start fresh sessions quickly without re-explaining the project.

## 1. Main Execution Prompt

```text
Use the superpowers:executing-plans skill.

This repo already completed brainstorming and design review. Do not restart design unless you discover a true blocker.

Read these files in order:
1. AGENTS.md
2. docs/plans/2026-04-13-nevam-design.md
3. docs/plans/2026-04-13-nevam-implementation-plan.md
4. docs/plans/2026-04-13-quality-gates.md
5. docs/plans/2026-04-13-execution-log.md

Then start executing docs/plans/2026-04-13-nevam-implementation-plan.md from the next incomplete task.

Rules:
- keep scope inside P0 until P0 is stable
- keep incident logic in image space
- do not bypass the run_loop() runner
- treat replay fallback as part of P0
- update docs/plans/2026-04-13-execution-log.md after each completed task
- verify each task before claiming it complete
```

## 2. Backend-Focused Prompt

```text
Use the superpowers:executing-plans skill.

Read AGENTS.md plus:
- docs/plans/2026-04-13-nevam-design.md
- docs/plans/2026-04-13-nevam-implementation-plan.md
- docs/plans/2026-04-13-execution-log.md

Focus on backend-owned work only:
- shared contracts
- kernel runner
- LLM wrapper
- GTFS ingest
- camera polling
- image-space geometry
- SSE/events
- verify queue
- replay fallback
- minimal generalization stub only after P0 is stable

Do not change frontend architecture unless backend/frontend contracts force it.
Update the execution log at the end with exact files changed and commands run.
```

## 3. Frontend-Focused Prompt

```text
Use the superpowers:executing-plans skill.

Read AGENTS.md plus:
- docs/plans/2026-04-13-nevam-design.md
- docs/plans/2026-04-13-nevam-implementation-plan.md
- docs/plans/2026-04-13-quality-gates.md
- docs/plans/2026-04-13-execution-log.md

Focus on frontend-owned work only:
- cockpit shell
- Cesium viewer bootstrap
- world-to-city flight
- incident queue
- stage strip
- query bar
- briefing flow
- scene intensification
- briefing overlay
- SSE integration

Do not invent new contracts. Follow the backend schema shape and update the execution log with exact verification steps.
```

## 4. Review Prompt

```text
Review the current NEVAM implementation against:
- AGENTS.md
- docs/plans/2026-04-13-nevam-design.md
- docs/plans/2026-04-13-nevam-implementation-plan.md
- docs/plans/2026-04-13-quality-gates.md
- docs/plans/2026-04-13-execution-log.md

Use a code-review mindset.
Find:
- scope drift
- broken contracts
- fake or unimplemented hero interactions
- missing verification
- places where live/replay modes diverge
- anything that violates image-space geometry or runner integrity

List findings first, ordered by severity, with file references.
```

## 5. Handoff Template

Paste this at the end of any working session:

```text
Status
- Current task:
- Completed:
- Verified:
- Blockers:
- Files changed:
- Commands to rerun first:
- Next recommended task:
```
