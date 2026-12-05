# API Reference

All API routes are defined in `backend/api/urls.py` and mounted under `/api/` in `backend/core/urls.py`, alongside the root `/healthz` liveness probe.

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/healthz` | Lightweight root liveness probe for Render and container orchestration |
| `GET` | `/api/health/` | API service health status and timestamp |
| `GET` | `/api/jobs/` | List recorded `AnalysisJob` entries |
| `POST` | `/api/jobs/` | Submit an Instagram or video URL for asynchronous analysis |
| `GET` | `/api/jobs/{id}/` | Retrieve full `AnalysisJob` payload with nested report, claims, and media assets |
| `GET` | `/api/jobs/{id}/status/` | Poll job `status`, `processing_phase`, `error_message`, and `risk_score` |
| `POST` | `/api/upload/` | Upload a local video or image (`multipart/form-data`) for analysis |

---

## Payloads

### `POST /api/jobs/`

```json
{
  "instagram_url": "https://www.instagram.com/reel/...",
  "analysis_mode": "audio"
}
```

Supported `analysis_mode` values: `"text"` | `"audio"`.

### `POST /api/upload/`

```text
Content-Type: multipart/form-data
file: <binary (.mp4 | .mov | .avi | .mkv | .webm | .jpg | .jpeg | .png | .webp)>
analysis_mode: "text" | "audio"
```

Uploads are streamed in chunks up to `500 MB` (`UPLOAD_MAX_FILE_SIZE_BYTES`).

### `GET /api/jobs/{id}/status/`

```json
{
  "id": 25,
  "status": "ANALYZING",
  "processing_phase": "Verifying extracted claims against live web sources",
  "error_message": "",
  "instagram_url": "https://www.instagram.com/...",
  "original_filename": "",
  "risk_score": null
}
```

---

## Job Lifecycle States

```text
PENDING -> DOWNLOADING -> PROCESSING -> ANALYZING -> GENERATING_REPORT -> COMPLETED | FAILED
```

---

## Claim Classification Taxonomy

| Label | Definition |
|---|---|
| `VERIFIED_LIKELY_TRUE` | Corroborated by independent, credible retrieved sources |
| `PLAUSIBLE` | Consistent with available evidence without full independent confirmation |
| `UNVERIFIED` | Insufficient external grounding evidence retrieved |
| `OPINION_OR_SATIRE` | Subjective commentary, framing, or satire rather than a falsifiable fact |
| `MISLEADING_CONTEXT` | Factually accurate element presented with deceptive framing or omission |
| `LIKELY_FALSE` | Directly contradicted by retrieved evidence |
| `HIGH_RISK` | False or unsubstantiated claim carrying material real-world harm |
