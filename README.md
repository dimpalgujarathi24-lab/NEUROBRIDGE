
Action: file_editor create /app/README.md --file-text "# NeuroBridge SignAI — Real-time ISL Translator

Real-time Indian Sign Language (ISL) → text translator built with FastAPI + WebSockets, MediaPipe Hands, and a TensorFlow Lite classifier.

```
frontend/
  index.html
  style.css
  app.js
backend/
  main.py
  requirements.txt
```

## How it works

1. Browser captures webcam (`getUserMedia`).
2. **MediaPipe Hands** extracts 21 landmarks per hand → a **126-dim** vector (`21 × 3 × 2`).
3. Keypoints are streamed continuously over **WebSocket** to `ws://localhost:8000/ws/translate`.
4. Backend buffers a sliding window of **30 frames** → shape `(1, 30, 126)`.
5. **TFLite** model classifies into one of:
   `[\"hello\",\"help\",\"pain\",\"water\",\"doctor\",\"emergency\",\"thank you\",\"yes\",\"no\",\"please\"]`.
6. Predictions are returned only when **confidence > 0.85**.

If `backend/isl_model.tflite` is missing, the backend falls back to a simulated predictor so the full pipeline can be demoed end-to-end.

## Run locally

### 1. Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

The server starts at `http://localhost:8000` and exposes the WebSocket at `ws://localhost:8000/ws/translate`.

(Optional) drop your trained model at `backend/isl_model.tflite` to use real predictions.

### 2. Frontend

Just open `frontend/index.html` in a modern browser (Chrome/Edge/Firefox).

> Note: most browsers require **HTTPS or `localhost`** for camera access. If you double-click the file and `getUserMedia` is blocked, serve the folder instead:
>
> ```bash
> cd frontend
> python -m http.server 5500
> # then open http://localhost:5500
> ```

Click **Start**, allow webcam access, and sign in front of the camera. Translation and confidence appear in real time.

## API

### `GET /`
Health/info JSON: labels, window size, whether the TFLite model is loaded.

### `WS /ws/translate`
**Send** (per frame):
```json
{ \"keypoints\": [/* 126 floats */] }
```
**Receive** (when confidence > 0.85):
```json
{ \"text\": \"hello\", \"confidence\": 0.91 }
```

## Stack

- **Frontend:** HTML/CSS/JS, MediaPipe Hands (CDN), WebSocket
- **Backend:** FastAPI, Uvicorn, NumPy, TensorFlow Lite
"
Observation: Overwrite successful: /app/README.md