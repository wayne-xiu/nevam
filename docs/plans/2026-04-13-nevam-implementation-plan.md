# NEVAM P0 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a hackathon-ready NEVAM P0 that ingests live GTFS and one NYC DOT camera, ranks incidents, renders a commander cockpit, and supports a brief-and-verify demo with replay fallback.

**Architecture:** The backend is a Python decision-loop kernel with typed stage contracts, mobility rules, and live/replay sensors. The frontend is a Next.js cockpit that subscribes to SSE stage events, displays a prioritized incident queue, and renders a Cesium-based globe-to-city evidence flow. Incident logic runs in image space with manually annotated camera polygons; the 3D layer is presentation, not measurement.

**Tech Stack:** Python 3.12, FastAPI, Pydantic, pytest, YOLOv8n, Next.js, React, TypeScript, npm, CesiumJS, Google Photorealistic 3D Tiles, SSE.

---

### Task 1: Initialize Workspace and Tooling

**Files:**
- Create: `backend/requirements.txt`
- Create: `backend/requirements-dev.txt`
- Create: `backend/.env.example`
- Create: `backend/README.md`
- Create: `.gitignore`

**Step 1: Initialize git so plan commits are possible**

Run:

```bash
git init
```

Expected: repository initialized in the project root.

**Step 2: Create the Python dependency files**

```txt
# backend/requirements.txt
fastapi
uvicorn[standard]
pydantic
sse-starlette
httpx
gtfs-realtime-bindings
ultralytics
Pillow
python-dotenv
anthropic
openai
google-genai
```

```txt
# backend/requirements-dev.txt
-r requirements.txt
pytest
pytest-asyncio
```

**Step 3: Create the frontend app**

Run:

```bash
npm create next-app@latest web -- --ts --tailwind --eslint --app --src-dir --import-alias "@/*"
```

Expected: `web/` scaffolded successfully.

**Step 4: Add root ignore rules**

```gitignore
.venv/
__pycache__/
.pytest_cache/
.env
.DS_Store
node_modules/
web/.next/
web/out/
traces/
```

**Step 5: Commit**

```bash
git add .gitignore backend/requirements.txt backend/requirements-dev.txt backend/.env.example backend/README.md web
git commit -m "chore: initialize nevam workspace"
```

### Task 2: De-Risk Live Sources and the 3D Stack Early

**Files:**
- Create: `scripts/probe_cameras.py`
- Create: `scripts/check_tiles_auth.sh`
- Create: `backend/config/cameras/candidate_cameras.json`
- Create: `backend/config/cameras/selected_camera.json`
- Create: `web/.env.local.example`

**Step 1: Record three candidate NYC cameras**

Create `backend/config/cameras/candidate_cameras.json` with 2-3 plausible hero cameras on or near 14th Street.

**Step 2: Add Google tiles environment placeholders**

```dotenv
# web/.env.local.example
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=
NEXT_PUBLIC_GOOGLE_MAP_ID=
```

**Step 3: Probe candidate cameras before building around them**

Run:

```bash
python3 scripts/probe_cameras.py
```

Expected: prints camera IDs, latest frame status, and a quick recommendation for the best candidate.

**Step 4: Verify Google Map Tiles auth before Cesium work**

Run:

```bash
sh scripts/check_tiles_auth.sh
```

Expected: a successful auth check or a very early failure that forces credential setup now, not on Day 2.

**Step 5: Save the selected camera**

Write `backend/config/cameras/selected_camera.json` with the chosen hero camera ID, coordinates, and corridor.

**Step 6: Commit**

```bash
git add scripts/probe_cameras.py scripts/check_tiles_auth.sh backend/config/cameras/candidate_cameras.json backend/config/cameras/selected_camera.json web/.env.local.example
git commit -m "chore: de-risk cameras and tiles auth"
```

### Task 3: Define Shared Contracts and Backend Test Skeleton

**Files:**
- Create: `backend/kernel/schemas.py`
- Create: `backend/tests/test_schemas.py`
- Create: `backend/tests/test_stage_events.py`

**Step 1: Write the failing schema tests**

```python
import pytest
from pydantic import ValidationError

from backend.kernel.schemas import Incident, StageEvent


def test_incident_allows_route_scoped_incidents_without_camera():
    incident = Incident(
        incident_id="inc-1",
        type="dwell_anomaly",
        corridor="14th Street",
        camera_id=None,
        confidence=0.81,
        impact_score=0.93,
        status="new",
        summary="Bus dwell anomaly",
        evidence_refs=[],
    )
    assert incident.camera_id is None


def test_stage_event_rejects_invalid_stage():
    with pytest.raises(ValidationError):
        StageEvent(
            run_id="run-1",
            stage="bogus",
            state="complete",
            timestamp="2026-04-13T12:00:00Z",
        )
```

**Step 2: Run tests to verify they fail**

Run:

```bash
python3 -m pytest backend/tests/test_schemas.py backend/tests/test_stage_events.py -v
```

Expected: import failures because schemas do not exist yet.

**Step 3: Write the minimal contract models**

```python
# backend/kernel/schemas.py
from typing import Any, Literal
from pydantic import BaseModel


class Observation(BaseModel):
    source: str
    timestamp: str
    camera_id: str | None = None
    route_id: str | None = None
    subject_id: str | None = None
    geo: dict[str, float] | None = None
    payload: dict[str, Any]


class Incident(BaseModel):
    incident_id: str
    type: str
    corridor: str
    camera_id: str | None = None
    confidence: float
    impact_score: float
    status: Literal["new", "briefed", "queued_for_verify", "resolved", "dismissed"]
    summary: str
    evidence_refs: list[str]


class StageEvent(BaseModel):
    run_id: str
    stage: Literal["sense", "identify", "assess", "decide", "act", "verify"]
    state: Literal["started", "complete", "failed"]
    timestamp: str
    incident_id: str | None = None
    summary: str | None = None
    payload_ref: str | None = None
```

**Step 4: Run tests to verify they pass**

Run:

```bash
python3 -m pytest backend/tests/test_schemas.py backend/tests/test_stage_events.py -v
```

Expected: PASS.

**Step 5: Commit**

```bash
git add backend/kernel/schemas.py backend/tests/test_schemas.py backend/tests/test_stage_events.py
git commit -m "feat: add shared kernel contracts"
```

### Task 4: Build the Decision Loop Runner and API Skeleton

**Files:**
- Create: `backend/kernel/stages.py`
- Create: `backend/kernel/runner.py`
- Create: `backend/api/main.py`
- Create: `backend/tests/test_runner.py`

**Step 1: Write the failing runner test**

```python
from backend.kernel.runner import run_loop


def test_runner_emits_all_six_stages():
    events = run_loop(mock_mode=True)
    assert [event.stage for event in events] == [
        "sense",
        "identify",
        "assess",
        "decide",
        "act",
        "verify",
    ]
```

**Step 2: Run the test to verify it fails**

Run:

```bash
python3 -m pytest backend/tests/test_runner.py -v
```

Expected: FAIL because `run_loop` does not exist yet.

**Step 3: Write the minimal runner and FastAPI app**

```python
# backend/kernel/runner.py
from datetime import datetime, UTC
from backend.kernel.schemas import StageEvent


STAGES = ["sense", "identify", "assess", "decide", "act", "verify"]


def run_loop(mock_mode: bool = False) -> list[StageEvent]:
    now = datetime.now(UTC).isoformat()
    return [
        StageEvent(run_id="run-1", stage=stage, state="complete", timestamp=now)
        for stage in STAGES
    ]
```

```python
# backend/api/main.py
from fastapi import FastAPI
from backend.kernel.runner import run_loop

app = FastAPI()


@app.post("/run_loop")
def trigger_run():
    return {"events": [event.model_dump() for event in run_loop(mock_mode=True)]}
```

**Step 4: Run tests and a smoke server**

Run:

```bash
python3 -m pytest backend/tests/test_runner.py -v
python3 -m uvicorn backend.api.main:app --reload
```

Expected: test PASS, server starts, `POST /run_loop` returns six stage events.

**Step 5: Commit**

```bash
git add backend/kernel/stages.py backend/kernel/runner.py backend/api/main.py backend/tests/test_runner.py
git commit -m "feat: add decision loop runner and api skeleton"
```

### Task 5: Add LLM Wrapper and Assess/Decide Structured Output

**Files:**
- Create: `backend/kernel/llm.py`
- Create: `backend/tests/test_llm_contract.py`
- Create: `backend/prompts/assess_mobility.md`
- Create: `backend/prompts/decide_actions.md`
- Modify: `backend/kernel/runner.py`
- Modify: `backend/.env.example`

**Step 1: Write the failing LLM contract test**

```python
from pydantic import BaseModel

from backend.kernel.llm import parse_structured_output


class AssessResult(BaseModel):
    summary: str
    confidence: float


def test_parse_structured_output_returns_typed_model():
    raw = {"summary": "Bus blocked by vehicle", "confidence": 0.87}
    parsed = parse_structured_output(raw, AssessResult)
    assert parsed.summary == "Bus blocked by vehicle"
    assert parsed.confidence == 0.87
```

**Step 2: Run the test to verify it fails**

Run:

```bash
python3 -m pytest backend/tests/test_llm_contract.py -v
```

Expected: FAIL because the wrapper does not exist yet.

**Step 3: Implement a provider-agnostic wrapper**

Create `backend/kernel/llm.py` with:

- a shared `complete(system, user, schema=None)` interface
- provider selection via env var
- one working provider first
- graceful fallback to deterministic mock output when no API key is present
- prompt caching notes for Claude-compatible stable system prompts

Add to `backend/.env.example`:

```dotenv
NEVAM_LLM_PROVIDER=mock
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
GEMINI_API_KEY=
OPENROUTER_API_KEY=
```

**Step 4: Add initial prompts**

`backend/prompts/assess_mobility.md` should summarize:
- GTFS dwell context
- camera detections
- lane occupancy evidence
- recurring hotspot context if present

`backend/prompts/decide_actions.md` should rank:
- `Brief`
- `Mark Hotspot`
- `Draft Incident Report`
- `Queue Verify`
- `Escalate`

**Step 5: Run tests**

Run:

```bash
python3 -m pytest backend/tests/test_llm_contract.py -v
```

Expected: PASS.

**Step 6: Commit**

```bash
git add backend/kernel/llm.py backend/tests/test_llm_contract.py backend/prompts/assess_mobility.md backend/prompts/decide_actions.md backend/.env.example backend/kernel/runner.py
git commit -m "feat: add llm wrapper and structured assess prompts"
```

### Task 6: Build the Cockpit Shell with Real Cesium Viewer Bootstrap

**Files:**
- Modify: `web/src/app/page.tsx`
- Create: `web/src/components/IncidentQueue.tsx`
- Create: `web/src/components/LoopStageStrip.tsx`
- Create: `web/src/components/IncidentPanel.tsx`
- Create: `web/src/components/SceneShell.tsx`
- Create: `web/src/lib/types.ts`
- Create: `web/src/lib/mockEvents.ts`
- Modify: `web/package.json`

**Step 1: Install Cesium early**

Run:

```bash
cd web && npm install cesium resium
```

Expected: packages install successfully.

**Step 2: Replace the scaffold with the cockpit shell**

```tsx
// web/src/app/page.tsx
import { IncidentQueue } from "@/components/IncidentQueue";
import { IncidentPanel } from "@/components/IncidentPanel";
import { LoopStageStrip } from "@/components/LoopStageStrip";
import { SceneShell } from "@/components/SceneShell";

export default function Page() {
  return (
    <main className="grid min-h-screen grid-cols-[320px_1fr_360px] bg-black text-white">
      <IncidentQueue />
      <section className="border-x border-white/10">
        <SceneShell />
      </section>
      <aside>
        <LoopStageStrip />
        <IncidentPanel />
      </aside>
    </main>
  );
}
```

**Step 3: Implement a real SceneShell, not an empty placeholder**

`SceneShell.tsx` must:

- create a real `Cesium.Viewer`
- load Google Photorealistic 3D Tiles using the configured env key
- set an initial globe-scale camera position
- expose a hardcoded helper such as `flyToNYC14thStreet()` for smoke testing the hero corridor

This task is not complete if the center panel is only a blank container. The goal is a working viewer with a real globe and a real fly-to path.

**Step 4: Verify the viewer renders and the world-to-city flight works now, not later**

Run:

```bash
cd web && npm run dev
```

Expected: split cockpit renders with a live Cesium viewer in the center panel, and a hardcoded test flight can move the camera from a globe-scale view to NYC / 14th Street.

**Step 5: Commit**

```bash
git add web/src/app/page.tsx web/src/components web/src/lib web/package.json package-lock.json
git commit -m "feat: add cockpit shell with early cesium scene"
```

### Task 7: Implement Live GTFS Ingest and Dwell Anomaly Promotion

**Files:**
- Create: `backend/sensors/gtfs_rt.py`
- Create: `backend/playbooks/mobility/rules.py`
- Create: `backend/tests/test_dwell_rule.py`
- Modify: `backend/kernel/runner.py`

**Step 1: Write the failing dwell rule test**

```python
from backend.playbooks.mobility.rules import detect_dwell_anomaly


def test_detect_dwell_anomaly_for_stationary_bus():
    incident = detect_dwell_anomaly(
        route_id="M14A",
        dwell_seconds=360,
        threshold_seconds=180,
    )
    assert incident is not None
    assert incident.type == "dwell_anomaly"
    assert incident.camera_id is None
```

**Step 2: Run the test to verify it fails**

Run:

```bash
python3 -m pytest backend/tests/test_dwell_rule.py -v
```

Expected: FAIL because the rule does not exist yet.

**Step 3: Implement GTFS polling and the first rule**

```python
def detect_dwell_anomaly(route_id: str, dwell_seconds: int, threshold_seconds: int):
    if dwell_seconds <= threshold_seconds:
        return None
    return Incident(
        incident_id=f"dwell-{route_id}",
        type="dwell_anomaly",
        corridor="14th Street",
        camera_id=None,
        confidence=0.7,
        impact_score=0.8,
        status="new",
        summary=f"{route_id} stationary for {dwell_seconds}s",
        evidence_refs=[],
    )
```

**Step 4: Run the test and a live smoke check**

Run:

```bash
python3 -m pytest backend/tests/test_dwell_rule.py -v
python3 -m uvicorn backend.api.main:app --reload
```

Expected: test PASS and GTFS-backed incidents appear in `/run_loop` output.

**Step 5: Commit**

```bash
git add backend/sensors/gtfs_rt.py backend/playbooks/mobility/rules.py backend/tests/test_dwell_rule.py backend/kernel/runner.py
git commit -m "feat: add gtfs ingest and dwell anomaly rule"
```

### Task 8: Implement Live Camera Polling, Image-Space Geometry, and Bus Lane Obstruction

**Files:**
- Create: `backend/sensors/nyc_dot_camera.py`
- Create: `backend/perception/yolo.py`
- Create: `backend/perception/zones.py`
- Create: `backend/config/cameras/14th_street_cam.json`
- Create: `backend/tests/test_bus_lane_rule.py`
- Modify: `backend/playbooks/mobility/rules.py`

**Step 1: Write the failing image-space rule test**

```python
from backend.perception.zones import centroid_in_polygon


def test_centroid_in_polygon_detects_lane_occupancy():
    polygon = [(0, 0), (100, 0), (100, 100), (0, 100)]
    bbox = (20, 20, 60, 60)
    assert centroid_in_polygon(bbox, polygon) is True
```

**Step 2: Run the test to verify it fails**

Run:

```bash
python3 -m pytest backend/tests/test_bus_lane_rule.py -v
```

Expected: FAIL because geometry helpers do not exist yet.

**Step 3: Implement image-space camera geometry and obstruction logic**

```json
{
  "camera_id": "cam-14th-default",
  "corridor": "14th Street",
  "bus_lane_polygon": [[10, 50], [180, 50], [220, 160], [20, 160]],
  "stop_zone_polygon": [[200, 60], [260, 60], [280, 150], [210, 150]],
  "queue_zone_polygon": [[0, 40], [320, 40], [320, 180], [0, 180]]
}
```

Implement:
- JPEG polling from the selected camera
- YOLO detection wrapper
- polygon overlap / centroid checks in frame coordinates
- a rule that promotes `bus_lane_obstruction` when:
  - a bus is present or correlated nearby,
  - a non-transit vehicle occupies the `bus_lane_polygon`,
  - dwell context indicates meaningful delay

**Step 4: Run the test and manual camera probe**

Run:

```bash
python3 -m pytest backend/tests/test_bus_lane_rule.py -v
python3 backend/sensors/nyc_dot_camera.py
```

Expected: test PASS and at least one live JPEG frame fetched successfully.

**Step 5: Commit**

```bash
git add backend/sensors/nyc_dot_camera.py backend/perception/yolo.py backend/perception/zones.py backend/config/cameras/14th_street_cam.json backend/playbooks/mobility/rules.py backend/tests/test_bus_lane_rule.py
git commit -m "feat: add camera polling and image-space obstruction rule"
```

### Task 9: Add SSE, Incident Promotion, Actions, and Verify Queue

**Files:**
- Create: `backend/api/events.py`
- Create: `backend/kernel/store.py`
- Create: `backend/playbooks/mobility/actions.py`
- Create: `backend/tests/test_verify_job.py`
- Modify: `backend/api/main.py`
- Modify: `backend/kernel/runner.py`

**Step 1: Write the failing verify job test**

```python
from backend.kernel.store import queue_verify_job


def test_queue_verify_job_marks_incident_pending():
    job = queue_verify_job("inc-1", "cam-1", 1200)
    assert job.incident_id == "inc-1"
    assert job.replay_window_sec == 60
    assert job.resolution_rule == "obstruction_cleared_or_bus_moving"
```

**Step 2: Run the test to verify it fails**

Run:

```bash
python3 -m pytest backend/tests/test_verify_job.py -v
```

Expected: FAIL because store and job logic do not exist yet.

**Step 3: Implement event stream and verify queue**

Add:
- `GET /events` SSE endpoint
- in-memory store of current incidents
- action recommendation generation using the LLM wrapper or mock provider
- `Queue Verify` action that emits `verify.queued`

**Step 4: Run tests and an end-to-end API smoke**

Run:

```bash
python3 -m pytest backend/tests/test_verify_job.py -v
python3 -m uvicorn backend.api.main:app --reload
```

Expected: test PASS; `/events` streams stage and verify events.

**Step 5: Commit**

```bash
git add backend/api/events.py backend/kernel/store.py backend/playbooks/mobility/actions.py backend/tests/test_verify_job.py backend/api/main.py backend/kernel/runner.py
git commit -m "feat: add sse actions and verify queue"
```

### Task 10: Wire the Frontend to Live SSE, Add Query Bar, and Render Real Incident State

**Files:**
- Create: `web/src/lib/events.ts`
- Create: `web/src/lib/types.ts`
- Create: `web/src/components/QueryBar.tsx`
- Modify: `web/src/components/IncidentQueue.tsx`
- Modify: `web/src/components/LoopStageStrip.tsx`
- Modify: `web/src/components/IncidentPanel.tsx`
- Modify: `web/src/app/page.tsx`

**Step 1: Define the acceptance target**

Manual target:
- frontend connects to `/events`
- queue updates when incidents are promoted
- stage strip reflects current run progress
- incident panel shows actions and summary
- query bar is visible and can trigger a run

**Step 2: Verify the current UI is still static**

Run:

```bash
cd web && npm run dev
```

Expected: shell renders but does not react to live backend state.

**Step 3: Implement the SSE client and query bar**

```ts
export function subscribeToEvents(onMessage: (event: MessageEvent<string>) => void) {
  const es = new EventSource("http://localhost:8000/events");
  es.onmessage = onMessage;
  return () => es.close();
}
```

The query bar can start simple:
- plain text input
- submit to `POST /run_loop`
- trigger a targeted run or mock command

**Step 4: Run backend and frontend together**

Run:

```bash
python3 -m uvicorn backend.api.main:app --reload
cd web && npm run dev
```

Expected: the cockpit updates from live stage events and incident promotions, and the query bar is visible.

**Step 5: Commit**

```bash
git add web/src/lib/events.ts web/src/lib/types.ts web/src/components/QueryBar.tsx web/src/components/IncidentQueue.tsx web/src/components/LoopStageStrip.tsx web/src/components/IncidentPanel.tsx web/src/app/page.tsx
git commit -m "feat: connect cockpit to sse and add query bar"
```

### Task 11: Implement Briefing Flow Connection and Scene Intensification

**Files:**
- Create: `web/src/components/BriefingOverlay.tsx`
- Create: `web/src/lib/briefingStore.ts`
- Modify: `web/src/components/IncidentPanel.tsx`
- Modify: `web/src/components/SceneShell.tsx`
- Modify: `web/src/app/page.tsx`

**Step 1: Define the briefing state contract**

The frontend needs a tiny shared state for the active briefing target:

- `activeIncidentId`
- `cameraId`
- `corridor`
- `evidenceRefs`
- `mode` such as `idle | briefing`

**Step 2: Connect the Brief button to visible scene behavior**

`IncidentPanel` should:

- expose a `Brief` button
- set the active briefing incident in the store when clicked

`SceneShell` should subscribe to that state and:

- call `flyToIncident(incident)`
- intensify overlays for the target corridor
- render the current CCTV frame and detection overlays for that incident

**Step 3: Add a minimal briefing overlay**

`BriefingOverlay.tsx` should render:

- incident summary
- confidence
- evidence timestamp
- optionally the streamed assessment text

The first goal is a visible `Brief -> scene reacts` loop, not perfect polish.

**Step 4: Run the cockpit and verify the hero interaction**

Run:

```bash
python3 -m uvicorn backend.api.main:app --reload
cd web && npm run dev
```

Expected: clicking `Brief` in the incident panel visibly changes the scene by flying to the target corridor and rendering a focused briefing state.

**Step 5: Commit**

```bash
git add web/src/components/BriefingOverlay.tsx web/src/lib/briefingStore.ts web/src/components/IncidentPanel.tsx web/src/components/SceneShell.tsx web/src/app/page.tsx
git commit -m "feat: connect brief action to scene intensification"
```

### Task 12: Implement Replay Fallback with a Defined Trace Model

**Files:**
- Create: `backend/sensors/replay.py`
- Create: `scripts/build_replay_trace.py`
- Create: `traces/.gitkeep`
- Modify: `backend/api/main.py`
- Modify: `backend/.env.example`

**Step 1: Define the replay design note**

Use this trace model:
- one JSONL file containing timestamped sensor events
- each record includes `sensor`, `timestamp`, and `payload`
- replay clock advances relative to trace start
- all sensors read from the same unified trace to stay synchronized

**Step 2: Verify the app currently has no replay mode**

Run:

```bash
grep -n "NEVAM_LIVE_MODE" backend/.env.example
```

Expected: missing or incomplete replay configuration.

**Step 3: Implement replay sensor wrappers**

```python
class ReplaySensor:
    def __init__(self, trace_path: str):
        self.trace_path = trace_path

    def poll(self):
        ...
```

Add to `backend/.env.example`:

```dotenv
NEVAM_LIVE_MODE=true
NEVAM_REPLAY_TRACE=traces/hero-corridor.jsonl
```

**Step 4: Build a trace and verify fallback**

Run:

```bash
python3 scripts/build_replay_trace.py
NEVAM_LIVE_MODE=false python3 -m uvicorn backend.api.main:app --reload
```

Expected: the frontend still receives incidents and stage events from replay data.

**Step 5: Commit**

```bash
git add backend/sensors/replay.py scripts/build_replay_trace.py traces/.gitkeep backend/api/main.py backend/.env.example
git commit -m "feat: add replay fallback mode"
```

### Task 13: Add Minimal P1 Generalization Stub

**Files:**
- Create: `backend/playbooks/overnight_watch/README.md`
- Create: `backend/playbooks/overnight_watch/synthetic.py`
- Create: `backend/playbooks/overnight_watch/rules.py`
- Modify: `backend/api/main.py`

**Step 1: Keep the scope intentionally tiny**

The goal is not a second product. The goal is a believable end-cap proof that the loop can run with a different sensor pack.

The stub must be invoked through the same `run_loop()` runner used by the mobility playbook, with the synthetic sensor acting as the Sense-stage input. The point of this stub is to prove the kernel is domain-agnostic. A shortcut path that bypasses the runner invalidates the claim.

Include only:
- one synthetic sensor stream
- one simple anomaly rule
- one summary output
- no verify requirement

**Step 2: Add a simple route or config switch**

Run:

```bash
python3 -m uvicorn backend.api.main:app --reload
```

Expected: a stub run can be triggered without affecting the mobility demo path.

**Step 3: Commit**

```bash
git add backend/playbooks/overnight_watch/README.md backend/playbooks/overnight_watch/synthetic.py backend/playbooks/overnight_watch/rules.py backend/api/main.py
git commit -m "feat: add minimal generalization stub"
```

### Task 14: Final Demo Hardening

**Files:**
- Modify: `docs/plans/2026-04-13-nevam-design.md`
- Create: `docs/plans/2026-04-13-demo-script.md`

**Step 1: Write the rehearsal checklist**

Include:
- camera health check
- GTFS health check
- Google tiles auth check
- LLM provider check
- replay fallback switch check
- 90-second script timing

**Step 2: Run the end-to-end smoke**

Run:

```bash
python3 -m uvicorn backend.api.main:app --reload
cd web && npm run dev
```

Expected: live demo path works; replay fallback also works.

**Step 3: Record exact fallback criteria**

Use:
- live if camera is healthy and incident quality is acceptable
- replay if camera quality is bad or live incident is flat

**Step 4: Save the script**

```md
00:00 World view
00:10 incident promoted
00:20 city cockpit
00:35 brief
00:55 action
01:10 verify
01:20 closing positioning
01:25 one more thing: generalization stub
```

**Step 5: Commit**

```bash
git add docs/plans/2026-04-13-nevam-design.md docs/plans/2026-04-13-demo-script.md
git commit -m "docs: add demo script and hardening checklist"
```

Plan complete and saved to `docs/plans/2026-04-13-nevam-implementation-plan.md`. Two execution options:

**1. Subagent-Driven (this session)** - I dispatch fresh subagent per task, review between tasks, fast iteration

**2. Parallel Session (separate)** - Open new session with executing-plans, batch execution with checkpoints

Which approach?
