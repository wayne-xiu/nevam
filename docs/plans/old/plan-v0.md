NEVAM: The Citizen's Mission Control for a Smarter City

Hackathon Project Proposal

Team Name: [Your Team Name]
Project Duration: 2 Days
1. Executive Summary

NEVAM (Maven spelled backward) is a civilian inversion of Palantir's Maven Smart System. It is a real-time, AI-powered geospatial intelligence dashboard that fuses scheduled transit data (GTFS), live traffic camera feeds, and advanced computer vision to create a living digital twin of a city's mobility arteries. The system replicates the Maven workflow—Sense, Identify, Assess, Decide, Act—to empower citizens, city planners, and transit advocates with actionable, ground-truth intelligence about the performance of their urban infrastructure.

Built for the Hayden AI and Echo Twin AI judges, NEVAM demonstrates how public data and open-source AI can be harnessed to make the invisible friction of the city visible, creating a transparent, community-driven feedback loop for smarter, safer streets.
2. The "Maven-Inspired" Workflow

We are explicitly modeling our system architecture on the proven operational loop of the Maven Smart System.
Maven Workflow Step	NEVAM Implementation
1. Sensor Fusion	Ingests GTFS-Realtime transit feeds, live traffic camera streams, and public 311 open data.
2. AI-Powered Identification	Uses YOLOv8 and Meta's Segment Anything Model 3.1 (SAM 3.1) to detect, segment, and track vehicles in the camera feed in real time.
3. AI Assessment & Planning	An LLM Agent (via OpenRouter/Claude) analyzes the fused data, comparing scheduled bus locations against actual observed positions to identify anomalies like bus lane blockages, dwell delays, and "ghost buses."
4. Decision Support	A 3D geospatial dashboard (powered by Google Photorealistic 3D Tiles) presents a unified operational picture with automated, natural-language incident reports.
5. Action & Integration	The system generates pre-filled 311 reports and evidence-based advocacy emails that can be sent to city officials with one click.
6. Assessment & Feedback	User confirmations and follow-up camera analysis create a closed feedback loop, verifying if reported issues were resolved.
3. Technical Architecture

We leverage the exact same foundational tools as Bilawal Sidhu's "WorldView" project, augmented with specialized smart city data and AI models.
3.1 Frontend: The "Mission Control" Interface

    3D Visualization Engine: CesiumJS + Google Map Tiles API (Photorealistic 3D Tiles).

        Why this matters: Provides the "wow factor" and spatial context necessary to understand complex urban intersections. This is the civilian equivalent of a military common operational picture.

    2D Fallback Map: MapLibre GL JS with OpenStreetMap vector tiles for rapid data overlays.

3.2 Data Pipelines: The "Sensors"
Sensor Name	Data Source	Purpose
Transit Pulse	GTFS-Realtime Feed (e.g., MTA, SFMTA)	Ground truth for scheduled bus/train locations.
Street Vision	Live Traffic Camera Stream / Pre-recorded Video	Visual observation of actual road conditions.
City Records	Public 311 API / Open Data Portal	Contextual data on existing complaints and infrastructure projects.
3.3 AI Brain: The "Analyst"

    Computer Vision Pipeline:

        YOLOv11 detects objects (cars, buses, trucks, pedestrians) at 30+ FPS.

        SAM 3.1 takes a text prompt (e.g., "the yellow bus at the intersection") and performs precise segmentation and persistent tracking using its new object multiplexing capability.

    LLM Reasoning Agent:

        Model: Claude 3.5 Sonnet or GPT-4o (via OpenRouter).

        Prompt Engineering: The agent receives structured data: "GTFS: Bus 42 at Main & 5th. Camera: SAM tracked a bus stationary for 4 min. A delivery truck is segmented in the bus lane 10m ahead." The agent outputs a human-readable assessment and recommended action.

3.4 Backend Orchestration

    API Layer: FastAPI (Python) to manage data ingestion from GTFS and camera feeds.

    Workflow Automation: n8n (self-hosted) to trigger the AI analysis pipeline on a cron schedule or via webhook when a user requests a "Situation Report."

4. The 2-Day Implementation Plan
Day 1: Foundation & "Sensor Fusion"

    Morning: Provision Google Cloud project. Enable Map Tiles API. Set up CesiumJS boilerplate with a 3D globe centered on a target city (e.g., San Francisco).

    Afternoon: Write Python scripts to fetch and parse GTFS-Realtime data. Render moving bus markers on the 2D map overlay.

    Evening: "Wizard of Oz" AI Prep. Record a 2-minute video of a busy intersection with a bus lane blockage. Process this video offline using a YOLO + SAM 3.1 Colab notebook to generate a JSON file of detected object trajectories. This file will simulate our "live" camera feed for the demo.

Day 2: AI Integration & The Maven Experience

    Morning: Build the LLM Analysis Agent. Create a function that takes the current GTFS position of a selected bus and the nearby object detection data from the JSON file. Craft the system prompt for the "Transit Analyst" persona.

    Afternoon: Assemble the Dashboard UI.

        Sidebar: "Intelligence Feed" displaying LLM-generated alerts (e.g., "⚠️ Bus Lane Violation Detected at Market St").

        Main View: 3D map with GTFS bus markers and a picture-in-picture view of the camera feed with SAM 3.1 segmentation masks overlaid.

        Action Panel: "Generate 311 Report" and "Alert City Council" buttons.

    Evening: Dry Run the Demo Narrative. Ensure the flow from "Click on a stalled bus" -> "AI analyzes scene" -> "Report generated" happens in under 30 seconds.

5. The Live Demo Narrative (60 Seconds)

    *"Welcome to NEVAM. This is a real-time, 3D view of downtown San Francisco, powered by Google's Photorealistic 3D Tiles. The blue icons are the official GTFS locations of Muni buses. Everything looks normal... on paper.*

    Now, let's switch to the 'Street Truth' layer. We are pulling in a live feed from the traffic camera at Market and 5th. Using Meta's Segment Anything Model 3.1, NEVAM is tracking every vehicle in the scene. We've prompted it to 'track the yellow bus.'

    *Watch. The bus has been stationary for over three minutes. The GTFS feed still thinks it's 'on time.' But look at what SAM 3.1 has segmented directly in front of the bus: a delivery truck occupying the red transit-only lane.*

    *This is the 'Maven moment.' I'm pressing 'Analyze Situation.' Our AI agent correlates the sensor data and reports: 'Bus #42 experiencing a 4-minute dwell delay. Root cause: Bus lane obstruction by a segmented delivery vehicle. This is a confirmed transit lane violation.'*

    NEVAM has turned a 'ghost bus' on a map into a verifiable event with a root cause and a recommended action. With one click, I can file a verified 311 report, complete with a screenshot of the SAM segmentation evidence.

    This is the citizen's dashboard for the self-healing city."

6. Alignment with Judges' Interests
Judge's Company Focus	NEVAM's Direct Relevance
Hayden AI (Automated Bus Lane Enforcement)	NEVAM demonstrates a crowd-sourced, low-cost proof-of-concept for identifying the exact problem Hayden AI solves. It visualizes the demand for automated enforcement by showing the real-world impact of violations on transit reliability.
Echo Twin AI (Digital Twin of City Operations)	NEVAM is a lightweight, citizen-facing digital twin. It fuses the "scheduled world" (GTFS) with the "real world" (camera vision) to create a live status check of a city asset. It embodies the concept of a "self-healing infrastructure" by closing the loop between detection and civic action.
7. Budget & Feasibility

    Google Cloud Credits: $200 available.

    Map Tiles API Cost: $0.006 per root tileset request. The first 1,000 requests/month are free. With a 2-day hackathon usage pattern (approx 100 demo loads/refreshes), the cost will be $0.00.

    LLM API Costs: Minimal (approx $0.50 for testing and demo queries using OpenRouter).

    Risk Mitigation: The "Wizard of Oz" JSON video feed ensures the demo runs smoothly regardless of hackathon WiFi reliability.

NEVAM is more than a dashboard; it's a demonstration of how open data, advanced AI, and a Maven-inspired workflow can empower citizens to be active participants in the digital transformation of their cities.