# Research: Image Upload & Processing Queue

**Feature**: 001-image-upload-queue
**Date**: 2025-12-20
**Status**: Complete

## Technology Decisions

### 1. Web Framework: FastAPI

**Decision**: Use FastAPI as the REST API framework

**Rationale**:
- Native async/await support aligns with constitution requirement for sync/async execution
- Built-in OpenAPI schema generation for contract documentation
- First-class Pydantic integration for request/response validation
- High performance with Starlette/Uvicorn
- Extensive middleware support for metrics, logging, error handling

**Alternatives Considered**:
| Alternative | Why Rejected |
|-------------|--------------|
| Flask | Sync-first; requires extensions for async; no built-in OpenAPI |
| Django REST | Heavier; ORM-focused when we're using Redis; slower startup |
| Starlette | Lower-level; FastAPI provides better DX with same performance |

### 2. Task Queue: Celery with Redis

**Decision**: Use Celery with Redis as both broker and result backend

**Rationale**:
- Industry-standard Python task queue with proven reliability
- Redis broker provides fast message delivery and persistence
- Built-in retry mechanisms satisfy constitution idempotency requirement
- Monitoring tools (Flower) available for observability
- Horizontal scaling via worker processes

**Alternatives Considered**:
| Alternative | Why Rejected |
|-------------|--------------|
| RQ (Redis Queue) | Simpler but fewer features; limited retry control |
| Dramatiq | Less mature ecosystem; smaller community |
| Huey | Limited monitoring; less suitable for production scale |
| RabbitMQ broker | Additional infrastructure; Redis sufficient for MVP |

### 3. Job Identifier Format: ULID

**Decision**: Use ULID (Universally Unique Lexicographically Sortable Identifier)

**Rationale**:
- URL-safe (no special characters) satisfying FR-004
- Sortable by creation time (useful for queue ordering)
- Unpredictable (security requirement from assumptions)
- Compact (26 characters vs 36 for UUID)
- Python library available: `python-ulid`

**Alternatives Considered**:
| Alternative | Why Rejected |
|-------------|--------------|
| UUID4 | Not sortable; longer; requires base64 encoding for URL safety |
| Sequential IDs | Predictable; security concern |
| Snowflake IDs | Requires coordination; more complex setup |

### 4. Image Validation: Pillow with python-magic

**Decision**: Use Pillow for image parsing + python-magic for MIME verification

**Rationale**:
- Pillow: Validates image is parseable, extracts dimensions/format
- python-magic: Verifies file content matches claimed MIME type (security)
- Dual validation prevents file type spoofing attacks
- Both are well-maintained, constitution-aligned libraries

**Alternatives Considered**:
| Alternative | Why Rejected |
|-------------|--------------|
| Pillow only | Doesn't verify MIME; could accept renamed files |
| python-magic only | Can't validate image integrity/dimensions |
| OpenCV | Heavier; designed for processing, not validation |

### 5. File Storage: Abstracted with Local + S3 Support

**Decision**: Storage abstraction layer supporting local filesystem (dev) and S3-compatible (prod)

**Rationale**:
- Local filesystem simplifies development and testing
- S3-compatible storage for production scalability
- Abstraction allows swapping backends without code changes
- Satisfies constitution requirement for modularity

**Implementation**:
- Abstract `StorageBackend` protocol in `src/lib/storage.py`
- `LocalStorage` implementation for development
- `S3Storage` implementation for production
- Backend selected via configuration

### 6. Structured Logging: structlog

**Decision**: Use structlog for structured JSON logging

**Rationale**:
- Native structured logging with key-value context
- Correlation ID propagation across async contexts
- JSON output for log aggregation systems
- Constitution compliance for observability

**Configuration**:
- Development: Pretty-printed console output
- Production: JSON lines for log aggregators
- Automatic context binding for request ID, job ID

### 7. Metrics: Prometheus Client

**Decision**: Use prometheus-client for metrics exposition

**Rationale**:
- Industry standard for container/Kubernetes environments
- Constitution requires queue depth, latency, success/failure rates
- FastAPI middleware integration available
- Grafana dashboard compatibility

**Metrics to Expose**:
- `image_queue_upload_total` (counter): Uploads by status
- `image_queue_upload_duration_seconds` (histogram): Upload latency
- `image_queue_status_queries_total` (counter): Status queries
- `image_queue_depth` (gauge): Current queue depth
- `image_queue_job_duration_seconds` (histogram): Processing time by stage

### 8. Configuration: Pydantic Settings

**Decision**: Use pydantic-settings for configuration management

**Rationale**:
- Type-safe configuration with validation
- Environment variable support (12-factor app)
- Constitution requirement for declarative configuration
- Automatic documentation of config options

**Configuration Structure**:
```python
class Settings(BaseSettings):
    # API
    api_host: str = "0.0.0.0"
    api_port: int = 8000

    # Storage
    storage_backend: Literal["local", "s3"] = "local"
    storage_path: Path = Path("./uploads")

    # Queue
    redis_url: str = "redis://localhost:6379/0"
    celery_broker_url: str = "redis://localhost:6379/1"

    # Limits
    max_file_size_mb: int = 20
    max_batch_size: int = 10
    job_retention_hours: int = 24
```

## Best Practices Applied

### Image Upload Handling

1. **Streaming uploads**: Process file chunks without loading entire file into memory
2. **Early validation**: Validate file size from Content-Length header before accepting body
3. **Atomic storage**: Write to temp file, validate, then move to final location
4. **Cleanup on failure**: Delete partial uploads if validation fails

### Queue Reliability

1. **Idempotency keys**: Job ID used as idempotency key; retries don't create duplicates
2. **Visibility timeout**: Jobs invisible to other workers while processing
3. **Dead-letter queue**: Failed jobs after max retries go to DLQ for analysis
4. **Graceful shutdown**: Workers complete current job before terminating

### Error Handling Patterns

1. **Transient vs permanent**: Network/storage errors retry; validation errors fail immediately
2. **Exponential backoff**: Retry delays increase (1s, 2s, 4s, 8s, 16s)
3. **Circuit breaker**: Storage service circuit breaker prevents cascade failures
4. **Correlation IDs**: All logs/errors include job ID for tracing

## Security Considerations

1. **File validation**: Both MIME type and content validation prevent file type attacks
2. **Size limits**: Enforced at multiple layers (nginx, FastAPI, validation stage)
3. **Path traversal**: Job IDs are ULIDs; no user-controlled file paths
4. **Rate limiting**: To be implemented via middleware (not in MVP scope)
5. **Authentication**: Assumed handled externally per spec assumptions

## Performance Considerations

1. **Async I/O**: All file and Redis operations use async APIs
2. **Connection pooling**: Redis connection pool for API and Celery
3. **Batch optimization**: Batch upload creates multiple jobs in single Redis transaction
4. **Status caching**: Recent status queries cached in Redis with short TTL (5s)

## Open Questions Resolved

| Question | Resolution |
|----------|------------|
| Job ID format | ULID - sortable, URL-safe, unpredictable |
| Storage backend | Abstraction with local/S3 implementations |
| Queue technology | Celery + Redis (broker + backend) |
| Logging format | structlog with JSON output |
| Metrics format | Prometheus exposition |
