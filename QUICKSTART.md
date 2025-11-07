# ⚡ HRC Studio - Quick Start Guide for AI Agent

## 🎯 Mission Brief

Build a local web app for evaluating HRC experiments with different YAML catalogs and LLM models. Compare results visually, analyze errors, iterate quickly.

## 📚 Read These Documents In Order

1. **Start Here** → `README.md` - Project overview
2. **Architecture** → `ARCHITECTURE.md` - System design  
3. **HRC Integration** → `HRC_INTEGRATION.md` - Reuse existing code
4. **Database** → `DATABASE_SCHEMA.md` - Data models
5. **API** → `API_SPEC.md` - REST endpoints
6. **Build** → `IMPLEMENTATION_STEPS.md` - Step-by-step instructions

## 🚀 TL;DR - What You're Building

**Frontend (React + TypeScript)**:
- Catalog Editor: Upload YAML, select model, configure run
- Dashboard: Show metrics (Exact Match, Hamming Loss, F1 scores)
- Deep Dive: Click issues to see errors with conversations

**Backend (FastAPI + SQLAlchemy)**:
- REST API for experiments, runs, predictions
- Reuse HRC components for catalog parsing, prompting, prediction
- SQLite database for storage
- Multi-label evaluation with sklearn

**Key Features**:
- Side-by-side YAML comparison (prod vs experiment)
- Real-time evaluation progress
- Interactive F1 bar chart (sortable)
- Per-issue error analysis
- Sample conversations for each error type

## 🛠️ Tech Stack Summary

| Component | Technology | Why |
|-----------|------------|-----|
| Backend Framework | FastAPI | Fast, async, auto-docs |
| Database | SQLite | Local, zero-config |
| ORM | SQLAlchemy | Type-safe queries |
| LLM Client | OpenAI SDK | Structured output |
| Evaluation | scikit-learn | MultiLabelBinarizer |
| Frontend Framework | React 18 | Component-based UI |
| Language | TypeScript | Type safety |
| Build Tool | Vite | Fast dev server |
| UI Library | Tailwind CSS | Utility-first styling |
| Code Editor | Monaco Editor | VS Code editor |
| Charts | Recharts | React charts |
| HTTP Client | Axios | API calls |
| Server State | React Query | Caching, refetching |

## 📂 Project Structure

```
hrc-studio/
├── backend/                  # FastAPI backend
│   ├── app/
│   │   ├── main.py          # FastAPI app entry
│   │   ├── database.py      # SQLAlchemy setup
│   │   ├── models/          # ORM models
│   │   ├── schemas/         # Pydantic schemas
│   │   ├── api/             # API routes
│   │   ├── services/        # Business logic
│   │   ├── core/hrc/        # HRC integration
│   │   └── repositories/    # Data access
│   ├── storage/             # File storage
│   │   ├── catalogs/        # YAML files
│   │   ├── datasets/        # CSV files
│   │   └── artifacts/       # Generated files
│   ├── tests/               # Backend tests
│   ├── requirements.txt     # Python dependencies
│   └── hrc_studio.db        # SQLite database
├── frontend/                 # React frontend
│   ├── src/
│   │   ├── pages/           # Main pages
│   │   ├── components/      # Reusable components
│   │   ├── api/             # API client
│   │   ├── hooks/           # Custom hooks
│   │   └── types/           # TypeScript types
│   └── package.json         # Node dependencies
└── docs/                     # Documentation
```

## 🔑 Key Concepts

### Multi-Label Classification

Unlike single-label problems, conversations can have **multiple** issues:
- Ground truth: `["wrong_color", "late_delivery"]`
- Prediction: `["wrong_color", "late_shipping"]`

### Evaluation Approach

**Use scikit-learn's MultiLabelBinarizer**:

```python
from sklearn.preprocessing import MultiLabelBinarizer
from sklearn.metrics import accuracy_score, hamming_loss, jaccard_score

mlb = MultiLabelBinarizer()
y_true = mlb.fit_transform(ground_truth)  # [[1, 0, 1], [0, 1, 0]]
y_pred = mlb.transform(predictions)       # [[1, 1, 0], [0, 1, 0]]

# Overall metrics
exact_match = accuracy_score(y_true, y_pred)  # % perfect matches
hamming = hamming_loss(y_true, y_pred)        # % wrong labels
jaccard = jaccard_score(y_true, y_pred, average='samples')  # IoU
```

**NO custom alignment logic needed!** This is simpler than the original notebook approach.

### HRC Components to Reuse

1. **YamlIssueCatalogRepository**: Parse YAML → Python objects
2. **YamlPromptRepository**: Build LLM prompt from catalog
3. **build_llm_output_schema**: Generate Pydantic model
4. **OpenAIPredictionClient**: Batch predictions with concurrency
5. **ConversationBatchService**: Clean conversations

**Don't reimplement these** - copy and adapt from HRC codebase.

## ⚠️ Critical Implementation Notes

### 1. File Paths

**HRC Codebase Location**:
```
/Users/roshan.velpula/care-ml-dags/care_ml/itc_help_request_classification/
```

**Production Catalog**:
```
/Users/roshan.velpula/care-ml-dags/care_ml/itc_help_request_classification/domain/resources/issues.yaml
```

**Ground Truth CSV**:
```
/Users/roshan.velpula/care-ml-dags/use_cases/ai_help_classification/data/customer_issues_labelled/dataset_issue_details_labelled_clean.csv
```

### 2. CSV Format Requirements

Ground truth CSV **must** have these columns:
- `CONVERSATION_CONTENT` (str): Full conversation text
- `Mapped_issue` (str): Comma-separated labels (e.g., `"wrong_color,late_delivery"`)
- `SAV_LINE_ID` (str): Unique conversation ID

### 3. YAML Catalog Structure

```yaml
- contact_type: BAD_PRODUCT
  issues:
    - id: WRONG_COLOR
      description: "Customer got wrong color"
      examples: ["Ordered black phone but received blue"]
      reasons: ["Wrong product color delivered"]
```

**Required fields**: `contact_type`, `issues`, `id`, `description`, `examples`, `reasons`

### 4. OpenAI API

**Set environment variable**:
```bash
export OPENAI_API_KEY="your-key-here"
```

**Models to support**:
- `gpt-4o` (best quality)
- `gpt-4.1-mini` (fast, cheap)
- `gpt-4-turbo` (previous gen)

### 5. CORS Configuration

**Backend must allow frontend origin**:
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],  # Frontend dev server
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## 🎨 UI Component Requirements

### Catalog Editor Page

**Must have**:
- [ ] Text input for experiment name
- [ ] File upload for YAML catalog
- [ ] Dropdown for model selection
- [ ] File upload for ground truth CSV
- [ ] "Run Evaluation" button
- [ ] Progress indicator during run

**Nice to have**:
- Monaco Editor for YAML editing
- Split view (prod vs experiment)
- Git-style diff viewer
- YAML validation with error highlighting

### Dashboard Page

**Must have**:
- [ ] Overall metrics cards (Exact Match, Hamming, Jaccard)
- [ ] Bar chart of per-label F1 scores (sorted)
- [ ] Hover tooltip showing precision, recall, support
- [ ] Cost analysis section

**Nice to have**:
- Comparison mode (baseline vs experiment)
- Delta indicators (🟢 improvement, 🔴 regression)
- Export to CSV button

### Deep Dive Page

**Must have**:
- [ ] Sidebar with clickable issue list
- [ ] Error breakdown (TP, FP, FN, TN)
- [ ] Confusion pattern analysis
- [ ] Sample conversations (3-5 per error type)
- [ ] Show ground truth vs prediction side-by-side

**Nice to have**:
- Confusion matrix heatmap
- Syntax highlighting for conversation text
- Filter by error type
- Pagination for large result sets

## 🧪 Testing Strategy

### Backend Tests

```python
# Test HRC integration
def test_catalog_parsing():
    repo = YamlIssueCatalogRepository(yaml_content)
    assert len(repo.groups()) > 0

# Test evaluation engine
def test_metrics_calculation():
    ground_truth = [["issue1", "issue2"], ["issue1"]]
    predictions = [["issue1"], ["issue1", "issue3"]]
    metrics = calculate_metrics(ground_truth, predictions)
    assert "exact_match" in metrics["overall"]

# Test API endpoints
def test_create_experiment(client):
    response = client.post("/api/v1/experiments", json={"name": "Test"})
    assert response.status_code == 201
```

### Frontend Tests (Optional for MVP)

```typescript
// Test component rendering
import { render, screen } from '@testing-library/react'

test('renders experiment form', () => {
  render(<CatalogEditor />)
  expect(screen.getByText('Experiment Name')).toBeInTheDocument()
})
```

### Manual Testing

1. Create experiment → Should save to database
2. Upload catalog → Should parse and store
3. Upload dataset → Should validate columns
4. Run evaluation → Should show progress
5. View results → Should display metrics
6. Click issue → Should show error analysis

## 🐛 Common Pitfalls to Avoid

### ❌ Don't Do This

1. **Don't use alignment logic** for multi-label evaluation
   - Old approach: Custom align_issues() function
   - New approach: MultiLabelBinarizer (much simpler!)

2. **Don't import from HRC codebase directly**
   - Old: `from care_ml.itc_help_request_classification import ...`
   - New: Copy files to `backend/app/core/hrc/`

3. **Don't store YAML content in JSON fields**
   - Old: `catalog_data JSONB`
   - New: `yaml_content TEXT`

4. **Don't make predictions synchronously in API endpoint**
   - Problem: Request times out (>90s for 500 convos)
   - Solution: For MVP, it's OK (use timeout=300s)
   - Future: Background jobs with Celery

5. **Don't forget to normalize label names**
   - Ground truth might have `"wrong-color"` (dash)
   - Catalog has `WRONG_COLOR` (underscore, uppercase)
   - Normalize to lowercase with underscores

### ✅ Do This Instead

1. **Use binarization**: `MultiLabelBinarizer` is your friend
2. **Copy HRC components**: Self-contained is better
3. **Store as TEXT**: Let database handle long strings
4. **Accept long requests**: Set timeouts appropriately
5. **Normalize early**: Clean labels before evaluation

## 📈 Success Metrics

You're done when:

1. ✅ User can upload experiment YAML
2. ✅ User can select OpenAI model
3. ✅ User can upload ground truth CSV
4. ✅ User can click "Run Evaluation"
5. ✅ Results page shows overall metrics
6. ✅ Results page shows per-label F1 bar chart
7. ✅ User can click any issue
8. ✅ Deep dive shows error breakdown
9. ✅ Deep dive shows sample conversations
10. ✅ All predictions stored in database

## 🚦 Implementation Workflow

### Phase 1: Foundation (Day 1)
- Create project structure
- Setup database
- Copy HRC components
- Test HRC integration

### Phase 2: Backend (Day 2)
- Create API endpoints
- Implement evaluation engine
- Test with curl/Postman

### Phase 3: Frontend (Day 3)
- Setup React project
- Create page stubs
- Integrate API client
- Test full flow

### Phase 4: Polish (Day 4)
- Add error handling
- Improve UI/UX
- Add loading states
- Write documentation

## 🔗 Quick Links

| Resource | Location |
|----------|----------|
| Full Architecture | `ARCHITECTURE.md` |
| Database Schema | `DATABASE_SCHEMA.md` |
| API Specification | `API_SPEC.md` |
| HRC Integration | `HRC_INTEGRATION.md` |
| Build Steps | `IMPLEMENTATION_STEPS.md` |
| Original Notebook | `/Users/roshan.velpula/care-ml-dags/use_cases/ai_help_classification/notebooks/hrc_itc_evals_multilabel.ipynb` |

## 🆘 Help & Troubleshooting

### If Stuck

1. Check error logs (backend console)
2. Check browser console (frontend)
3. Verify database state: `sqlite3 hrc_studio.db "SELECT * FROM experiments;"`
4. Test API with curl: `curl http://localhost:8000/health`
5. Check CORS: Look for CORS errors in browser console

### Common Errors

| Error | Solution |
|-------|----------|
| `ModuleNotFoundError` | Check `PYTHONPATH` or use `python -m` |
| `CORS error` | Check middleware in `main.py` |
| `Database locked` | Close connections, restart backend |
| `OpenAI rate limit` | Reduce `max_concurrent` parameter |
| `YAML parse error` | Validate YAML syntax |

## 📞 Final Checklist Before Starting

- [ ] Read README.md
- [ ] Read ARCHITECTURE.md
- [ ] Read HRC_INTEGRATION.md
- [ ] Read DATABASE_SCHEMA.md
- [ ] Read API_SPEC.md
- [ ] Verify HRC codebase accessible
- [ ] Verify ground truth CSV exists
- [ ] Have OpenAI API key ready
- [ ] Python 3.11+ installed
- [ ] Node.js 18+ installed
- [ ] Understand multi-label evaluation approach

**If all checked, proceed to IMPLEMENTATION_STEPS.md!** 🚀

## 🎯 Remember the Goal

Build a tool that lets you:
1. **Upload** a modified YAML catalog
2. **Run** evaluation with different models
3. **Compare** results against production
4. **Analyze** errors at issue level
5. **Iterate** quickly on catalog improvements

**Keep it simple, make it work, iterate based on usage!**

Good luck! 🍀

