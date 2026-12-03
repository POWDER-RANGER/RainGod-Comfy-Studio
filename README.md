# Rain God’s Sad Boy Pipeline

> **An artist-controlled creative production workspace for music projects, lyrics, beats, cover art, and music-video assets.**
>
> Powered by ComfyUI and selected, explicitly verified integrations. Features are documented as working only after they pass the relevant tests.

[![CI](https://github.com/POWDER-RANGER/RainGod-Comfy-Studio/actions/workflows/ci.yml/badge.svg)](https://github.com/POWDER-RANGER/RainGod-Comfy-Studio/actions/workflows/ci.yml)
[![Security Scans](https://github.com/POWDER-RANGER/RainGod-Comfy-Studio/actions/workflows/security.yml/badge.svg)](https://github.com/POWDER-RANGER/RainGod-Comfy-Studio/actions/workflows/security.yml)
[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://python.org)
[![ComfyUI](https://img.shields.io/badge/ComfyUI-Integration-green.svg)](https://github.com/comfyanonymous/ComfyUI)

---

## Overview

Rain God’s Sad Boy Pipeline is the **single master project** for Rain’s creative workflow. It brings project organization, creative references, prompt/workflow control, generation orchestration, and output provenance together around Rain’s own artistic direction. The aim is to help Rain make more work with control—not to replace his taste or decisions.

This repository is the only active studio codebase. Existing Rain God Studio variants are historical/reference sources, not separate products. The `POWDER-RANGER/ComfyUI` fork remains a generation engine/dependency rather than a competing studio. We will reuse good components where they fit, but keep the artist-facing experience and workflow tailored to Rain.

**Verification policy:** a configured endpoint, preset, mock test, or planned integration is not proof of a working generation feature. Real output, provider status, setup requirements, and known limitations must be recorded separately.

Built by **Curtis Charles Farrar** ([@POWDER-RANGER](https://github.com/POWDER-RANGER)) | ORCID: [0009-0008-9273-2458](https://orcid.org/0009-0008-9273-2458)

### Artist-led reference

Rain's personal artistic channel is the canonical starting point for the studio's artist reference catalog: [Rain God Music on YouTube](https://youtube.com/@raingodmusic). The studio is intended to help Rain develop and organize work while leaving artistic decisions and final approval with him. See [Artist Reference Workflow](docs/ARTIST_REFERENCE.md) for the proposed evidence-first process and data-handling boundaries.


---

## Architecture

```
RainGod Comfy Studio
├── switchboard/          ← Vanilla JS dashboard (6 panels, live health/queue/generation)
├── backend/              ← FastAPI backend
│   ├── rain_backend.py       REST API (9 endpoints)
│   ├── comfyui_client.py     Circuit breaker + retry + dedup
│   ├── workflow_builder.py   Dynamic ComfyUI graph assembly
│   ├── lora_manager.py       LoRA scan/load/chain/merge
│   └── rain_backend_config.py  All presets + GPU detection
├── workflows/            ← ComfyUI JSON templates (8 presets)
├── files/                ← Multi-provider adapters
│   ├── gemini_adapter.py     Google Gemini
│   ├── groq_adapter.py       Groq LLM
│   ├── suno_adapter.py       Suno music generation
│   ├── replicate_adapter.py  Replicate inference
│   ├── ollama_adapter.py     Local Ollama
│   ├── hf_adapter.py         HuggingFace
│   ├── dispatcher.py         Multi-provider routing
│   └── comfy_cloud_adapter.py  Cloud ComfyUI
├── skills/               ← Agent skill definitions (7 skills)
├── tests/                ← 184 pytest tests
├── scripts/              ← quickstart + start_all
├── examples/             ← Album art generation CLI
└── docs/                 ← Architecture docs
```

---

## Quick Start

```bash
git clone https://github.com/POWDER-RANGER/RainGod-Comfy-Studio.git
cd RainGod-Comfy-Studio
chmod +x scripts/rain_quickstart.sh
./scripts/rain_quickstart.sh
```

Or manually:

```bash
python -m venv venv && source venv/bin/activate
pip install -r backend/requirements.txt
uvicorn backend.rain_backend:app --host 0.0.0.0 --port 8000
```

Then open `http://localhost:8000/docs` for the API or `switchboard/index.html` in your browser for the dashboard.

### Local project records (development only)

`POST /projects` creates a project and `GET /projects/{project_id}` returns its metadata, recorded generation jobs, and saved assets. To attach a ComfyUI request to a project, include its `project_id` and `"approved": true` in `POST /generate`. The local SQLite database defaults to `.raingod/raingod.sqlite3`; set `RAINGOD_DB_PATH` to choose another location. Jobs retain their prompt/settings, approval decision, seed/workflow settings, provider run ID, and submission state across API restarts. When a project-linked image is retrieved from ComfyUI, the studio copies the bytes into `.raingod/assets` and records their MIME type, byte size, and SHA-256 hash. The saved copy is served from `/projects/{project_id}/assets/{asset_id}` and verified against its stored hash when read.

To try project creation locally, start the backend on loopback with
`uvicorn backend.rain_backend:app --host 127.0.0.1 --port 8000`. From a second terminal, run:

```bash
curl -sS -X POST http://127.0.0.1:8000/projects -H 'Content-Type: application/json' -d '{"name":"Cover study"}'
```

Copy the returned `id`, restart the backend from the same directory, and open
`http://127.0.0.1:8000/projects/<id>` with that ID. The saved name and ID persist.
A new project has empty `jobs` and `assets` lists. This workflow requires neither
a running ComfyUI engine nor provider credentials. Project names must contain
at least one non-whitespace character.

This is an initial local persistence slice. It saves image bytes only when a client retrieves them, so it does not yet automatically capture an output before ComfyUI history expires or recover queued/running jobs after a restart. It also has no authentication or per-user access control and does not support shared/multi-instance operation. Do not expose this API publicly or use its SQLite/file storage as a cloud datastore. Private deployment still needs authenticated access, managed PostgreSQL, private object storage, and a recovery-capable worker/queue before real staging can meet the product milestone.

---

## Backend API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Backend + ComfyUI status |
| GET | `/presets` | All sampler/resolution/LoRA presets |
| POST | `/projects` | Create a local development project |
| GET | `/projects/{project_id}` | Project and recorded generation provenance |
| GET | `/projects/{project_id}/assets/{asset_id}` | Retrieve a locally persisted project image |
| POST | `/generate` | Single image generation (async, 202) |
| POST | `/batch-generate` | Batch generation |
| GET | `/queue/status` | ComfyUI queue state |
| DELETE | `/queue/{id}` | Cancel queued prompt |
| GET | `/outputs/{filename}` | Retrieve generated file |

---

## Workflow Templates

| Template | Steps | Resolution | Notes |
|----------|-------|-----------|-------|
| `txt2img_draft` | 20 | 512×512 | Fastest preview |
| `txt2img_quality` | 40 | 1024×1024 | Default production |
| `txt2img_final` | 80 | 2048×2048 | Maximum quality |
| `txt2img_ultra` | 80 | 2048×2048 | Ultra sampler |
| `txt2img_synthwave_lora` | 40 | 1024×1024 | Synthwave LoRA |
| `img2img_refine` | 30 | source | 75% denoise |

---

## Provider Adapters (`backend/adapters/` and `files/`)

The repository currently contains adapters and duplicate/older provider-related code in more than one location. Treat this inventory as an audit target, not a promise that every adapter is fully operational. The canonical modules will be determined by imports and tests before any duplicate is removed.

| Adapter | Provider | Use Case |
|---------|----------|----------|
| `gemini_adapter.py` | Google Gemini | Prompt generation / vision |
| `groq_adapter.py` | Groq | Fast LLM inference |
| `suno_adapter.py` | Suno | AI music generation |
| `replicate_adapter.py` | Replicate | Remote model inference |
| `ollama_adapter.py` | Ollama | Local LLM |
| `hf_adapter.py` | HuggingFace | Model hub inference |
| `comfy_cloud_adapter.py` | ComfyUI Cloud | Remote ComfyUI |

---

## Testing

```bash
pip install pytest pytest-cov
pytest tests/ --verbose --cov=backend --cov-report=term-missing
```

184 tests across: API endpoints, circuit breaker, workflow builder, LoRA manager.

---

## Docker

```bash
docker-compose up -d
```

Services: ComfyUI (:8188) + RAINGOD backend (:8000) + Redis + Nginx reverse proxy.

---

## Windows Quick Launch

```powershell
.\start_all.ps1
```

---

## Security

- All GitHub Actions SHA-pinned
- CodeQL + Bandit + OSV Scanner + DevSkim running on every push
- Dependabot configured for pip + actions updates
- CORS restricted via `ALLOWED_ORIGINS` env var
- Non-root Docker user
- Path traversal protection on `/outputs/` endpoint

---

## Documentation

- [`docs/PRODUCT_BLUEPRINT.md`](docs/PRODUCT_BLUEPRINT.md) — verified baseline, cloud architecture, approval/security boundaries, and prioritized implementation plan
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — Full system architecture

- [`docs/REPOSITORY_STRATEGY.md`](docs/REPOSITORY_STRATEGY.md) — canonical master repository and consolidation rules
- [`INSTALLATION.md`](INSTALLATION.md) — Setup guide
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — Contribution guidelines
- [`CONTACT.md`](CONTACT.md) — Contact & support

---

## License

MIT — see [LICENSE](LICENSE). Attribution required.  
**Curtis Charles Farrar** | ORCID: [0009-0008-9273-2458](https://orcid.org/0009-0008-9273-2458)
