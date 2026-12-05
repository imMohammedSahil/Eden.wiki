# Architecture and Pipeline

## End-to-End Topology

```mermaid
flowchart TD
    U(["Client / Analyst"]) -->|URL or Multipart Upload| API["Django REST API (backend/api/)"]
    API -->|Create AnalysisJob| DB[("SQLite (dev) / PostgreSQL (prod)")]
    API -->|Enqueue or Dispatch| QUEUE["Celery + Redis / Async Pipeline"]

    subgraph PIPE["Forensic Processing Pipeline"]
        ING["Ingestion Service\nyt-dlp -> Instaloader -> Playwright"] -->|MediaAsset| STORE["Local Media Storage"]
        ING --> MODE{"analysis_mode"}
        MODE -->|text / frame / image| OCR["OCR Stage\nOpenCV Keyframes + EasyOCR / Vision API"]
        MODE -->|audio| ASR["ASR Stage\nFFmpeg 16kHz WAV + Whisper"]
        OCR --> SEARCH["Bounded Web Grounding\nDuckDuckGo HTML -> Yahoo Fallback"]
        ASR --> SEARCH
        SEARCH -->|Snippets + Citations| REASON["Reasoning Orchestrator\nPydantic ReportModel Validation"]
    end

    REASON -->|Persist AnalysisReport + ClaimRecords| DB
    UI["React 19 Dossier UI (frontend/)"] -->|Poll /api/jobs/id/status/| API
    API -->|Return Report JSON| UI
    UI -.->|Offline / Fresh Clone Fallback| EXAMPLES["Bundled Example Dossiers (#21, #22, #25)"]
```

---

## Design Principles

- **Non-blocking job lifecycle:** Submission endpoints (`POST /api/jobs/`, `POST /api/upload/`) persist an `AnalysisJob` record, dispatch processing off the HTTP request thread, and return immediately. The client polls `/api/jobs/{id}/status/` until completion.
- **Adversarial media retrieval:** Remote URL ingestion layers `yt-dlp`, `instaloader`, and headless `playwright` in sequence so rate limits or session blocks degrade retrieval latency rather than availability. An MD5 hash cache avoids duplicate downloads.
- **Memory-bounded OCR:** On constrained containers (e.g. 512 MB RAM), Eden routes preprocessed keyframes to a remote Vision OCR fallback rather than loading local EasyOCR/PyTorch weights into resident memory.
- **Bounded parallel grounding:** Extracted claims are verified against live search results using `ThreadPoolExecutor(max_workers=3)` with DuckDuckGo HTML primary search and Yahoo fallback.

---

## Mode-Selective Extraction

| `analysis_mode` | `AnalysisType` | Extraction Stages |
|---|---|---|
| `text` | `TEXT` | Keyframe or image extraction via OpenCV, preprocessing (deskew + contrast normalization), OCR via EasyOCR or remote Vision API |
| `audio` | `AUDIO` | Audio stream demuxing via FFmpeg to 16 kHz mono WAV, timestamped speech transcription via OpenAI Whisper |

For video inputs in `text` mode, Eden samples keyframes using a duration-aware interval to bound CPU overhead:

```text
interval_seconds = max(2, floor(duration_seconds / 6))
```

---

## Reasoning Cascade

```mermaid
stateDiagram-v2
    [*] --> Primary
    Primary: Gemini 2.5 Flash / 2.0 Flash
    Primary --> Secondary: HTTP 429 / 503 / Timeout
    Secondary: Gemini Flash-Lite / Fallback Tier
    Secondary --> Tertiary: Quota Exhausted
    Tertiary: Hugging Face (Llama-3-8B / Mistral-7B)
    Tertiary --> Offline: Network Unreachable
    Offline: Offline Forensic Heuristic Engine
    Primary --> Validate: Raw JSON Output
    Secondary --> Validate: Raw JSON Output
    Tertiary --> Validate: Raw JSON Output
    Offline --> Validate: Deterministic Struct
    Validate: Pydantic Schema Check (ReportModel / ClaimModel)
    Validate --> [*]: Validated Dossier Persisted
    Validate --> Secondary: Schema Validation Failure
```

Every tier produces structured JSON validated against Pydantic v2 (`ReportModel` / `ClaimModel`) before persisting `AnalysisReport` and `ClaimRecord` rows.
