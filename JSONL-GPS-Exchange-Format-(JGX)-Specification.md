# 🛰️ JSONL GPX Exchange Format Specification (v0.1)

A streaming-friendly, line-delimited JSON format for recording GPS waypoints and multi-segment tracks. Designed for low-memory ingestion, 
deterministic reconstruction to GPX 1.1, and seamless integration with analytical tooling (Pandas, DuckDB, Polars).

---

## 📋 Table of Contents
1. [Overview](#1-overview)
2. [JSON Schema Definition](#2-json-schema-definition)
3. [Field Reference](#3-field-reference)
4. [Multi-Track & Segment Semantics](#4-multi-track--segment-semantics)
5. [The `_ext` Extension Mechanism](#5-the-_ext-extension-mechanism)
6. [Example JSONL Payload](#6-example-jsonl-payload)
7. [Loading & Processing in Pandas](#7-loading--processing-in-pandas)
8. [Reconstruction to GPX 1.1](#8-reconstruction-to-gpx-11)
9. [Validation & Production Best Practices](#9-validation--production-best-practices)
10. [Version History](#10-version-history)

---

## 1. Overview
GPX-JSONL standardizes GPS telemetry ingestion by:
- Encoding exactly **one geographic point per line**
- Supporting **unlimited tracks**, each with **multiple segments**
- Using explicit `track_id` and `segment_index` fields for deterministic grouping
- Providing a flat, schema-stable `_ext` object for arbitrary sensor/device metadata
- Guaranteeing lossless round-trip conversion to standard GPX 1.1

---

## 2. JSON Schema Definition
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["type", "lat", "lon", "ele", "time", "name", "cmt", "desc", "track_id", "segment_index"],
  "properties": {
    "type": { "type": "string", "enum": ["waypoint", "track_point"] },
    "lat": { "type": "number", "minimum": -90.0, "maximum": 90.0 },
    "lon": { "type": "number", "minimum": -180.0, "maximum": 180.0 },
    "ele": { "type": ["number", "null"] },
    "time": { "type": ["string", "null"], "format": "date-time" },
    "name": { "type": ["string", "null"] },
    "cmt": { "type": ["string", "null"] },
    "desc": { "type": ["string", "null"] },
    "track_id": { 
      "type": ["string", "null"],
      "description": "Stable identifier for the track session. null for waypoints."
    },
    "segment_index": { 
      "type": ["integer", "null"],
      "minimum": 0,
      "description": "0-based segment counter within a track_id. Resets per track. null for waypoints."
    },
    "_ext": {
      "type": ["object", "null"],
      "description": "Optional flat key-value object for arbitrary point-level metadata."
    }
  },
  "additionalProperties": false
}
```

---

## 3. Field Reference

| Field             | Type              | Required | Description                                                                 |
|-------------------|-------------------|----------|-----------------------------------------------------------------------------|
| `type`            | `"waypoint"`\|"track_point" | ✅        | Discriminator for record category                                           |
| `lat` / `lon`     | number            | ✅        | WGS84 decimal degrees. 6–7 decimals recommended (~10–11 cm precision)       |
| `ele`             | number \| null    | Optional | Elevation in meters. `null` if unavailable                                  |
| `time`            | string \| null    | Optional | ISO 8601 UTC timestamp (`YYYY-MM-DDTHH:MM:SSZ`). `null` if unavailable      |
| `name` / `cmt`/`desc` | string \| null | Optional | Maps to GPX `<name>`, `<cmt>`, `<desc>`                                     |
| `track_id`        | string \| null    | ✅        | Session identifier. `null` for waypoints. Use URL-safe alphanumeric + `_`   |
| `segment_index`   | integer \| null   | ✅        | 0-based segment counter. Starts at `0` per `track_id`. `null` for waypoints |
| `_ext`            | object \| null    | Optional | Flat metadata dictionary (e.g., HR, speed, device metrics). See §5         |

---

## 4. Multi-Track & Segment Semantics

1. **Interleaving is fully supported**: Points from different `track_id`s may appear in any order. Global line order represents recording/streaming 
sequence.
2. **Segment indices are local**: Every new `track_id` must start with `segment_index: 0`. Increments only apply within the same `track_id`.
3. **Waypoints are global**: Carry `track_id: null` and `segment_index: null`. They do not belong to or break segments.
4. **Reconstruction ordering**: Within each `(track_id, segment_index)` group, points must be sorted by `time`. If `time` is `null`, fallback to 
original file line order.
5. **No inline track metadata**: Track-level `<name>`, `<desc>`, or routing data belong in a companion manifest or database, not the point stream.

---

## 5. The `_ext` Extension Mechanism

### Purpose
- Maintain schema stability across device upgrades or sensor additions
- Avoid sparse columns in analytical pipelines
- Allow parsers to ignore unknown keys gracefully

### Rules
- Must be a **flat JSON object** (no nested objects/arrays)
- Use `snake_case` + unit suffixes: `hr_bpm`, `speed_ms`, `baro_hpa`, `sat_count`
- May be omitted entirely or set to `null` if no extensions apply
- Core parsers must ignore unrecognized keys; custom consumers may filter explicitly

### Example `_ext` Payloads
```json
"_ext": {"sat_count": 8, "hdop": 0.9, "hr_bpm": 142}
"_ext": {"speed_ms": 3.1, "cadence_rpm": 85, "battery_pct": 72}
```

---

## 6. Example JSONL Payload
```jsonl
{"type":"waypoint","lat":47.0500,"lon":8.3000,"ele":450.0,"time":"2024-06-15T09:55:00Z","name":"Park 
Entrance","cmt":null,"desc":null,"track_id":null,"segment_index":null}
{"type":"track_point","lat":47.0510,"lon":8.3010,"ele":452.1,"time":"2024-06-15T10:00:00Z","name":null,"cmt":null,"desc":null,"track_id":"run_mornin{"type":"track_point","lat":47.0510,"lon":8.3010,"ele":452.1,"time":"2024-06-15T10:00:00Z","name":null,"cmt":null,"desc":null,"track_id":"run_morning","segment_index":0,"_ext":{"sat_count":7,"hr_bpm":138}}
{"type":"track_point","lat":47.0520,"lon":8.3020,"ele":455.3,"time":"2024-06-15T10:01:00Z","name":null,"cmt":null,"desc":null,"track_id":"run_mornin{"type":"track_point","lat":47.0520,"lon":8.3020,"ele":455.3,"time":"2024-06-15T10:01:00Z","name":null,"cmt":null,"desc":null,"track_id":"run_morning","segment_index":0}
{"type":"track_point","lat":47.0530,"lon":8.3030,"ele":458.0,"time":"2024-06-15T10:05:00Z","name":null,"cmt":null,"desc":null,"track_id":"bike_after{"type":"track_point","lat":47.0530,"lon":8.3030,"ele":458.0,"time":"2024-06-15T10:05:00Z","name":null,"cmt":null,"desc":null,"track_id":"bike_afternoon","segment_index":0,"_ext":{"speed_ms":4.2}}
{"type":"track_point","lat":47.0525,"lon":8.3028,"ele":457.5,"time":"2024-06-15T10:02:00Z","name":null,"cmt":null,"desc":null,"track_id":"run_mornin{"type":"track_point","lat":47.0525,"lon":8.3028,"ele":457.5,"time":"2024-06-15T10:02:00Z","name":null,"cmt":null,"desc":null,"track_id":"run_morning","segment_index":1}
{"type":"waypoint","lat":47.0540,"lon":8.3040,"ele":null,"time":"2024-06-15T10:10:00Z","name":"Checkpoint 
B","cmt":null,"desc":null,"track_id":null,"segment_index":null}
```

---

## 7. Loading & Processing in Pandas

### ⚠️ Common Pitfall
`df["_ext"].apply(pd.Series)` causes O(N) Python loops, memory spikes, and row misalignment when `_ext` is missing.

### ✅ Production-Ready Pattern
```python
import pandas as pd
import numpy as np

def load_gpx_jsonl(filepath, chunksize=50_000):
    chunks = []
    for chunk in pd.read_json(filepath, lines=True, chunksize=chunksize):
        # 1. Extract & validate dicts
        raw_ext = [x for x in chunk["_ext"] if isinstance(x, dict)]
        
        # 2. Vectorized flattening (C-level optimized)
        ext_df = pd.DataFrame(raw_ext).reindex(index=chunk.index, fill_value=np.nan)
        ext_df.columns = [f"ext_{c}" for c in ext_df.columns]
        
        # 3. Drop raw _ext & concat
        chunk_out = pd.concat([chunk.drop(columns=["_ext"]), ext_df], axis=1)
        chunks.append(chunk_out)
        
    return pd.concat(chunks, ignore_index=True)

df = load_gpx_jsonl("gps_stream.jsonl")
```

### 💡 Performance Tips
| Scenario | Recommendation |
|----------|----------------|
| File > 2GB | Use `chunksize=50_000`–`100_000` |
| Sparse `_ext` keys | Convert to sparse arrays: `df[cols] = df[cols].astype(pd.SparseDtype("float64", np.nan))` |
| Only need specific sensors | Filter at extraction: `[ {k:v for k,v in d.items() if k in TARGET_KEYS} for d in raw_ext ]` |
| SQL-like queries | Skip Pandas entirely → use DuckDB: `duckdb.query("SELECT *, ext.hr_bpm FROM read_json_auto('gps.jsonl', format='json')")` |

---

## 8. Reconstruction to GPX 1.1

```python
from collections import defaultdict
import xml.etree.ElementTree as ET

waypoints = []
tracks = defaultdict(lambda: defaultdict(list))

for _, row in df.iterrows():
    if row["type"] == "waypoint":
        waypoints.append(row)
    else:
        tracks[row["track_id"]][row["segment_index"]].append(row)

# Sort segments & points deterministically
for tid in tracks:
    for seg in tracks[tid]:
        tracks[tid][seg].sort(key=lambda p: p.get("time") or "")

# Emit GPX (simplified structure mapping)
gpx = ET.Element("gpx", attrib={"version":"1.1","creator":"jsonl-converter"})

# Waypoints
wpt_elem = ET.SubElement(gpx, "wpts")
for wp in waypoints:
    pt = ET.SubElement(wpt_elem, "wpt", attrib={"lat":str(wp["lat"]),"lon":str(wp["lon"])})
    if wp.get("time"): ET.SubElement(pt, "time").text = wp["time"]
    if wp.get("name"): ET.SubElement(pt, "name").text = wp["name"]

# Tracks
trk_elem = ET.SubElement(gpx, "trks")
for tid, segments in sorted(tracks.items()):
    trk = ET.SubElement(trk_elem, "trk")
    ET.SubElement(trk, "name").text = tid
    for seg_idx in sorted(segments):
        seg = ET.SubElement(trk, "trkseg")
        for pt_data in segments[seg_idx]:
            trkpt = ET.SubElement(seg, "trkpt", attrib={"lat":str(pt_data["lat"]),"lon":str(pt_data["lon"])})
            if pt_data.get("time"): ET.SubElement(trkpt, "time").text = pt_data["time"]
            if pt_data.get("ele") is not None: ET.SubElement(trkpt, "ele").text = str(pt_data["ele"])
```

> 🔹 `_ext` fields are dropped during standard GPX export unless explicitly mapped to namespaces like `gpxtpx:` or `tracks:`.

---

## 9. Validation & Production Best Practices

| Category | Rule |
|----------|------|
| **Coordinates** | `lat ∈ [-90, 90]`, `lon ∈ [-180, 180]`. Never `null` or missing |
| **Timestamps** | ISO 8601 with timezone (`Z` or `±HH:MM`). Parsers should reject ambiguous formats |
| **Track IDs** | URL-safe, lowercase, alphanumeric + `_`. Max 64 chars recommended |
| **File Encoding** | UTF-8 without BOM. Unix line endings (`\n`) preferred |
| **Write-Time Validation** | Reject if `additionalProperties` exist or types mismatch. Log/drop malformed lines instead of crashing stream |
| **Precision** | 6 decimal places ≈ 11cm. Avoid floating-point drift by serializing with `round(coord, 6)` |

---

## 10. Version History
| Version | Changes |
|---------|---------|
| `v0.1`  | Initial version. Jul 2026 |
