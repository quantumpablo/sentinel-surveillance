# SENTINEL — Urban Surveillance Platform

<div align="center">

![SENTINEL](https://img.shields.io/badge/SENTINEL-v4.1-0af0d8?style=for-the-badge&labelColor=04080c)
![Status](https://img.shields.io/badge/STATUS-OPERATIONAL-22e06a?style=for-the-badge&labelColor=04080c)
![License](https://img.shields.io/badge/LICENSE-MIT-1e7fff?style=for-the-badge&labelColor=04080c)
![No Backend](https://img.shields.io/badge/NO_BACKEND-100%25_CLIENT-ffb020?style=for-the-badge&labelColor=04080c)

**Professional aerial video analysis platform for urban surveillance, security operations and infrastructure monitoring.**

[Features](#features) · [Quick Start](#quick-start) · [Tools](#tools) · [Export](#export) · [Docs](#documentation)

</div>

---

## Overview

SENTINEL is a browser-based, zero-dependency surveillance analysis platform built for security professionals, urban planners, and operations teams. Drop in any drone or aerial video and get real-time AI-powered object detection, heatmaps, configurable alert zones, and bidirectional flow counting — all running locally in your browser with no data leaving your machine.

Built on **TensorFlow.js + COCO-SSD**, it runs entirely client-side. No server. No cloud. No setup.

```
┌─────────────────────────────────────────────────┐
│  VIDEO INPUT  →  AI DETECTION  →  ANALYSIS      │
│                                                  │
│  DJI / Any drone  COCO-SSD     Heatmap           │
│  MP4, MOV, AVI    MobileNetV2  Alert Zones       │
│  WEBM             10-20 FPS    Flow Counter      │
│                                ─────────────     │
│                                CSV / JSON / TXT  │
└─────────────────────────────────────────────────┘
```

---

## Features

| Module | Description |
|--------|-------------|
| **AI Detection** | Real-time detection of persons, vehicles and trucks with confidence scoring |
| **Persistent Tracking** | Each object gets a unique ID maintained across frames with X/Y position history |
| **Heatmap** | Cumulative thermal activity map (blue → cyan → green → yellow → red) |
| **Alert Zones** | Draw custom polygons on the video frame. System detects intrusions in real time |
| **Flow Counter** | Draw a line across any passage to count bidirectional traffic (IN / OUT) |
| **Motion Trails** | Visual movement trails per tracked object |
| **Timeline Chart** | Real-time activity graph for persons, vehicles and trucks over last 180 frames |
| **Density Analysis** | Cumulative density map + per-category distribution bars |
| **Alert Thresholds** | Configurable person and vehicle count thresholds with visual alerts |
| **Data Export** | Frame-by-frame CSV, structured JSON, and full mission report TXT |

---

## Quick Start

### Option 1 — Open directly (no install)

```bash
git clone https://github.com/quantumpablo/sentinel-surveillance.git
cd sentinel-surveillance
# Open index.html in Chrome or Firefox
open index.html
```

> ⚠️ **Chrome recommended.** Some browsers restrict local file access for video. If you have issues, use Option 2.

### Option 2 — Local server (recommended)

```bash
git clone https://github.com/quantumpablo/sentinel-surveillance.git
cd sentinel-surveillance

# Python 3
python3 -m http.server 8080

# Node.js
npx serve .

# Then open: http://localhost:8080
```

### Option 3 — GitHub Pages

Fork this repo, go to **Settings → Pages → Deploy from branch `main`**, and access at:
```
https://quantumpablo.github.io/sentinel-surveillance/
```

---

## Tools

### Detection
The core engine runs COCO-SSD (MobileNetV2 backbone) via TensorFlow.js. Detects:
- **Persons** — cyan bounding boxes
- **Vehicles** (car, motorcycle, bicycle) — blue bounding boxes  
- **Trucks / Buses** — amber bounding boxes

Configurable confidence threshold (20–95%) and analysis speed (1–20 fps).

### Heatmap
Accumulates detection centroids over the entire session using a Gaussian kernel spread across an 80×45 grid. Rendered with bilinear upsampling and a 10px blur for smooth thermal visualization. Toggle on/off at any time without losing accumulated data.

### Alert Zones
1. Click **ZONA** in the toolbar (or select from left panel)
2. Click on the video to place polygon vertices
3. Double-click to close the polygon
4. The system highlights any detection centroid inside the polygon
5. Intrusion count is tracked per zone

Multiple zones supported with distinct colors. Each zone can be individually enabled/disabled from the **ZONAS** tab.

### Flow Counter
1. Click **FLUJO** in the toolbar
2. Click once to set line start, again to set line end
3. The system tracks each object ID and detects direction of crossing
4. IN / OUT counts displayed in real time

Uses persistent object IDs to avoid double-counting the same object.

### Tracking Panel
The **TRACKS** tab shows all currently visible objects with:
- Unique ID, class label, confidence score
- Real-time X/Y centroid position
- Number of frames the object has been visible
- Confidence bar

---

## Export

| Format | Content | Use case |
|--------|---------|----------|
| **CSV** | Frame, Timestamp, Persons, Vehicles, Trucks, Total | Data analysis, Excel, BI tools |
| **JSON** | Full metadata + per-frame timeline + zone summary + flow counts | System integration, APIs |
| **TXT Report** | Human-readable mission report with event log | Briefings, documentation |

### JSON structure
```json
{
  "meta": {
    "file": "mission_001.mp4",
    "duration": 120.5,
    "frames": 1204,
    "alerts": 3,
    "zones": [{ "name": "ZONA-01", "breaches": 12 }],
    "lineCounter": { "in": 34, "out": 29 }
  },
  "timeline": [
    { "frame": 1, "ts": "0:00", "p": 2, "c": 1, "t": 0, "total": 3 }
  ]
}
```

---

## Configuration

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Confidence | 20–95% | 55% | Minimum detection confidence |
| Analysis speed | 1–20 fps | 10 fps | Detection frequency |
| Person threshold | 1–30 | 5 | Alert when N or more persons detected |
| Vehicle threshold | 1–20 | 3 | Alert when N or more vehicles detected |
| Bounding boxes | on/off | on | Show/hide detection boxes |
| Labels | on/off | on | Show/hide class labels with ID and confidence |
| Trails | on/off | off | Show motion trails per object |
| Persistent IDs | on/off | on | Show unique object IDs on labels |

---

## Documentation

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — System architecture and module breakdown
- [`docs/USAGE.md`](docs/USAGE.md) — Detailed usage guide with workflows
- [`docs/API.md`](docs/API.md) — Internal state and data structures reference

---

## Browser Compatibility

| Browser | Support | Notes |
|---------|---------|-------|
| Chrome 90+ | ✅ Full | Recommended |
| Firefox 88+ | ✅ Full | — |
| Edge 90+ | ✅ Full | — |
| Safari 15+ | ⚠️ Partial | Some video formats may not load |

**Requirements:** WebGL enabled (for TensorFlow.js GPU acceleration)

---

## Tech Stack

- **TensorFlow.js** `4.15.0` — ML inference in the browser
- **COCO-SSD** `2.2.3` — Object detection model (MobileNetV2 backbone)
- **IBM Plex Mono / Condensed** — Typography
- **Vanilla JS / HTML5 Canvas** — Zero framework dependencies

---

## License

MIT © 2024 quantumpablo

---

<div align="center">
<sub>SENTINEL — Built for professionals who need answers from aerial footage, fast.</sub>
</div>
