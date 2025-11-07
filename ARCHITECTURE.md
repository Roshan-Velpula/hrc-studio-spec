# 🏗️ HRC Studio - System Architecture

## Overview

HRC Studio is a local web application for evaluating Help Request Classification experiments. It enables rapid iteration on YAML catalogs and LLM model selection with comprehensive evaluation metrics and error analysis.

## Architecture Pattern

**Pattern**: Clean Architecture + Repository Pattern  
**Communication**: REST API between frontend and backend  
**State Management**: Frontend uses React Query for server state  
**Data Flow**: Unidirectional (Frontend → API → Service → Repository → Database)

## System Components

```
┌─────────────────────────────────────────────────────────────────┐
│                        Browser (React)                           │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  UI Components (Catalog Editor, Dashboard, Deep Dive)      │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  React Query (Server State Cache)                          │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  API Client (Axios)                                        │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              ↓ HTTP/JSON
┌─────────────────────────────────────────────────────────────────┐
│                     FastAPI Backend                              │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  API Layer (Routers)                                       │ │
│  │  • /experiments, /runs, /catalogs, /evaluations           │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Service Layer (Business Logic)                           │ │
│  │  • EvaluationEngine, ComparisonService, CatalogService    │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  HRC Integration Layer                                     │ │
│  │  • CatalogRepository, PromptBuilder, PredictionClient     │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Repository Layer (Data Access)                            │ │
│  │  • ExperimentRepo, RunRepo, PredictionRepo                │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              ↓ SQL/Files
┌─────────────────────────────────────────────────────────────────┐
│                      Storage Layer                               │
│  ┌──────────────────────┬────────────────────────────────────┐  │
│  │  SQLite Database     │  File System                       │  │
│  │  • experiments       │  • storage/catalogs/*.yaml         │  │
│  │  • runs              │  • storage/datasets/*.csv          │  │
│  │  • predictions       │  • storage/artifacts/*.json        │  │
│  │  • metrics           │                                    │  │
│  └──────────────────────┴────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## Technology Stack

### Backend Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Web Framework** | FastAPI 0.104+ | REST API, async support, auto-docs |
| **ORM** | SQLAlchemy 2.0+ | Database abstraction, type-safe queries |
| **Validation** | Pydantic v2 | Request/response validation, settings |
| **Database** | SQLite | Local storage, zero-config |
| **Task Management** | Synchronous (for MVP) | Run evaluations in request context |
| **YAML Parser** | PyYAML | Parse catalog files |
| **Data Processing** | Pandas | DataFrame operations |
| **ML Evaluation** | scikit-learn | MultiLabelBinarizer, metrics |
| **LLM Client** | OpenAI SDK | API calls (from HRC) |
| **CORS** | fastapi.middleware.cors | Allow frontend requests |

### Frontend Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Framework** | React 18 | UI components, hooks |
| **Language** | TypeScript | Type safety |
| **Build Tool** | Vite | Fast dev server, HMR |
| **UI Library** | shadcn/ui | Pre-built components |
| **Styling** | Tailwind CSS | Utility-first CSS |
| **Code Editor** | Monaco Editor | YAML editing |
| **Charts** | Recharts | Interactive visualizations |
| **HTTP Client** | Axios | API requests |
| **Server State** | React Query | Cache, refetch, mutations |
| **Routing** | React Router v6 | Client-side routing |
| **Diff Viewer** | react-diff-viewer-continued | Git-style diffs |

## Core Services

### 1. EvaluationEngine Service

**Responsibility**: Execute full evaluation pipeline

**Input**:
- Ground truth DataFrame (from CSV)
- Catalog YAML content (as string)
- Model ID (e.g., "gpt-4o")
- Run metadata (experiment_id, run_id)

**Process**:
1. Parse catalog YAML using `YamlIssueCatalogRepository`
2. Build system prompt using `YamlPromptRepository`
3. Generate Pydantic schema using `build_llm_output_schema`
4. Preprocess conversations using `ConversationBatchService`
5. Get predictions using `OpenAIPredictionClient`
6. Calculate metrics using `MultiLabelBinarizer` + sklearn
7. Store predictions and metrics in database

**Output**:
- EvaluationResult object with metrics
- Stored predictions in database
- Stored metrics in database

**Code Structure**:
```python
class EvaluationEngine:
    def __init__(
        self,
        catalog_service: CatalogService,
        prompt_service: PromptService,
        prediction_service: PredictionService,
        metrics_service: MetricsService
    ):
        pass
    
    async def run_evaluation(
        self,
        ground_truth_df: pd.DataFrame,
        catalog_yaml: str,
        model_id: str,
        run_id: str
    ) -> EvaluationResult:
        # Implementation
        pass
```

### 2. ComparisonService

**Responsibility**: Compare two evaluation runs

**Input**:
- Baseline run_id (e.g., production)
- Experiment run_id

**Process**:
1. Load metrics for both runs from database
2. Calculate deltas (experiment - baseline)
3. Identify regressions (issues that got worse)
4. Identify improvements (issues that got better)
5. Generate comparison summary

**Output**:
- ComparisonResult with side-by-side metrics
- Delta values with significance indicators

### 3. CatalogService

**Responsibility**: Manage catalog versions and diffs

**Input**:
- Catalog YAML content
- Catalog version name

**Process**:
1. Validate YAML syntax and structure
2. Generate hash of content
3. Store in database and file system
4. Detect changes from baseline

**Output**:
- CatalogVersion object
- Validation errors (if any)

**Diff Generation**:
```python
def generate_diff(
    baseline_yaml: str,
    experiment_yaml: str
) -> CatalogDiff:
    # Parse both YAMLs
    # Compare structures
    # Return added/removed/modified issues
    pass
```

### 4. MetricsService

**Responsibility**: Calculate multi-label metrics

**Input**:
- Ground truth labels (list of lists)
- Predicted labels (list of lists)

**Process**:
1. Binarize labels using `MultiLabelBinarizer`
2. Calculate overall metrics:
   - Exact Match Ratio: `accuracy_score(y_true_binary, y_pred_binary)`
   - Hamming Loss: `hamming_loss(y_true_binary, y_pred_binary)`
   - Jaccard Score: `jaccard_score(y_true_binary, y_pred_binary, average='samples')`
3. Calculate per-label metrics:
   - Use `classification_report` with `output_dict=True`
   - Extract precision, recall, f1-score, support per label

**Output**:
- MetricsResult with overall and per-label metrics

**Key Implementation Detail**:
```python
from sklearn.preprocessing import MultiLabelBinarizer
from sklearn.metrics import (
    accuracy_score,
    hamming_loss,
    jaccard_score,
    classification_report
)

def calculate_metrics(
    ground_truth: List[List[str]],
    predictions: List[List[str]]
) -> MetricsResult:
    mlb = MultiLabelBinarizer()
    y_true = mlb.fit_transform(ground_truth)
    y_pred = mlb.transform(predictions)
    
    overall_metrics = {
        "exact_match": accuracy_score(y_true, y_pred),
        "hamming_loss": hamming_loss(y_true, y_pred),
        "jaccard_score": jaccard_score(y_true, y_pred, average='samples')
    }
    
    report = classification_report(
        y_true, y_pred, 
        target_names=mlb.classes_,
        output_dict=True,
        zero_division=0
    )
    
    per_label_metrics = []
    for label in mlb.classes_:
        per_label_metrics.append({
            "label": label,
            "precision": report[label]["precision"],
            "recall": report[label]["recall"],
            "f1_score": report[label]["f1-score"],
            "support": report[label]["support"]
        })
    
    return MetricsResult(
        overall=overall_metrics,
        per_label=per_label_metrics
    )
```

## Data Flow Diagrams

### Evaluation Run Flow

```
User                Frontend              Backend                   HRC Core              Database
  │                    │                     │                         │                     │
  │  Upload catalog    │                     │                         │                     │
  │  Select model      │                     │                         │                     │
  │  Click "Run"       │                     │                         │                     │
  ├───────────────────>│                     │                         │                     │
  │                    │  POST /runs         │                         │                     │
  │                    ├────────────────────>│                         │                     │
  │                    │                     │  Create run record      │                     │
  │                    │                     ├────────────────────────────────────────────>  │
  │                    │                     │                         │                     │
  │                    │                     │  Parse catalog          │                     │
  │                    │                     ├────────────────────────>│                     │
  │                    │                     │  Build prompt           │                     │
  │                    │                     ├────────────────────────>│                     │
  │                    │                     │  Generate schema        │                     │
  │                    │                     ├────────────────────────>│                     │
  │                    │                     │                         │                     │
  │                    │                     │  Get predictions        │                     │
  │                    │                     ├────────────────────────>│                     │
  │                    │                     │  (OpenAI API calls)     │                     │
  │                    │                     │<────────────────────────│                     │
  │                    │                     │                         │                     │
  │                    │                     │  Calculate metrics      │                     │
  │                    │                     ├─────────────────────────│                     │
  │                    │                     │                         │                     │
  │                    │                     │  Store predictions      │                     │
  │                    │                     ├────────────────────────────────────────────>  │
  │                    │                     │  Store metrics          │                     │
  │                    │                     ├────────────────────────────────────────────>  │
  │                    │                     │                         │                     │
  │                    │  Response: run_id   │                         │                     │
  │                    │<────────────────────│                         │                     │
  │  Show results      │                     │                         │                     │
  │<───────────────────│                     │                         │                     │
```

### Deep Dive Flow

```
User                Frontend              Backend              Database
  │                    │                     │                     │
  │  Click on issue    │                     │                     │
  │  "display_issues"  │                     │                     │
  ├───────────────────>│                     │                     │
  │                    │  GET /runs/{id}/    │                     │
  │                    │  analysis/          │                     │
  │                    │  display_issues     │                     │
  │                    ├────────────────────>│                     │
  │                    │                     │  Load predictions   │
  │                    │                     │  Filter by issue    │
  │                    │                     ├────────────────────>│
  │                    │                     │<────────────────────│
  │                    │                     │                     │
  │                    │                     │  Calculate:         │
  │                    │                     │  • TP, FP, FN, TN   │
  │                    │                     │  • Confusion pairs  │
  │                    │                     │                     │
  │                    │  Response:          │                     │
  │                    │  • Metrics          │                     │
  │                    │  • Confusion data   │                     │
  │                    │  • Sample convos    │                     │
  │                    │<────────────────────│                     │
  │  Show analysis     │                     │                     │
  │<───────────────────│                     │                     │
```

## HRC Integration Strategy

### Reusable Components from HRC

**Copy and adapt these components directly:**

1. **YamlIssueCatalogRepository**
   - Path: `care_ml/itc_help_request_classification/adapters/repositories/yaml_issue_catalog_repository.py`
   - Usage: Parse YAML, create enum, get groups
   - Adaptation: Remove BigQuery dependencies, use file path instead

2. **YamlPromptRepository**
   - Path: `care_ml/itc_help_request_classification/adapters/repositories/yaml_prompt_repository.py`
   - Usage: Build system prompt from catalog
   - Adaptation: None needed, works as-is

3. **OpenAIPredictionClient**
   - Path: `care_ml/itc_help_request_classification/adapters/openai_prediction_client.py`
   - Usage: Batch predictions with structured output
   - Adaptation: Keep interface, may adjust error handling

4. **build_llm_output_schema**
   - Path: `care_ml/itc_help_request_classification/domain/domain_services/llm_schema_builder.py`
   - Usage: Generate Pydantic model from catalog
   - Adaptation: None needed

5. **ConversationBatchService**
   - Path: `care_ml/itc_help_request_classification/domain/domain_services/conversation_preprocessing_service.py`
   - Usage: Clean and format conversations
   - Adaptation: None needed

6. **Domain Models**
   - Path: `care_ml/itc_help_request_classification/domain/value_objects/`
   - Usage: ContactType, IssueGroup, Prompt, etc.
   - Adaptation: None needed

### Integration Approach

**Option 1**: Copy relevant files into `backend/app/core/hrc/`
- Pros: Self-contained, no external dependencies
- Cons: Need to maintain copies

**Option 2**: Import from original HRC codebase
- Pros: Always up-to-date with HRC changes
- Cons: Requires HRC repo to be available

**Recommendation**: Use Option 1 for stability and self-containment.

## File Storage Structure

```
storage/
├── catalogs/
│   ├── prod_v2.3.1.yaml              # Production catalog
│   ├── exp_123_refined_taxonomy.yaml # Experiment catalog
│   └── exp_456_new_issues.yaml
├── datasets/
│   └── ground_truth_500.csv          # Uploaded ground truth
└── artifacts/
    ├── run_abc123_predictions.json   # Full predictions
    ├── run_abc123_metrics.json       # Computed metrics
    └── run_abc123_report.json        # Analysis report
```

## API Design Principles

1. **RESTful**: Use standard HTTP verbs (GET, POST, PUT, DELETE)
2. **Consistent**: All responses follow same structure
3. **Paginated**: Large result sets use cursor-based pagination
4. **Validated**: Pydantic schemas for all requests/responses
5. **Documented**: Auto-generated OpenAPI docs at `/docs`

## Frontend Architecture

### Component Hierarchy

```
App
├── Layout
│   ├── Sidebar
│   └── Header
├── Routes
│   ├── CatalogEditorPage
│   │   ├── SplitYAMLEditor
│   │   │   ├── MonacoEditor (left: prod)
│   │   │   └── MonacoEditor (right: experiment)
│   │   ├── DiffViewer
│   │   └── ConfigPanel
│   │       ├── ModelSelector
│   │       ├── DatasetUploader
│   │       └── RunButton
│   ├── DashboardPage
│   │   ├── MetricsGrid
│   │   │   ├── MetricCard (Exact Match)
│   │   │   ├── MetricCard (Hamming Loss)
│   │   │   └── MetricCard (Jaccard)
│   │   ├── F1BarChart
│   │   └── CostAnalysis
│   └── DeepDivePage
│       ├── IssueSidebar
│       │   └── IssueList (clickable)
│       ├── ErrorAnalysis
│       │   ├── ConfusionMatrix
│       │   └── ConfusionPatterns
│       └── ConversationViewer
│           └── ConversationCard[]
```

### State Management Strategy

**Server State (React Query)**:
- Experiments list
- Run details
- Evaluation metrics
- Predictions

**Local State (useState)**:
- Form inputs (model selection, file upload)
- UI state (sidebar open/closed, selected issue)
- Editor content (before save)

**Why React Query?**
- Automatic caching
- Background refetching
- Optimistic updates
- Request deduplication

## Security Considerations

**Local deployment simplifications**:
- No authentication needed (single user)
- No HTTPS required (localhost)
- No rate limiting needed
- No authorization checks

**Basic protections**:
- Input validation (Pydantic)
- File upload size limits (10MB max)
- CORS restricted to localhost:5173
- SQL injection protection (SQLAlchemy ORM)

## Performance Considerations

### Backend Optimizations

1. **Database Indexing**:
   - Index on `run_id` in predictions table
   - Index on `experiment_id` in runs table
   - Composite index on `(run_id, label)` in metrics table

2. **Lazy Loading**:
   - Don't load full predictions in list views
   - Use pagination for conversation samples

3. **Caching**:
   - Cache catalog parsing results (in-memory)
   - Cache prompt building (hash-based)

### Frontend Optimizations

1. **Code Splitting**:
   - Lazy load Monaco Editor
   - Lazy load Recharts
   - Route-based splitting

2. **Virtual Scrolling**:
   - Use react-window for large conversation lists

3. **Debouncing**:
   - Debounce YAML editor validation (500ms)

## Deployment Strategy

### Local Development Setup

```bash
# Terminal 1 - Backend
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# Terminal 2 - Frontend
cd frontend
npm install
npm run dev  # Runs on port 5173
```

### Production-Like Local Setup (Docker)

```yaml
# docker-compose.yml
version: '3.8'
services:
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    volumes:
      - ./backend/storage:/app/storage
      - ./backend/hrc_studio.db:/app/hrc_studio.db
  
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend
```

## Error Handling Strategy

### Backend Errors

```python
class HRCStudioException(Exception):
    """Base exception"""
    pass

class CatalogValidationError(HRCStudioException):
    """Invalid YAML catalog"""
    pass

class EvaluationError(HRCStudioException):
    """Evaluation pipeline failed"""
    pass

class OpenAIError(HRCStudioException):
    """OpenAI API error"""
    pass
```

**Error Response Format**:
```json
{
    "error": {
        "type": "CatalogValidationError",
        "message": "Invalid YAML: missing 'contact_type' field",
        "details": {
            "line": 42,
            "field": "contact_type"
        }
    }
}
```

### Frontend Error Handling

```typescript
// Use React Query's error handling
const { data, error, isError } = useQuery({
    queryKey: ['run', runId],
    queryFn: () => api.getRun(runId),
    retry: 3,
    retryDelay: 1000
});

if (isError) {
    return <ErrorBoundary error={error} />;
}
```

## Testing Strategy

### Backend Tests

1. **Unit Tests**: Individual service functions
2. **Integration Tests**: API endpoints with database
3. **E2E Tests**: Full evaluation pipeline

```python
# Example unit test
def test_metrics_calculation():
    ground_truth = [["issue1", "issue2"], ["issue1"]]
    predictions = [["issue1"], ["issue1", "issue3"]]
    
    result = calculate_metrics(ground_truth, predictions)
    
    assert result.overall.exact_match == 0.0
    assert result.overall.hamming_loss > 0
```

### Frontend Tests

1. **Component Tests**: React Testing Library
2. **Integration Tests**: API mocking with MSW
3. **E2E Tests**: Playwright (optional)

## Monitoring and Logging

### Backend Logging

```python
import logging

logger = logging.getLogger("hrc_studio")
logger.setLevel(logging.INFO)

# Log important events
logger.info("Starting evaluation", extra={
    "run_id": run_id,
    "model": model_id,
    "catalog_version": catalog_version
})
```

### Metrics to Track

- Evaluation run duration
- OpenAI API costs per run
- Database query performance
- Error rates

## Next Steps

Now that you understand the architecture, proceed to:
1. `HRC_INTEGRATION.md` - Learn how to integrate existing HRC code
2. `DATABASE_SCHEMA.md` - Understand the data model
3. `IMPLEMENTATION_STEPS.md` - Start building

## Architecture Validation Checklist

Before implementing, verify:
- [ ] Technology choices are available on local machine
- [ ] HRC codebase is accessible at specified path
- [ ] Ground truth CSV format is understood
- [ ] Multi-label evaluation approach is clear
- [ ] Data flow makes sense for all user journeys
- [ ] File storage structure is workable
- [ ] No cloud dependencies introduced

**Ready to dive into implementation details!** 🚀

