# Eden Engineering Wiki

Technical reference documentation for **Eden**, a forensic OSINT engine for image and video misinformation detection.

Eden ingests Instagram Reels, image posts, and local media uploads, extracts visual text and spoken transcripts via OpenCV, EasyOCR, FFmpeg, and Whisper, grounds factual assertions against live web search results, and synthesizes structured evidentiary dossiers through a multi-tier LLM cascade orchestrated with Django, Celery, and React.

---

## Documentation Index

| Page | Scope |
|---|---|
| [[Architecture and Pipeline\|Architecture-and-Pipeline]] | System topology, ingestion fallback chain, OCR/ASR stages, reasoning cascade |
| [[API Reference\|API-Reference]] | REST endpoints, request/response schemas, job states, claim taxonomy |
| [[Frontend and Built-in Dossiers\|Frontend-and-Built-in-Dossiers]] | React 19 routes, key modules, offline fallback dossiers (`#21`, `#22`, `#25`) |
| [[Deployment and GHCR\|Deployment-and-GHCR]] | GHCR container images, environment variables, local setup, Render, CI/Security |

---

## Project Links

- **Repository:** [imMohammedSahil/Eden](https://github.com/imMohammedSahil/Eden)
- **Engineering Roadmap:** [Eden Engineering Roadmap (Project #6)](https://github.com/users/imMohammedSahil/projects/6)
- **Issue Tracker:** [Eden Issues](https://github.com/imMohammedSahil/Eden/issues)
- **Container Packages:** [eden-backend](https://github.com/users/imMohammedSahil/packages/container/package/eden-backend) | [eden-frontend](https://github.com/users/imMohammedSahil/packages/container/package/eden-frontend)
- **Security Policy:** [SECURITY.md](https://github.com/imMohammedSahil/Eden/blob/main/SECURITY.md)
