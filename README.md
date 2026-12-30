# Seduhin

Precision coffee brewing recipe generator and calibration engine built with React, TypeScript, and FastAPI.

**Live Application:** [seduhin-app.vercel.app](https://seduhin-app.vercel.app)

## Architecture Overview

```mermaid
flowchart LR
    UI["React + TypeScript + Tailwind<br/>(precision-coffee/frontend)"] -->|"REST /api/*"| API["FastAPI Coffee Engine<br/>(precision-coffee/backend)"]
    API --> ENGINE["Deterministic Recipe Calculator<br/>12 Methods · 17 Grinders · 18 Presets"]
    UI --> TIMER["Interactive Multi-Stage<br/>Brew Timer & Calibration"]
```

## Key Capabilities

- **Multi-Method Recipe Engine:** Supports 12 brewing methods, 17 grinder calibration profiles, and 18 barista presets with taste-based search.
- **Bean-Aware Parameter Calculation:** Computes dose, water temperature, grinder click/setting, and staged pour schedules from origin, process, and roast inputs.
- **Interactive Brew Timer:** Stage-by-stage progress tracking with audio cues for pouring intervals.
- **Automated Taste Calibration:** Adjusts extraction variables based on post-brew sour/bitter feedback and stores local brew history.

## Quick Start

### Prerequisites
- Python `3.10+`
- Node.js `18+`

### Run Locally (Windows PowerShell)
```powershell
cd precision-coffee
.\start.ps1
```

### Run Manually (2 Terminals)
```bash
# Terminal 1 — FastAPI Backend (http://127.0.0.1:8000)
cd precision-coffee/backend
pip install -r requirements.txt
python main.py

# Terminal 2 — Vite + React Frontend (http://localhost:5173)
cd precision-coffee/frontend
npm install
npm run dev
```

## Repository Structure

```text
seduhin/
├── LICENSE                         # MIT License
├── README.md                       # Repository overview
└── precision-coffee/
    ├── backend/                    # FastAPI server, coffee_engine.py, unit tests
    ├── frontend/                   # React + TypeScript + Vite + TailwindCSS UI
    ├── vercel.json                 # Vercel multi-service web/api routing
    └── start.ps1                   # Local one-command launcher
```

## License & Maintainer

Released under the [MIT License](./LICENSE). Maintained by **SLEEPYKOALA** ([@athcode](https://github.com/athcode)).
