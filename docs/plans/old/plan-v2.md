NEVAM: A Civilian Decision-Loop Engine, Demonstrated on Urban Mobility

Hackathon Project Proposal v2

Team Size: 2
Project Duration: 2 Days
Target City: New York City
Target Corridor: 14th St or 34th St (Select Bus Service, dedicated bus lanes, NYC DOT camera coverage)

## 1. Executive Summary

NEVAM is a civilian Sense → Identify → Assess → Decide → Act → Verify decision-loop engine, demonstrated on an urban mobility playbook. The engine is the product; the mobility scenario is the first instance.

The pitch is deliberately larger than v1. v1 framed NEVAM as "a civilian MAVEN for streets and transit." That framing was accurate but too narrow: the same loop that detects a bus lane obstruction can, with a different sensor pack and rule set, triage overnight anomalies in a portfolio, flag unusual logins on your personal accounts, or surface supply-chain risks in a business. v2 makes that generality explicit in the architecture (a domain-agnostic kernel with pluggable playbooks) and demonstrable on stage (a second playbook flip during the demo).

The visual target borrows from Bilawal Sidhu's WorldView "spy satellite simulator": photorealistic 3D Tiles, live sensor fusion, CCTV-on-building projection, render-mode toggles, click-to-track anything. WorldView's magic is an omniscient *eye*. NEVAM differentiates from WorldView by adding an analyst *brain* and a commander's *hand* — the decision loop that tells you what matters right now, explains why, and closes the action.

The hackathon MVP is disciplined: one primary playbook (mobility, end-to-end), one secondary playbook stub (overnight watch, skeleton only), one live corridor, live sensing where it is cheap and reliable, scripted rendering where reliability dominates. The hero moment is a real GTFS-Realtime anomaly picked live at demo time, assessed against a live NYC DOT camera, and resolved by a live-but-scriptable agent run that visibly walks through every stage of the loop.

## 2. Product Thesis

> NEVAM is not a dashboard. It is a decision-loop engine with a spatial UI.

Cities, businesses, and individuals already have dashboards. What they lack is a system that (a) watches many streams continuously, (b) explains what matters right now, (c) recommends the next action, and (d) verifies whether the action worked. Every piece of NEVAM must route through that loop. Features that do not contribute to a stage of the loop get cut.

Three commitments follow from this thesis:

1. **The loop is domain-agnostic.** A sensor is a sensor, whether it is a GTFS feed, a traffic camera, a stock ticker, or a calendar. The kernel must never know what a "bus" is. Domain knowledge lives in swappable playbooks.

2. **Live where cheap, scripted where fragile.** The *sense* and *assess* stages are live. The *evidence theater* (the photorealistic bloom that makes the demo feel like WorldView) is scripted to one corridor for reliability. Honest about both.

3. **The UI embodies the loop.** Users do not interpret the loop; they watch the system move through it. Every stage has a visible presence on screen. This is what makes the reframe legible to a judge in 60 seconds.

## 3. What Changed From v1

| Dimension | v1 | v2 |
| --- | --- | --- |
| Framing | "Civilian MAVEN for streets" | Generic decision-loop engine, mobility as first instance |
| Default view | Map with incidents overlaid | Sparse agent frame; photoreal scene blooms on demand |
| Sensing | GTFS + one camera, both scriptable | GTFS + one camera **live**; evidence theater scripted |
| Scope of loop | Implicit in UI layout | Explicit visible stages in the UI |
| Second domain | Not modeled | Overnight Watch playbook stub proves the generalization |
| Computer vision | SAM 3.1 + YOLO | **YOLOv8n only** — SAM cut, budget invested elsewhere |
| Orchestration | n8n | **Cut** — the kernel's runner is the orchestrator |
| 3D | CesiumJS as default canvas | CesiumJS + Google Photorealistic 3D Tiles **inside evidence theater only** |
| Query | Not modeled | **Bloomberg-style command bar**, always available |
| Build assumption | Unspecified team size | 2 people, 2 days, realistic cuts |

## 4. The NEVAM Decision Loop

The loop is six stages. Every run — whether triggered by a scheduled poll, a human query, or a sensor anomaly — walks through them in order. Stages are deterministic Python state transitions. LLM calls happen *inside* stages for summarization and ranking, never for transitions.

| Stage | Function | Example (mobility) | Example (overnight watch) |
| --- | --- | --- | --- |
| **Sense** | Collect raw observations from sensors | "Bus 14 is stationary at Mission & 5th" | "Portfolio dropped 4.2% overnight" |
| **Identify** | Turn raw observations into named entities with schemas | `TransitVehicle(id=14, route=M14A, state=stationary, dwell=6min)` | `PortfolioDelta(symbol=AAPL, change=-4.2%, window=overnight)` |
| **Assess** | Correlate entities against rules and context, produce structured findings with confidence | `IncidentCandidate(type=bus_lane_obstruction, confidence=0.72, evidence=[cam_frame_42, gtfs_trace_14])` | `AnomalyCandidate(type=single_name_drawdown, confidence=0.84, evidence=[news_article_9])` |
| **Decide** | Rank action options against the findings | `[draft_311, draft_operator_brief, snooze, escalate]` ranked by fit | `[brief_me, research_further, rebalance_alert, dismiss]` ranked by fit |
| **Act** | Execute the chosen action (or prepare it for human one-click execution) | Generates a draft 311 report with timestamped evidence | Generates a morning brief document |
| **Verify** | Re-run the loop on the same target after a delay; compare state | Re-polls the camera 20 min later; updates incident status | Re-polls the portfolio mid-morning; updates anomaly status |

Two architectural properties fall out of this:

- **Stages are typed I/O contracts, not prompts.** The kernel enforces Pydantic schemas at every boundary. An LLM can produce mediocre prose inside a stage but cannot break the flow.
- **Every run is traceable.** A completed run is a structured artifact (sensor observations → identified entities → assessment → decision → action → verification outcome) that can be replayed, audited, or shown as evidence.

## 5. Architecture

NEVAM is structured in four horizontal layers plus a pluggable playbook slot.

```
┌──────────────────────────────────────────────────────────────┐
│  LAYER 4 — INTERFACE                                         │
│  Agent Frame (sparse, typographic, always on)                │
│  + Query Bar (Bloomberg-style command line, always on)       │
│  + Evidence Theater (blooms on "Brief me")                   │
│  + Playbook Switcher (top-right)                             │
└──────────────────────────────────────────────────────────────┘
                              ▲
                              │ renders state of
                              │
┌──────────────────────────────────────────────────────────────┐
│  LAYER 3 — DECISION LOOP KERNEL (domain-agnostic)            │
│                                                              │
│   Sense → Identify → Assess → Decide → Act → Verify          │
│     ▲                                                │       │
│     └─────────────────── feedback ───────────────────┘       │
│                                                              │
│  Python state machine. Typed I/O contracts. LLM calls live   │
│  inside stages. Stage transitions are deterministic.         │
└──────────────────────────────────────────────────────────────┘
                              ▲
                              │ plugs into
                              │
┌──────────────────────────────────────────────────────────────┐
│  LAYER 2 — PLAYBOOKS (domain knowledge, swappable)           │
│                                                              │
│  ┌──────────────────────┐   ┌──────────────────────────┐    │
│  │ Mobility Playbook    │   │ Overnight Watch Playbook │    │
│  │ (primary, full)      │   │ (stub, architecturally   │    │
│  │                      │   │  real but scoped small)  │    │
│  │ rules, incident      │   │                          │    │
│  │ schemas, actions     │   │ rules, anomaly schemas   │    │
│  └──────────────────────┘   └──────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
                              ▲
                              │ consumes from
                              │
┌──────────────────────────────────────────────────────────────┐
│  LAYER 1 — SENSING                                           │
│                                                              │
│  Mobility sensor pack (all live):                            │
│   • GTFS-RT (MTA Bus Time) — ~30s updates                    │
│   • NYC DOT camera — 2-5 Hz JPEG poll + YOLOv8n              │
│   • NYC 311 open data — ambient context                      │
│   • Photorealistic 3D Tiles — on-demand, evidence theater    │
│                                                              │
│  Overnight Watch sensor pack (synthetic):                    │
│   • Mock portfolio stream                                    │
│   • Mock news/headlines stream                               │
│   • Mock calendar stream                                     │
└──────────────────────────────────────────────────────────────┘
```

### Key architectural commitments

1. **The kernel is the actual product.** Every feature routes through it. No shortcut paths from sensors to UI.
2. **Playbooks are the only place domain knowledge lives.** The kernel does not know what a bus is. Swapping playbooks is how the same kernel serves radically different domains.
3. **Sensors are pluggable adapters with a uniform contract.** Live, replayed, or synthetic — all look identical to the kernel. This is what makes L1 fallback a one-env-flag swap.
4. **LLMs live inside kernel stages, not between them.** State transitions are deterministic code. LLM produces prose inside Assess and rankings inside Decide.
5. **Evidence Theater is a rendering surface, not a route.** The agent frame and the theater coexist in one UI tree. "Brief me" is a state transition, not a page navigation.

## 6. The Two Contracts That Hold Everything Together

**Sensor contract** — every sensor looks identical to the kernel:

```python
class Sensor(Protocol):
    name: str
    async def poll(self) -> list[Observation]: ...
```

The kernel cannot tell the difference between a live GTFS feed and a replay of last Tuesday. This enables the L1 fallback with one env flag and makes synthetic sensors first-class citizens.

**Stage contract** — every stage of the loop looks identical to the runner:

```python
class Stage(Protocol):
    name: Literal["sense","identify","assess","decide","act","verify"]
    async def run(self, context: RunContext) -> StageOutput: ...
```

`RunContext` carries typed observations, intermediate findings, and the active playbook's config. `StageOutput` carries a typed result plus optional prose. The runner owns stage transitions; stages never choose what comes next.

## 7. Component Layout

```
nevam/
├── backend/
│   ├── kernel/
│   │   ├── stages.py           # Sense/Identify/Assess/Decide/Act/Verify base classes
│   │   ├── schemas.py          # Pydantic I/O contracts shared across all stages
│   │   ├── runner.py           # State machine that walks one run through stages
│   │   └── llm.py              # Multi-provider LLM wrapper (see §8)
│   │
│   ├── playbooks/
│   │   ├── base.py             # Abstract Playbook interface
│   │   ├── mobility/
│   │   │   ├── rules.py        # bus_lane_obstruction, dwell_anomaly
│   │   │   ├── schemas.py      # MobilityIncident, LaneZone, TransitObservation
│   │   │   └── actions.py      # 311 draft, operator brief templates
│   │   └── overnight_watch/
│   │       ├── rules.py        # Simple anomaly rules on synthetic inputs
│   │       └── synthetic.py    # Mocked portfolio / news / calendar streams
│   │
│   ├── sensors/
│   │   ├── base.py             # Sensor Protocol
│   │   ├── gtfs_rt.py          # MTA Bus Time GTFS-RT
│   │   ├── nyc_dot_camera.py   # JPEG poller (2-5 Hz)
│   │   ├── nyc_311.py          # NYC 311 open data
│   │   └── replay.py           # Wraps any sensor, replays from cached traces
│   │
│   ├── perception/
│   │   ├── yolo.py             # YOLOv8n wrapper: frame -> detections
│   │   ├── zones.py            # Polygon zone logic (is vehicle in bus lane?)
│   │   └── tracker.py          # Simple multi-object tracking across frames
│   │
│   ├── api/
│   │   ├── main.py             # FastAPI entry
│   │   ├── routes.py           # POST /query, POST /run_loop, GET /playbooks
│   │   └── events.py           # GET /events (SSE stream of kernel state)
│   │
│   ├── config.py               # Env flags, LIVE_MODE toggle, API keys
│   └── pyproject.toml
│
├── web/                        # Next.js + React + TypeScript
│   ├── src/app/
│   │   ├── layout.tsx          # Top bar: query box + playbook switcher
│   │   └── page.tsx            # Agent frame (default view)
│   │
│   ├── src/components/
│   │   ├── AgentFrame/
│   │   │   ├── IncidentQueue.tsx      # Left rail, live triage stream
│   │   │   ├── TopRecommendation.tsx  # Center, current agent recommendation
│   │   │   └── LoopStageStrip.tsx     # Shows which stage a run is in
│   │   ├── QueryBar/                  # Bloomberg-style command line
│   │   ├── EvidenceTheater/
│   │   │   ├── Cesium3DScene.tsx      # Photoreal 3D tiles
│   │   │   ├── CameraProjection.tsx   # CCTV draped on building geometry
│   │   │   ├── DetectionOverlay.tsx   # YOLO labels on tracked vehicles
│   │   │   ├── RenderModeSwitch.tsx   # Day / thermal / incident-heatmap
│   │   │   └── AgentNarration.tsx     # Voice-over text overlay
│   │   └── PlaybookSwitcher/          # Flip between mobility and overnight watch
│   │
│   ├── src/lib/
│   │   ├── events.ts                  # SSE client
│   │   └── types.ts                   # Generated from backend Pydantic schemas
│   │
│   └── package.json
│
├── scripts/
│   ├── precompute_demo.py      # Day 1: pick corridor, cache camera IDs + geometry
│   ├── probe_cameras.py        # Morning-of-demo: which cameras are up and well-lit
│   └── build_replay_trace.py   # Produces L1 fallback traces from a live session
│
└── docs/
    ├── plan-v0.md              # Original proposal
    ├── plan-v1.md              # Disciplined rewrite
    └── plan-v2.md              # This document
```

## 8. Technology Choices

| Concern | Choice | Why |
| --- | --- | --- |
| LLM | **Multi-provider via a thin wrapper** — Claude, OpenAI, Gemini interchangeable | We want freedom to pick per-stage and per-cost. See below. |
| LLM default | **Claude Opus 4.6** via the Anthropic SDK | Best at structured outputs and long-context reasoning; prompt caching supported. |
| LLM fallback | OpenAI GPT + Google Gemini via OpenRouter or direct SDKs | Hedge against rate limits during demo. |
| CV model | **YOLOv8n** (Ultralytics) | 30+ FPS on CPU, trivial to integrate, zero licensing friction. SAM 3.1 explicitly cut — too expensive for too little marginal demo value. |
| 3D | **CesiumJS + Google Photorealistic 3D Tiles** | Same stack as WorldView. Used only inside the evidence theater. |
| Backend | **Python + FastAPI** | Python is where the CV, GTFS parsing, and LLM ecosystems live. FastAPI is the lowest-ceremony async HTTP layer. |
| Frontend | **Next.js (App Router) + Tailwind + Zustand** | React is where the team is productive; Next.js App Router gives us SSR-free client-heavy UI with minimal config; Zustand is the smallest store that covers SSE-driven state. |
| Eventing | **Server-Sent Events (SSE)** | One-way kernel → UI is all we need. SSE is simpler than WebSockets and survives flaky networks better. |
| Orchestration | **None.** The kernel's runner is the orchestrator. | v1's n8n is cut. |

### LLM wrapper design

The kernel never imports a provider SDK directly. It calls:

```python
class LLMClient(Protocol):
    async def complete(
        self,
        system: str,
        user: str,
        schema: type[BaseModel] | None = None,
    ) -> BaseModel | str: ...
```

`llm.py` provides three implementations (`ClaudeClient`, `OpenAIClient`, `GeminiClient`) selected at startup via `NEVAM_LLM_PROVIDER`. Each stage specifies its system prompt and expected output schema, and the wrapper handles provider-specific structured-output translation (tool calls for Claude/OpenAI, responseSchema for Gemini). Prompt caching is enabled for providers that support it on the stable system prompt.

Per-stage provider overrides are supported via config so we can, e.g., run Assess on Claude and Decide on Gemini during the demo if one rate-limits.

## 9. Sensing Strategy: Liveness Level L2

NEVAM commits to **live Sense and live Assess, scripted Evidence Theater**.

| Stage | Liveness | What that means |
| --- | --- | --- |
| Sense | **Live** | GTFS-RT is polled live. NYC DOT camera is polled live. 311 is polled live. The hero bus is whatever GTFS says is most anomalous *right now*. |
| Identify | **Live** | Observations become typed entities from whatever is actually in the feed. |
| Assess | **Live** | YOLOv8n runs live on actual camera frames. The agent reports what it actually sees, honestly, including "I see vehicles but none in the transit lane — likely passenger loading." |
| Decide | **Live** | The LLM ranks action options against the real findings. |
| Act | **Live drafting, human-gated send** | 311 draft is generated from real evidence. Send button is wired but we don't actually send to NYC 311 during the demo. |
| Verify | **Live** | The run is re-queued after N minutes; actual updated state is compared against original. |
| Evidence Theater rendering | **Scripted to one corridor** | CesiumJS camera flight, CCTV-on-building projection, render mode transitions — all pre-authored for 14th St or 34th St. Works on other corridors but looks unpolished. |

### Why this is the right tradeoff

1. **"Live sense" is the part that makes a system feel alive.** When the agent says *"I'm watching 847 buses right now; these 3 are anomalous this minute"*, that sentence is unfakeable. A scripted demo cannot produce it. L2 can, because it is true.
2. **Honest agent uncertainty is a feature.** The moment where the agent says *"I see vehicles in the scene but none in the transit lane — the delay may have another cause"* is more compelling than a canned "violation detected!" because it proves the system is reasoning, not replaying.
3. **Scripted theater is bounded risk.** The 3D bloom only needs to look good on one specific corridor. We author it once and rehearse it.

### L1 fallback

A single env flag — `NEVAM_LIVE_MODE=false` — swaps every live sensor for its replay wrapper, which reads from a cached trace produced by `scripts/build_replay_trace.py` during a morning-of-demo dry run. The frontend is identical in both modes. This is our insurance policy against catastrophic WiFi failure or a DOT camera outage. We rehearse with live mode; we have a working replay trace in our pocket.

### Confirmed research results (NYC)

| Piece | Status | Access |
| --- | --- | --- |
| NYC DOT cameras | Publicly accessible, no auth | `https://webcams.nyctmc.org/api/cameras` lists all; each camera serves a near-real-time JPEG at `https://webcams.nyctmc.org/api/cameras/{id}/image`. Latency ~1 second. |
| MTA Bus Time GTFS-RT | Free public API | Free API key from the MTA developer portal. GTFS-RT and OneBusAway REST both supported. Updates ~30s. |
| NYC 311 | Free, no auth | NYC Open Data Socrata endpoint. |
| Bus-lane coverage | Confirmed | 14th St, 34th St, 1st/2nd Ave all have Select Bus Service + DOT camera coverage. |
| Prior art | `sbdchd/nyc-dot-cameras`, `wttdotm/traffic_cam_pho` | Reference implementations we can borrow scraping patterns from. |

## 10. Data Flow: One Incident, End to End

The diagram below traces a single hero run through the system. This is the canonical demo path.

```
┌─ LAYER 1: SENSING ───────────────────────────────────────────┐
│  [GTFS-RT]  Bus M14A-14, dwell 6m12s, route schedule 8m      │
│     │                                                        │
│     ▼                                                        │
│  [NYC 311]  Open complaint: "delivery vehicles blocking      │
│             14th St transit lane" — 3 reports this week      │
│     │                                                        │
│     ▼                                                        │
│  [DOT Camera cam_1c4a]  live JPEG, ~1s latency               │
│     │   │                                                    │
│     │   ▼                                                    │
│     │ [YOLOv8n]  2 cars, 1 truck, 1 bus, 3 pedestrians       │
│     │ [Zone logic]  truck is inside LaneZone("transit")      │
│     ▼                                                        │
│  observations: list[Observation]                             │
└──┬───────────────────────────────────────────────────────────┘
   │
   ▼
┌─ LAYER 3: KERNEL RUN ────────────────────────────────────────┐
│                                                              │
│  Sense ──► observations captured, timestamped                │
│     │                                                        │
│     ▼                                                        │
│  Identify ──► TransitVehicle(M14A-14, state=stationary,      │
│               dwell=6m12s),                                  │
│               RoadVehicle(truck, in_zone=transit),           │
│               OpenComplaintContext(pattern=recurring)        │
│     │                                                        │
│     ▼                                                        │
│  Assess ──► [mobility rules fire]                            │
│      bus_lane_obstruction(confidence=0.78)                   │
│      dwell_anomaly(confidence=0.91)                          │
│      [LLM prose] "M14A-14 has been stationary for            │
│      6 minutes against an 8-minute scheduled headway. A      │
│      truck is currently occupying the transit-only lane      │
│      ~15m ahead. 311 shows 3 similar complaints at this      │
│      corner in the last 7 days. This is a high-confidence    │
│      bus lane obstruction on a recurring hotspot."           │
│     │                                                        │
│     ▼                                                        │
│  Decide ──► ranked actions:                                  │
│      1. draft_311_report (fit=0.88)                          │
│      2. draft_operator_brief (fit=0.71)                      │
│      3. snooze_5min (fit=0.12)                               │
│     │                                                        │
│     ▼                                                        │
│  Act ──► [on human "Send 311" click]                         │
│      Generates structured 311 report draft:                  │
│        complaint_type, location, timestamp, evidence IDs,    │
│        natural-language summary, SAM-free screenshot         │
│      (Does not actually submit during demo.)                 │
│     │                                                        │
│     ▼                                                        │
│  Verify ──► scheduled re-run in 20 minutes                   │
│      same corridor, same vehicle, updated state              │
│                                                              │
└──┬───────────────────────────────────────────────────────────┘
   │ (all stage outputs stream over SSE)
   ▼
┌─ LAYER 4: INTERFACE ─────────────────────────────────────────┐
│                                                              │
│  Agent Frame receives SSE events:                            │
│    • IncidentQueue left rail: new entry appears              │
│    • TopRecommendation center: renders the Assess prose      │
│    • LoopStageStrip: highlights "Assess" → "Decide"          │
│                                                              │
│  User clicks [Brief me]                                      │
│     │                                                        │
│     ▼                                                        │
│  Evidence Theater blooms:                                    │
│    • Cesium scene flies to 14th & 5th Ave                    │
│    • Live camera JPEG draped onto building face              │
│    • YOLO bounding boxes overlaid in real time               │
│    • RenderModeSwitch auto-snaps to "incident heatmap"       │
│    • AgentNarration renders Assess prose on top              │
│                                                              │
│  User clicks [Draft 311]                                     │
│    • Theater shrinks, Act panel shows report draft           │
│    • Evidence screenshots attached                           │
│                                                              │
│  User clicks [Dismiss] or [Verify in 20 min]                 │
│    • Run is closed, Verify run is queued                     │
└──────────────────────────────────────────────────────────────┘
```

### What the user sees on screen vs what runs under the hood

- **The loop stage strip is literal.** Six pills across the top of the agent frame. As the run progresses, each pill lights up in sequence. The user watches the loop *move*. This is the single most important UI element, because it converts an abstract architecture commitment into a visible product feature.
- **Assess prose appears word-by-word via streamed LLM tokens.** This is the only place streaming matters in the UI; the rest is discrete state transitions.
- **The left-rail incident queue is a separate subscriber to the same SSE stream.** It is not a separate API. The kernel emits `run.assess.complete` and both the queue and the top-recommendation center pick it up.

## 11. User Experience

### Default view: Agent Frame

Dark, typographic, sparse. Three zones:

- **Top bar (always visible):** query command line on the left, playbook switcher on the right.
- **Left rail:** live IncidentQueue — triage stream, priority-ranked, updates continuously as new runs complete. Each entry shows corridor + anomaly type + confidence.
- **Center:** TopRecommendation — the single thing the agent thinks you should look at right now. Renders the Assess prose. Three buttons: `[Brief me]` `[Snooze]` `[Dismiss]`.
- **Above center:** LoopStageStrip — six pills showing where the current run is in the loop.

No map. No 3D. No camera feed. Just the agent's voice and its triage. The 360° feeling comes from the IncidentQueue streaming many runs and from the query bar's omnipresence, not from a busy map.

### Query interaction

Any text typed into the query bar invokes a new kernel run. Examples:

- `brief bus 14` → runs the loop targeted at a specific vehicle
- `what's happening on 14th st` → runs the loop targeted at a corridor
- `show me corridors above 60% delay` → runs a Sense-only scan and surfaces results
- `switch playbook overnight_watch` → flips the playbook
- Plain English questions route through the Mobility Analyst stage prompt and return via the normal agent frame channels

The query bar is the same input channel the system uses internally — a human-typed query triggers the same kernel run as a scheduled poll. This is what makes the query box architecturally real, not a bolt-on.

### Brief me: the Evidence Theater bloom

On `[Brief me]`, the agent frame does not navigate. The EvidenceTheater component overlays the frame with a dramatic bloom transition (~1.5s):

1. The center panel fades and the Cesium 3D scene flies in from the edges.
2. Camera flies to the exact coordinates of the subject (bus or corridor).
3. The live NYC DOT camera JPEG is projected onto the face of the nearest building using a textured plane.
4. YOLO detection overlays appear on vehicles in the projected frame, labeled in a surveillance typeface.
5. The 311 complaint pins from the last 30 days drop in as ground markers.
6. The render mode snaps from "day" to "incident heatmap" — a subtle color grade that makes the active transit lane glow red.
7. The agent narration renders as a small text block in the bottom-left, streaming in.

The theater is dismissible — one key press or click returns to the agent frame. The underlying run continues; the theater is a viewing lens over it.

### Render modes (WorldView homage)

Three modes, toggled via `RenderModeSwitch`:

- **Day** — normal photoreal tiles, clean overlays.
- **Incident heatmap** — color-graded to emphasize active and historical incidents; the transit lane glows red where blockages are active.
- **Thermal** — faux FLIR overlay for aesthetic punch. Not meaningful, but signals intelligence-apparatus provenance. Two-line shader.

We are explicitly steal-borrowing from WorldView's "render modes change emotional tone in a frame" insight. These are not eye candy; they are product.

### Playbook switcher

Top-right dropdown. Two options:

- **Mobility Ops** (default, full)
- **Overnight Watch** (stub, five-second demo flash)

When flipped, the agent frame chrome does not change. The IncidentQueue refills from the new playbook's sensors. The TopRecommendation re-renders with a new prose line. The loop stage strip is identical. This is the moment the generalization story lands on stage.

## 12. The Overnight Watch Playbook (Stub)

The stub is deliberately minimal but architecturally real:

- **Three synthetic sensors:** mock portfolio stream (OHLC data from a static CSV, replayed on a clock), mock news headlines (three hard-coded headlines with topic tags), mock calendar (one upcoming meeting).
- **One rule:** `single_name_drawdown` — fires when a position drops >3% overnight with matching negative news.
- **One action template:** `morning_brief` — generates a short prose brief.
- **Skipped:** Verify stage (no-op), evidence theater (no 3D, just a static card).

Total build: ~2 hours on Day 2. The goal is not to build a finance product; the goal is to run through the exact same kernel with a swapped sensor pack and prove it works. In the demo, this runs for five seconds while we narrate "the same loop, different domain."

## 13. Demo Narrative (90 seconds)

```
00:00  "NEVAM is a decision-loop engine. It watches many streams,
        decides what matters, explains why, and recommends action.
        Today we're running it on urban mobility in New York."

00:08  [Screen: Agent Frame at default]
       "The left rail is NEVAM's live triage — right now it's
        watching 847 buses, 2,100 vehicles across camera coverage,
        and the 311 firehose. You can see new runs completing
        continuously. This is the Sense layer, live."

00:20  [Click top incident in the left rail]
       "Let's look at the one the agent has flagged as priority one.
        Bus M14A-14 on 14th Street has been stationary for 6 minutes
        against an 8-minute scheduled headway. That's the Assess
        output — and you can see NEVAM ran through every stage of
        the loop to get there."  [Gesture at LoopStageStrip]

00:32  [Click Brief me]
       [Evidence Theater blooms]
       "NEVAM has pulled the nearest DOT camera, projected the live
        feed onto the street you're looking at, and YOLO is labeling
        every vehicle in frame. The agent's assessment: a delivery
        truck is occupying the transit-only lane 15 meters ahead
        of the stalled bus. 311 shows three similar complaints at
        this corner in the last week — this is a recurring hotspot."

00:50  [Render mode switch to incident heatmap]
       "The red glow on the lane shows where blockages are active
        and historical. This corner is a pattern, not an accident."

00:58  [Click Draft 311]
       "One click produces a draft 311 report with timestamped
        evidence and a natural-language summary. The Verify stage
        will re-check this corridor in 20 minutes and update the
        incident status."

01:10  [Return to Agent Frame; flip playbook to Overnight Watch]
       "And because the loop is domain-agnostic, here's the same
        system running on a different sensor pack — a personal
        overnight watch playbook. Same agent, same stages, same
        UI chrome. The loop doesn't care whether it's watching
        buses or a portfolio."

01:25  [Back to mobility]
       "This is NEVAM — a civilian decision-loop engine with a
        spatial UI. It's not a dashboard. It's a system that
        watches, decides, explains, and acts."

01:30  [End]
```

### Why this narrative lands

- **The loop is shown, not explained.** The loop stage strip lights up live during the run; the user never has to take our word for it.
- **Honest agent output.** If the corridor we pick happens to have no truck in the lane, the agent says "I see no transit lane obstruction" and we move to a backup vehicle. We rehearse for this.
- **The render mode switch is the WorldView moment.** One frame of transition communicates "this system has presentation gravity."
- **The playbook flip is the reframe moment.** It takes five seconds and says more about the product's ambition than any slide.

## 14. Build Plan: 2 People, 2 Days

Two roles. No team-of-five fantasies.

### Role A — "Kernel & Sensing"
Owns: `backend/kernel/`, `backend/playbooks/`, `backend/sensors/`, `backend/perception/`, `backend/api/`.

### Role B — "Agent Frame & Theater"
Owns: `web/` entirely. Consumes backend contracts via generated TypeScript types.

### Day 1 — Foundation

**Morning (both)**
- 1h: project skeleton, repo layout, shared schema definitions, SSE contract agreed on paper
- 30m: Role A provisions MTA API key and confirms GTFS-RT endpoint responds; Role B scaffolds Next.js + Tailwind + Zustand + SSE client stub
- 30m: Role A confirms NYC DOT camera endpoint returns JPEGs for three candidate cameras; `probe_cameras.py` written as a one-off script

**Afternoon**
- **Role A:** Write `kernel/stages.py`, `kernel/schemas.py`, `kernel/runner.py`. Make the runner walk a canned RunContext through all six stages and stream events over SSE. Use a stub LLM client that returns hardcoded prose. **Done when:** a POST to `/run_loop` produces a visible stream of stage events.
- **Role B:** Build the Agent Frame shell. IncidentQueue, TopRecommendation, LoopStageStrip. Wire SSE client. Render the canned run from Role A's stub events. **Done when:** you can hit `/run_loop` and watch the loop stage strip light up in the frontend.

**Evening**
- **Role A:** Implement `sensors/gtfs_rt.py` (live) + `playbooks/mobility/rules.py` with a first `dwell_anomaly` rule. Wire it into the kernel so a real GTFS poll produces a real Sense/Identify/Assess run. **Done when:** the IncidentQueue shows real delayed buses from live MTA data.
- **Role B:** Build the QueryBar component. Route its input to `/run_loop` with the typed query as a parameter. **Done when:** typing `brief bus 14` produces a real kernel run visible in the UI.

**End of Day 1 target:** The whole mobility loop runs on live GTFS data, end to end, through the agent frame. No camera yet. No evidence theater. But the loop is real and visible.

### Day 2 — Perception, Theater, and the Second Playbook

**Morning**
- **Role A:** Implement `sensors/nyc_dot_camera.py` (JPEG poll) + `perception/yolo.py` + `perception/zones.py`. Wire camera observations into the Assess stage. Add `bus_lane_obstruction` rule. **Done when:** the agent frame shows a real live-detected bus lane obstruction (or honestly reports none found) for 14th St.
- **Role B:** Build the EvidenceTheater component. Cesium scene, camera flight, JPEG-on-building projection, YOLO overlay receiver. Hardcode the flight path for 14th St. **Done when:** clicking `[Brief me]` on an IncidentQueue entry blooms a photoreal scene of the corridor with live camera + overlays.

**Afternoon**
- **Role A:** Implement `playbooks/mobility/actions.py` — 311 draft template + operator brief template. Wire into the Act stage. Implement `playbooks/overnight_watch/` stub with synthetic sensors and one rule. **Done when:** clicking `[Draft 311]` produces a real draft document, and flipping the playbook switcher makes the agent frame render an overnight watch run.
- **Role B:** Build the PlaybookSwitcher. Build the RenderModeSwitch + incident-heatmap mode. Polish the theater transition. **Done when:** the full demo narrative can be walked through end to end without a rehearsal prompt.

**Evening**
- **Both:** Run `scripts/build_replay_trace.py` to capture a 10-minute trace of live sensor data. Verify L1 fallback works by flipping `NEVAM_LIVE_MODE=false` and walking the same demo. **Done when:** the demo is indistinguishable in replay mode.
- **Both:** Dry-run the demo narrative three times. Fix any rhythm issues.

**End of Day 2 target:** A rehearsed, 90-second demo that runs live on real NYC mobility data with a dramatic evidence theater moment and a playbook flip, backed by a one-env-flag replay fallback.

### If we run short

Cut in this order (most disposable first):
1. Render mode switch (thermal mode) — pure polish.
2. Incident heatmap render mode — nice, not critical.
3. NYC 311 sensor — add back if time allows; not critical to hero.
4. Overnight Watch playbook — the reframe is weakened if cut; cut only if Day 2 afternoon is on fire.
5. Evidence theater camera flight — if Cesium is eating the day, replace with a static photoreal screenshot and a Ken Burns pan in CSS. Ugly but demo-viable.
6. Verify stage — degrade to a stub that just logs. The demo doesn't show Verify finishing anyway.

**Never cut:**
- The kernel.
- The live GTFS-RT sensor.
- The live camera sensor + YOLO.
- The agent frame with the loop stage strip.
- L1 fallback trace.

## 15. Reliability and Fallback

### Risks, ranked

1. **Live NYC DOT camera goes offline mid-demo.** Mitigation: pre-scout 3 cameras in the target corridor. `probe_cameras.py` the morning of the demo and pick the healthiest one. Worst case: flip to L1 replay mode.
2. **MTA GTFS-RT rate-limits or lags.** Mitigation: cache observations for 2 minutes so a rate limit produces stale data, not empty data.
3. **LLM provider rate-limits during the demo window.** Mitigation: multi-provider wrapper selects a different provider via env flag in 30 seconds. Have keys for Claude, OpenAI, and Gemini ready.
4. **Demo WiFi is unusable.** Mitigation: L1 fallback with a pre-recorded replay trace from a morning dry run. The frontend is identical; the audience cannot tell.
5. **No delayed bus exists at demo time.** Mitigation: hilariously unlikely in NYC at any hour, but if so, the agent honestly says "no anomalies above threshold right now" and we use the query bar to replay the trace manually.
6. **Cesium performance is bad on the demo machine.** Mitigation: pre-warm the tile cache by opening the target corridor in a browser tab an hour before the demo. Cesium caches aggressively.

### The one-env-flag fallback

```
NEVAM_LIVE_MODE=true   # Default. Real NYC DOT camera, real GTFS-RT.
NEVAM_LIVE_MODE=false  # Every sensor is replaced by its replay wrapper.
                       # Replays from traces/2026-04-13-dryrun.jsonl
```

The frontend cannot tell the difference. This is the point of the uniform Sensor contract.

## 16. Alignment With Judges

### Hayden AI (automated bus lane and curb enforcement)

NEVAM directly demonstrates the *demand signal* for Hayden's enforcement products. More importantly, it shows how enforcement data *prioritizes attention* within a broader mobility operations loop. The judges see: live bus lane blockage detection, real evidence, recurring-hotspot analysis (via 311 history), and a civilian-facing decision loop that closes the enforcement story from sensing to action. Hayden's advantage over NEVAM is that they actually have city contracts and persistent camera hardware; NEVAM's advantage is that it shows the *operational layer* around their sensors.

### Echo Twin AI (digital twin of city operations)

NEVAM is a lightweight, operational digital twin — but its differentiator is the *decision loop*, not the twin itself. Echo Twin judges see: fused scheduled world (GTFS) + observed world (camera) + action world (311 drafts), all bound together by an explicit Sense→Act→Verify loop. The architectural commitment that the same loop serves non-mobility domains (demonstrated by the Overnight Watch playbook flip) reframes the twin as a general decision substrate, not a city-specific visualization.

### What to say if asked "is it real?"

Honest answer:
- **Sense and Assess are live.** Real GTFS, real camera, real YOLO, real LLM on real observations.
- **Evidence Theater rendering is scripted for one corridor** for demo reliability. The rendering code is general; only the camera flight path is hand-authored.
- **The 311 draft is real but not submitted** during the demo.
- **The Overnight Watch playbook is a stub** — real kernel, real sensor contract, synthetic data.

## 17. Open Questions / Day 1 Spikes

These are the things we don't know yet that could invalidate assumptions. Each one should be resolved on Day 1 morning before committing to the build plan.

1. **Does a specific 14th St DOT camera reliably cover a bus lane with enough resolution for YOLOv8n?** Spike: 30 minutes, `probe_cameras.py` + eyeball the frames.
2. **Does MTA Bus Time GTFS-RT actually show us stationary buses at 1-minute resolution, or does it aggregate?** Spike: 30 minutes, poll for 10 minutes, inspect dwell durations.
3. **Can Cesium + Google Photorealistic 3D Tiles render a camera flight on 14th St at a believable frame rate on the demo machine?** Spike: 1 hour, hello-world Cesium scene at the target coordinates.
4. **Are structured outputs reliable enough across Claude/OpenAI/Gemini for the Decide stage, or do we need provider-specific prompts?** Spike: 45 minutes, run a dozen Decide stage calls against each provider with the same schema.

If any of these spike into yellow/red, we reduce scope *before* committing to the Day 1 afternoon build.

## 18. Budget

- **Google Cloud credits:** $200 available.
- **Map Tiles API (Photorealistic 3D Tiles):** first 1,000 root-tileset requests/month are free. 2-day hackathon usage: ~$0.
- **LLM costs:** <$5 across all providers. Prompt caching keeps the hot path cheap.
- **YOLOv8n:** free, CPU-only.
- **NYC DOT cameras:** free, no auth.
- **MTA Bus Time:** free with dev key.
- **NYC 311:** free, no auth.

Total expected hackathon cost: <$10.

## 19. Final Positioning

NEVAM should be pitched as:

> A civilian AI decision-loop engine with a spatial UI — demonstrated on urban mobility, architected to generalize.

Not as:
- a bus lane detector
- a smart map
- another Claude wrapper
- a digital twin

Its differentiation is that it closes the loop from sensing to action — and that the loop itself is the product, not the domain. That is what separates NEVAM from WorldView (which has the eye but no brain), from v1 (which had the loop implicit but hidden), and from every other "AI + city" hackathon project (which has the domain but no architectural general-purpose claim).

The hackathon demo proves the loop on mobility. The playbook flip proves the architecture generalizes. The pitch does the rest.
