# NEVAM Agent Instructions

## Mission

Build the NEVAM hackathon MVP without widening scope or breaking the approved design.

The project is:
- engine-first in architecture
- mobility-first in the live demo
- commander-cockpit in UI
- image-space in incident logic
- live-first with replay fallback

## Read First

Before changing code, read these files in order:

1. `docs/plans/2026-04-13-nevam-design.md`
2. `docs/plans/2026-04-13-nevam-implementation-plan.md`
3. `docs/plans/2026-04-13-quality-gates.md`
4. `docs/plans/2026-04-13-execution-log.md`

If starting a fresh session, also use:

- `docs/plans/2026-04-13-session-prompts.md`

## Non-Negotiable P0

Do not expand scope before these work:

- live GTFS ingest
- one working NYC camera feed
- one manually annotated camera geometry
- dwell anomaly detection
- bus lane obstruction detection
- impact-ranked incident queue
- visible loop stage strip
- basic briefing flow with evidence
- replay fallback on the same corridor

Stretch features are forbidden until P0 is stable.

## Architecture Guardrails

### Incident Logic

- Use image-space geometry only.
- Evaluate detections against manually annotated polygons in camera-frame coordinates.
- Do not attempt full camera calibration or world-space CV.

### Kernel Integrity

- Route all playbooks through the same `run_loop()` runner.
- Do not add shortcut API paths that bypass the runner.
- LLMs support Assess and Decide inside stages.
- Stage transitions remain deterministic code.

### UI Integrity

- The world-to-city opening is a real feature, not a pitch-only idea.
- `Brief` must visibly change the scene.
- The incident queue and stage strip stay visible and useful.

### Reliability

- Keep live mode and replay mode on the same contracts.
- If live sources are weak, degrade to replay, not improvisation.
- De-risk cameras and tiles auth before building around them.

## Tech Constraints

Current local toolchain:

- `python3`
- `node`
- `npm`

Not currently present:

- `uv`
- `pnpm`

Prefer the toolchain already assumed by the implementation plan.

## Quality Rules

- Write or keep the contract tests that protect schemas, geometry, and verify behavior.
- Do not accept fake buttons for `Brief` or `Verify`.
- Do not let frontend/backend payloads drift from the shared contracts.
- Keep `camera_id` optional for route-scoped incidents such as dwell anomalies.
- If a task reveals a design contradiction, stop and record it in the execution log before continuing.

## Stop-The-Line Conditions

Pause implementation and record a blocker if any of these happen:

- no viable NYC camera for the hero corridor
- Google tiles auth or Cesium bootstrap fails repeatedly
- live GTFS does not produce usable dwell signals
- replay trace model cannot reproduce the same UI flow
- a proposed shortcut would bypass the kernel runner

## Session Handoff

At the end of a working session, update `docs/plans/2026-04-13-execution-log.md` with:

- current task
- what was completed
- what was verified
- blockers or risks
- next recommended task
- commands another session should rerun first

Use flat, factual notes. Keep handoffs short and executable.
