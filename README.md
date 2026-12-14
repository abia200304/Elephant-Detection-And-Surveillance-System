# 🐘 Elephant Detection and Surveillance System (EDSS)

A computer-vision alternative to GPS-collar tracking: a custom-trained **YOLOv8** model identifies **individual elephants** in camera images, logs each sighting with its location and time, and shows the sightings on a web dashboard.

> Final-year team project, forked from [bitproh/ElephantTracker](https://github.com/bitproh/ElephantTracker).

## How it works

```
Camera image ──► YOLOv8 (best.pt) ──► identified elephant + confidence
                                            │  (conf ≥ 0.6)
                                            ▼
                        POST /api/events  {elephant_id, lat, lon, timestamp}
                                            │
                                            ▼
                          Flask server + SQLite (events.db)
                                            │
                                            ▼
                         Web dashboard (website/) — sighting history per elephant
```

- **Individual identification:** the model is trained on two classes, one per elephant (`lakshmikutty`, `narayanankutty`), so it recognizes *which* elephant was seen, not just that an elephant is present.
- **Event logging:** each confident detection is timestamped in IST and sent to the REST API.
- **Dashboard:** static pages served by Flask, with one profile page per elephant.

## Repository structure

| Path | Purpose |
|---|---|
| `yolo.py` | Runs detection on a camera image and sends sightings to the server |
| `main.py` / `best.py` | Command-line inference on a single image |
| `server.py` | Flask REST API (`GET`/`POST /api/events`) backed by SQLite |
| `website/` | Dashboard frontend (HTML/CSS/JS) |
| `dataset.yaml` | YOLO dataset config (2 classes) |
| `best.pt`, `last.pt` | Trained YOLOv8 weights |
| `components/` | Sample test images |

## Quick start

```bash
pip install ultralytics opencv-python flask flask-cors requests pytz

# 1. Start the API and dashboard
python server.py            # http://127.0.0.1:5000

# 2. Detect on one image
python main.py components/test.jpg

# 3. Run detection and send the sighting to the server
python yolo.py              # set image_folder in yolo.py to your image path
```

## Tech stack

YOLOv8 (Ultralytics) · OpenCV · Flask · SQLite · HTML/CSS/JavaScript · Firebase

## Future work

- Live video streams from camera traps instead of single images
- Camera-specific GPS coordinates in place of fixed per-elephant locations
- More individuals and an expanded training dataset
