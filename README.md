# Image Queue

A Python-based image upload and processing queue system for ML pipelines. Upload images, track processing status, and retrieve results through a simple REST API.

## Features

- **Single & Batch Upload**: Upload 1-10 images per request (JPEG, PNG, WebP)
- **Job Tracking**: Unique job IDs with real-time status updates
- **Queue Management**: FIFO processing with position tracking
- **Reliability**: Dead-letter queues, retries, circuit breakers
- **Observability**: Structured logging, Prometheus metrics

## Tech Stack

| Component | Technology |
|-----------|------------|
| API | FastAPI + Uvicorn |
| Queue | Celery + Redis |
| Storage | Local filesystem / S3-compatible |
| Validation | Pillow + python-magic |
| Testing | pytest + httpx |

## Quick Start

### Prerequisites

- Python 3.11+
- Redis server

### Installation

```bash
# Clone and setup
git clone <repository-url>
cd image_queue

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install -e ".[dev]"
```

### Start Services

```bash
# Terminal 1: Start Redis (Docker)
docker run -d --name redis -p 6379:6379 redis:7-alpine

# Terminal 2: Start API
uvicorn src.api.main:app --reload --port 8000

# Terminal 3: Start worker
celery -A src.workers worker --loglevel=info
```

### Test It

```bash
# Upload an image
curl -X POST http://localhost:8000/jobs \
  -F "files=@your_image.jpg"

# Check status (use job ID from response)
curl http://localhost:8000/jobs/<job_id>
```

## API Reference

### Upload Images

```http
POST /jobs
Content-Type: multipart/form-data
```

**Request**: Form field `files` with 1-10 image files

**Response** (201):
```json
{
  "jobs": [
    {
      "id": "01JFXYZ123456789ABCDEFGH",
      "status": "queued",
      "queue_position": 1
    }
  ]
}
```

### Get Job Status

```http
GET /jobs/{job_id}
```

**Response** (200):
```json
{
  "id": "01JFXYZ123456789ABCDEFGH",
  "status": "queued",
  "created_at": "2025-12-20T10:30:00Z",
  "updated_at": "2025-12-20T10:30:00Z",
  "queue_position": 1,
  "image": {
    "original_filename": "photo.jpg",
    "file_size": 2048576,
    "format": "jpeg"
  }
}
```

**Status Values**: `queued` → `processing` → `completed` | `failed`

### Health Check

```http
GET /health
```

## Configuration

Create a `.env` file:

```bash
# API
API_HOST=0.0.0.0
API_PORT=8000

# Storage
STORAGE_BACKEND=local        # local | s3
STORAGE_PATH=./uploads

# Redis
REDIS_URL=redis://localhost:6379/0
CELERY_BROKER_URL=redis://localhost:6379/1

# Limits
MAX_FILE_SIZE_MB=20
MAX_BATCH_SIZE=10
JOB_RETENTION_HOURS=24
```

## Project Structure

```
src/
├── api/                 # FastAPI application
│   ├── main.py          # App factory
│   ├── routes/          # Endpoint handlers
│   └── dependencies.py  # Shared dependencies
├── stages/              # Pipeline stages
│   ├── validation.py    # Image validation
│   ├── storage.py       # File storage
│   └── queue.py         # Queue operations
├── models/              # Pydantic models
│   ├── job.py           # Job entity
│   ├── image.py         # Image metadata
│   └── responses.py     # API responses
├── workers/             # Celery workers
│   └── processor.py     # Job processor
├── lib/                 # Utilities
│   ├── storage.py       # Storage abstraction
│   ├── metrics.py       # Prometheus metrics
│   └── logging.py       # Structured logging
└── config/
    └── settings.py      # Configuration

tests/
├── unit/                # Unit tests
├── integration/         # Integration tests
└── contract/            # API contract tests
```

## Development

### Run Tests

```bash
# All tests
pytest

# With coverage
pytest --cov=src --cov-report=html

# Specific category
pytest tests/unit/
pytest tests/integration/
```

### Code Quality

```bash
# Linting
ruff check src/ tests/

# Type checking
mypy src/

# Formatting
black src/ tests/
isort src/ tests/
```

### API Documentation

- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc
- OpenAPI spec: http://localhost:8000/openapi.json

## Error Codes

| Code | Description | Retryable |
|------|-------------|-----------|
| `VALIDATION_FAILED` | Invalid file format or size | No |
| `STORAGE_ERROR` | Storage service error | Yes |
| `QUEUE_FULL` | Queue capacity reached | Yes |
| `PROCESSING_TIMEOUT` | Job exceeded time limit | Yes |
| `NOT_FOUND` | Job ID not found | No |

## Metrics

Prometheus metrics available at `/metrics`:

- `image_queue_upload_total` - Upload count by status
- `image_queue_upload_duration_seconds` - Upload latency
- `image_queue_status_queries_total` - Status query count
- `image_queue_depth` - Current queue depth

## License

MIT
