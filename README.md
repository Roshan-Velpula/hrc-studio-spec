# 🎯 HRC Studio - Complete Build Specification for AI Agent

> **Mission**: Build a local web application for evaluating and comparing HRC (Help Request Classification) experiments with different catalog versions and LLM models.

## 📋 Project Overview

**Name**: HRC Studio  
**Type**: Local web application (FastAPI + React)  
**Purpose**: Iterate on HRC configurations with visual experiment comparison and deep-dive error analysis  
**User**: Solo data scientist, local deployment  
**Scale**: ~500 conversations, full evaluation runs

## 🎯 Core Requirements

### Functional Requirements
1. **Catalog Management**: Upload/edit YAML catalogs, view prod vs experiment side-by-side with git-style diff
2. **Experiment Configuration**: Select OpenAI model (GPT-4o, GPT-4.1-mini, etc.), upload ground truth CSV
3. **Evaluation Execution**: Run full evaluation pipeline, show real-time progress
4. **Results Dashboard**: Display multi-label metrics (Exact Match, Hamming Loss, Jaccard, per-label F1)
5. **Deep Dive Analysis**: Click on any issue to see error breakdown, confusion patterns, sample conversations

### Non-Functional Requirements
- **Local Setup**: Runs on localhost, no cloud deployment needed
- **No Authentication**: Single-user application
- **Performance**: <5 minutes for 500 conversation evaluation
- **Storage**: SQLite database, local file storage for CSVs/YAMLs
- **UI/UX**: Modern, responsive, interactive charts

## 📁 Project Structure

```
hrc-studio/
├── backend/                      # FastAPI backend
│   ├── app/
│   │   ├── main.py              # FastAPI app entry point
│   │   ├── config.py            # Configuration management
│   │   ├── database.py          # SQLAlchemy setup
│   │   ├── models/              # SQLAlchemy ORM models
│   │   ├── schemas/             # Pydantic request/response schemas
│   │   ├── api/                 # API route handlers
│   │   ├── services/            # Business logic layer
│   │   ├── core/                # HRC integration layer
│   │   └── utils/               # Helper functions
│   ├── storage/                 # Local file storage
│   │   ├── catalogs/            # Uploaded YAML files
│   │   ├── datasets/            # Ground truth CSVs
│   │   └── artifacts/           # Generated reports
│   ├── requirements.txt
│   └── README.md
├── frontend/                     # React frontend
│   ├── src/
│   │   ├── components/          # Reusable React components
│   │   ├── pages/               # Main page components
│   │   ├── hooks/               # Custom React hooks
│   │   ├── api/                 # API client
│   │   ├── types/               # TypeScript types
│   │   ├── utils/               # Helper functions
│   │   └── App.tsx              # Root component
│   ├── package.json
│   └── README.md
├── hrc-integration/              # Copied from care-ml-dags
│   └── (HRC core components)
├── docs/                         # Documentation
│   ├── ARCHITECTURE.md
│   ├── API_SPEC.md
│   ├── DATABASE_SCHEMA.md
│   └── HRC_INTEGRATION.md
├── docker-compose.yml            # Local development setup
└── README.md                     # Main documentation
```

## 🚀 Quick Start for AI Agent

**Step 1**: Read all documentation files in order:
1. `ARCHITECTURE.md` - Understand system design
2. `HRC_INTEGRATION.md` - Learn how to reuse existing HRC code
3. `DATABASE_SCHEMA.md` - Understand data model
4. `API_SPEC.md` - API contract
5. `BACKEND_GUIDE.md` - Backend implementation details
6. `FRONTEND_GUIDE.md` - Frontend implementation details
7. `IMPLEMENTATION_STEPS.md` - Step-by-step build instructions

**Step 2**: Follow implementation steps in `IMPLEMENTATION_STEPS.md` sequentially

**Step 3**: Validate each component before moving to next

## 📚 Key Documentation Files

| File | Purpose |
|------|---------|
| `ARCHITECTURE.md` | System architecture, technology stack, design decisions |
| `HRC_INTEGRATION.md` | How to reuse existing HRC codebase components |
| `DATABASE_SCHEMA.md` | Complete database schema with SQLAlchemy models |
| `API_SPEC.md` | All API endpoints with request/response examples |
| `BACKEND_GUIDE.md` | Backend implementation with code templates |
| `FRONTEND_GUIDE.md` | Frontend implementation with component templates |
| `IMPLEMENTATION_STEPS.md` | Step-by-step build instructions |
| `CODE_TEMPLATES.md` | Reusable code snippets |
| `TESTING_GUIDE.md` | Testing strategy and examples |

## 🎯 Success Criteria

The project is complete when:
- ✅ User can upload a YAML catalog and see it side-by-side with production
- ✅ User can select an OpenAI model from dropdown
- ✅ User can upload ground truth CSV (same format as notebook)
- ✅ User can click "Run Evaluation" and see progress
- ✅ Results page shows: Exact Match, Hamming Loss, Jaccard Score
- ✅ Results page shows sortable bar chart of per-label F1 scores
- ✅ User can click any issue to see error breakdown with sample conversations
- ✅ All predictions are stored and can be reviewed

## 🛠️ Technology Stack

### Backend
- **Framework**: FastAPI 0.104+
- **Database**: SQLite with SQLAlchemy 2.0+
- **Validation**: Pydantic v2
- **YAML**: PyYAML
- **DataFrames**: Pandas
- **ML Evaluation**: scikit-learn
- **LLM Client**: OpenAI SDK (from HRC codebase)

### Frontend
- **Framework**: React 18 + TypeScript
- **Build Tool**: Vite
- **UI Components**: shadcn/ui (Radix UI + Tailwind)
- **Code Editor**: Monaco Editor
- **Charts**: Recharts
- **HTTP Client**: Axios
- **Routing**: React Router v6

### Development Tools
- **Backend Server**: Uvicorn
- **CORS**: Enabled for localhost:5173 → localhost:8000
- **Hot Reload**: Enabled for both frontend and backend

## 📖 Context You Need to Know

### About HRC (Help Request Classification)
HRC is an LLM-based multi-label classification system that:
1. Takes customer support conversations as input
2. Classifies them into multiple issues (e.g., `WRONG_COLOR`, `LATE_DELIVERY`)
3. Issues are organized by contact_type (e.g., `BAD_PRODUCT`, `LATE_DELIVERY`)
4. Uses YAML catalog (`issues.yaml`) to define taxonomy
5. Builds prompts dynamically from catalog
6. Calls OpenAI API with structured output (Pydantic models)
7. Returns list of issue IDs per conversation

### Multi-Label Evaluation Approach
- Use `MultiLabelBinarizer` from sklearn (NO custom alignment logic)
- Metrics: Exact Match Ratio, Hamming Loss, Jaccard Score (samples average)
- Per-label: Precision, Recall, F1-score, Support
- See notebook: `/Users/roshan.velpula/care-ml-dags/use_cases/ai_help_classification/notebooks/hrc_itc_evals_multilabel.ipynb`

### Existing HRC Codebase Location
Path: `/Users/roshan.velpula/care-ml-dags/care_ml/itc_help_request_classification/`

Key reusable components:
- `domain/resources/issues.yaml` - Production catalog
- `adapters/repositories/yaml_issue_catalog_repository.py` - Parse YAML
- `adapters/repositories/yaml_prompt_repository.py` - Build prompts
- `adapters/openai_prediction_client.py` - Call OpenAI
- `domain/domain_services/llm_schema_builder.py` - Generate Pydantic schema
- `domain/domain_services/conversation_preprocessing_service.py` - Clean conversations
- `config.py` - HRCConfig class

### Ground Truth CSV Format
Located: `/Users/roshan.velpula/care-ml-dags/use_cases/ai_help_classification/data/customer_issues_labelled/dataset_issue_details_labelled_clean.csv`

Required columns:
- `CONVERSATION_CONTENT` (str): Full conversation text
- `Mapped_issue` (str): Comma-separated ground truth labels (e.g., "wrong_color,late_delivery")
- `SAV_LINE_ID` (str): Unique conversation identifier
- Optional: `SAV_GROUP_ID`, `CONTACT_TYPE`, `ISSUE_DETAIL`

## 🚨 Important Notes for Implementation

1. **No BigQuery**: Original HRC uses BigQuery. You'll create local file-based repositories instead.

2. **Reuse, Don't Rewrite**: Copy and adapt HRC core components. Don't reimplement catalog parsing or prompt building.

3. **Follow Original Patterns**: Use the same domain models (Pydantic), same preprocessing logic.

4. **Frontend State**: Use React Query for server state, don't store evaluation results in React state.

5. **File Storage**: Store uploaded files with unique IDs (UUID) to avoid naming conflicts.

6. **Error Handling**: Wrap OpenAI calls in try-catch, store errors in database.

7. **Progress Tracking**: Use WebSocket or SSE (Server-Sent Events) for real-time progress updates.

## 🎬 Next Steps

1. Read `ARCHITECTURE.md` to understand the big picture
2. Read `HRC_INTEGRATION.md` to understand existing code
3. Follow `IMPLEMENTATION_STEPS.md` step-by-step
4. Refer to other docs as needed during implementation

## 📞 Getting Help

If stuck, refer to:
- Original notebook for evaluation logic
- HRC codebase for domain patterns
- FastAPI docs for backend patterns
- React docs for frontend patterns

**Start with `ARCHITECTURE.md` next!** 🚀

