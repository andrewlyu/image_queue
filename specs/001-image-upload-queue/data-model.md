# Data Model: Image Upload & Processing Queue

**Feature**: 001-image-upload-queue
**Date**: 2025-12-20
**Storage**: Redis (job metadata), Filesystem/S3 (image files)

## Entity Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                           Job                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ id: ULID (primary key)                                    │   │
│  │ status: enum (queued|processing|completed|failed)         │   │
│  │ created_at: datetime                                      │   │
│  │ updated_at: datetime                                      │   │
│  │ queue_position: int | null                                │   │
│  │ error: ErrorInfo | null                                   │   │
│  │ result_ref: string | null                                 │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              │ 1:1                               │
│                              ▼                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ image: ImageMetadata                                      │   │
│  │ ├─ original_filename: string                              │   │
│  │ ├─ file_size: int (bytes)                                 │   │
│  │ ├─ format: enum (jpeg|png|webp)                           │   │
│  │ ├─ storage_key: string                                    │   │
│  │ └─ content_hash: string (SHA-256)                         │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

## Entities

### Job

Represents a single image processing request in the queue.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | ULID (string) | Yes | Unique identifier, URL-safe, sortable |
| `status` | JobStatus enum | Yes | Current processing state |
| `created_at` | datetime (ISO 8601) | Yes | When job was submitted |
| `updated_at` | datetime (ISO 8601) | Yes | Last status change |
| `queue_position` | int \| null | No | Position in queue (only when status=queued) |
| `error` | ErrorInfo \| null | No | Error details (only when status=failed) |
| `result_ref` | string \| null | No | Reference to result (only when status=completed) |
| `image` | ImageMetadata | Yes | Metadata about the uploaded image |

**Redis Key Pattern**: `job:{id}` → JSON serialized Job

### JobStatus (Enum)

| Value | Description | Valid Transitions |
|-------|-------------|-------------------|
| `queued` | Job accepted, waiting in queue | → processing |
| `processing` | Job currently being processed | → completed, failed |
| `completed` | Job finished successfully | (terminal) |
| `failed` | Job failed with error | (terminal) |

**State Diagram**:
```
          ┌─────────┐
    ──────►  queued │
          └────┬────┘
               │
               ▼
          ┌─────────────┐
          │ processing  │
          └──────┬──────┘
                 │
        ┌────────┴────────┐
        ▼                 ▼
  ┌───────────┐    ┌──────────┐
  │ completed │    │  failed  │
  └───────────┘    └──────────┘
```

### ImageMetadata

Metadata about the uploaded image file.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `original_filename` | string | Yes | Original name from upload |
| `file_size` | int | Yes | Size in bytes |
| `format` | ImageFormat enum | Yes | Detected image format |
| `storage_key` | string | Yes | Storage backend reference |
| `content_hash` | string | Yes | SHA-256 hash of file content |

### ImageFormat (Enum)

| Value | MIME Type | Extensions |
|-------|-----------|------------|
| `jpeg` | image/jpeg | .jpg, .jpeg |
| `png` | image/png | .png |
| `webp` | image/webp | .webp |

### ErrorInfo

Error details for failed jobs.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `code` | string | Yes | Error code (e.g., "VALIDATION_FAILED") |
| `message` | string | Yes | Human-readable error message |
| `details` | object \| null | No | Additional error context |
| `timestamp` | datetime | Yes | When error occurred |
| `retryable` | bool | Yes | Whether retry might succeed |

**Error Codes**:
| Code | Description | Retryable |
|------|-------------|-----------|
| `VALIDATION_FAILED` | File validation failed | No |
| `STORAGE_ERROR` | Storage backend error | Yes |
| `PROCESSING_TIMEOUT` | Job exceeded time limit | Yes |
| `PROCESSING_ERROR` | ML pipeline error | Depends |
| `QUEUE_FULL` | Queue capacity reached | Yes |

## Validation Rules

### Job

1. `id` MUST be a valid ULID (26 alphanumeric characters)
2. `status` MUST be one of the defined enum values
3. `queue_position` MUST be null unless status is "queued"
4. `error` MUST be null unless status is "failed"
5. `result_ref` MUST be null unless status is "completed"
6. `updated_at` MUST be >= `created_at`

### ImageMetadata

1. `original_filename` MUST be non-empty, max 255 characters
2. `original_filename` MUST be sanitized (no path separators)
3. `file_size` MUST be > 0 and <= 20MB (20,971,520 bytes)
4. `format` MUST match detected MIME type
5. `storage_key` MUST be a valid storage reference
6. `content_hash` MUST be a valid SHA-256 hex string (64 chars)

## Redis Data Structures

### Job Storage

```
# Individual job (hash or JSON string)
job:{ulid} → {
  "id": "01JFXYZ...",
  "status": "queued",
  "created_at": "2025-12-20T10:30:00Z",
  "updated_at": "2025-12-20T10:30:00Z",
  "queue_position": 5,
  "error": null,
  "result_ref": null,
  "image": {
    "original_filename": "photo.jpg",
    "file_size": 2048576,
    "format": "jpeg",
    "storage_key": "uploads/01JFXYZ.../photo.jpg",
    "content_hash": "a1b2c3d4..."
  }
}

# TTL: 24 hours after created_at (FR-013)
```

### Queue Management

```
# Pending jobs queue (sorted set by creation time)
queue:pending → ZADD score=timestamp member=job_id

# Queue position lookup
queue:position:{job_id} → int (cached, TTL 5s)

# Processing jobs (set with visibility timeout)
queue:processing → SADD job_id (with expiry for timeout detection)

# Dead letter queue (list)
queue:dlq → LPUSH job_id
```

### Metrics Counters

```
# Upload counters (for prometheus scraping)
metrics:uploads:total → int
metrics:uploads:success → int
metrics:uploads:failed → int

# Queue depth (gauge)
metrics:queue:depth → int
```

## File Storage Structure

### Local Filesystem

```
uploads/
├── {job_id}/
│   └── {sanitized_filename}
└── temp/
    └── {upload_id}  # Temporary during upload
```

### S3-Compatible

```
Bucket: image-queue-uploads
├── jobs/{job_id}/{sanitized_filename}
└── temp/{upload_id}
```

## Pydantic Models (Reference)

```python
from enum import Enum
from datetime import datetime
from pydantic import BaseModel, Field
from ulid import ULID

class JobStatus(str, Enum):
    QUEUED = "queued"
    PROCESSING = "processing"
    COMPLETED = "completed"
    FAILED = "failed"

class ImageFormat(str, Enum):
    JPEG = "jpeg"
    PNG = "png"
    WEBP = "webp"

class ImageMetadata(BaseModel):
    original_filename: str = Field(max_length=255)
    file_size: int = Field(gt=0, le=20_971_520)
    format: ImageFormat
    storage_key: str
    content_hash: str = Field(pattern=r"^[a-f0-9]{64}$")

class ErrorInfo(BaseModel):
    code: str
    message: str
    details: dict | None = None
    timestamp: datetime
    retryable: bool

class Job(BaseModel):
    id: str  # ULID
    status: JobStatus
    created_at: datetime
    updated_at: datetime
    queue_position: int | None = None
    error: ErrorInfo | None = None
    result_ref: str | None = None
    image: ImageMetadata
```
