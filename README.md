<div align="center">

# Naruto Shadow Clone Jutsu

**Real-time hand-sign recognition in the browser. Make the shadow clone sign at your webcam and clones of you appear in a puff of smoke.**

![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-F7DF1E?logo=javascript&logoColor=black)
![TensorFlow.js](https://img.shields.io/badge/TensorFlow.js-in--browser%20training-FF6F00?logo=tensorflow&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Holistic%20%2B%20Segmentation-0097A7?logo=google&logoColor=white)
![No backend](https://img.shields.io/badge/backend-none-lightgrey)

<img src="docs/demo.jpeg" alt="Shadow clones appearing after the hand sign is detected" width="720">

**~30 fps · fully client-side · custom-trained gesture classifier**

</div>

---

## How It Works

The app runs a full ML pipeline in the browser using three things working together:

**1. Hand landmark tracking (MediaPipe Holistic)**
Every frame from your webcam gets sent through MediaPipe Holistic, which returns 21 landmark points per hand — fingertips, knuckles, wrist — with x/y/z coordinates. That's 126 numbers total representing both hands.

**2. Gesture classification (TensorFlow.js)**
Those 126 numbers go into a small neural network that outputs a single probability: *"how likely is this the clone sign?"* I trained this model myself using the trainer page — recording samples of my chosen hand sign and negative samples (random hand positions). The model runs fully in-browser.

**3. Body cutout + clone rendering (MediaPipe Selfie Segmentation + Canvas)**
When the gesture is detected, MediaPipe Selfie Segmentation cuts out my body silhouette from the background. That silhouette gets drawn multiple times at different positions and scales using the HTML Canvas API, with smoke sprite animations layered on top.

---

## A Few Decisions Worth Noting

**Why normalize landmarks?**
Raw coordinates change based on how close your hand is to the camera. By subtracting the wrist position and scaling by the wrist-to-MCP distance, the model learns the *shape* of the gesture regardless of hand size or distance.

**Why a neural net instead of heuristics?**
Hand-coded rules (e.g. "finger X is above finger Y") get brittle fast. A trained model generalizes better and can handle natural variation in how different people form the same sign.

**Why Dropout?**
Training data is small and personal. Dropout(0.3) prevents the model from memorizing my exact hand positions and helps it generalize.

**Why browser-only?**
Zero latency. No server round-trips, no infra to manage, runs offline. The whole pipeline — tracking, inference, rendering — runs at ~30fps in-browser.

---

## Stack

- **MediaPipe Holistic** — real-time hand + pose landmark detection
- **MediaPipe Selfie Segmentation** — body silhouette extraction
- **TensorFlow.js** — in-browser neural network training and inference
- **HTML Canvas API** — clone and smoke rendering
- All libraries loaded from jsDelivr, **pinned to exact versions** so the MediaPipe loaders and their WASM files always match

---

## Running It

You need Node.js installed, just for the local server (webcam APIs need a secure context such as `localhost`).

```bash
npm install
npm start          # serves the project on http://localhost:3000
```

Then open Chrome and go to:
- `http://localhost:3000/trainer` — record samples and train your model
- `http://localhost:3000` — run the main app with your trained model

---

## Training Your Own Gesture

1. Go to `/trainer` in Chrome
2. Press `1` to record your chosen hand sign (~50+ samples)
3. Press `2` to record negative samples — random hand positions, edge cases (~50+ samples)
4. Click **Train Model** and wait for 50 epochs
5. Click **Save Model** — downloads `gesture-model.json` + `gesture-model.weights.bin`
6. Move both files into the [`model/`](model) folder
7. Go to the main app and perform your sign

The confidence threshold is set at 0.97 in `js/app.js` — you can tune it up or down depending on how strict you want detection to be.

---

## Files

| File | What it does |
|------|-------------|
| `index.html` / `js/app.js` / `css/main.css` | Main app: gesture detection, clone rendering, smoke effects |
| `trainer.html` / `js/trainer.js` / `css/trainer.css` | Record samples, train the model, export it |
| `model/` | Your trained model goes here (git-ignored) |
| `assets/` | Smoke sprite frames and overlay button images |
| `docs/` | README images |

---

Built on top of [nasha-wanich/naruto-shadow-clone-jutsu](https://github.com/nasha-wanich/naruto-shadow-clone-jutsu) — personalized, tuned, and documented.
