# Thales Optronic Video Indexing

[![Repository quality](https://github.com/SyedTashfin/Thales-optronic-video-indexing/actions/workflows/quality.yml/badge.svg)](https://github.com/SyedTashfin/Thales-optronic-video-indexing/actions/workflows/quality.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Finding a moment in a long recording means manually watching hours of footage.
This academic team project explored an alternative: convert unstructured video
into structured, searchable metadata, then let an analyst jump from a search
result to the associated timestamp, frame or transcript.

The repository demonstrates the software architecture of that prototype:
a React client, FastAPI service, asynchronous Celery/Redis processing,
SQLite metadata and local report files. It is an academic team project, not
a production deployment, a product endorsement, or evidence of individual
sole authorship.

## See the workflow

[45-second sanitized walkthrough](docs/public-demo/sanitized-architecture-walkthrough.mp4)
· [Captions](docs/public-demo/sanitized-architecture-walkthrough.en.vtt)
· [Interactive walkthrough source](docs/public-demo/index.html)

The walkthrough uses fictional placeholders, no real project footage, and no
live inference. It is not a recording of an operational customer system.

## Architecture

```mermaid
flowchart LR
    UI[React + TypeScript UI] --> API[FastAPI service]
    API --> DB[(SQLite metadata)]
    API --> Queue[Redis task queue]
    Queue --> Worker[Celery processing worker]
    Worker --> Artifacts[Local report and transcript files]
    Worker --> DB
    API --> Artifacts
```

The important engineering separation is between request handling and
long-running processing: the API accepts a job, the worker updates its
status asynchronously, and the interface consumes the resulting metadata.
The prototype includes video metadata, transcription and report-export
components. Reports can be represented as JSON, PDF and CSV.

[Architecture overview](docs/ARCHITECTURE.md) · [API reference](docs/API.md)

## Verify without models or customer data

This is the recommended first step for reviewers. It runs the existing
deterministic metadata and serialization tests, not the inference pipeline.
No API key, model download, Redis instance or video upload is needed.

**Python 3.12 and uv:**

```sh
uv venv --python 3.12
uv pip sync --require-hashes requirements-ci.txt
HF_HUB_OFFLINE=1 TRANSFORMERS_OFFLINE=1 MISTRAL_API_KEY="" \
  ENTITY_INDEXING_DATA_DIR="$(mktemp -d)" .venv/bin/python -m pytest -q
uvx --isolated --from ruff==0.15.0 ruff check --select E9,F63,F7,F82 backend thales tests scripts ui
uvx --isolated --from pip-audit==2.10.1 pip-audit -r requirements-ci.txt --disable-pip --require-hashes
```

**Frontend (Node.js 22.12+; CI pins 22.24.0):**

```sh
cd frontend
npm ci --ignore-scripts
npm run build
npm audit --audit-level=low
```

The [CI workflow](.github/workflows/quality.yml) runs these checks on pull
requests and main, validates Docker Compose configuration, and scans the
tracked source for secret patterns without printing matched values.
These checks do **not** establish model accuracy, image-recognition
performance, production security or customer adoption.

## Local development

The existing full-stack development environment requires Docker Compose,
system/model dependencies and, for some optional code paths, external API
access. The Docker configuration is a local-development setup, not a
hardened deployment.

```sh
docker compose config --quiet
docker compose up --build
```

- Frontend: `http://127.0.0.1:5173`
- API: `http://127.0.0.1:8010`
- Redis: `127.0.0.1:6379`

Ports are bound to loopback by default. Keep the environment private and use
only fictional or explicitly authorized input. **Do not expose these services
to a public network.** Upload, download, delete and sharing endpoints are not
a verified, authenticated production trust boundary. Do not provide personal
browser cookies, real operational media, credentials or customer records.

The original full runtime has broad dependency constraints and has not been
reproduced or comprehensively vulnerability-audited by the lightweight CI.
See [security policy](SECURITY.md) and [contributing](CONTRIBUTING.md) for what
has been checked and what remains outside scope.

## Repository map

| Path | Purpose |
|---|---|
| `frontend/` | React/TypeScript client |
| `backend/` | API and background processing |
| `thales/` | Earlier academic command-line components |
| `tests/` | Deterministic unit tests for metadata transformations |
| `docs/public-demo/` | Fictional, sanitized demonstration |
| `data/`, `reports/` | Local runtime outputs; do not commit new generated data |

Legacy example files exist in the repository. They are not used in the public
walkthrough, and their presence is **not** a grant to redistribute proprietary
media, reports or other third-party information.

## Limits and attribution

This repository is an academic engineering prototype, not a certified
production system. The lightweight tests do not establish end-to-end video
processing, model quality, latency, throughput, data rights, or security
of a publicly hosted service. No measured model-performance or business
impact figure is asserted here. For the public-safe explanation and code
review, use the sanitized walkthrough and deterministic checks.

Code is covered by the [MIT license](LICENSE); that license does not grant
rights to third-party media, trademarks, model weights, or proprietary data.

[Portfolio](https://syedtashfin.com) · [GitHub profile](https://github.com/SyedTashfin)
