# GEM Data – Minimal Dataset Ingestion Service

## Overview
This project implements a simplified version of a contributor dataset ingestion service for GEM Data.  
The system accepts structured financial datasets, validates them against instrument schemas, and stores them in an S3-compatible layout with traceability, versioning, and basic contributor-specific rules.  
The focus is on demonstrating engineering thinking: service design, schema validation, data storage patterns, and infrastructure structure rather than a fully deployed production system.

---

## Architecture

### Key Design Decisions
- **FastAPI** chosen for its strong typing, speed, and built-in validation support.
- **JSON** for clarity and easier schema validation (CSV supported later).
- **S3-style layout** adopted to ensure contributor-level isolation and auditability.
- **Terraform** structure included to outline AWS resources and security posture.
- **Separation of concerns** between API, validation, storage, and schemas.

### High-Level Flow
1. A contributor posts a dataset to:  
   `POST /ingest/{service}/{instrument}`
2. The API validates request metadata and dataset structure.
3. If valid, the dataset is written into versioned storage (local/S3).
4. A metadata file is stored alongside the dataset for auditability.
5. The service returns an ingestion receipt with status.

### Architecture Diagram
```
                +------------------------+
                |     Contributor        |
                | (Bank / Hedge Fund)    |
                +-----------+------------+
                            |
                            | POST /ingest/{service}/{instrument}
                            v
                  +---------+----------+
                  |     FastAPI        |
                  |  Ingestion API     |
                  +---------+----------+
                            |
                +-----------+------------+
                | Schema & Semantic      |
                | Validation Layer       |
                +-----------+------------+
                            |
                  +---------+----------+
                  |  Storage Adapter   |
                  | (Local / S3 Layout)|
                  +---------+----------+
                            |
              s3://gem-data/contributors/{id}/{service}/{instrument}/{date}/{version}
```

---

## API

### `POST /ingest/{service}/{instrument}`
Ingest a dataset for a specific service and instrument.

#### Path Parameters
- `service`: e.g. `equity_options`
- `instrument`: e.g. `equity_vanilla_option`

#### Request Body (JSON)
```json
{
  "contributor_id": "bank_abc",
  "submission_type": "historical",
  "timestamp": "2025-01-15T10:00:00Z",
  "data": [
    {
      "underlier": "AAPL",
      "tenor": "1Y",
      "strike_pct": 100,
      "volatility": 0.23
    }
  ]
}
```

#### Response
```json
{
  "status": "accepted",
  "version": "v1",
  "path": "contributors/bank_abc/equity_options/equity_vanilla_option/2025-01-15/v1/"
}
```

---

## Validation

### Required Fields
- `contributor_id`
- `submission_type` (`historical` or `daily`)
- `timestamp`
- `data[]` (must not be empty)

### Instrument Rules (Example: Equity Vanilla Option)
| Field         | Type   | Notes |
|---------------|--------|-------|
| underlier     | str    | non-empty |
| tenor         | str    | must match patterns like 1M, 3M, 1Y |
| strike_pct    | float  | > 0 |
| volatility    | float  | 0–5 |

### Contributor-Specific Rules
Example:
- `bank_abc`: strike_pct ∈ [50, 150]
- `bank_xyz`: volatility cap = 2.0

These rules allow realistic variation in contributor data models.

---

## Storage & Versioning

### Layout
```
s3://gem-data/
  contributors/
    {contributor_id}/
      {service}/
        {instrument}/
          {submission_date}/
            v1/
              submission.json
              metadata.json
            v2/
              submission.json
              metadata.json
```

### Versioning Strategy
- Each successful ingestion writes to a new version folder (`v1`, `v2`, …).
- Version computed by counting existing version folders for that date.
- Ensures:
  - Auditability  
  - Idempotency  
  - No overwriting existing data  

### Idempotency
Handled by:
- Hashing payload to detect duplicates.
- If hash already exists → respond with existing version without rewriting.

---

## Observability

### Logs
- `ingestion_request_received`
- `validation_success`
- `validation_failure`
- `dataset_written`
- `dataset_version_created`

### Metrics (conceptual)
- `ingestion_success_count`
- `ingestion_failure_count`
- `schema_validation_error_count`
- `avg_payload_size_bytes`
- `latency_ms`

### Tracing
- Each request assigned a correlation ID.

---

## Scaling & Handling Large Payloads

### Techniques
- **Streaming upload** to avoid loading entire files into memory.
- **Chunked validation** for large CSVs.
- **S3 multipart upload** (if connecting to real AWS).
- **Async workers (Celery/SQS)** for heavy validation jobs.
- **Backpressure** before accepting oversized payloads.
- **Schema evolution system** through versioned schema folders.

### Future Improvements
- Auto-detect file type (CSV/JSON/Parquet).
- Asynchronous ingestion pipeline (API → queue → workers).
- Contributor-specific throttling & quotas.
- UI for dataset submission status.
- Automated schema documentation generation.

---

## Next Steps With More Time
If more time were available, I would:

- Add full CSV ingestion and streaming validators  
- Implement async pipeline with SQS or Kafka  
- Add proper authentication (API keys, IAM roles, STS)  
- Build a contributor dashboard for dataset history  
- Add Terraform modules for ECS + API Gateway + S3 + IAM  
- Add automated contract tests and integration tests  
- Implement schema registry with versioning  
