# Google Pixel Camera: SceneAssist

> An intent-aware camera prototype that treats photos as tasks, not just memories.

A sponsored capstone project with **Google Pixel**, developed at the **Information School, University of Washington, Seattle**.

**Live demo:** [View both prototypes](https://anushb1.github.io/integration-ab/select)

---

## The Problem

A lot of camera usage isn't about preserving memories. It's about completing a task. People photograph notes, event flyers, QR codes, business cards, grocery lists, posters, and addresses because they want to do something with that content later. But today's camera treats all of these the same way: it saves an image and leaves the user to manually interpret, organize, and act on it.

We set out to design a smarter camera that understands what's in front of it and surfaces the most useful next action, without cluttering the interface.

## Two Design Directions

We explored two prototypes representing different product bets on where "camera intelligence" should live.

### 1. Live Intent (Plan A)
An intent-aware layer **embedded inside the default camera mode**. As the user points their phone at things, the camera quietly surfaces relevant actions (*Copy text*, *Add to calendar*, *Create list*, *Open in Maps*, *Save to file*, *Convert to doc*) only when confidence is high.

The thesis: smart camera behavior should feel *native*, not modal.

### 2. SceneAssist (Plan B)
A **dedicated mode** users opt into when they want deeper analysis of a captured scene. It trades speed for richer, more deliberate interpretation of the image.

The thesis: for higher-stakes capture (dense text, complex scenes, longer documents), users benefit from a focused mode rather than passive suggestions.

Both modes support the same set of downstream actions: copy text, create lists, add calendar events, find locations on Maps, and export the full captured content as a file.

---

## Architecture (Plan A / Live Intent prototype in this repo)

```
┌─────────────────────────────────────────────────────┐
│  Browser (camera-intent-app/)                       │
│  ├── Live camera preview (getUserMedia + canvas)    │
│  ├── On-device OCR (Tesseract.js, English LSTM)     │
│  ├── Rule-based classifier                          │
│  │   (event / list / document / note)               │
│  └── Intent strip UI (confidence-gated pills)       │
└─────────────────────────────────────────────────────┘
                          ↓
                    POST /analyze-image
                          ↓
┌─────────────────────────────────────────────────────┐
│  Node / Express server (server.js)                  │
│  ├── Proxies requests to Google Gemini              │
│  │   (gemini-1.5-pro → gemini-2.0-flash → 1.5-flash)│
│  ├── Returns normalized { texts[], intents[] }      │
│  └── Keeps GEMINI_API_KEY off the client            │
└─────────────────────────────────────────────────────┘
```

**Two perception paths, one UI:**
- **Live preview:** fast, offline-capable OCR via Tesseract.js runs on downscaled frames in the browser. It's good enough to classify scenes and drive the always-on intent strip.
- **"Examine text" (deeper analysis):** the full-resolution frame gets sent to the server, which calls Gemini for structured text-region detection and richer intent suggestions.

This split keeps the always-on path cheap and private (no server round-trip for normal preview) and reserves the heavier multimodal model for moments when the user explicitly asks for more.

---

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | Vanilla HTML, CSS, JavaScript |
| Camera & frames | `getUserMedia`, `<video>`, `<canvas>` |
| On-device OCR | Tesseract.js (English LSTM, served locally from `/vendor/`) |
| Backend | Node.js with Express |
| Multimodal analysis | Google Gemini API (1.5-pro / 2.0-flash) |
| Design & prototyping | ProtoPie, Figma |

The app is designed to look and feel like a Pixel device. Type, motion, and layout follow Google's Material 3 and Pixel camera conventions.

---

## Repo Structure

```
Google-Pixel-Camera-SceneAssist/
├── camera-intent-app/
│   └── index.html               # Self-contained prototype (UI + client logic)
├── docs/                        # Mirror of camera-intent-app for GitHub Pages
├── tesseract-lang/
│   └── eng.traineddata          # Local OCR language data
├── server.js                    # Express server + Gemini proxy
├── package.json
└── README.md
```

### Branches
- `main`: current working prototype
- `plan-a-mvp`: Live Intent (embedded in default camera mode)
- `plan-a-selection-wip`: in-progress selection and interaction work for Plan A
- `plan-b-mvp`: SceneAssist (dedicated mode)

---

## Running Locally

Requires Node 18+ and a Google Gemini API key.

```bash
# Install dependencies
npm install

# Create a .env file in the project root
echo "GEMINI_API_KEY=your_key_here" > .env

# Start the server
npm start
```

Then open `http://localhost:3000` in a Chromium-based browser. Camera access is required. (Note: Tesseract.js requires `http://localhost`. It won't work from `file://`.)

---

## My Contributions

I was one of four collaborators on this capstone. My work spanned research, interaction design, and Cursor-assisted technical prototyping.

**Research and design**
- Ran usability testing sessions for both the Live Intent and SceneAssist flows, synthesized findings, and turned them into iteration priorities for the team.
- Designed interactive user flows in **ProtoPie**, which we used across research sessions, team reviews, and sponsor check-ins with Google.

**Feature prototyping (SceneAssist mode)**
- Defined the interaction architecture for SceneAssist features and prototyped them in-browser with **Cursor**, **vanilla JavaScript**, **HTML canvas**, and **Tesseract.js** for on-device OCR. I focused on how the dedicated mode should handle capture, text extraction, and action surfacing differently from the always-on Live Intent layer.

**Parallel technical exploration: Board Capture (scrapped)**
- I independently designed and prototyped a separate *Board Capture* flow for blackboard and whiteboard use cases, where the user's job is capturing a full spatial surface rather than a single text region.
- I architected a five-layer system: live camera preview, OCR with lightweight scene heuristics, an intent decision layer, a dedicated Board Scan capture mode, and post-capture processing. I built the first four layers using **Tesseract.js**, canvas-based frame analysis, and custom state machines for preview and capture-session logic (Cursor-assisted, as with the rest of the team's prototyping).
- One of the key technical decisions I made was to separate **scene-level intent** from **OCR-derived actions**, after I noticed a purely OCR-first system was misclassifying blackboards as documents. That restructuring produced a more defensible architecture where higher-confidence capture cues could override weaker text signals.
- **Why it was scrapped:** the final stage (multi-frame stitching via OpenCV.js, automated blur and overlap detection, and end-to-end export) was out of scope given the capstone timeline. The team consolidated around the broader Live Intent + SceneAssist direction, which generalized across more user scenarios than board capture alone.
- **What it contributed to the final project:** the pattern of separating capture-mode intent from post-capture actions carried over into how we structured the Live Intent pill system: confidence-gated, scene-aware, and more resistant to noisy OCR-driven suggestions.

---

## Roadmap

Scoped but not fully implemented in the prototypes:

- Confidence-tuned intent suggestions (reducing false positives on ambiguous scenes)
- On-device multimodal inference, to remove the Gemini server dependency
- Persistent "captures" (saving the structured output of a scene, meaning the extracted text and chosen intent, to a user history)
- Richer export destinations (Google Docs, Keep, Tasks)

---

## Team

A University of Washington iSchool capstone sponsored by **Google Pixel**:

- **Aswathy Udhaya Kumar**: [@aswathyudhayakumar](https://github.com/aswathyudhayakumar)
- **Anushka Bhagchandani**: [@anushb1](https://github.com/anushb1)
- **Yiting Wang**: [@EvieeeW](https://github.com/EvieeeW)
- **Jenna Klein**: [LinkedIn](https://www.linkedin.com/in/jennaallynn/)

The live demo is currently hosted from [@anushb1's deployment](https://anushb1.github.io/integration-ab/select).

---

## Context

This was a sponsored capstone with **Google Pixel** at the **University of Washington Information School**, exploring how on-device intelligence and multimodal models can make smartphone cameras better at completing the task the user is actually trying to do, not just saving the image.
