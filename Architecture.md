# Architecture

Spotter has three main components: a detector, a recognizer, and a frontend. They're kept separate so you can swap any piece out independently.

## Detection

YOLOv8 trained on real license plate images. Takes a full image and returns bounding boxes with confidence scores. Exported to ONNX and loaded via ONNX Runtime at startup, no PyTorch needed in production.

## Recognition

A custom LPRNet built in PyTorch. Takes a cropped plate image (188x48px) and outputs character possibilities using CTC. Also exported to ONNX.

The CTC decode tracks per-character confidence and averages them into a plate-level score. Confidence is calibrated via temperature scaling, the model's raw logits are divided by a temperatue value `T` before softmax, which corrects for the overconfidence that CTC-trained models show by default. `T` is found by minimizing Expected Calibration Error (ECE) on real augmented plates and stored in `.env` as `TEMPERATURE`

Results below the confidence threshold are rejected outright rather than returning garbage text. Recognized plates are also validated against known NL/DE/FR format regexes and flagged if they don't match. If an unrecognized result contains a valid plate as a substring, the recognizer retries up to twice and will trim the last character is that produces a valid format.

## Deduplication

Both the video processor and webcam endpoint maintain a `seen_plates` set per session. New plates are checked against it using Levenshtein distance (max 2) rather than exact string match, this catches OCR confusions like `13BSRB` vs `I3BSRB` that would otherwise slip through as separate detections.

## API

FastAPI app with seven routers:

- `detect` - detection only
- `recognize` - recognition only (expects a pre-cropped plate)
- `pipeline` - detect + recognize in one shot, supports batch mode
- `video` - processes a full video file, returns unique plates
- `webcam` - WebSocket endpoint for live streaming
- `history` - returns past recognitions from SQLite, supports `/stats`
- `watchlist` - manage plates to flag on recognition

Rate limiting via slowapi. LRU cache on pipeline/recognize/detect keyed by MD5 image hash. All recognitions are persisted to SQLite.

## Frontend

SvelteKit single-page app served via GitHub Pages. Hits the FastAPI backend directly. The webcam tab sends JPEG frames over a WebSocket every 500ms and deduplicates results client-side on top of the server-side fuzzy dedup.

## Data flow

```
IImage/frame
    └─ YOLO detector → bounding boxes
            └─ crop each box
                    └─ LPRNet recognizer → text + confidence
                            └─ temperature scaling
                                    └─ confidence threshold check
                                            └─ format validation
                                                    └─ fuzzy dedup
                                                            └─ persist to SQLite
                                                                    └─ watchlist check
                                                                            └─ result
```
