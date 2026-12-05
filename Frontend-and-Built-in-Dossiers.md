# Frontend and Built-in Dossiers

The frontend is a React 19 single-page application built with Vite 8, React Router 7, Tailwind CSS 4, Framer Motion, and GSAP.

---

## Client Routing and Fallback Flow

```mermaid
flowchart LR
    R0["/ (LandingPage)"] --> R1["/app (EdenHome)"]
    R1 -->|Submit URL or Upload| API["Backend API"]
    R1 -->|Open Case| R2["/operation/:id (ReportDashboard)"]
    R1 --> R3["/operations (OperationsDirectory)"]
    R1 --> R4["/library (ResearchLibrary)"]
    R1 --> R5["/pipeline (PipelinePreview)"]
    R2 -->|Fetch Job| API
    API -.->|Backend Offline or Missing ID| BUNDLE["exampleDossiers.json (#21, #22, #25)"]
    BUNDLE --> R2
```

---

## Key Modules (`frontend/src/`)

| Module | Responsibility |
|---|---|
| `components/home/LandingPage.jsx` | Intro sequence, ambient Web Audio controller, entry into `/app` |
| `components/home/EdenHome.jsx` | Ingestion console, horizontal **BEYOND THE FRAME** feature showcase, dossier launcher |
| `components/ReportDashboard.jsx` | Bento dossier view: risk gauge, summary, claim cards, verdict breakdown, OCR block, timeline |
| `components/IntelNetworkGraph.jsx` | Interactive claim-to-evidence relationship graph |
| `components/AudioWaveVisualizer.jsx` | Waveform/spectrogram playback and transcript anchoring |
| `components/CustomCursor.jsx` | Global `#FF551A` 8-point starburst cursor using `mix-blend-mode: difference` |
| `data/exampleDossiers.json` | Bundled reference dossiers (`#21` video + thumbnail, `#22` image, `#25` image) |
| `hooks/useOperationHistory.js` | Merges live API history with `localStorage` and built-in example dossiers |

---

## Built-in Reference Dossiers

Dossiers `#21`, `#22`, and `#25` (along with static media assets in `frontend/public/examples/`) are bundled directly in the frontend so fresh clones and static deployments render full forensic dossiers without requiring an active backend.
