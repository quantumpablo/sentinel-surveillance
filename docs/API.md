# Internal API & Data Structures

Reference for developers who want to extend or integrate SENTINEL.

---

## Core Data Structures

### Track Object
```typescript
interface Track {
  cls:    'person' | 'car' | 'truck'  // Detected class
  conf:   number                       // Confidence 0–1
  x:      number                       // Centroid X (display px)
  y:      number                       // Centroid Y (display px)
  w:      number                       // Width (display px)
  h:      number                       // Height (display px)
  frames: number                       // Frames this track has been alive
  trail:  Array<{x: number, y: number}>// Last 30 centroid positions
}

// Accessed via: trackedObjects[id]: Track
```

### Zone
```typescript
interface Zone {
  id:           number
  name:         string           // e.g. "ZONA-01"
  color:        string           // Hex color
  points:       Array<{x,y}>     // Polygon vertices in display-space px
  enabled:      boolean
  breachCount:  number           // Total detections inside this zone
}
```

### Frame Log Entry
```typescript
interface FrameLogEntry {
  frame: number   // Frame index
  ts:    string   // Video timestamp "M:SS"
  p:     number   // Person count
  c:     number   // Vehicle count
  t:     number   // Truck count
  total: number   // p + c + t
}
```

### JSON Export Schema
```typescript
interface ExportData {
  meta: {
    file:        string
    duration:    number          // seconds
    frames:      number
    alerts:      number
    zones:       Array<{ name: string, breaches: number }>
    lineCounter: { in: number, out: number }
  }
  timeline: FrameLogEntry[]
}
```

---

## Key Functions

### `doDetect(): Promise<void>`
Main detection function. Called on each tick. Runs model inference, updates all state, draws to canvases, checks thresholds.

### `renderHeat(W: number, H: number): void`
Renders the current `heatGrid` to `heatCanvas`. Called inside `doDetect()` when `heatmapActive === true`.

### `drawZones(W: number, H: number): void`
Redraws all zones and in-progress zone to `zoneCanvas`. Called after each detection frame and after zone edits.

### `pointInPoly(pt: {x,y}, poly: {x,y}[]): boolean`
Ray-casting point-in-polygon test. Returns `true` if `pt` is inside `poly`.

### `lineSide(a, b, p): 1 | -1`
Returns which side of line AB point P is on. Used for flow counter crossing detection.

### `exportCSV() / exportJSON() / exportReport(): void`
Trigger file download from current in-memory state. Safe to call at any time during or after a session.

### `evLog(msg: string, type: 'info'|'track'|'warn'|'alert'|'zone'): void`
Appends a timestamped entry to the event feed. Max 200 entries (oldest removed).

---

## Constants

```js
const HEAT_W = 80        // Heatmap grid width
const HEAT_H = 45        // Heatmap grid height
const TL_MAX = 180       // Timeline ring buffer size (frames)
const ZONE_COLORS = [    // Palette for successive zones
  '#0af0d8', '#ff3b30', '#ffb020',
  '#22e06a', '#1e7fff', '#bb7dff'
]
const CAR_CLS   = ['car', 'motorcycle', 'bicycle']
const TRUCK_CLS = ['truck', 'bus']
```

---

## Extending the Model

SENTINEL uses COCO-SSD. To swap in a different TensorFlow.js model:

1. Replace the `<script>` CDN tags with your model's loader
2. Update `initModel()` to load your model
3. Update `doDetect()` — replace `model.detect(video)` with your inference call
4. Map your model's output classes to `'person' | 'car' | 'truck'` (or add new categories)
5. Update `COLORS` and `LABELS` objects accordingly

---

## Adding a New Export Format

```js
function exportXLSX() {
  // 1. Build your data structure from frameLog, zones, etc.
  // 2. Create a Blob
  const blob = new Blob([content], { type: 'your/mime' });
  // 3. Trigger download
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'sentinel_data.xlsx';
  a.click();
  evLog('Exported XLSX', 'info');
}
```

Wire it up to a new toolbar button or the CONFIG panel.
