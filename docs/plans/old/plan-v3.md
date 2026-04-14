NEVAM: A Civilian Spatial-Intelligence Decision Loop

Hackathon Project Proposal v3

Team Size: 2  
Project Duration: 2 Days  
Target City: New York City  
Default Hero Corridor: 14th Street

## 1. Executive Summary

NEVAM is a civilian spatial-intelligence and decision-loop engine with a command-center interface. It ingests many live public signals, identifies what matters now, explains why it matters, recommends the next action, and verifies whether the situation changed. The product is engine-first: the core value is the loop, not any single domain. For the hackathon MVP, that engine is demonstrated on urban mobility operations in New York City.

The demo is intentionally built around a WorldView-style sensory field and a MAVEN-style decision cadence, but with a civic-intel framing. NEVAM opens at globe scale, shows a live, layered world, then flies into a priority urban incident in NYC. There, the system fuses GTFS transit telemetry, live street camera evidence, and city context into a prioritized operational brief for a human commander. The commander can inspect, sort, brief, verify, and act.

The product claim is simple:

> NEVAM is not just a map, a camera dashboard, or a transit tool.  
> It is an AI-assisted decision loop for the physical world.

## 2. Product Thesis

WorldView proves that the physical world can be rendered as a live, queryable sensory field. NEVAM adds the missing layer: operational intelligence.

The thesis is:

> Seeing everything is not enough. The system must decide what matters, explain why, and help close the loop.

That leads to four design commitments:

1. The product is engine-first. The decision loop is the core asset.
2. The demo is mobility-first. Urban operations is the clearest live proof.
3. The experience is commander-first. The user sits in a cockpit, not a dashboard.
4. The tone is civic-intel. Strong command aesthetics, civilian mission.

## 3. Final Design Decisions

These choices are locked for v3.

- Product framing: engine-first
- Live demo domain: urban mobility only
- Generalization proof: architecture and closing narrative, not a second live playbook
- User persona: commander in a civic-intel cockpit
- Monitoring model: ambient-first, continuously scanning
- Default UI: split cockpit
- Opening sequence: world to city
- Hero corridor: 14th Street by default, with free navigation elsewhere
- Primary incident class: bus lane obstruction
- Additional live classes: dwell anomaly, with queue spillback limited to camera-ROI queue growth as a stretch
- Default ranking: impact-first
- Commander sorting: priority default, with region and confidence as alternates
- Action model: operational actions, mixed autonomy
- Verification model: immediate replay check plus timed recheck
- Spatial stack: Google Photorealistic 3D Tiles + CesiumJS
- Street evidence mode: projected CCTV in 3D
- Sensing strategy: ops-first with selectable ambient layers
- Liveness strategy: live-first with replay fallback

## 4. The NEVAM Incident Chain

NEVAM should not borrow military "kill chain" language directly. The civilian equivalent is an incident chain:

1. Detect
2. Correlate
3. Prioritize
4. Brief
5. Act
6. Verify

That incident chain is how the commander experiences the system. Under the hood, it maps to the formal loop:

Sense -> Identify -> Assess -> Decide -> Act -> Verify

Each stage should be visible in the interface. The loop is not just architecture; it is a product feature.

## 5. Demo Spine

The demo should feel like a system that is already watching the world before the human touches it.

### Opening: World to City

The experience opens on a global 3D view using Google Photorealistic 3D Tiles. A few ambient layers are visible or available as toggles: flights, satellites, weather, and broad mobility context. The point is not to analyze those sources deeply. The point is to create the sensation that NEVAM has a 360-degree sensory field.

An AI triage system is already running. It elevates a priority mobility incident and flies into New York City, defaulting to 14th Street.

### City Cockpit

Once inside NYC, the commander sees a split cockpit:

- a live spatial scene anchored in the 3D city
- an incident-first command rail
- a visible loop stage strip
- a priority queue sortable by impact, region, or confidence
- an action panel with operator-grade choices

The hero incident is a bus lane obstruction. NEVAM fuses GTFS delay signals, live camera observations, and city context to brief the commander on the likely root cause and recommend action.

### Evidence Moment

When the commander selects `Brief`, the evidence theater intensifies:

- the camera feed is projected into the 3D scene
- the bus, blocking vehicle, and lane zone are highlighted
- the agent narrates the operational assessment
- the commander sees not just where the problem is, but why it matters

### Action and Verify

The commander can:

- generate an incident brief
- mark a hotspot candidate
- queue verification
- draft an incident report
- escalate for review

Low-risk actions can be automated. High-stakes actions remain human-gated. The loop closes with both:

- an immediate replay-style verification view for demo payoff
- a scheduled timed recheck for real operational logic

## 6. Primary Use Cases

### P0: Bus Lane Obstruction

Detect when a bus is delayed because a non-transit vehicle occupies the bus lane or stop zone. This is the hero incident.

Why it matters:
- strongest Hayden relevance
- visually legible
- easy to connect to delay and operational harm

### P1: Dwell Anomaly

Detect when a bus is stationary beyond an expected threshold without clear forward movement.

Why it matters:
- provides live triage breadth
- gives the system a second operational behavior beyond obstruction
- works even when the camera view is ambiguous

### P1: Queue Spillback

Detect queue growth inside the hero camera ROI when vehicles fail to clear cleanly and begin to stack back toward the intersection. This is a stretch-class incident, not part of the non-negotiable vertical slice.

Why it matters:
- makes the system feel like real mission control
- broadens the story beyond one vehicle
- fits Echo Twin and digital-twin framing

## 7. Sensor Strategy

The sensing model should feel expansive without becoming noisy. Not every layer should drive the AI equally.

### Decision-Grade Live Sensors

These are the feeds that should actually influence triage and incident scoring.

- MTA Bus Time GTFS-Realtime
- GTFS static route and stop geometry
- NYC DOT camera frames
- NYC 311 context
- weather context, if useful and cheap

Optional if integration is fast:
- 511NY incidents / traffic context

### Context Layers

These improve reasoning and explainability.

- manually defined lane and stop-zone polygons for the hero corridor
- route geometry
- camera metadata
- corridor or hotspot history

### Geometry Model

For the MVP, all incident logic should run in camera image space, not true world space.

- each hero camera gets manually annotated polygons for `bus_lane`, `stop_zone`, and optional `queue_zone`
- YOLO detections are evaluated against those polygons in frame coordinates
- rules fire from image-space occupancy and persistence, plus GTFS context
- the 3D scene is a presentation layer that visualizes the camera, detections, and incident location

Important constraint:

> Do not attempt full camera calibration or real-world 3D measurement in the hackathon build.

That work is not required to prove the product. The commander needs defensible evidence, not perfect photogrammetry.

### Ambient Layers

These create the WorldView-like commander feeling, but they should be secondary by default.

- OpenSky aircraft
- CelesTrak satellites
- optional weather or radar overlays

Important rule:

> Ambient layers create atmosphere. Decision-grade layers create intelligence.

## 8. UI and Interaction Model

The UI should feel like a cockpit, not a dashboard.

### Default Layout: Split Cockpit

Recommended structure:

- Main scene: Cesium globe/city scene, always alive
- Left rail: prioritized incident queue
- Top strip: visible Sense -> Identify -> Assess -> Decide -> Act -> Verify stages
- Right or lower panel: current incident summary, actions, and verification state
- Global query bar: available, but secondary to ambient monitoring

The UI must communicate that NEVAM is already working before the commander interacts with it.

### Incident Queue

The queue is the heart of the commander experience.

Default sort:
- priority / impact

Alternate sorts:
- region
- confidence

Each queue item should show:
- incident type
- corridor or region
- confidence
- impact estimate
- status

### Evidence Theater

The scene should have two intensities:

1. Ambient cockpit view
2. Focused briefing view

On `Brief`, the system should:

- fly the camera to the target corridor
- intensify overlays
- project live CCTV into the scene
- render detections and lane zones
- narrate the assessment

This is the WorldView homage, but tied to a real operational decision.

### Action Panel

Operational actions only:

- `Brief`
- `Mark Hotspot`
- `Draft Incident Report`
- `Queue Verify`
- `Escalate`

Mixed autonomy:
- auto: `Queue Verify`, `Refresh Evidence`, `Mark Hotspot Candidate`
- human review: `Brief`, `Draft Incident Report`, `Escalate`

## 9. Decision Logic

NEVAM should feel agentic, but the core logic should remain grounded and inspectable.

### Stage Model

The engine walks each run through:

1. Sense
2. Identify
3. Assess
4. Decide
5. Act
6. Verify

State transitions should be deterministic code. LLMs should support summarization, ranking, and explanation inside stages, not control the stage machine.

### Ranking Model

Priority should be impact-first.

The score should combine:

- delay severity
- duration / persistence
- number of affected routes or vehicles
- recurrence / hotspot history
- confidence as a modifier

Confidence matters, but it should not dominate ranking. NEVAM is supposed to elevate what is operationally important, not just what is easiest to classify.

## 10. Architecture

The architecture remains engine-first, but the live demo path is mobility-only.

| Layer | Role | v3 Decision |
| --- | --- | --- |
| Layer 1: Sensing | Ingest live and replayable public signals | GTFS-RT, GTFS static, NYC DOT cameras, NYC 311, optional weather/511NY, selectable ambient layers |
| Layer 2: Perception and Playbook Logic | Turn observations into mobility incidents | YOLO detections, lane/zone logic, bus-lane obstruction, dwell anomaly, queue spillback rules |
| Layer 3: Decision Loop Kernel | Run the engine with typed stage outputs | Domain-agnostic `Sense -> Identify -> Assess -> Decide -> Act -> Verify` runner |
| Layer 4: Interface | Render the commander cockpit and evidence flow | Split cockpit, incident queue, stage strip, action panel, projected CCTV briefing theater |
| Cross-cutting | Reliability and demo safety | Live-first operation with replay fallback on the same contracts |

### Layer 1: Sensing

Adapters ingest live and replayable public data.

### Layer 2: Perception and Playbook Logic

Mobility-specific schemas, rules, and action templates live here.

### Layer 3: Decision Loop Kernel

The kernel is domain-agnostic. It knows how to run the loop, validate typed state, and emit stage events. It does not know what a bus is.

### Layer 4: Interface

The split cockpit renders live state, triage, evidence, actions, and verification.

### Generalization

The architecture should preserve the idea of future playbooks, but v3 should not spend live demo time proving them. That proof belongs in:

- the architecture diagram
- the closing narrative
- the roadmap / future work section

## 11. Shared Contracts

Parallel implementation will fail unless the backend and frontend share a small set of canonical objects. These are the minimum required contracts for v3.

| Contract | Purpose | Required Fields |
| --- | --- | --- |
| `Observation` | Raw sensed fact emitted by a sensor poll | `source`, `timestamp`, `camera_id?`, `route_id?`, `subject_id?`, `geo?`, `payload` |
| `Incident` | Normalized incident candidate shown in the queue | `incident_id`, `type`, `corridor`, `camera_id`, `confidence`, `impact_score`, `status`, `summary`, `evidence_refs` |
| `StageEvent` | One SSE event representing stage progress | `run_id`, `stage`, `state`, `timestamp`, `incident_id?`, `summary?`, `payload_ref?` |
| `ActionRecommendation` | Action shown in the command panel | `action_id`, `label`, `autonomy`, `rationale`, `required_review` |
| `EvidenceArtifact` | Screenshot, camera frame, detection overlay, or replay snippet | `artifact_id`, `type`, `camera_id`, `timestamp`, `uri_or_blob_ref`, `annotations` |
| `VerifyJob` | Queued follow-up check for a selected incident | `incident_id`, `camera_id`, `scheduled_at`, `replay_window_sec`, `resolution_rule` |

### SSE Event Model

The frontend should subscribe to one event stream and derive all live UI state from it.

Minimum event types:

- `run.started`
- `stage.updated`
- `incident.promoted`
- `action.generated`
- `verify.queued`
- `verify.completed`

### Incident Status Model

The MVP should keep the incident lifecycle simple:

- `new`
- `briefed`
- `queued_for_verify`
- `resolved`
- `dismissed`

## 12. Recommended Technical Stack

| Concern | Choice | Why |
| --- | --- | --- |
| Frontend | Next.js + React + TypeScript | Fast UI iteration and clean component model for the cockpit |
| Spatial renderer | CesiumJS | Best fit for globe-to-city motion and 3D tiles rendering |
| Map substrate | Google Photorealistic 3D Tiles | Closest match to the WorldView visual effect |
| Backend | Python + FastAPI | Natural fit for CV, GTFS parsing, typed APIs, and rapid integration |
| CV | YOLOv8n or equivalent lightweight detector | Fast enough for single-camera live inference in a hackathon MVP |
| Eventing | SSE | Simpler and more reliable than WebSockets for one-way live state streaming |
| Validation | Pydantic | Strong typed contracts between sensors, stages, and UI |
| LLM layer | Provider-agnostic wrapper for Claude, OpenAI, and Gemini | Lets you swap providers for cost, latency, or rate-limit reasons |
| Replay safety | Sensor replay wrappers | Keeps the live and fallback demos on the same architecture |

- Frontend: Next.js + React + TypeScript
- Spatial renderer: CesiumJS
- Map substrate: Google Photorealistic 3D Tiles
- Backend: Python + FastAPI
- CV: YOLOv8n or equivalent lightweight detector
- Event stream: SSE
- State validation: Pydantic
- LLM layer: provider-agnostic wrapper for Claude, OpenAI, and Gemini

Two critical implementation principles:

1. The kernel runner is the orchestrator. No external workflow engine needed.
2. Every sensor should support replay mode behind the same contract.

## 13. Non-Negotiable P0

This is the minimum vertical slice that must work before any stretch work is justified.

- live GTFS ingest
- one working NYC camera feed
- one manually annotated camera geometry
- dwell anomaly detection
- bus lane obstruction detection
- impact-ranked incident queue
- visible loop stage strip
- basic briefing flow with evidence
- replay fallback on the same corridor

If any feature does not directly strengthen this slice, it is not P0.

Stretch only after P0 is stable:

- queue spillback / queue growth in camera ROI
- weather integration
- 511NY enrichment
- selectable ambient air/space layers
- advanced render modes
- richer 3D projection polish

## 14. MVP Build Plan for 2 People, 2 Days

This plan assumes ruthless prioritization.

### Day 1

Shared goals:
- establish repo skeleton
- lock schema contracts
- stand up backend and event stream
- ingest GTFS live
- confirm at least one usable NYC camera
- build the incident queue and loop stage strip

Backend owner:
- kernel runner
- typed stage outputs
- GTFS sensor
- first dwell anomaly rule

Frontend owner:
- split cockpit shell
- incident queue
- stage strip
- basic Cesium globe/city scene

End-of-day target:
- live GTFS-based incident queue visible in the cockpit
- world-to-city camera flight works at a basic level

### Day 2

Shared goals:
- integrate live camera polling
- add YOLO detections and lane logic
- wire bus lane obstruction rule
- project CCTV in 3D
- implement action panel
- implement replay fallback
- rehearse demo

End-of-day target:
- the commander sees live prioritized incidents
- can select a top incident
- can enter a briefing view with projected CCTV
- can generate an incident brief
- can trigger immediate replay verify and queued timed recheck

### Day 2 Stretch Only

Only tackle these if P0 is already stable:

- queue growth / spillback inside camera ROI
- weather or 511NY context enrichment
- ambient OpenSky or satellite overlays
- fancier render modes and theater polish

## 15. Reliability and Fallback

The system should be live-first, not live-only.

### Primary Mode

- live GTFS
- live NYC camera polling
- live triage
- live LLM summarization

### Fallback Mode

- replay trace captured from the same corridor and incident window earlier that day
- same frontend
- same loop
- same actions

The fallback should be one flag or one environment switch away.

This is not cheating. It is demo reliability engineering.

### Verify Contract

To avoid a fake Verify button, the MVP Verify stage should be explicitly scoped:

- buffer the last `30-60` seconds of JPEG frames per active hero camera
- persist the evidence frame and annotations captured during Assess
- when the commander selects `Queue Verify`, create a `VerifyJob` with a scheduled re-poll time
- when Verify runs, compare current bus movement and blocking-object presence against the original incident evidence
- mark the incident `resolved` only if the obstruction is no longer present or the bus is clearly moving again

The immediate replay check is presentation. The timed recheck is the real verification mechanic.

## 16. What To Cut If Time Gets Tight

Cut in this order:

1. satellites and aircraft as default-visible layers
2. fancy render modes
3. weather integration
4. queue spillback as a fully polished class
5. projected CCTV sophistication, if needed

Do not cut:

- globe-to-city cinematic opening
- incident queue
- loop stage strip
- live GTFS sensing
- at least one working camera evidence path
- replay fallback

## 17. Why This Is Strong for the Judges

### Hayden AI

NEVAM demonstrates the real operational context around bus lane enforcement. It does not just detect a violation. It shows how an obstruction affects bus movement, becomes a prioritized incident, and enters an action loop.

### Echo Twin AI

NEVAM behaves like a lightweight operational twin of mobility systems, but with explicit decision support. It fuses observed state, scheduled state, and action state into one operational surface.

### General Hackathon Appeal

The project has:

- a big visual hook
- many live data feeds
- clear AI reasoning
- a commander narrative
- a believable MVP path

## 18. Closing Positioning

The final pitch should land on this:

> NEVAM is a civilian spatial-intelligence cockpit for the real world.  
> It senses broadly, prioritizes intelligently, briefs clearly, and helps humans act.

Urban mobility is the first live demonstration because it offers dense public data and urgent operational problems. But the architecture is built so the same loop could later support executive operations, logistics, infrastructure, or personal monitoring workflows.

That generalization should be mentioned at the end as the implication of the architecture, not as the main thing the live demo tries to prove.
