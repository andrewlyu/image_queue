# Quickstart: Image Upload & Processing Queue

Get the Image Queue API running locally in 5 minutes.

## Prerequisites

- Python 3.11+
- Redis server (local or Docker)
- pip or uv package manager

## Quick Setup

### 1. Install Dependencies

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -e ".[dev]"
```

### 2. Start Redis

```bash
# Option A: Docker (recommended)
docker run -d --name redis -p 6379:6379 redis:7-alpine

# Option B: Local Redis
redis-server
```

### 3. Configure Environment

```bash
# Create .env file
cat > .env << 'EOF'
# API
API_HOST=0.0.0.0
API_PORT=8000

# Storage
STORAGE_BACKEND=local
STORAGE_PATH=./uploads

# Queue
REDIS_URL=redis://localhost:6379/0
CELERY_BROKER_URL=redis://localhost:6379/1

# Limits
MAX_FILE_SIZE_MB=20
MAX_BATCH_SIZE=10
JOB_RETENTION_HOURS=24
EOF
```

### 4. Start the API

```bash
# Terminal 1: Start API server
uvicorn src.api.main:app --reload --host 0.0.0.0 --port 8000
```

### 5. Start Celery Worker (separate terminal)

```bash
# Terminal 2: Start Celery worker
celery -A src.workers worker --loglevel=info
```

## Verify Installation

### Check API Health

```bash
curl http://localhost:8000/health
# Expected: {"status": "healthy"}
```

### Upload a Test Image

```bash
# Upload single image
curl -X POST http://localhost:8000/jobs \
  -F "files=@test_image.jpg" \
  | jq

# Expected response:
# {
#   "jobs": [
#     {
#       "id": "01JFXYZ...",
#       "status": "queued",
#       "queue_position": 1
#     }
#   ]
# }
```

### Check Job Status

```bash
# Replace with actual job ID from upload response
curl http://localhost:8000/jobs/01JFXYZ... | jq

# Expected response:
# {
#   "id": "01JFXYZ...",
#   "status": "queued",
#   "queue_position": 1,
#   "created_at": "2025-12-20T10:30:00Z",
#   "image": {
#     "original_filename": "test_image.jpg",
#     "file_size": 102400,
#     "format": "jpeg"
#   }
# }
```

## API Endpoints Summary

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/jobs` | Upload image(s) for processing |
| GET | `/jobs/{id}` | Get job status |
| GET | `/health` | Health check |
| GET | `/metrics` | Prometheus metrics |

## Common Operations

### Upload Multiple Images (Batch)

```bash
curl -X POST http://localhost:8000/jobs \
  -F "files=@image1.jpg" \
  -F "files=@image2.png" \
  -F "files=@image3.webp" \
  | jq
```

### Watch Job Progress

```bash
# Poll status every 2 seconds
JOB_ID="01JFXYZ..."
while true; do
  STATUS=$(curl -s "http://localhost:8000/jobs/$JOB_ID" | jq -r '.status')
  echo "Status: $STATUS"
  if [[ "$STATUS" == "completed" || "$STATUS" == "failed" ]]; then
    break
  fi
  sleep 2
done
```

## Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=src --cov-report=html

# Run specific test categories
pytest tests/unit/           # Unit tests only
pytest tests/integration/    # Integration tests only
pytest tests/contract/       # Contract tests only
```

## Development Tools

### API Documentation

- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc
- OpenAPI JSON: http://localhost:8000/openapi.json

### Celery Monitoring (optional)

```bash
# Install Flower
pip install flower

# Start Flower dashboard
celery -A src.workers flower --port=5555

# Open http://localhost:5555
```

### Redis CLI

```bash
# Connect to Redis
redis-cli

# Check queue depth
ZCARD queue:pending

# List recent jobs
KEYS job:*
```

## Troubleshooting

### "Connection refused" to Redis

```bash
# Check if Redis is running
redis-cli ping
# Expected: PONG

# If not running, start it:
docker start redis  # If using Docker
# or
redis-server        # If running locally
```

### Celery worker not processing jobs

```bash
# Check Celery is connected to Redis
celery -A src.workers inspect active

# Check for errors in worker logs
celery -A src.workers worker --loglevel=debug
```

### File upload fails with "Unsupported format"

Ensure you're uploading a valid JPEG, PNG, or WebP image:

```bash
# Check file type
file your_image.jpg
# Should show: JPEG image data, ...

# Check MIME type
file --mime-type your_image.jpg
# Should show: image/jpeg
```

## Next Steps

1. Review the [API Contract](./contracts/api.yaml) for full endpoint details
2. Check [Data Model](./data-model.md) for entity structures
3. See [Research](./research.md) for technology decisions
