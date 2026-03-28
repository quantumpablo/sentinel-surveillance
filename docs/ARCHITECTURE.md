# Architecture

## Overview

SENTINEL is a single-file, client-side web application. All processing happens in the browser — no backend, no network requests during analysis, no data persistence beyond the session.

```
index.html
├── <style>          CSS (variables, layout, components)
├── <body>           HTML structure (shell, panels, canvases)
└── <script>         Application logic (~700 lines JS)
```

---

## Module Breakdown

### 1. Detection Engine
**File:** `index.html` — `doDetect()` function

Runs on every tick defined by `fpsSlider`. Calls `model.detect(video)` and filters predictions by:
- Confidence threshold (`cfSlider`)
- Class membership (person / car-group / truck-group)

Scales bounding box coordinates from video native resolution to canvas display size using `scX / scY` factors.

```
video element → model.detect() → filter → scale → draw + update state
```

### 2. Tracker
**File:** `index.html` — inside `doDetect()`

Simple nearest-centroid tracker. For each detection, finds the closest existing track within 60px. If found, updates it. If not, creates a new track with an incrementing ID.

```js
trackedObjects: {
  [id]: { cls, conf, x, y, w, h, frames, trail: [{x,y}] }
}
```

Tracks are garbage-collected when not matched in a frame.

### 3. Heatmap
**File:** `index.html` — `renderHeat()`

Uses an 80×45 float grid (`heatGrid: Float32Array`). For each detection centroid, a 5×5 Gaussian kernel is added. On render, the grid is normalized, mapped to a thermal color palette, drawn to an offscreen canvas, then upsampled with bilinear interpolation + CSS blur to fill the display canvas.

### 4. Zone Engine
**File:** `index.html` — `saveZone()`, `drawZones()`, `pointInPoly()`

Zones are stored as arrays of `{x, y}` screen-space points. On each detection frame, every detection centroid is tested against every enabled zone using the ray-casting algorithm (`pointInPoly`).

```
zone.points: [{x,y}, ...]   ← screen coordinates at time of drawing
```

> Note: Zone coordinates are in display-space, not video-space. If the window is resized significantly after zone definition, zones may need to be redrawn.

### 5. Flow Counter
**File:** `index.html` — `lineSide()`, line click handlers

Uses the cross-product sign of `(B-A) × (P-A)` to determine which side of the line a point is on. Tracks the previous side for each object ID in `prevCenters`. When side changes, increments IN or OUT.

```js
function lineSide(a, b, p) {
  return ((b.x-a.x)*(p.y-a.y) - (b.y-a.y)*(p.x-a.x)) > 0 ? 1 : -1;
}
```

### 6. Timeline Chart
**File:** `index.html` — `drawTimeline()`

Ring buffer of 180 values per series (persons, vehicles, trucks, total). Drawn as polylines on a `<canvas>` element. Redraws every detection frame.

### 7. Export System
**File:** `index.html` — `exportCSV()`, `exportJSON()`, `exportReport()`

All export functions operate on in-memory state:
- `frameLog[]` — per-frame detection counts (max 5000 entries)
- `zones[]` — zone metadata and breach counts
- `lcIn / lcOut` — flow counter state
- `evFeed` DOM — event log text

---

## Canvas Stack

The video area uses 4 stacked `<canvas>` elements (z-index layering):

| Canvas | z-index | Purpose |
|--------|---------|---------|
| `heatCanvas` | 2 | Heatmap (50% opacity) |
| `detCanvas` | 3 | Bounding boxes + labels + trails |
| `zoneCanvas` | 4 | Zone polygons (pointer-events: none normally) |
| `lineCanvas` | 5 | Flow line (pointer-events: auto when active) |

---

## State Reference

```js
// Detection
let model          // COCO-SSD model instance
let running        // Detection loop active
let frameCount     // Total frames processed

// Tracking
let trackedObjects // {[id]: track}
let nextId         // Auto-increment track ID
let prevCenters    // {[id]: {x,y,side}} for line crossing

// Heatmap
let heatGrid       // Float32Array(HEAT_W * HEAT_H)

// Zones
let zones          // [{id, name, color, points, enabled, breachCount}]
let zonePoints     // In-progress polygon vertices

// Line counter
let lineStart      // {x, y}
let lineEnd        // {x, y}
let lcIn, lcOut    // Crossing counts

// Timeline
let tlP, tlC, tlT, tlTot  // Ring buffers (max 180)

// Export
let frameLog       // [{frame, ts, p, c, t, total}] max 5000
```
