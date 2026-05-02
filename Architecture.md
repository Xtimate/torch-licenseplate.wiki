# Architecture

Spotter has three main components: a detector, a recognizer, and a frontend. They're kept seperate so you can swap any piece out independantly.

## Detection

YOLOv8 trained on real license plate images. Takes a full image and returns bounding boxes with confidence scores. Exported to ONNX and loaded via ONNX Runtime at startup, no PyTorch needed in production.

## Recognition

A custom LPRNet built in PyTorch. Takes a cropped plate image (188x48px) and outputs character possibilities using CTC. Also exported to ONNX.

The CTC decode tracks per-character confidence and averages them into a plate-level score. Results below the confidence threshhold are rejected outright rather than returning garbage text. On top of that, recognized plates are validated against known NL/DE/FR format regexes and flagged if they don't match.

## Deduplication

Both the video processor and webcam endpoint maintain a `seen_plates` set per session. New plates are checked against it using Levenshtein distance (max 2) rather than exact string match, this catches OCR confusions like `13BSRB` vs `I3BSRB` that would otherwise slip through as seperate detections.

## API

FastAPI app with five routers:

- `detect` - detection only
- `recognize` - recognition only (expects a pre-cropped plate)
- `pipeline` - detect + recognize in one shot, supports batch mode
- `video` - processes a full video file, returns unique plates
- `webcam` - WebSocket endpoint for live streaming

## Frontend

SvelteKit single-page app served via GitHub Pages. Hits the FastAPI backend directly. The webcam tab sends JPEG frames over a WebSocket every 500ms and deduplicates results client-side on top of the server-side fuzzy dedup.

## Data flow

```
Image/frame
    └─ YOLO detector → bounding boxes
            └─ crop each box
                    └─ LPRNet recognizer → text + confidence
                            └─ confidence threshold check
                                    └─ format validation
                                            └─ fuzzy dedup
                                                    └─ result
```
