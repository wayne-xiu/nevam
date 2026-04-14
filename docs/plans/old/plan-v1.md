NEVAM: Urban Mobility Mission Control

Hackathon Project Proposal v1

Team Name: [Your Team Name]  
Project Duration: 2-3 Days

## 1. Executive Summary

NEVAM is a civilian AI decision-support system for urban mobility operations. It fuses transit telemetry, street-level video, curb and traffic context, and public city data into a live operational picture of how streets are actually performing. Rather than showing disconnected feeds on a map, NEVAM detects incidents, diagnoses likely causes, estimates impact on transit and traffic, and recommends the next best action.

The project is inspired by modern AI operational workflows such as Sense -> Identify -> Assess -> Decide -> Act -> Verify, but applies that loop to public mobility systems: bus lanes, curb space, transit delay, congestion spillback, and recurring street friction. The result is a civilian "MAVEN for streets and transit": an urban mission control layer for agencies, operators, advocates, and city partners.

For the hackathon, the product ambition is intentionally large, but the MVP is disciplined. We will demonstrate the full decision lifecycle through one primary playbook and one secondary playbook, proving that NEVAM can turn raw urban signals into evidence-backed action in under 30 seconds.

## 2. Product Thesis

Cities already have dashboards, feeds, and complaints. What they often lack is operational intelligence: a fast, trusted explanation of what is happening, why it matters, and what to do next.

NEVAM is built around one core thesis:

> NEVAM is not a dashboard of urban data feeds. It is a decision-support system for street operations.

This distinction matters. A dashboard helps people observe. NEVAM helps them decide and act.

## 3. The NEVAM Decision Loop

| Decision Step | NEVAM Function |
| --- | --- |
| Sense | Ingest GTFS-Realtime, traffic camera or replay feeds, 311/open data, street geometry, curb/lane context |
| Identify | Detect and track buses, cars, trucks, curb occupation, queue growth, blocked lanes, and unusual dwell behavior |
| Assess | Correlate observed conditions with official state to determine incident type, severity, confidence, and likely cause |
| Decide | Recommend next actions by stakeholder: monitor, escalate, report, enforce, reroute, or investigate |
| Act | Generate incident cards, evidence packages, draft 311 reports, and operational briefs |
| Verify | Re-check later frames or updated state to determine whether the issue cleared or persisted |

This lifecycle is the core product story. Every feature in the MVP should map clearly to one of these six steps.

## 4. Core Use Cases and Playbooks

NEVAM should be presented as a modular platform with multiple operational playbooks. The hackathon MVP does not need to fully implement all of them, but it should show a credible path to each.

### P0: Bus Lane Obstruction

Detect when a bus is delayed or forced to dwell because a non-transit vehicle occupies a transit lane or stop zone. Correlate camera evidence with bus telemetry and generate an incident report with likely root cause.

Why it matters:
- Strongest fit for Hayden AI
- Visually legible in a live demo
- Easy to connect to real-world operational harm

### P1: Curb Misuse / Double Parking

Detect repeated curb occupation or illegal stopping in loading, bus, or no-stopping zones. Flag likely impact on lane throughput, deliveries, or transit reliability.

Why it matters:
- Extends the same perception stack beyond buses
- Broadens value beyond one niche enforcement scenario
- Shows how NEVAM can reason about curb operations, not just transit

### P1: Intersection Spillback / Queue Growth

Track queue length and slow clearing at a target intersection. Surface when congestion begins to spill into upstream blocks or interfere with transit movement.

Why it matters:
- Strong fit for "digital twin" and city operations framing
- Makes the system feel like traffic mission control, not only transit monitoring

### P2: Transit Dwell Anomaly / Service Mismatch

Identify unusual stationing or delay patterns by comparing GTFS-Realtime state with observed vehicle behavior. Highlight suspected service degradation and attach street evidence when available.

Why it matters:
- Strengthens the transit operations story
- Useful, but less visually immediate than a clear blockage

## 5. Product Scope: Platform Ambition vs Hackathon Proof

One reason hackathon projects collapse is that they confuse the full product story with what must be built live. NEVAM should not do that.

| Layer | Full Product Vision | Hackathon MVP |
| --- | --- | --- |
| Geography | Citywide mobility mission control | One target city or district |
| Inputs | Many live feeds and public datasets | One GTFS feed, one camera or replay source, limited supporting context |
| Playbooks | Transit, curb, congestion, incident operations | One fully polished playbook, one secondary playbook if time permits |
| Action Outputs | 311, operator alerts, enforcement briefs, hotspot analytics | Draft 311 / brief generation plus incident card |
| Interface | Full mission control with 2D/3D layers and timeline | High-clarity map plus video plus incident panel; 3D if time allows |

This lets the presentation stay ambitious while keeping the build grounded.

## 6. Operational Architecture

NEVAM should be described in operational layers rather than just frontend/backend/model names.

### 6.1 Sensing Layer

Inputs:
- GTFS-Realtime feed for transit vehicle positions and status
- Live traffic camera stream or pre-recorded replay for reliable demo playback
- Public 311 / open data feeds for incident context
- Street metadata such as route geometry, curb rules, or lane annotations

### 6.2 Perception Layer

The perception stack converts pixels and telemetry into structured signals.

Functions:
- Object detection for buses, cars, trucks, pedestrians
- Multi-object tracking over time
- Zone reasoning for bus lane, stop zone, curb space, or queue area
- Time-based event detection such as "bus stationary for N seconds" or "truck occupying restricted zone"

Suggested models:
- YOLOv11 or YOLOv8 for object detection
- SAM 2 / SAM 3.1 only if it materially improves demo clarity for segmentation overlays

Important design note:
- Detection and rules should produce the core incident signal
- The LLM should explain and package the result, not invent the incident

### 6.3 Intelligence Layer

This layer fuses evidence into operational meaning.

Functions:
- Match observed scene conditions with transit context
- Estimate likely cause and severity
- Score confidence
- Determine affected route, lane, or hotspot
- Rank incidents for operator attention

This is where NEVAM becomes more than a map.

### 6.4 Action Layer

Outputs:
- Incident summary card
- Natural-language situation report
- Draft 311 report
- Draft operational brief or partner email
- Verification status after re-checking

### 6.5 Mission Control Interface

Core UI:
- Primary map view with street, route, and incident overlays
- Embedded or picture-in-picture camera panel
- Live intelligence feed of detected incidents
- Evidence panel with screenshot, timestamps, confidence, and rationale
- Action panel with "Generate Brief" and "Draft 311 Report"

Optional polish:
- CesiumJS + Google Photorealistic 3D Tiles for presentation impact
- Replay timeline for before/after incident review

## 7. AI System Design

To feel like an AI-first system rather than a dashboard with an LLM bolted on, NEVAM should make the AI roles explicit.

### Scene Analyst

Consumes object tracks, lane/curb zones, and temporal context to determine whether a mobility rule or anomaly has been triggered.

Example output:
- `bus_lane_blockage_detected`
- `bus_dwell_delay`
- `queue_growth_warning`

### Mobility Analyst

Correlates scene-level events with GTFS and system context.

Example questions:
- Which route is affected?
- How long has the event persisted?
- Is this likely hurting reliability or throughput?

### Action Agent

Turns structured evidence into stakeholder-ready output.

Outputs:
- concise operator summary
- 311 draft
- evidence-backed email or briefing note

This can be implemented as a simple orchestrated pipeline rather than a complex autonomous agent swarm. The product can still be presented as agentic because each stage performs a different analytical role.

## 8. Why This Is Strong for the Judges

### Hayden AI

NEVAM is directly aligned with automated bus lane and curb enforcement, but extends the story beyond detection alone. It shows:
- where transit lanes are being blocked
- how those blockages affect actual bus movement
- how vision evidence can support prioritization and action
- how cities might reason about recurring hotspots, not just isolated violations

In short, Hayden sees the enforcement and operations value immediately.

### Echo Twin AI

NEVAM is a lightweight, operational digital twin for mobility systems. It fuses:
- the scheduled world
- the observed world
- the action layer

That is a much stronger story than "we made a map." It shows how a digital twin becomes useful when it helps operators interpret reality and decide what to do.

## 9. MVP Build Plan for 2-3 Days

### Day 1: Sensing and Incident Skeleton

Goals:
- Select target city, route, and one high-value intersection or corridor
- Ingest one GTFS-Realtime feed
- Stand up a simple mission control UI shell
- Prepare one reliable camera or replay source
- Define lane/curb zones and the first event rule set

Deliverable by end of day:
- map with bus positions
- camera/replay visible in UI
- first structured incident event produced from perception data

### Day 2: Intelligence and Action

Goals:
- Correlate detected incidents with GTFS vehicle context
- Build the incident feed and evidence panel
- Add LLM-generated summary and recommended action
- Generate draft 311 or operational brief output
- Polish the primary bus lane obstruction playbook end to end

Deliverable by end of day:
- click incident -> inspect evidence -> generate report flow in under 30 seconds

### Day 3: Secondary Playbook and Demo Polish

If a third day exists, use it only after the primary loop is stable.

Goals:
- Add one secondary playbook such as curb misuse or queue growth
- Add timeline / replay / verification state
- Add optional 3D layer if it improves pitch impact without risking reliability
- Tighten copy, visuals, and demo choreography

Deliverable by end of day:
- polished mission control demo with one core playbook and one expansion path

## 10. Demo Narrative

### Opening

"NEVAM is an urban mobility mission control system. It combines transit telemetry, street video, and public city data to detect what is happening on the street, explain why it matters, and recommend what to do next."

### Show the Operational Picture

"Here we see the live operational view: buses from GTFS-Realtime, camera coverage of a key intersection, and the NEVAM incident feed. The system is continuously watching for mobility disruptions such as bus lane blockages, curb misuse, and congestion growth."

### Trigger the Main Use Case

"NEVAM has flagged a high-priority incident. The bus appears delayed, and the street camera shows a delivery vehicle occupying the transit lane ahead of it. The system correlates the bus location, the vehicle track, and the lane geometry to classify this as a likely bus lane obstruction event."

### Show Why This Is AI, Not Just Visualization

"This is not just a map marker. NEVAM has assessed severity, identified the likely cause, and generated an action-ready incident summary with evidence."

### Show Action

"With one click, we can create a draft 311 report or an operational brief that includes timestamped evidence, the affected route, and the likely root cause."

### Close

"This is a civilian AI decision loop for streets and transit: sense, identify, assess, decide, act, and verify."

## 11. Design Principles

To keep the project elegant, every implementation choice should follow these rules:

- Build one decision loop, not a pile of features
- Use AI where it adds judgment, explanation, or prioritization
- Keep incident generation grounded in observable evidence
- Prefer reliable demo inputs over brittle live integrations
- Let the UI explain the system, not just decorate it
- Treat 3D as optional polish, not the foundation

## 12. Feasibility and Risk Management

### Technical Risk

Biggest risk:
- spending too much time on 3D visuals, agent orchestration, or model experimentation before the incident loop works

Mitigation:
- make the primary success metric the end-to-end incident workflow
- use replay video if live camera integration is unstable
- keep the CV signal simple and legible

### Demo Risk

Biggest risk:
- the system appears broad but the demo feels fragile or unclear

Mitigation:
- prove one incident class extremely well
- use one secondary playbook only if the primary loop is already polished
- script the demo around one clear operational win

### Cost

Expected hackathon cost is low:
- GTFS and public data: free
- replay video: free
- LLM summarization: minimal
- optional 3D tiles usage: controlled and low-volume

## 13. Final Positioning

NEVAM should be pitched as:

> A civilian AI mission control system for streets, transit, and curb operations.

Not just:
- a smart map
- a camera analytics demo
- a generic digital twin

Its differentiation is that it closes the loop from sensing to action. That is what makes it feel like a real urban MAVEN system rather than a collection of interesting components.
