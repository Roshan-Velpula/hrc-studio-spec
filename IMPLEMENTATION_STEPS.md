# 🛠️ HRC Studio - Step-by-Step Implementation Guide

## Overview

This document provides **exact** implementation steps for building HRC Studio. Follow these steps sequentially. Each step includes validation criteria - don't proceed until current step works.

## Prerequisites Checklist

Before starting, verify:
- [ ] Python 3.11+ installed (`python3 --version`)
- [ ] Node.js 18+ installed (`node --version`)
- [ ] npm or yarn installed
- [ ] Access to `/Users/roshan.velpula/care-ml-dags/` directory
- [ ] OpenAI API key available
- [ ] Ground truth CSV exists at path mentioned in README

---

## Phase 1: Project Setup (30 minutes)

### Step 1.1: Create Project Structure

```bash
# Create main project directory
mkdir -p ~/hrc-studio
cd ~/hrc-studio

# Create backend structure
mkdir -p backend/app/{api,models,schemas,services,core/hrc,repositories,utils}
mkdir -p backend/storage/{catalogs,datasets,artifacts}
mkdir -p backend/tests

# Create frontend structure
mkdir -p frontend/src/{components,pages,hooks,api,types,utils}

# Create docs directory
mkdir -p docs
```

**Validation**: Run `tree -L 3 ~/hrc-studio` and verify structure matches.

---

### Step 1.2: Initialize Backend

```bash
cd ~/hrc-studio/backend

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Create requirements.txt
cat > requirements.txt << 'EOF'
fastapi==0.104.1
uvicorn[standard]==0.24.0
sqlalchemy==2.0.23
pydantic==2.5.0
pydantic-settings==2.1.0
python-multipart==0.0.6
pandas==2.1.3
scikit-learn==1.3.2
pyyaml==6.0.1
openai==1.3.7
python-dotenv==1.0.0
EOF

# Install dependencies
pip install -r requirements.txt

# Create .env file
cat > .env << 'EOF'
OPENAI_API_KEY=your-key-here
DATABASE_URL=sqlite:///./hrc_studio.db
DEBUG=true
EOF
```

**Validation**: 
- Run `pip list | grep fastapi` - should show FastAPI installed
- Run `python -c "import fastapi; print(fastapi.__version__)"` - should print version

---

### Step 1.3: Initialize Frontend

```bash
cd ~/hrc-studio/frontend

# Create Vite + React + TypeScript project
npm create vite@latest . -- --template react-ts

# Install dependencies
npm install

# Install UI libraries
npm install axios
npm install react-query
npm install react-router-dom
npm install @monaco-editor/react
npm install recharts
npm install react-diff-viewer-continued
npm install clsx tailwind-merge

# Install Tailwind CSS
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# Install shadcn/ui (optional but recommended)
npm install @radix-ui/react-dialog @radix-ui/react-dropdown-menu @radix-ui/react-select
```

**Validation**:
- Run `npm run dev` - should start dev server on port 5173
- Visit http://localhost:5173 - should see Vite welcome page

---

## Phase 2: Database Setup (30 minutes)

### Step 2.1: Create Database Models

Create `backend/app/models/base.py`:

```python
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()
```

Create `backend/app/models/__init__.py`:

```python
from .base import Base
from .experiment import Experiment
from .catalog_version import CatalogVersion
from .evaluation_run import EvaluationRun
from .prediction import Prediction
from .evaluation_metric import EvaluationMetric

__all__ = [
    "Base",
    "Experiment",
    "CatalogVersion",
    "EvaluationRun",
    "Prediction",
    "EvaluationMetric",
]
```

Copy the SQLAlchemy models from `DATABASE_SCHEMA.md` into respective files:
- `backend/app/models/experiment.py`
- `backend/app/models/catalog_version.py`
- `backend/app/models/evaluation_run.py`
- `backend/app/models/prediction.py`
- `backend/app/models/evaluation_metric.py`

### Step 2.2: Create Database Connection

Create `backend/app/database.py`:

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, Session
from contextlib import contextmanager
from typing import Generator
from .models.base import Base

DATABASE_URL = "sqlite:///./hrc_studio.db"

engine = create_engine(
    DATABASE_URL,
    connect_args={"check_same_thread": False},
    echo=False
)

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

def init_db():
    """Initialize database tables"""
    Base.metadata.create_all(bind=engine)
    print("✅ Database initialized")

def get_db_session() -> Generator[Session, None, None]:
    """FastAPI dependency for database sessions"""
    db = SessionLocal()
    try:
        yield db
        db.commit()
    except Exception:
        db.rollback()
        raise
    finally:
        db.close()
```

### Step 2.3: Create Migration Script

Create `backend/app/migrations/init.py`:

```python
import sys
from pathlib import Path

# Add parent directory to path
sys.path.insert(0, str(Path(__file__).parent.parent.parent))

from app.database import init_db

if __name__ == "__main__":
    init_db()
    print("🎉 Database setup complete!")
```

### Step 2.4: Run Migration

```bash
cd ~/hrc-studio/backend
source venv/bin/activate
python app/migrations/init.py
```

**Validation**:
- Check that `hrc_studio.db` file was created
- Run `sqlite3 hrc_studio.db ".tables"` - should show all tables
- Run `sqlite3 hrc_studio.db ".schema experiments"` - should show schema

---

## Phase 3: HRC Integration (1 hour)

### Step 3.1: Copy HRC Core Components

```bash
cd ~/hrc-studio/backend/app/core/hrc

# Copy domain models
# You'll need to manually copy and adapt these files from HRC codebase
```

Create these files based on `HRC_INTEGRATION.md`:

1. `backend/app/core/hrc/__init__.py` (empty file)
2. `backend/app/core/hrc/catalog_repository.py` (copy from HRC_INTEGRATION.md)
3. `backend/app/core/hrc/prompt_repository.py` (copy from HRC_INTEGRATION.md)
4. `backend/app/core/hrc/schema_builder.py` (copy from HRC_INTEGRATION.md)
5. `backend/app/core/hrc/prediction_client.py` (copy from HRC_INTEGRATION.md)
6. `backend/app/core/hrc/preprocessing.py` (copy from HRC_INTEGRATION.md)

### Step 3.2: Test HRC Integration

Create `backend/tests/test_hrc_integration.py`:

```python
import pytest
from app.core.hrc.catalog_repository import YamlIssueCatalogRepository
from app.core.hrc.prompt_repository import YamlPromptRepository
from app.core.hrc.schema_builder import build_llm_output_schema

def test_catalog_parsing():
    """Test with minimal catalog"""
    minimal_yaml = """
- contact_type: TEST
  issues:
    - id: TEST_ISSUE
      description: "Test issue"
      examples: ["test example"]
      reasons: ["test reason"]
"""
    
    repo = YamlIssueCatalogRepository(minimal_yaml)
    groups = repo.groups()
    issue_enum = repo.issue_enum()
    
    assert len(groups) == 1
    assert len(list(issue_enum)) == 1
    assert groups[0].contact_type == "TEST"

def test_prompt_building():
    """Test prompt generation"""
    minimal_yaml = """
- contact_type: TEST
  issues:
    - id: TEST_ISSUE
      description: "Test"
      examples: ["test"]
      reasons: ["test"]
"""
    
    catalog_repo = YamlIssueCatalogRepository(minimal_yaml)
    prompt_repo = YamlPromptRepository(catalog_repo)
    prompt = prompt_repo.load()
    
    assert "TEST" in prompt
    assert "TEST_ISSUE" in prompt

def test_schema_building():
    """Test schema generation"""
    minimal_yaml = """
- contact_type: TEST
  issues:
    - id: TEST_ISSUE
      description: "Test"
      examples: ["test"]
      reasons: ["test"]
"""
    
    catalog_repo = YamlIssueCatalogRepository(minimal_yaml)
    schema = build_llm_output_schema(catalog_repo)
    
    assert schema is not None
    assert hasattr(schema, '__fields__')
```

Run tests:

```bash
cd ~/hrc-studio/backend
source venv/bin/activate
pip install pytest
pytest tests/test_hrc_integration.py -v
```

**Validation**: All tests should pass.

---

## Phase 4: Backend Services (2 hours)

### Step 4.1: Create Evaluation Engine Service

Create `backend/app/services/evaluation_engine.py`:

Copy the complete implementation from `HRC_INTEGRATION.md` section "Full Integration Example".

### Step 4.2: Create Repository Layer

Create `backend/app/repositories/experiment_repository.py`:

Copy implementation from `DATABASE_SCHEMA.md` section "Repository Pattern Example".

Create similar repositories for:
- `run_repository.py`
- `prediction_repository.py`
- `metrics_repository.py`

### Step 4.3: Create Pydantic Schemas

Create schema files in `backend/app/schemas/`:
- `experiment.py`
- `run.py`
- `metrics.py`
- `catalog.py`

Copy implementations from `API_SPEC.md` section "Pydantic Schemas".

### Step 4.4: Test Service Layer

Create `backend/tests/test_evaluation_engine.py`:

```python
import pytest
import pandas as pd
from app.services.evaluation_engine import EvaluationEngine

@pytest.fixture
def sample_ground_truth():
    """Create sample ground truth dataframe"""
    return pd.DataFrame({
        'SAV_LINE_ID': ['1', '2', '3'],
        'CONVERSATION_CONTENT': [
            'Customer: My phone screen is broken',
            'Customer: Wrong color received',
            'Customer: Late delivery'
        ],
        'Mapped_issue': ['display_issues', 'wrong_color', 'late_delivery']
    })

@pytest.fixture
def sample_catalog():
    """Minimal test catalog"""
    return """
- contact_type: BAD_PRODUCT
  issues:
    - id: WRONG_COLOR
      description: "Wrong color"
      examples: ["wrong color"]
      reasons: ["wrong color"]
    - id: DISPLAY_ISSUES
      description: "Display problems"
      examples: ["broken screen"]
      reasons: ["display issue"]
- contact_type: LATE_DELIVERY
  issues:
    - id: LATE_DELIVERY
      description: "Late delivery"
      examples: ["late"]
      reasons: ["delay"]
"""

def test_evaluation_engine_initialization(sample_ground_truth, sample_catalog):
    """Test that evaluation engine initializes"""
    engine = EvaluationEngine()
    assert engine is not None

# Note: Full integration test requires OpenAI API key
```

**Validation**: Run `pytest tests/test_evaluation_engine.py -v`

---

## Phase 5: API Implementation (2 hours)

### Step 5.1: Create API Routes

Create `backend/app/api/experiments.py`:

Copy implementation from `API_SPEC.md` section "api/experiments.py".

Create similar files for:
- `backend/app/api/runs.py`
- `backend/app/api/catalogs.py`
- `backend/app/api/models.py`

### Step 5.2: Create Main FastAPI App

Create `backend/app/main.py`:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.api import experiments, runs, catalogs
from app.database import init_db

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

# Initialize database on startup
@app.on_event("startup")
def startup_event():
    init_db()

# Include routers
app.include_router(experiments.router, prefix="/api/v1/experiments", tags=["experiments"])
app.include_router(runs.router, prefix="/api/v1/runs", tags=["runs"])
app.include_router(catalogs.router, prefix="/api/v1/catalogs", tags=["catalogs"])

@app.get("/health")
def health_check():
    return {"status": "ok"}

@app.get("/")
def root():
    return {"message": "HRC Studio API", "docs": "/docs"}
```

### Step 5.3: Start Backend Server

```bash
cd ~/hrc-studio/backend
source venv/bin/activate
uvicorn app.main:app --reload --port 8000
```

**Validation**:
- Visit http://localhost:8000/docs - should see Swagger UI
- Visit http://localhost:8000/health - should return `{"status": "ok"}`
- Check CORS: `curl -H "Origin: http://localhost:5173" http://localhost:8000/health -v`

---

## Phase 6: Frontend Implementation (3 hours)

### Step 6.1: Setup API Client

Create `frontend/src/api/client.ts`:

Copy implementation from `API_SPEC.md` section "API Client (Frontend)".

### Step 6.2: Setup React Query

Create `frontend/src/main.tsx`:

```typescript
import React from 'react'
import ReactDOM from 'react-dom/client'
import { QueryClient, QueryClientProvider } from 'react-query'
import App from './App'
import './index.css'

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      refetchOnWindowFocus: false,
      retry: 1,
    },
  },
})

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
    </QueryClientProvider>
  </React.StrictMode>,
)
```

### Step 6.3: Create Basic Layout

Create `frontend/src/App.tsx`:

```typescript
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom'
import CatalogEditor from './pages/CatalogEditor'
import Dashboard from './pages/Dashboard'
import DeepDive from './pages/DeepDive'

function App() {
  return (
    <BrowserRouter>
      <div className="min-h-screen bg-gray-50">
        <nav className="bg-white shadow">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div className="flex justify-between h-16">
              <div className="flex space-x-8">
                <Link to="/" className="inline-flex items-center px-1 pt-1 text-gray-900">
                  HRC Studio
                </Link>
                <Link to="/catalog" className="inline-flex items-center px-1 pt-1 text-gray-500 hover:text-gray-900">
                  Catalog Editor
                </Link>
                <Link to="/dashboard" className="inline-flex items-center px-1 pt-1 text-gray-500 hover:text-gray-900">
                  Dashboard
                </Link>
                <Link to="/deep-dive" className="inline-flex items-center px-1 pt-1 text-gray-500 hover:text-gray-900">
                  Deep Dive
                </Link>
              </div>
            </div>
          </div>
        </nav>

        <main className="max-w-7xl mx-auto py-6 sm:px-6 lg:px-8">
          <Routes>
            <Route path="/" element={<CatalogEditor />} />
            <Route path="/catalog" element={<CatalogEditor />} />
            <Route path="/dashboard/:runId" element={<Dashboard />} />
            <Route path="/deep-dive/:runId" element={<DeepDive />} />
          </Routes>
        </main>
      </div>
    </BrowserRouter>
  )
}

export default App
```

### Step 6.4: Create Page Components (Stubs)

Create `frontend/src/pages/CatalogEditor.tsx`:

```typescript
import { useState } from 'react'
import api from '../api/client'

export default function CatalogEditor() {
  const [experimentName, setExperimentName] = useState('')
  const [yamlContent, setYamlContent] = useState('')
  const [modelId, setModelId] = useState('gpt-4o')

  const handleCreateExperiment = async () => {
    try {
      const response = await api.createExperiment({
        name: experimentName,
        description: 'Test experiment'
      })
      alert(`Experiment created: ${response.data.id}`)
    } catch (error) {
      console.error('Failed to create experiment:', error)
    }
  }

  return (
    <div className="space-y-6">
      <h1 className="text-3xl font-bold">Catalog Editor</h1>
      
      <div className="bg-white p-6 rounded-lg shadow">
        <div className="space-y-4">
          <div>
            <label className="block text-sm font-medium text-gray-700">
              Experiment Name
            </label>
            <input
              type="text"
              value={experimentName}
              onChange={(e) => setExperimentName(e.target.value)}
              className="mt-1 block w-full rounded-md border-gray-300 shadow-sm"
              placeholder="My experiment"
            />
          </div>

          <div>
            <label className="block text-sm font-medium text-gray-700">
              Model
            </label>
            <select
              value={modelId}
              onChange={(e) => setModelId(e.target.value)}
              className="mt-1 block w-full rounded-md border-gray-300 shadow-sm"
            >
              <option value="gpt-4o">GPT-4o</option>
              <option value="gpt-4.1-mini">GPT-4.1 Mini</option>
            </select>
          </div>

          <button
            onClick={handleCreateExperiment}
            className="bg-blue-600 text-white px-4 py-2 rounded-md hover:bg-blue-700"
          >
            Create Experiment
          </button>
        </div>
      </div>

      <div className="bg-white p-6 rounded-lg shadow">
        <p className="text-gray-500">Full implementation: Monaco editor, file upload, etc.</p>
      </div>
    </div>
  )
}
```

Create similar stub files for:
- `frontend/src/pages/Dashboard.tsx`
- `frontend/src/pages/DeepDive.tsx`

### Step 6.5: Start Frontend

```bash
cd ~/hrc-studio/frontend
npm run dev
```

**Validation**:
- Visit http://localhost:5173
- Should see navigation bar
- Clicking tabs should change routes
- Creating experiment should work (if backend is running)

---

## Phase 7: Integration Testing (1 hour)

### Step 7.1: End-to-End Test

Create a manual test script:

```bash
#!/bin/bash
# test_e2e.sh

echo "🧪 Running E2E test..."

# 1. Create experiment
echo "Creating experiment..."
EXPERIMENT=$(curl -s -X POST http://localhost:8000/api/v1/experiments \
  -H "Content-Type: application/json" \
  -d '{"name": "E2E Test", "description": "Automated test"}')

EXPERIMENT_ID=$(echo $EXPERIMENT | jq -r '.id')
echo "✅ Created experiment: $EXPERIMENT_ID"

# 2. Upload catalog
echo "Uploading catalog..."
# (Add catalog upload test)

# 3. Check health
echo "Checking health..."
HEALTH=$(curl -s http://localhost:8000/health)
echo "✅ Health check: $HEALTH"

echo "🎉 E2E test complete!"
```

**Validation**: Script should complete without errors.

---

## Phase 8: Polish & Documentation (1 hour)

### Step 8.1: Add Logging

Update `backend/app/main.py` to add logging:

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

logger = logging.getLogger(__name__)

@app.on_event("startup")
def startup_event():
    logger.info("🚀 Starting HRC Studio API")
    init_db()
    logger.info("✅ Database initialized")
```

### Step 8.2: Add README Files

Create `backend/README.md`:

```markdown
# HRC Studio - Backend

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Run

```bash
uvicorn app.main:app --reload
```

## Test

```bash
pytest tests/ -v
```
```

Create `frontend/README.md` with similar content.

### Step 8.3: Create Docker Setup (Optional)

Create `docker-compose.yml` in root:

```yaml
version: '3.8'

services:
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    volumes:
      - ./backend/storage:/app/storage
      - ./backend/hrc_studio.db:/app/hrc_studio.db
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
  
  frontend:
    build: ./frontend
    ports:
      - "5173:5173"
    depends_on:
      - backend
```

---

## Validation Checklist

Before considering MVP complete:

### Backend
- [ ] Database tables created successfully
- [ ] Can create experiment via API
- [ ] Can upload catalog YAML
- [ ] Can upload dataset CSV
- [ ] Can trigger evaluation run
- [ ] HRC components work (catalog parsing, prompt building)
- [ ] Metrics calculation works
- [ ] API docs accessible at /docs

### Frontend
- [ ] Dev server runs without errors
- [ ] Can navigate between pages
- [ ] Can create experiment from UI
- [ ] Can select model from dropdown
- [ ] Basic form validation works

### Integration
- [ ] Frontend can call backend API
- [ ] CORS configured correctly
- [ ] File uploads work
- [ ] Error messages display properly

---

## Troubleshooting Guide

### Backend won't start

**Error**: `ModuleNotFoundError: No module named 'app'`

**Solution**:
```bash
cd backend
export PYTHONPATH="${PYTHONPATH}:$(pwd)"
uvicorn app.main:app --reload
```

### Frontend API calls fail

**Error**: `Network Error` or `CORS error`

**Solution**:
- Check backend is running on port 8000
- Check CORS middleware is configured in `main.py`
- Check frontend is calling correct URL (http://localhost:8000)

### Database locked error

**Error**: `sqlite3.OperationalError: database is locked`

**Solution**:
- Close all database connections
- Delete `hrc_studio.db-shm` and `hrc_studio.db-wal` files
- Restart backend

### OpenAI API errors

**Error**: `AuthenticationError: No API key provided`

**Solution**:
```bash
export OPENAI_API_KEY="your-actual-key"
```

---

## Next Steps After MVP

Once basic functionality works:

1. **Enhanced Catalog Editor**:
   - Integrate Monaco Editor for YAML editing
   - Add diff viewer for catalog comparison
   - Add YAML validation with error highlighting

2. **Rich Dashboard**:
   - Add Recharts for visualizations
   - Implement sortable bar chart for F1 scores
   - Add cost analysis charts

3. **Deep Dive Analysis**:
   - Add confusion matrix visualization
   - Implement conversation viewer with highlighting
   - Add export to CSV functionality

4. **Polish**:
   - Add loading states
   - Add error boundaries
   - Improve styling with Tailwind

---

## Time Estimates

| Phase | Estimated Time | Cumulative |
|-------|----------------|------------|
| Project Setup | 30 min | 30 min |
| Database Setup | 30 min | 1 hour |
| HRC Integration | 1 hour | 2 hours |
| Backend Services | 2 hours | 4 hours |
| API Implementation | 2 hours | 6 hours |
| Frontend Implementation | 3 hours | 9 hours |
| Integration Testing | 1 hour | 10 hours |
| Polish & Documentation | 1 hour | 11 hours |

**Total MVP Time**: ~11 hours of focused work

---

**Ready to build!** Start with Phase 1 and validate each step before moving forward. 🚀

