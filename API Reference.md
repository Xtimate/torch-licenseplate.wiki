# API Reference

Base URL: `https://your-domain.com`

All endpoints except `/health` and `/history` accept
`multipart/form-data` with a `file` field.
Rate limits are per IP address.

---

## Health

### `GET /health`

Returns component status. Use this to verify the API is up
and models are loaded.

**Response `200`:**
```json
{
  "status": "ok",
  "components": {
    "detector": "ok",
    "recognizer": "ok"
  }
}
```

Returns `503` with `"status": "degraded"` if a model failed
to load.

---

## Detection

### `POST /detect`
Rate limit: 20/minute

Takes a full image and returns bounding boxes for any license
plates found.

**Request:** `multipart/form-data`, field `file` — any image.

**Response:**
```json
[
  {
    "x1": 122, "y1": 110,
    "x2": 1382, "y2": 461,
    "conf": 0.84
  }
]
```

Empty array if no plates detected.

---

## Recognition

### `POST /recognize`

Takes a pre-cropped plate image and returns the recognized text.
Expects the plate to fill most of the frame — use `/pipeline`
if you're starting from a full image.

**Request:** `multipart/form-data`, field `file` — cropped plate image.

**Response (accepted):**
```json
{
  "text": "PG589G",
  "confidence": 0.76,
  "char_confidences": [0.81, 0.74, 0.69, 0.88, 0.72, 0.79],
  "valid_format": true,
  "country": "NL"
}
```

**Response (rejected):**
```json
{
  "text": null,
  "confidence": 0.42,
  "reason": "confidence 0.420 below threshold 0.500"
}
```

If the plate is on the watchlist, the response also includes:
```json
{
  "watchlist_hit": true,
  "watchlist_notes": "stolen vehicle"
}
```

---

## Pipeline

### `POST /pipeline`
Rate limit: 10/minute

Detect + recognize in one shot. Takes a full image, returns
all recognized plates with their bounding boxes.

**Request:** `multipart/form-data`, field `file` — any image.

**Response:**
```json
[
  {
    "text": "PG589G",
    "confidence": 0.76,
    "valid_format": true,
    "country": "NL",
    "x1": 122, "y1": 110,
    "x2": 1382, "y2": 461,
    "conf": 0.84
  }
]
```

Empty array if no plates found or all rejected.

### `POST /pipeline/batch`
Rate limit: 10/minute

Same as `/pipeline` but accepts multiple images at once.

**Request:** `multipart/form-data`, field `files` — multiple images.

**Response:**
```json
[
  { "image_index": 0, "plates": [ ... ] },
  { "image_index": 1, "plates": [] }
]
```

---

## Video

### `POST /video`

Process a full video file. Extracts frames, runs the pipeline,
and returns unique plates across the entire video with fuzzy
deduplication (Levenshtein distance ≤ 2).

**Request:** `multipart/form-data`, field `file` — video file.

**Response:** Same shape as `/pipeline`.

---

## Webcam

### `WebSocket /webcam`

Send JPEG frames as raw bytes, receive JSON results per frame.
The server maintains a `seen_plates` set for the session and
only returns new plates.

**Send:** Raw JPEG bytes.

**Receive:**
```json
[
  {
    "text": "PG589G",
    "confidence": 0.76,
    "valid_format": true,
    "country": "NL",
    "x1": 122, "y1": 110,
    "x2": 1382, "y2": 461,
    "conf": 0.84
  }
]
```

Empty array if no new plates in the frame.

---

## History

### `GET /history`

Returns past recognitions from the database.

**Query params:**
- `limit` — max results, default 50, max 200
- `offset` — pagination offset, default 0
- `country` — filter by country code (e.g. `NL`)
- `source` — filter by source (`pipeline`, `recognize`,
  `video`, `webcam`)

### `GET /stats`

Returns aggregate statistics over all stored recognitions.

---

## Watchlist

### `GET /watchlist`

Returns all watchlist entries.

### `POST /watchlist`

Add a plate to the watchlist.

**Request body (JSON):**
```json
{
  "text": "PG589G",
  "notes": "stolen vehicle"
}
```

### `DELETE /watchlist/{text}`

Remove a plate from the watchlist by text.

### `GET /watchlist/check/{text}`

Check if a plate is on the watchlist.

**Response (match):**
```json
{
  "match": true,
  "entry": { "text": "PG589G", "notes": "stolen vehicle" }
}
```

**Response (no match):**
```json
{ "match": false }
```
