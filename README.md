# AirGrid — Community Environmental Intelligence & Early Warning

> 🏆 **Winner — 1st Place, Clean Air & Climate Resilience Track**  
> **Google Cloud Build with AI: Code for Communities (Second Edition · Google / Hack2Skill)**

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-airgrid.onrender.com-brightgreen?style=for-the-badge)](https://airgrid.onrender.com/)
[![Demo Video](https://img.shields.io/badge/▶_Demo_Video-YouTube-red?style=for-the-badge&logo=youtube)](https://youtu.be/-AMg8rKNaAU)

Hyperlocal pollution intelligence before exposure: fusing citizen reports, satellite aerosol observations, ground sensors, and wind vectors into actionable community defense.

---

## The Problem

India has **about 645** continuous ambient air quality stations (CAAQMS) covering **1.4 billion** people. Monitors are concentrated in urban centers, leaving wide geographic gaps across peri-urban industrial belts, highways, and rural corridors. Episodic pollution events (illegal waste burning, intermittent furnace venting, crop residue smoke) often disperse within hours—before a distant monitor detects them or averages them out.

The signals needed to spot these events exist across disconnected systems: citizens see smoke first-hand, Sentinel-5P satellites capture aerosol anomalies, and OpenAQ/CPCB stations track PM2.5 where monitors exist. What's missing is a **fusion and decision layer** that brings these streams together on one live map while explicitly accounting for sensor-coverage gaps.

---

## What AirGrid Does

One continuous loop: **Observe → Fuse → Classify → Forecast → Alert → Verify → Act.**
<img width="1238" height="763" alt="image" src="https://github.com/user-attachments/assets/701dff98-66ba-4255-93bf-5e8121897fd0" />


| Capability | How It Works |
| :--- | :--- |
| 🎙️ **Multi-lingual citizen reporting** | Photo, text, and voice input in **Hindi, Malayalam, Tamil, Bengali, and English**. Browser Web Speech API (`SpeechRecognition`) converts speech to text; **Gemini (`gemini-3-flash-preview` default)** translates, classifies pollution type, extracts location hints, and scores smoke/haze in uploaded photos asynchronously after persisting the report. |
| 🛰️ **Satellite aerosol fusion** | **Sentinel-5P OFFL** absorbing aerosol index (`COPERNICUS/S5P/OFFL/L3_AER_AI`) via **Google Earth Engine**. Seeded demo cells use preset overrides; elsewhere, cells report explicit `no data` if Earth Engine is disabled or returns no observations (no fabricated scores). |
| 📡 **Ground sensor integration** | Live PM2.5 from **OpenAQ v3** with circuit-breaker throttling and CPCB-calibrated mock station fallback when no API key is configured or rate limits hit. |
| 🔬 **Evidence-fusion hotspot engine** | Six-factor weighted confidence scoring over **Uber H3 Resolution 7 (~5.16 km²)** hexagons (satellite `0.24` · citizen `0.24` · sensor `0.20` · historical deviation `0.16` · weather `0.10` · coverage uncertainty `0.06`), using hourly Z-scores against 14-day baselines. |
| 🟣 **Hidden Hotspot detection** | When strong citizen reports + satellite signal (or ≥3 corroborating reports) coincide inside an H3 cell with no nearby ground sensor in the active grid, AirGrid surfaces it as a **Hidden Hotspot** instead of treating missing data as clean air. |
| 🌬️ **Wind-aware plume forecasting** | **Open-Meteo** wind vectors (with deterministic offline fallback) × **LightGBM** 12–24 hour PM2.5 forecasting. Models downwind H3 rings and estimates exposed population, schools, and clinics using our synthetic demographic model. |
| 🚨 **Role-based action queue** | Citizen, Verifier, Authority, Researcher, and BRICS Coordinator views. Verifiers review evidence bundles and acknowledge zones; Authorities issue public health advisories (with printable A4 PDF incident reports) and full audit trails. |
| 🌍 **BRICS federation protocol** | Interoperable `brics.v1` REST endpoints for cross-border hotspot exchange, shared predictive model registry, and resource coordination requests, populated in the UI with clearly labeled simulated demo payloads (`EastAsia-PlumeNet-Demo`, `IndoGangetic-Fusion-Demo`, etc.). |

---

## Demo Scenario

AirGrid's seeded demo covers 5 Indian regions (Delhi-NCR, Kochi/Kerala, Mumbai, Bengaluru, Kolkata) with 13 pre-scripted citizen reports across 5 clusters, plus simulated BRICS partner payloads:

| Metric | Baseline Monitoring Concept | Seeded Demo Scenario |
| :--- | :--- | :--- |
| Pollution visibility outside station cells | Only cells near active CAAQMS/OpenAQ monitors | **Citizen + preset satellite fusion** highlights unmonitored H3 gaps |
| Ingestion-to-queue workflow | Fragmented grievance portals & delayed summaries | **Immediate report persistence** with background Gemini classification (~2–3s typical photo/text processing) |
| Sensor-blind zones in demo | 0 flagged without ground sensor | **Demo Hidden Hotspots** surfaced via citizen + preset satellite convergence |
| Downwind exposure estimate | None | **12-hour forecast** + modeled downwind H3 corridor & synthetic school/hospital counts |
| Citizen voice input | English-only forms | **4 Indian languages + English** (browser speech-to-text + Gemini translation/classification) |

> **Note on real-world stations vs. demo cells:** Major industrial corridors such as Peenya (Bengaluru), Howrah (Kolkata), and Eloor (Kerala) have CPCB monitoring/daily AQI coverage in reality (and Peenya and Howrah are sensor-covered in our demo station grid too). In the demo scenario, unmonitored cells such as an unmonitored H3 cell east of Noida (`873da1068ffffff`) and an Eloor grid cell without a co-located station in our sparse mock list demonstrate how AirGrid flags sub-district blind spots between fixed stations.

---

## Why the AI is Defensible

Every quantitative score on the map comes from **deterministic engines we wrote and tested**—evidence-fusion scoring (`hotspot_detection.py`), autoregressive forecasting (`forecast.py`), downwind propagation (`propagation.py`), and synthetic demographic estimation (`impact_engine.py`). Confidence scores are transparent weighted sums, not black-box probabilities.

**Gemini handles unstructured synthesis and triage:**
- Regional text / browser voice transcripts → English translation + structured pollution metadata (`TextAnalysis`)
- Citizen photos → visual smoke/haze evidence extraction (`PhotoAnalysis`)
- Fused cell metrics → concise incident narrative and draft advisory proposals (`EvidenceAnalysis`)

AI proposals are **never auto-published**. Advisory text requires explicit human authorization from an Authority account before issuance.

---

## System Architecture

```mermaid
flowchart TD
    A["Citizen Reports<br/>(Browser Voice-to-Text / Photo / Text in Hindi,<br/>Malayalam, Tamil, Bengali, English)"]

    B["Google Gemini (gemini-3-flash-preview)<br/>(Translation · Image Severity ·<br/>Structured Incident Extraction & Draft Advisories)"]

    C["Sentinel-5P OFFL / Earth Engine<br/>(Aerosol Index or Explicit No Data)"]

    D["OpenAQ v3 / Demo Sensor Grid<br/>(Hourly PM2.5 Readings)"]

    E["Spatial H3 Hexagonal Grid<br/>(Resolution 7, ~5.16 km²)"]

    F["Evidence-Fusion Engine & LightGBM Forecast<br/>• 6-factor weighted confidence scoring<br/>• Z-score anomaly detection vs 14-day baseline<br/>• Wind-aware 12h plume propagation (Open-Meteo)"]

    G["Firebase Firestore<br/>(Real-time sync, local JSON fallback)"]

    H["Role-Based Workflows"]

    I["Citizen<br/>(Reports & public status)"]

    J["Verifier<br/>(Evidence review, field dispatch)"]

    K["Authority<br/>(Advisories, A4 PDF report, audit trail)"]

    A --> B

    B --> E
    C --> E
    D --> E

    E --> F
    F --> G
    G --> H

    H --> I
    H --> J
    H --> K
```

### Technology Stack

| Technology | Role | How Used |
| :--- | :--- | :--- |
| **Google Gemini (`gemini-3-flash-preview`)** | Translation, structured text classification, photo haze scoring, evidence summarization | Bounded async pipeline with fallback candidates (`gemini-3.1-flash-lite-preview`), single-flight coalescing, and honest `unavailable` fallbacks |
| **Google Earth Engine** | Sentinel-5P OFFL (`COPERNICUS/S5P/OFFL/L3_AER_AI`) retrieval | Optional live orbital aerosol check over H3 cells (`no data` when disabled/unavailable; demo cells use preset overrides) |
| **Firebase Firestore** | State persistence (reports, incidents, alerts, federation events) | Real-time cloud persistence with fast automatic fallback to local `data/demo_state.json` |
| **Leaflet + OpenStreetMap** | Interactive geospatial command map | Canvas-accelerated H3 hex rendering, downwind plume corridors, and OpenAQ station markers |
| **Render (Live) & Docker** | Production deployment | Hosted live on **Render** (`render.yaml`, `airgrid.onrender.com`); multi-stage `Dockerfile` also supports **Google Cloud Run** |

---

## Data Methodology

Because real-time hyperlocal episodic incident datasets are not publicly available in unified form, the seeded demo uses transparent synthetic and preset data alongside live API integrations:

- **Citizen reports**: 13 pre-scripted demo reports across 5 Indian regions in Hindi, Malayalam, Marathi, Kannada, Bengali, and English (`demo_scenario.py`), while the live voice input dropdown supports Hindi, Malayalam, Tamil, Bengali, and English.
- **Sensor grid**: OpenAQ v3 live integration with rate-limit circuit breakers and a 20-station CPCB-style mock grid fallback (`openaq_client.py`).
- **Satellite imagery**: Seeded demo hotspots include preset satellite scores (`preset_demo`). Non-demo cells query Earth Engine OFFL when enabled and return `no data` otherwise (`main.py`).
- **Historical baselines**: 14 days of deterministic synthetic hourly PM2.5 (`historical_data.py`) used for Z-score anomaly comparison and LightGBM training.
- **Demographics**: Population, school, and hospital counts are heuristic estimates generated from distance to major Indian urban centers (`impact_engine.py`), not real OSM/government facility records.
- **BRICS federation**: Functional `brics.v1` endpoints seeded with clearly labeled simulated demo models and resource requests (`demo_scenario.py`).

All seeded demo reports are tagged `is_demo: true`.

---

## Getting Started

```bash
git clone https://github.com/AthulRm18/airgrid.git
cd airgrid/backend

cp .env.example .env
# Fill in: GEMINI_API_KEY (required for live AI), OPENAQ_API_KEY (optional)

pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

In a second terminal:
```bash
cd airgrid/frontend
npm install
npm run dev
# Open http://localhost:5173
```

| Script / Endpoint | Purpose |
| :--- | :--- |
| `python -m unittest discover -s tests` (in `backend/`) | Run backend unit test suite |
| `python scratch/system_audit.py` | Integration check across health, sensors, hotspots, evidence, forecasts |
| `POST /api/demo/seed` | Seed the 5-region demo scenario & simulated BRICS payloads |
| `GET /api/data-sources` | Inspect live vs. mock/no-data status of integrations |

### Environment Variables

| Variable | Required | Description |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | ✅ | Google AI Studio API key |
| `GEMINI_MODEL` | — | Default: `gemini-3-flash-preview` |
| `OPENAQ_API_KEY` | — | OpenAQ v3 key (falls back to mock grid) |
| `USE_EARTH_ENGINE` | — | `true` to enable Sentinel-5P OFFL Earth Engine lookup |
| `FIREBASE_CREDENTIALS` | — | Path or JSON for Firestore service account (falls back to local JSON) |
| `DEMO_AUTO_SEED` | — | `true` to auto-seed demo data when DB is empty |

---

## Deployment

### Render (Current Live Deployment)
Live instance runs on Render via [`render.yaml`](render.yaml) using the multi-stage [`Dockerfile`](Dockerfile) (`GEMINI_API_KEY`, `FIREBASE_SERVICE_ACCOUNT_JSON`, `DEMO_AUTO_SEED=true`).

### Google Cloud Run (Supported Container Target)
```bash
gcloud builds submit --tag gcr.io/YOUR_PROJECT_ID/airgrid
gcloud run deploy airgrid \
  --image gcr.io/YOUR_PROJECT_ID/airgrid \
  --platform managed --region asia-south1 \
  --allow-unauthenticated \
  --set-env-vars GEMINI_API_KEY="your_key",DEMO_AUTO_SEED="true"
```

---

## Fits the Existing Stack — a Decision Layer, Not a Replacement

India's monitoring ecosystem already collects ground station readings (CPCB/CAAQMS) and satellite observations (Sentinel-5P). AirGrid acts as a **fusion and triage layer** on top of those streams:
- **Ingest**: Ground sensors via OpenAQ, satellite via Earth Engine, citizen reports via browser voice/photo/text + Gemini.
- **Fuse**: Uber H3 Res 7 aligns all available signals and flags missing-sensor blind spots explicitly.
- **Act**: Role-based verification, printable A4 incident reports, and human-approved advisories.

---

## License & Ethics

Released under the [MIT License](LICENSE). All AI-generated advisories require explicit human authorization before issuance, missing satellite or sensor signals are surfaced transparently instead of fabricated, and synthetic/demo datasets are explicitly labeled.

**Built by**: *Team Infinite Loops - Athul R Mohan & Gourinath Sunil*
