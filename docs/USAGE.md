# Usage Guide

## Basic Workflow

### 1. Load a video
- Drag and drop any video file onto the drop zone
- Or click the drop zone / **CARGAR** button to browse
- Supported formats: MP4, MOV, AVI, WEBM
- The system logs file name, size, resolution and duration automatically

### 2. Start detection
- Click **INICIAR** in the toolbar
- The AI model begins analyzing frames at the configured rate
- Object counts appear in the HUD badges at the bottom of the video
- The timeline chart starts updating in real time

### 3. Read the dashboard
- **Left panel → Stats**: maximum simultaneous counts for each category
- **Left panel → Event Log**: timestamped system events and alerts
- **Right panel → Tracks**: live list of all currently tracked objects
- **Bottom chart**: activity over the last 180 analyzed frames

---

## Using Alert Zones

Alert zones let you define regions of interest. Any object detected inside triggers a breach event.

**To draw a zone:**
1. Make sure a video is loaded
2. Click **ZONA** in the toolbar (or click "Zonas de Alerta" in the left panel)
3. The cursor changes to a crosshair on the video
4. Click to place polygon vertices — you'll see them connect as you go
5. Double-click to close and save the zone

**Managing zones:**
- Open the **ZONAS** tab in the right panel to see all zones
- Each zone shows vertex count and total breach count
- Toggle individual zones on/off with the switch
- Click **LIMPIAR** in the toolbar to remove all zones

> **Tip:** Draw tight zones around entry points, restricted areas, or key infrastructure for precise monitoring.

---

## Using the Flow Counter

The flow counter tracks how many objects cross a defined line, and in which direction.

**To set up a line:**
1. Click **FLUJO** in the toolbar
2. Click once on the video to set the start point
3. Click again to set the end point — the green line appears
4. Counting starts immediately

**Reading counts:**
- The IN/OUT counter appears at the bottom of the video
- IN = objects crossing from one side to the other
- OUT = objects crossing in the opposite direction
- Counts are also shown in the exported data

> **Tip:** Place the line across a gate, doorway, or road to measure pedestrian or vehicle flow.

---

## Heatmap

Click **CALOR** in the toolbar to toggle the thermal heatmap overlay. 

The heatmap accumulates over the entire session — the longer you run detection, the more complete the picture. It does not reset when you pause/resume, only when you click **STOP** or **LIMPIAR**.

**Color scale:**
- 🔵 Blue/dark — low activity
- 🟢 Green — moderate activity  
- 🟡 Yellow — high activity
- 🔴 Red — peak activity

---

## Configuring Alerts

Open the **CONFIG** tab in the right panel.

| Setting | Effect |
|---------|--------|
| **Umbral personas** | Triggers the red alert overlay when N or more persons are in the same frame |
| **Umbral vehículos** | Same but for vehicles (cars + trucks combined) |

When an alert fires:
- Red blinking bar appears on the video
- The ALERTAS indicator in the header turns red
- An event is logged every ~60 frames while active

---

## Exporting Data

Three export formats are available from the toolbar or the CONFIG tab:

### CSV
Best for spreadsheet analysis or BI tools. One row per analyzed frame:
```
Frame, Timestamp, Personas, Vehiculos, Camiones, Total
1, 0:00, 2, 1, 0, 3
2, 0:00, 3, 1, 0, 4
...
```

### JSON
Best for programmatic use or integration with other systems. Includes full metadata, zone breach summaries, and the complete frame timeline.

### Informe TXT
Human-readable mission report. Includes detection maxima, flow counts, zone breach summary, configuration, and the full event log. Suitable for operational briefings or archiving.

---

## Performance Tips

- **Lower analysis speed** (fpsSlider) if the browser feels slow — 5-8 fps is usually sufficient for most scenarios
- **Raise confidence threshold** to reduce false positives in complex scenes
- **Disable trails** if you don't need them — they add canvas drawing overhead
- Best performance in Chrome with hardware acceleration enabled (`chrome://flags/#enable-webgl`)
- For long videos (>30 min), export data periodically as `frameLog` is capped at 5000 entries
