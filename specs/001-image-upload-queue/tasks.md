# Tasks: Image Upload & Processing Queue

**Input**: Design documents from `/specs/001-image-upload-queue/`
**Prerequisites**: plan.md (required), spec.md (required), research.md, data-model.md, contracts/api.yaml

**Tests**: Included per Constitution requirement (Test-First Development - NON-NEGOTIABLE)

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story?] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Single project**: `src/`, `tests/` at repository root
- Structure follows plan.md specification

---

## Phase 1: Setup

**Purpose**: Project initialization and configuration

- [ ] T001 Create project directory structure per plan.md (src/api/, src/stages/, src/models/, src/workers/, src/lib/, src/config/, tests/)
- [ ] T002 Initialize Python project with pyproject.toml (Python 3.11+, FastAPI, Celery, Redis, Pydantic, pytest dependencies)
- [ ] T003 [P] Create src/__init__.py with package initialization
- [ ] T004 [P] Create tests/conftest.py with shared pytest fixtures (Redis mock, test client, sample images)
- [ ] T005 [P] Configure linting with ruff.toml and formatting with pyproject.toml (black, isort)
- [ ] T006 [P] Create .env.example with all configuration variables from research.md

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**CRITICAL**: No user story work can begin until this phase is complete

- [ ] T007 Implement Settings model with Pydantic in src/config/settings.py (API host/port, storage backend, Redis URLs, limits)
- [ ] T008 [P] Implement structured logging setup with structlog in src/lib/logging.py (JSON format, correlation IDs)
- [ ] T009 [P] Implement Prometheus metrics definitions in src/lib/metrics.py (upload counters, queue depth gauge, latency histograms)
- [ ] T010 Implement storage abstraction protocol in src/lib/storage.py (StorageBackend protocol, LocalStorage, temp file handling)
- [ ] T011 Implement Redis connection factory in src/api/dependencies.py (connection pool, async client)
- [ ] T012 Create FastAPI app factory in src/api/main.py (lifespan, middleware, routes, health endpoint)
- [ ] T013 [P] Create Celery app configuration in src/workers/__init__.py (broker URL, result backend, task routes)

**Checkpoint**: Foundation ready - user story implementation can now begin

---

## Phase 3: User Story 1 - Upload Single Image (Priority: P1) MVP

**Goal**: Users can upload a single image and receive a job identifier with "queued" status

**Independent Test**: Upload a valid JPEG/PNG/WebP file, verify job ID returned and status is "queued"

### Tests for User Story 1 (TDD - Write First, Must Fail)

- [ ] T014 [P] [US1] Unit test for JobStatus enum and Job model validation in tests/unit/test_job_model.py
- [ ] T015 [P] [US1] Unit test for ImageMetadata model validation in tests/unit/test_image_model.py
- [ ] T016 [P] [US1] Unit test for validation stage (format, size checks) in tests/unit/test_validation_stage.py
- [ ] T017 [P] [US1] Unit test for storage stage (save, retrieve, delete) in tests/unit/test_storage_stage.py
- [ ] T018 [P] [US1] Unit test for queue stage (enqueue, position) in tests/unit/test_queue_stage.py
- [ ] T019 [US1] Contract test for POST /jobs endpoint schemas in tests/contract/test_api_contracts.py
- [ ] T020 [US1] Integration test for single image upload flow in tests/integration/test_upload_flow.py

### Implementation for User Story 1

- [ ] T021 [P] [US1] Implement JobStatus enum in src/models/job.py
- [ ] T022 [P] [US1] Implement ImageFormat enum in src/models/image.py
- [ ] T023 [P] [US1] Implement ErrorInfo model in src/models/job.py
- [ ] T024 [US1] Implement ImageMetadata model in src/models/image.py (validation rules from data-model.md)
- [ ] T025 [US1] Implement Job model in src/models/job.py (ULID generation, status transitions, Redis serialization)
- [ ] T026 [US1] Implement API response models in src/models/responses.py (CreateJobResponse, JobSummary, ErrorResponse)
- [ ] T027 [US1] Implement validation stage in src/stages/validation.py (MIME check with python-magic, Pillow parsing, size validation)
- [ ] T028 [US1] Implement storage stage in src/stages/storage.py (atomic write, SHA-256 hash, cleanup on failure)
- [ ] T029 [US1] Implement queue stage in src/stages/queue.py (Redis ZADD for pending queue, position calculation)
- [ ] T030 [US1] Implement POST /jobs route for single upload in src/api/routes/upload.py (file handling, pipeline orchestration)
- [ ] T031 [US1] Add upload metrics instrumentation in src/api/routes/upload.py (counter, latency histogram)
- [ ] T032 [US1] Add structured logging for upload operations in src/api/routes/upload.py (correlation ID, timing)

**Checkpoint**: User Story 1 complete - single image upload works independently

---

## Phase 4: User Story 2 - Check Job Status (Priority: P2)

**Goal**: Users can query job status by ID and see current state, queue position, or error details

**Independent Test**: Query status for a known job ID, verify correct status and metadata returned

### Tests for User Story 2 (TDD - Write First, Must Fail)

- [ ] T033 [P] [US2] Unit test for job retrieval from Redis in tests/unit/test_job_model.py
- [ ] T034 [P] [US2] Unit test for queue position lookup in tests/unit/test_queue_stage.py
- [ ] T035 [US2] Contract test for GET /jobs/{id} endpoint schemas in tests/contract/test_api_contracts.py
- [ ] T036 [US2] Integration test for status query flow in tests/integration/test_status_flow.py

### Implementation for User Story 2

- [ ] T037 [US2] Add Job.get_by_id() class method in src/models/job.py (Redis lookup, deserialization)
- [ ] T038 [US2] Add queue position refresh in src/stages/queue.py (cached position with 5s TTL)
- [ ] T039 [US2] Implement GET /jobs/{id} route in src/api/routes/status.py (job lookup, 404 handling)
- [ ] T040 [US2] Add status query metrics in src/api/routes/status.py (counter, latency)
- [ ] T041 [US2] Add structured logging for status queries in src/api/routes/status.py

**Checkpoint**: User Story 2 complete - status queries work independently

---

## Phase 5: User Story 3 - Upload Multiple Images (Priority: P3)

**Goal**: Users can upload 2-10 images in a single request, each getting its own job ID

**Independent Test**: Upload 3-5 images in one request, verify each gets unique job ID

### Tests for User Story 3 (TDD - Write First, Must Fail)

- [ ] T042 [P] [US3] Unit test for batch validation (max 10 files) in tests/unit/test_validation_stage.py
- [ ] T043 [P] [US3] Unit test for partial success handling in tests/unit/test_batch_processing.py
- [ ] T044 [US3] Contract test for batch upload response schemas in tests/contract/test_api_contracts.py
- [ ] T045 [US3] Integration test for batch upload flow in tests/integration/test_batch_upload_flow.py

### Implementation for User Story 3

- [ ] T046 [US3] Add PartialSuccessResponse and FileError models in src/models/responses.py
- [ ] T047 [US3] Extend POST /jobs route for batch handling in src/api/routes/upload.py (loop with individual validation)
- [ ] T048 [US3] Implement partial success logic in src/api/routes/upload.py (207 status, collect errors)
- [ ] T049 [US3] Add batch upload metrics in src/api/routes/upload.py (batch size histogram)
- [ ] T050 [US3] Optimize batch queue insertion in src/stages/queue.py (Redis pipeline for multiple ZADD)

**Checkpoint**: User Story 3 complete - batch uploads work independently

---

## Phase 6: Queue Worker & Reliability

**Purpose**: Background processing worker and reliability features (constitution compliance)

- [ ] T051 [P] Unit test for job processor worker in tests/unit/test_processor.py
- [ ] T052 [P] Integration test for queue reliability (retry, DLQ) in tests/integration/test_queue_reliability.py
- [ ] T053 Implement job processor Celery task in src/workers/processor.py (status transitions, result handling)
- [ ] T054 Implement dead-letter queue routing in src/stages/queue.py (move to DLQ after max retries)
- [ ] T055 Implement circuit breaker for storage in src/lib/storage.py (failure threshold, recovery)
- [ ] T056 Add job TTL expiration in src/models/job.py (24-hour retention per FR-013)

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T057 [P] Add comprehensive error handling middleware in src/api/main.py
- [ ] T058 [P] Add request ID middleware for correlation in src/api/main.py
- [ ] T059 [P] Create /metrics endpoint for Prometheus scraping in src/api/main.py
- [ ] T060 [P] Add OpenAPI schema validation against contracts/api.yaml in tests/contract/test_api_contracts.py
- [ ] T061 Run full test suite and verify all tests pass
- [ ] T062 Run mypy type checking and fix any errors
- [ ] T063 Run ruff linting and fix any issues
- [ ] T064 Validate quickstart.md instructions work end-to-end

---

## Dependencies & Execution Order

### Phase Dependencies

```
Phase 1: Setup
    │
    ▼
Phase 2: Foundational (BLOCKS all user stories)
    │
    ├──────────────────────────────────┐
    ▼                                  ▼
Phase 3: User Story 1 (P1)     Phase 4: User Story 2 (P2)
    │                                  │
    └──────────────┬───────────────────┘
                   ▼
           Phase 5: User Story 3 (P3)
                   │
                   ▼
           Phase 6: Queue Worker
                   │
                   ▼
           Phase 7: Polish
```

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Phase 2 - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Phase 2 - Uses Job model from US1 but tests independently
- **User Story 3 (P3)**: Can start after Phase 2 - Extends US1 upload route, best done after US1

### Within Each User Story

1. Tests MUST be written and FAIL before implementation (TDD)
2. Models before stages
3. Stages before routes
4. Core implementation before metrics/logging
5. Verify tests PASS after implementation

### Parallel Opportunities

**Phase 1** (all parallel after T001-T002):
```
T003, T004, T005, T006
```

**Phase 2** (parallel groups):
```
T008, T009 (parallel - no dependencies)
T012, T013 (parallel - after T007, T010, T011)
```

**User Story 1 Tests** (all parallel):
```
T014, T015, T016, T017, T018
```

**User Story 1 Implementation** (parallel groups):
```
T021, T022, T023 (enums - parallel)
T027, T028, T029 (stages - parallel after models)
```

---

## Parallel Example: User Story 1

```bash
# Launch all tests for User Story 1 together (TDD - must fail first):
Task: "Unit test for JobStatus enum and Job model in tests/unit/test_job_model.py"
Task: "Unit test for ImageMetadata model in tests/unit/test_image_model.py"
Task: "Unit test for validation stage in tests/unit/test_validation_stage.py"
Task: "Unit test for storage stage in tests/unit/test_storage_stage.py"
Task: "Unit test for queue stage in tests/unit/test_queue_stage.py"

# Launch enum models together:
Task: "Implement JobStatus enum in src/models/job.py"
Task: "Implement ImageFormat enum in src/models/image.py"
Task: "Implement ErrorInfo model in src/models/job.py"

# Launch stages together (after models complete):
Task: "Implement validation stage in src/stages/validation.py"
Task: "Implement storage stage in src/stages/storage.py"
Task: "Implement queue stage in src/stages/queue.py"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test single image upload independently
5. Deploy/demo if ready - this is a working MVP!

### Incremental Delivery

1. Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy (MVP!)
3. Add User Story 2 → Test independently → Deploy
4. Add User Story 3 → Test independently → Deploy
5. Add Queue Worker → Full reliability
6. Polish → Production ready

### TDD Workflow (Constitution Requirement)

For each user story:
1. Write ALL tests first (T0XX marked with [US#])
2. Run tests → Verify they FAIL (Red)
3. Implement code (T0XX implementation tasks)
4. Run tests → Verify they PASS (Green)
5. Refactor if needed → Keep tests green
6. Move to next story

---

## Notes

- [P] tasks = different files, no dependencies on incomplete tasks
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- TDD is NON-NEGOTIABLE per constitution - tests MUST fail before implementation
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
