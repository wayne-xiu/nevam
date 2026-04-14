# NEVAM Design

> Validated design distilled from `docs/plan-v3.md` for implementation handoff.

**Date:** 2026-04-13  
**Status:** Approved for implementation planning  
**Workspace note:** This directory is not currently a git repository, so design/plan files can be saved locally but not committed until git is initialized.

## Goal

Build a civilian spatial-intelligence cockpit that continuously senses live urban mobility data, prioritizes incidents, briefs a human commander, recommends actions, and verifies outcomes.

The product is engine-first, but the hackathon demo is mobility-first.

## Product Identity

- Engine-first architecture
- Mobility-only live demo
- Civic-intel tone with MAVEN feeling
- Commander cockpit persona
- Ambient-first monitoring model
- World-to-city opening

## Demo Spine

1. Open on a global photoreal 3D scene.
2. Show ambient selectable world layers to create a 360-degree sensing feel.
3. Elevate a priority urban mobility incident automatically.
4. Fly into NYC, defaulting to 14th Street.
5. Show a split cockpit with live scene, incident queue, stage strip, and action panel.
6. Select the top incident and brief it with projected CCTV.
7. Generate an operational artifact and queue verification.
8. Mention future generalization at the end rather than proving it live.

## Non-Negotiable P0

- Live GTFS ingest
- One working NYC camera feed
- One manually annotated camera geometry
- Dwell anomaly detection
- Bus lane obstruction detection
- Impact-ranked incident queue
- Visible loop stage strip
- Basic briefing flow with evidence
- Replay fallback on the same corridor

## Incident Classes

### P0

- `bus_lane_obstruction`
- `dwell_anomaly`

### Stretch

- `queue_growth_in_roi`

Queue growth is intentionally scoped to the active camera ROI. Do not attempt corridor-wide spillback modeling in the hackathon build.

## Sensor Strategy

### Decision-Grade

- MTA Bus Time GTFS-Realtime
- GTFS static route/stop geometry
- NYC DOT camera JPEG polling
- NYC 311 context
- Optional weather

### Context

- Manually annotated `bus_lane`, `stop_zone`, and optional `queue_zone` polygons
- Camera metadata
- Corridor and hotspot history

### Ambient

- OpenSky aircraft
- CelesTrak satellites
- Optional weather/radar overlays

Ambient layers are for atmosphere. Decision-grade layers drive triage.

## Geometry Model

Incident logic runs in image space, not world space.

- Detections are evaluated against polygons drawn directly in camera-frame coordinates.
- GTFS and corridor metadata provide context and prioritization.
- The 3D scene visualizes the incident but does not perform precise measurement.

Do not attempt full camera calibration or world-space CV in the MVP.

## Interaction Model

### Default UI

- Main Cesium globe/city scene
- Incident queue rail
- Loop stage strip
- Current incident summary and action panel
- Query bar as a secondary input path

### Action Model

Operational actions only:

- `Brief`
- `Mark Hotspot`
- `Draft Incident Report`
- `Queue Verify`
- `Escalate`

Mixed autonomy:

- auto: `Queue Verify`, `Refresh Evidence`, `Mark Hotspot Candidate`
- human review: `Brief`, `Draft Incident Report`, `Escalate`

### Verify Model

- Immediate replay-style check for demo payoff
- Timed recheck for real verification

## Priority Model

Default queue sorting is impact-first.

Priority score should combine:

- delay severity
- persistence
- number of affected vehicles/routes
- recurrence/hotspot history
- confidence as a modifier

Alternate commander sorts:

- region
- confidence

## Shared Contracts

The backend and frontend must share these canonical objects:

- `Observation`
- `Incident`
- `StageEvent`
- `ActionRecommendation`
- `EvidenceArtifact`
- `VerifyJob`

Minimum SSE event types:

- `run.started`
- `stage.updated`
- `incident.promoted`
- `action.generated`
- `verify.queued`
- `verify.completed`

## Tech Stack

- Frontend: Next.js + React + TypeScript
- 3D: CesiumJS
- Map substrate: Google Photorealistic 3D Tiles
- Backend: Python + FastAPI
- CV: YOLOv8n
- Eventing: SSE
- Validation: Pydantic
- LLM wrapper: Claude / OpenAI / Gemini interchangeable

## Main Risks

1. Camera projection and lane reasoning drift if image-space geometry is not kept explicit.
2. Frontend and backend drift if contracts are not defined first.
3. Day 2 scope explodes if stretch work starts before P0 is stable.
4. Live demo quality suffers if replay fallback is not ready early.

## Cut Order

1. Ambient layers by default
2. Fancy render modes
3. Weather integration
4. Queue growth as a polished incident class
5. Sophisticated CCTV projection polish

Do not cut:

- Globe-to-city opening
- Incident queue
- Stage strip
- GTFS sensing
- At least one camera evidence path
- Replay fallback

## Positioning

NEVAM is a civilian spatial-intelligence cockpit for the real world. It senses broadly, prioritizes intelligently, briefs clearly, and helps humans act.

Urban mobility is the first demonstration because it has dense public data and clear operational stakes. The architecture is intentionally broader, but that generalization belongs in the closing narrative, not the core live demo.
