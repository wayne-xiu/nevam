# NEVAM Quality Gates

Use this file as the minimum quality bar during execution.

## Core Rules

- No scope expansion before P0 is stable.
- No world-space CV or camera calibration in the MVP.
- No shortcut path that bypasses `run_loop()`.
- No fake `Brief` or `Verify` interactions.
- No claims of “AI-assisted” without the LLM wrapper actually wired into Assess/Decide.
- No divergence between live mode and replay mode contracts.

## Task Gates

### After Task 2

- at least one viable hero camera is selected
- Google tiles auth is confirmed or explicitly blocked
- a selected camera file exists

### After Task 3

- shared contracts exist
- invalid stages are rejected
- route-scoped incidents can omit `camera_id`

### After Task 5

- one LLM provider or mock provider works through the shared wrapper
- Assess and Decide prompts exist
- no stage transition depends on LLM free-form behavior

### After Task 6

- a real Cesium viewer boots
- tiles load successfully
- a hardcoded world-to-city flight works

### After Task 7

- GTFS produces real observations
- at least one dwell anomaly can be promoted
- route-scoped incidents work without camera linkage

### After Task 8

- image-space geometry is tested
- camera polling works on the selected hero camera
- obstruction logic uses detections plus polygons, not hand-set booleans

### After Task 9

- SSE event stream is live
- incidents and actions flow through the runner and API
- verify jobs are queueable

### After Task 10

- queue, stage strip, and query bar all react to live events
- frontend state is driven by contracts, not ad hoc payloads

### After Task 11

- clicking `Brief` visibly changes the scene
- scene intensification is real
- briefing overlay shows real incident context

### After Task 12

- replay trace format is documented
- replay mode can drive the same UI flow as live mode

### After Task 13

- the generalization stub runs through the same kernel runner
- it remains clearly P1 and does not destabilize P0

## Demo Gates

Before calling the demo ready:

- world-to-city opening works
- one priority incident can be selected
- `Brief` flies to the corridor and shows evidence
- incident summary is present
- one operator action can be generated
- immediate replay verify works
- timed verify is queued
- replay fallback works

## Stop Conditions

Stop and reassess if:

- Cesium boots but tiles do not load
- the selected camera does not give useful evidence
- the scene does not react to `Brief`
- replay mode cannot reproduce the same briefing flow
- the team starts adding stretch features before the demo loop is real
