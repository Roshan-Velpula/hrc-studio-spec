# 🌐 API Specification - HRC Studio

## Base Configuration

- **Base URL**: `http://localhost:8000`
- **API Prefix**: `/api/v1`
- **Content-Type**: `application/json`
- **CORS**: Enabled for `http://localhost:5173` (frontend dev server)

## API Endpoints Overview

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/experiments` | GET, POST | List/create experiments |
| `/experiments/{id}` | GET, PUT, DELETE | Get/update/delete experiment |
| `/experiments/{id}/catalog` | POST | Upload catalog for experiment |
| `/experiments/{id}/dataset` | POST | Upload ground truth dataset |
| `/experiments/{id}/runs` | POST | Trigger evaluation run |
| `/runs/{id}` | GET | Get run details |
| `/runs/{id}/status` | GET | Get run status (for polling) |
| `/runs/{id}/metrics` | GET | Get evaluation metrics |
| `/runs/{id}/predictions` | GET | Get predictions (paginated) |
| `/runs/{id}/analysis/{label}` | GET | Deep dive for specific label |
| `/catalogs/{id}` | GET | Get catalog details |
| `/catalogs/{id}/diff` | GET | Compare two catalogs |
| `/models` | GET | List available OpenAI models |

---

## Detailed API Endpoints

### 1. Experiments

#### List Experiments

```http
GET /api/v1/experiments?limit=20&offset=0
```

**Query Parameters**:
- `limit` (int, optional): Number of results (default: 20)
- `offset` (int, optional): Pagination offset (default: 0)

**Response** (200 OK):
```json
{
  "experiments": [
    {
      "id": "exp-123",
      "name": "Refined BAD_PRODUCT taxonomy",
      "description": "Added new issues for product quality",
      "status": "completed",
      "created_at": "2025-01-15T10:30:00Z",
      "latest_run_id": "run-456"
    }
  ],
  "total": 42,
  "limit": 20,
  "offset": 0
}
```

#### Create Experiment

```http
POST /api/v1/experiments
```

**Request Body**:
```json
{
  "name": "Experiment name",
  "description": "Optional description"
}
```

**Response** (201 Created):
```json
{
  "id": "exp-789",
  "name": "Experiment name",
  "description": "Optional description",
  "status": "draft",
  "created_at": "2025-01-15T11:00:00Z"
}
```

#### Get Experiment

```http
GET /api/v1/experiments/{experiment_id}
```

**Response** (200 OK):
```json
{
  "id": "exp-123",
  "name": "Refined BAD_PRODUCT taxonomy",
  "description": "Added new issues",
  "status": "completed",
  "created_at": "2025-01-15T10:30:00Z",
  "catalog_version": {
    "id": "cat-456",
    "version_name": "v2.4.0",
    "yaml_hash": "abc123...",
    "file_path": "storage/catalogs/cat-456.yaml"
  },
  "dataset": {
    "file_path": "storage/datasets/data-789.csv",
    "sample_size": 500
  },
  "runs": [
    {
      "id": "run-111",
      "model_id": "gpt-4o",
      "status": "completed",
      "started_at": "2025-01-15T10:35:00Z",
      "completed_at": "2025-01-15T10:42:00Z"
    }
  ]
}
```

#### Delete Experiment

```http
DELETE /api/v1/experiments/{experiment_id}
```

**Response** (204 No Content)

---

### 2. Catalog Management

#### Upload Catalog

```http
POST /api/v1/experiments/{experiment_id}/catalog
```

**Request Body** (multipart/form-data):
```
catalog_file: <file.yaml>
version_name: "v2.4.0"
is_production: false
```

**Response** (201 Created):
```json
{
  "id": "cat-456",
  "experiment_id": "exp-123",
  "version_name": "v2.4.0",
  "yaml_hash": "abc123def456...",
  "file_path": "storage/catalogs/cat-456.yaml",
  "is_production": false,
  "issue_count": 48,
  "contact_type_count": 6,
  "created_at": "2025-01-15T10:31:00Z"
}
```

#### Get Catalog

```http
GET /api/v1/catalogs/{catalog_id}
```

**Response** (200 OK):
```json
{
  "id": "cat-456",
  "version_name": "v2.4.0",
  "yaml_content": "- contact_type: BAD_PRODUCT\n  issues:\n...",
  "yaml_hash": "abc123...",
  "is_production": false,
  "parsed_data": {
    "contact_types": [
      {
        "name": "BAD_PRODUCT",
        "issue_count": 12,
        "issues": ["WRONG_COLOR", "WRONG_MODEL", ...]
      }
    ]
  },
  "created_at": "2025-01-15T10:31:00Z"
}
```

#### Compare Catalogs (Diff)

```http
GET /api/v1/catalogs/{catalog_id}/diff?baseline={baseline_catalog_id}
```

**Query Parameters**:
- `baseline` (string, required): Baseline catalog ID to compare against

**Response** (200 OK):
```json
{
  "baseline": {
    "id": "cat-prod",
    "version_name": "production-v2.3.1",
    "issue_count": 45
  },
  "experiment": {
    "id": "cat-456",
    "version_name": "v2.4.0",
    "issue_count": 48
  },
  "diff": {
    "added_issues": [
      {
        "id": "NEW_ISSUE_1",
        "contact_type": "BAD_PRODUCT",
        "description": "..."
      }
    ],
    "removed_issues": [
      {
        "id": "OLD_ISSUE",
        "contact_type": "BAD_PRODUCT"
      }
    ],
    "modified_issues": [
      {
        "id": "EXISTING_ISSUE",
        "changes": {
          "description": {
            "old": "Old description",
            "new": "New description"
          },
          "examples": {
            "added": ["New example"],
            "removed": []
          }
        }
      }
    ],
    "summary": {
      "total_changes": 5,
      "added": 3,
      "removed": 1,
      "modified": 1
    }
  }
}
```

---

### 3. Dataset Upload

#### Upload Ground Truth Dataset

```http
POST /api/v1/experiments/{experiment_id}/dataset
```

**Request Body** (multipart/form-data):
```
dataset_file: <file.csv>
```

**Response** (201 Created):
```json
{
  "file_path": "storage/datasets/data-789.csv",
  "sample_size": 500,
  "columns": ["SAV_LINE_ID", "CONVERSATION_CONTENT", "Mapped_issue"],
  "validation": {
    "valid": true,
    "required_columns_present": true,
    "missing_values": {
      "CONVERSATION_CONTENT": 0,
      "Mapped_issue": 2
    }
  }
}
```

---

### 4. Evaluation Runs

#### Trigger Evaluation Run

```http
POST /api/v1/experiments/{experiment_id}/runs
```

**Request Body**:
```json
{
  "model_id": "gpt-4o",
  "catalog_version_id": "cat-456",
  "dataset_path": "storage/datasets/data-789.csv",
  "sample_size": 500
}
```

**Response** (202 Accepted):
```json
{
  "run_id": "run-111",
  "status": "queued",
  "message": "Evaluation queued for processing"
}
```

#### Get Run Status

```http
GET /api/v1/runs/{run_id}/status
```

**Response** (200 OK):
```json
{
  "run_id": "run-111",
  "status": "running",
  "progress": {
    "current": 250,
    "total": 500,
    "percentage": 50.0
  },
  "estimated_completion": "2025-01-15T10:45:00Z"
}
```

**Possible status values**: `queued`, `running`, `completed`, `failed`

#### Get Run Details

```http
GET /api/v1/runs/{run_id}
```

**Response** (200 OK):
```json
{
  "id": "run-111",
  "experiment_id": "exp-123",
  "catalog_version_id": "cat-456",
  "model_id": "gpt-4o",
  "sample_size": 500,
  "status": "completed",
  "started_at": "2025-01-15T10:35:00Z",
  "completed_at": "2025-01-15T10:42:00Z",
  "duration_seconds": 420,
  "total_cost_usd": 1.24,
  "error_rate": 0.012
}
```

---

### 5. Evaluation Metrics

#### Get Evaluation Metrics

```http
GET /api/v1/runs/{run_id}/metrics
```

**Response** (200 OK):
```json
{
  "run_id": "run-111",
  "overall": {
    "exact_match": 0.467,
    "hamming_loss": 0.071,
    "jaccard_score": 0.701
  },
  "per_label": [
    {
      "label": "imei",
      "precision": 1.000,
      "recall": 1.000,
      "f1_score": 1.000,
      "support": 7
    },
    {
      "label": "invoice",
      "precision": 0.978,
      "recall": 0.889,
      "f1_score": 0.931,
      "support": 9
    }
  ],
  "cost_breakdown": {
    "avg_cost_per_conversation": 0.00248,
    "total_cost": 1.24,
    "prompt_cost": 1.19,
    "completion_cost": 0.05
  }
}
```

---

### 6. Predictions

#### Get Predictions (Paginated)

```http
GET /api/v1/runs/{run_id}/predictions?limit=50&offset=0&filter_errors=false
```

**Query Parameters**:
- `limit` (int, optional): Results per page (default: 50)
- `offset` (int, optional): Pagination offset (default: 0)
- `filter_errors` (bool, optional): Show only errors (default: false)

**Response** (200 OK):
```json
{
  "predictions": [
    {
      "id": "pred-1",
      "conversation_id": "SAV-12345",
      "ground_truth": ["wrong_color", "late_delivery"],
      "predicted_issues": ["wrong_color", "late_shipping"],
      "is_exact_match": false,
      "conversation_content": "Customer: I ordered...",
      "cost_usd": 0.00248
    }
  ],
  "total": 500,
  "limit": 50,
  "offset": 0,
  "has_more": true
}
```

---

### 7. Deep Dive Analysis

#### Get Label-Specific Analysis

```http
GET /api/v1/runs/{run_id}/analysis/{label}?sample_size=10
```

**Path Parameters**:
- `label` (string): Issue label (e.g., "display_issues")

**Query Parameters**:
- `sample_size` (int, optional): Sample conversations per error type (default: 10)

**Response** (200 OK):
```json
{
  "label": "display_issues",
  "metrics": {
    "precision": 0.96,
    "recall": 0.59,
    "f1_score": 0.73,
    "support": 39
  },
  "confusion_matrix": {
    "true_positives": 23,
    "false_positives": 1,
    "false_negatives": 16,
    "true_negatives": 460
  },
  "confusion_patterns": {
    "false_positive_confusions": [
      {"label": "body_appearance", "count": 8},
      {"label": "scratches", "count": 5}
    ],
    "false_negative_confusions": [
      {"label": "other_issues", "count": 12},
      {"label": "screen_defects", "count": 4}
    ]
  },
  "sample_conversations": {
    "false_positives": [
      {
        "conversation_id": "SAV-123",
        "conversation_content": "Customer: The screen has...",
        "ground_truth": ["body_appearance"],
        "predicted": ["display_issues", "body_appearance"]
      }
    ],
    "false_negatives": [
      {
        "conversation_id": "SAV-456",
        "conversation_content": "Customer: My display...",
        "ground_truth": ["display_issues", "scratches"],
        "predicted": ["scratches"]
      }
    ],
    "true_positives": [
      {
        "conversation_id": "SAV-789",
        "conversation_content": "Customer: The screen is broken...",
        "ground_truth": ["display_issues"],
        "predicted": ["display_issues"]
      }
    ]
  }
}
```

---

### 8. Utility Endpoints

#### List Available Models

```http
GET /api/v1/models
```

**Response** (200 OK):
```json
{
  "models": [
    {
      "id": "gpt-4o",
      "name": "GPT-4o",
      "description": "Latest multimodal model",
      "input_cost_per_1m": 2.50,
      "output_cost_per_1m": 10.00
    },
    {
      "id": "gpt-4.1-mini",
      "name": "GPT-4.1 Mini",
      "description": "Fast and cost-effective",
      "input_cost_per_1m": 0.15,
      "output_cost_per_1m": 0.60
    },
    {
      "id": "gpt-4-turbo",
      "name": "GPT-4 Turbo",
      "description": "Previous generation",
      "input_cost_per_1m": 10.00,
      "output_cost_per_1m": 30.00
    }
  ]
}
```

---

## Error Responses

### Standard Error Format

```json
{
  "error": {
    "type": "ValidationError",
    "message": "Invalid catalog YAML",
    "details": {
      "line": 42,
      "field": "contact_type",
      "reason": "Missing required field"
    }
  }
}
```

### HTTP Status Codes

| Code | Meaning | When Used |
|------|---------|-----------|
| 200 | OK | Successful GET request |
| 201 | Created | Successful POST creating resource |
| 202 | Accepted | Async operation queued |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Invalid request data |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Resource already exists (e.g., duplicate hash) |
| 422 | Unprocessable Entity | Validation failed |
| 500 | Internal Server Error | Server error |

---

## Pydantic Schemas (Request/Response Models)

### schemas/experiment.py

```python
from pydantic import BaseModel, Field
from datetime import datetime
from typing import Optional, List
from enum import Enum

class ExperimentStatus(str, Enum):
    DRAFT = "draft"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"

class ExperimentCreate(BaseModel):
    name: str = Field(..., min_length=1, max_length=255)
    description: Optional[str] = None

class ExperimentResponse(BaseModel):
    id: str
    name: str
    description: Optional[str]
    status: ExperimentStatus
    created_at: datetime
    
    class Config:
        from_attributes = True

class ExperimentDetail(ExperimentResponse):
    catalog_version: Optional[dict]
    dataset: Optional[dict]
    runs: List[dict]
```

### schemas/run.py

```python
from pydantic import BaseModel, Field
from datetime import datetime
from typing import Optional
from enum import Enum

class RunStatus(str, Enum):
    QUEUED = "queued"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"

class RunCreate(BaseModel):
    model_id: str = Field(..., description="OpenAI model ID")
    catalog_version_id: str
    dataset_path: str
    sample_size: int = Field(..., gt=0)

class RunResponse(BaseModel):
    id: str
    experiment_id: str
    status: RunStatus
    model_id: str
    sample_size: int
    started_at: Optional[datetime]
    completed_at: Optional[datetime]
    duration_seconds: Optional[int]
    total_cost_usd: Optional[float]
    error_rate: Optional[float]
    
    class Config:
        from_attributes = True
```

### schemas/metrics.py

```python
from pydantic import BaseModel
from typing import List

class OverallMetrics(BaseModel):
    exact_match: float
    hamming_loss: float
    jaccard_score: float

class PerLabelMetric(BaseModel):
    label: str
    precision: float
    recall: float
    f1_score: float
    support: int

class MetricsResponse(BaseModel):
    run_id: str
    overall: OverallMetrics
    per_label: List[PerLabelMetric]
    cost_breakdown: dict
```

---

## FastAPI Implementation Example

### main.py

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.api import experiments, runs, catalogs, models

app = FastAPI(
    title="HRC Studio API",
    description="Evaluation platform for Help Request Classification",
    version="1.0.0"
)

# CORS middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Include routers
app.include_router(experiments.router, prefix="/api/v1/experiments", tags=["experiments"])
app.include_router(runs.router, prefix="/api/v1/runs", tags=["runs"])
app.include_router(catalogs.router, prefix="/api/v1/catalogs", tags=["catalogs"])
app.include_router(models.router, prefix="/api/v1/models", tags=["models"])

@app.get("/health")
def health_check():
    return {"status": "ok"}
```

### api/experiments.py

```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from typing import List
from uuid import uuid4

from app.database import get_db_session
from app.schemas.experiment import ExperimentCreate, ExperimentResponse
from app.models.experiment import Experiment
from app.repositories.experiment_repository import ExperimentRepository

router = APIRouter()

@router.post("/", response_model=ExperimentResponse, status_code=201)
def create_experiment(
    data: ExperimentCreate,
    db: Session = Depends(get_db_session)
):
    """Create new experiment"""
    repo = ExperimentRepository(db)
    experiment = repo.create(name=data.name, description=data.description)
    return experiment

@router.get("/", response_model=List[ExperimentResponse])
def list_experiments(
    limit: int = 20,
    offset: int = 0,
    db: Session = Depends(get_db_session)
):
    """List all experiments"""
    repo = ExperimentRepository(db)
    experiments = repo.list_all(limit=limit, offset=offset)
    return experiments

@router.get("/{experiment_id}", response_model=ExperimentResponse)
def get_experiment(
    experiment_id: str,
    db: Session = Depends(get_db_session)
):
    """Get experiment by ID"""
    repo = ExperimentRepository(db)
    experiment = repo.get_by_id(experiment_id)
    if not experiment:
        raise HTTPException(status_code=404, detail="Experiment not found")
    return experiment
```

---

## Testing API with curl

### Create Experiment
```bash
curl -X POST http://localhost:8000/api/v1/experiments \
  -H "Content-Type: application/json" \
  -d '{"name": "Test Experiment", "description": "My first test"}'
```

### Upload Catalog
```bash
curl -X POST http://localhost:8000/api/v1/experiments/exp-123/catalog \
  -F "catalog_file=@issues.yaml" \
  -F "version_name=v1.0.0"
```

### Trigger Run
```bash
curl -X POST http://localhost:8000/api/v1/experiments/exp-123/runs \
  -H "Content-Type: application/json" \
  -d '{
    "model_id": "gpt-4o",
    "catalog_version_id": "cat-456",
    "dataset_path": "storage/datasets/data-789.csv",
    "sample_size": 100
  }'
```

---

## API Documentation

FastAPI provides automatic interactive documentation:

- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc
- **OpenAPI JSON**: http://localhost:8000/openapi.json

---

## API Client (Frontend)

### api/client.ts

```typescript
import axios from 'axios';

const API_BASE_URL = 'http://localhost:8000/api/v1';

const client = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

export const api = {
  // Experiments
  listExperiments: () => client.get('/experiments'),
  createExperiment: (data: { name: string; description?: string }) =>
    client.post('/experiments', data),
  getExperiment: (id: string) => client.get(`/experiments/${id}`),
  
  // Runs
  createRun: (experimentId: string, data: any) =>
    client.post(`/experiments/${experimentId}/runs`, data),
  getRun: (runId: string) => client.get(`/runs/${runId}`),
  getRunMetrics: (runId: string) => client.get(`/runs/${runId}/metrics`),
  
  // Analysis
  getLabelAnalysis: (runId: string, label: string) =>
    client.get(`/runs/${runId}/analysis/${label}`),
};

export default api;
```

---

**Next**: Read `IMPLEMENTATION_STEPS.md` for step-by-step build instructions! 🛠️

