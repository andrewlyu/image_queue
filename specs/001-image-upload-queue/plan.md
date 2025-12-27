# Implementation Plan: Image Upload & Processing Queue

**Branch**: `001-image-upload-queue` | **Date**: 2025-12-20 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-image-upload-queue/spec.md`

## Summary

Implement an image upload system with processing queue functionality. Users can upload single or batch images (JPEG, PNG, WebP up to 20MB), receive unique job identifiers, and track processing status through the queue lifecycle (queued → processing → completed/failed). The system follows pipeline-first architecture with modular stages for upload validation, queue management, and status tracking.

## Technical Context

**Language/Version**: Python 3.11+
**Primary Dependencies**: FastAPI (REST API), Celery (task queue), Redis (broker + result backend), Pydantic (validation)
**Storage**: Redis (job metadata + queue), local filesystem or S3-compatible (image files)
**Testing**: pytest, pytest-asyncio, httpx (async client testing)
**Target Platform**: Linux server (containerized deployment)
**Project Type**: Single project (API service)
**Performance Goals**: 3s upload response, 500ms status query, 95% success rate
**Constraints**: 20MB max file size, 10 images per batch, 24h status retention
**Scale/Scope**: Initial MVP for single-node deployment; horizontal scaling via Celery workers

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### I. Pipeline-First Architecture

| Requirement | Compliance | Implementation |
|-------------|------------|----------------|
| Modular, composable stages | ✅ PASS | Upload → Validation → Queue → Status as separate stages |
| Self-contained with clear I/O contracts | ✅ PASS | Each stage has Pydantic input/output models |
| Independently testable stages | ✅ PASS | Unit tests per stage without full pipeline |
| Declarative configuration | ✅ PASS | YAML config for queue settings, file limits, retention |
| Idempotent queue operations | ✅ PASS | Job ID-based operations; retries don't create duplicates |
| Sync and async execution | ✅ PASS | FastAPI async endpoints; Celery async workers |

### II. Test-First Development (NON-NEGOTIABLE)

| Requirement | Compliance | Implementation |
|-------------|------------|----------------|
| TDD methodology | ✅ PASS | Tests written before implementation in tasks.md |
| Contract tests for schemas | ✅ PASS | Pydantic model validation + OpenAPI contract tests |
| Integration tests for queue | ✅ PASS | Redis queue reliability tests (retry, timeout) |
| Performance tests | ✅ PASS | Benchmark suite for upload/status endpoints |

### III. Observability & Reliability

| Requirement | Compliance | Implementation |
|-------------|------------|----------------|
| Structured logging | ✅ PASS | structlog with correlation IDs |
| Metrics tracking | ✅ PASS | Prometheus metrics for queue depth, latency, rates |
| Timing/resource data | ✅ PASS | Stage-level timing in logs and metrics |
| Dead-letter queue | ✅ PASS | Failed jobs route to DLQ with full context |
| Circuit breakers | ✅ PASS | Circuit breaker for storage service |

**Gate Status**: ✅ PASSED - All constitution requirements satisfied

## Project Structure

### Documentation (this feature)

```text
specs/001-image-upload-queue/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output (OpenAPI specs)
│   └── api.yaml
└── tasks.md             # Phase 2 output (/speckit.tasks command)
```

### Source Code (repository root)

```text
src/
├── api/                 # FastAPI application
│   ├── __init__.py
│   ├── main.py          # App factory and startup
│   ├── routes/          # Endpoint handlers
│   │   ├── __init__.py
│   │   ├── upload.py    # POST /jobs (single + batch)
│   │   └── status.py    # GET /jobs/{id}
│   └── dependencies.py  # Shared deps (storage, queue)
├── stages/              # Pipeline stages (constitution: modular)
│   ├── __init__.py
│   ├── validation.py    # Image format/size validation stage
│   ├── storage.py       # File storage stage
│   └── queue.py         # Queue enqueue/dequeue stage
├── models/              # Pydantic models
│   ├── __init__.py
│   ├── job.py           # Job entity model
│   ├── image.py         # Image metadata model
│   └── responses.py     # API response models
├── workers/             # Celery workers (thin wrappers)
│   ├── __init__.py
│   └── processor.py     # Job processor worker
├── lib/                 # Shared utilities
│   ├── __init__.py
│   ├── storage.py       # Storage abstraction (local/S3)
│   ├── metrics.py       # Prometheus metrics
│   └── logging.py       # Structured logging setup
├── config/              # Configuration
│   ├── __init__.py
│   └── settings.py      # Pydantic settings model
└── __init__.py

tests/
├── conftest.py          # Shared fixtures
├── contract/            # Contract tests (API schemas)
│   ├── __init__.py
│   └── test_api_contracts.py
├── integration/         # Integration tests (queue, storage)
│   ├── __init__.py
│   ├── test_upload_flow.py
│   └── test_queue_reliability.py
└── unit/                # Unit tests (stages, models)
    ├── __init__.py
    ├── test_validation_stage.py
    ├── test_storage_stage.py
    └── test_job_model.py
```

**Structure Decision**: Single project structure selected. This is an API service without frontend. The structure follows constitution requirements with:
- `src/stages/` for modular pipeline stages
- `src/workers/` for thin Celery wrappers
- `src/lib/` for shared utilities (metrics, logging)
- `src/config/` for Pydantic configuration models

## Complexity Tracking

> No constitution violations. All requirements met with standard patterns.

| Aspect | Decision | Rationale |
|--------|----------|-----------|
| Storage | Redis + filesystem | Simpler than PostgreSQL for MVP; job metadata fits key-value pattern |
| Queue | Celery + Redis | Standard Python queue solution; constitution-compliant |
| API | FastAPI | Async-first, OpenAPI generation, Pydantic integration |
