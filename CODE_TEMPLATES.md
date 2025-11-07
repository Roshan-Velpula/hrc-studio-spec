# 📝 Code Templates - Ready to Copy

This document contains ready-to-use code snippets for common components. Copy-paste and adapt as needed.

## Backend Templates

### 1. FastAPI Route Template

```python
# backend/app/api/experiments.py
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session
from typing import List
from uuid import uuid4

from app.database import get_db_session
from app.schemas.experiment import ExperimentCreate, ExperimentResponse
from app.repositories.experiment_repository import ExperimentRepository

router = APIRouter()

@router.post("/", response_model=ExperimentResponse, status_code=status.HTTP_201_CREATED)
def create_experiment(
    data: ExperimentCreate,
    db: Session = Depends(get_db_session)
):
    """Create new experiment"""
    try:
        repo = ExperimentRepository(db)
        experiment = repo.create(name=data.name, description=data.description)
        return experiment
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail=str(e)
        )

@router.get("/", response_model=List[ExperimentResponse])
def list_experiments(
    limit: int = 20,
    offset: int = 0,
    db: Session = Depends(get_db_session)
):
    """List all experiments with pagination"""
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
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Experiment {experiment_id} not found"
        )
    
    return experiment

@router.delete("/{experiment_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_experiment(
    experiment_id: str,
    db: Session = Depends(get_db_session)
):
    """Delete experiment"""
    repo = ExperimentRepository(db)
    deleted = repo.delete(experiment_id)
    
    if not deleted:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Experiment {experiment_id} not found"
        )
```

### 2. Repository Template

```python
# backend/app/repositories/experiment_repository.py
from sqlalchemy.orm import Session
from typing import List, Optional
from uuid import uuid4

from app.models.experiment import Experiment, ExperimentStatus

class ExperimentRepository:
    def __init__(self, session: Session):
        self.session = session
    
    def create(self, name: str, description: Optional[str] = None) -> Experiment:
        """Create new experiment"""
        experiment = Experiment(
            id=str(uuid4()),
            name=name,
            description=description,
            status=ExperimentStatus.DRAFT
        )
        self.session.add(experiment)
        self.session.flush()  # Get ID without committing
        return experiment
    
    def get_by_id(self, experiment_id: str) -> Optional[Experiment]:
        """Get experiment by ID"""
        return self.session.query(Experiment).filter(
            Experiment.id == experiment_id
        ).first()
    
    def list_all(
        self, 
        limit: int = 100, 
        offset: int = 0,
        status: Optional[ExperimentStatus] = None
    ) -> List[Experiment]:
        """List experiments with optional filtering"""
        query = self.session.query(Experiment)
        
        if status:
            query = query.filter(Experiment.status == status)
        
        return query.offset(offset).limit(limit).all()
    
    def update_status(
        self, 
        experiment_id: str, 
        status: ExperimentStatus
    ) -> Optional[Experiment]:
        """Update experiment status"""
        experiment = self.get_by_id(experiment_id)
        
        if not experiment:
            return None
        
        experiment.status = status
        self.session.flush()
        return experiment
    
    def delete(self, experiment_id: str) -> bool:
        """Delete experiment (cascades to related records)"""
        experiment = self.get_by_id(experiment_id)
        
        if not experiment:
            return False
        
        self.session.delete(experiment)
        self.session.flush()
        return True
```

### 3. Service Template

```python
# backend/app/services/evaluation_engine.py
import logging
import pandas as pd
from typing import Dict, List
from sklearn.preprocessing import MultiLabelBinarizer
from sklearn.metrics import (
    accuracy_score,
    hamming_loss,
    jaccard_score,
    classification_report
)

from app.core.hrc.catalog_repository import YamlIssueCatalogRepository
from app.core.hrc.prompt_repository import YamlPromptRepository
from app.core.hrc.schema_builder import build_llm_output_schema
from app.core.hrc.prediction_client import OpenAIPredictionClient
from app.core.hrc.preprocessing import ConversationBatchService

logger = logging.getLogger(__name__)

class EvaluationEngine:
    """Main service for running evaluations"""
    
    def run_evaluation(
        self,
        ground_truth_df: pd.DataFrame,
        catalog_yaml: str,
        model_id: str
    ) -> Dict:
        """
        Run full evaluation pipeline.
        
        Args:
            ground_truth_df: DataFrame with CONVERSATION_CONTENT and Mapped_issue
            catalog_yaml: YAML catalog content as string
            model_id: OpenAI model ID
        
        Returns:
            Dictionary with predictions, metrics, costs
        """
        logger.info(f"Starting evaluation with model {model_id}")
        
        # Step 1: Parse catalog
        catalog_repo = YamlIssueCatalogRepository(catalog_yaml)
        logger.info(f"Parsed catalog: {len(list(catalog_repo.issue_enum()))} issues")
        
        # Step 2: Build prompt
        prompt_repo = YamlPromptRepository(catalog_repo)
        prompt = prompt_repo.load()
        prompt_hash = prompt_repo.compute_hash(prompt)
        logger.info(f"Built prompt: {len(prompt)} chars, hash={prompt_hash[:8]}")
        
        # Step 3: Generate schema
        schema = build_llm_output_schema(catalog_repo)
        logger.info(f"Generated schema: {schema.__name__}")
        
        # Step 4: Preprocess conversations
        service = ConversationBatchService(ground_truth_df)
        messages = service.prepare_for_llm_processing()
        logger.info(f"Preprocessed {len(messages)} conversations")
        
        # Step 5: Get predictions
        client = OpenAIPredictionClient(model_id=model_id, max_concurrent=50)
        predictions_df = client.predict_batch(messages, schema, prompt)
        logger.info(f"Got predictions: {len(predictions_df)} rows")
        
        # Step 6: Calculate metrics
        ground_truth = self._extract_ground_truth(ground_truth_df)
        predictions = predictions_df["AI_CUSTOMER_ISSUE"].tolist()
        
        metrics = self._calculate_metrics(ground_truth, predictions)
        logger.info(f"Calculated metrics: EM={metrics['overall']['exact_match']:.3f}")
        
        # Step 7: Assemble result
        result = {
            "predictions_df": predictions_df,
            "metrics": metrics,
            "total_cost": float(predictions_df["total_cost_usd"].sum()),
            "error_rate": float(predictions_df.get("error", pd.Series([0])).mean()),
            "catalog_version": catalog_repo.catalog_version(),
            "catalog_hash": catalog_repo.catalog_hash(),
            "prompt_hash": prompt_hash
        }
        
        logger.info("Evaluation complete")
        return result
    
    def _extract_ground_truth(self, df: pd.DataFrame) -> List[List[str]]:
        """Extract ground truth labels from DataFrame"""
        return df["Mapped_issue"].apply(
            lambda x: sorted(x.split(",")) if isinstance(x, str) else []
        ).tolist()
    
    def _calculate_metrics(
        self,
        ground_truth: List[List[str]],
        predictions: List[List[str]]
    ) -> Dict:
        """Calculate multi-label metrics"""
        
        # Binarize labels
        mlb = MultiLabelBinarizer()
        y_true = mlb.fit_transform(ground_truth)
        y_pred = mlb.transform(predictions)
        
        # Overall metrics
        overall = {
            "exact_match": float(accuracy_score(y_true, y_pred)),
            "hamming_loss": float(hamming_loss(y_true, y_pred)),
            "jaccard_score": float(jaccard_score(
                y_true, y_pred, 
                average='samples', 
                zero_division=0
            ))
        }
        
        # Per-label metrics
        report = classification_report(
            y_true, y_pred,
            target_names=mlb.classes_,
            output_dict=True,
            zero_division=0
        )
        
        per_label = []
        for label in mlb.classes_:
            per_label.append({
                "label": label,
                "precision": float(report[label]["precision"]),
                "recall": float(report[label]["recall"]),
                "f1_score": float(report[label]["f1-score"]),
                "support": int(report[label]["support"])
            })
        
        # Sort by F1 descending
        per_label.sort(key=lambda x: x["f1_score"], reverse=True)
        
        return {
            "overall": overall,
            "per_label": per_label
        }
```

### 4. File Upload Handler

```python
# backend/app/api/uploads.py
from fastapi import APIRouter, UploadFile, File, HTTPException
from pathlib import Path
import shutil
from uuid import uuid4
import pandas as pd

router = APIRouter()

STORAGE_DIR = Path("storage")
CATALOGS_DIR = STORAGE_DIR / "catalogs"
DATASETS_DIR = STORAGE_DIR / "datasets"

# Ensure directories exist
CATALOGS_DIR.mkdir(parents=True, exist_ok=True)
DATASETS_DIR.mkdir(parents=True, exist_ok=True)

@router.post("/catalog")
async def upload_catalog(catalog_file: UploadFile = File(...)):
    """Upload YAML catalog file"""
    
    # Validate file extension
    if not catalog_file.filename.endswith(('.yaml', '.yml')):
        raise HTTPException(
            status_code=400,
            detail="File must be YAML (.yaml or .yml)"
        )
    
    # Generate unique filename
    file_id = str(uuid4())
    file_path = CATALOGS_DIR / f"{file_id}.yaml"
    
    # Save file
    with file_path.open("wb") as buffer:
        shutil.copyfileobj(catalog_file.file, buffer)
    
    # Read and validate content
    with file_path.open("r") as f:
        yaml_content = f.read()
    
    try:
        import yaml
        parsed = yaml.safe_load(yaml_content)
        
        if not isinstance(parsed, list):
            raise ValueError("YAML must be a list of contact types")
        
    except Exception as e:
        # Delete invalid file
        file_path.unlink()
        raise HTTPException(
            status_code=400,
            detail=f"Invalid YAML: {str(e)}"
        )
    
    return {
        "file_id": file_id,
        "file_path": str(file_path),
        "size_bytes": file_path.stat().st_size,
        "content_preview": yaml_content[:200]
    }

@router.post("/dataset")
async def upload_dataset(dataset_file: UploadFile = File(...)):
    """Upload ground truth CSV file"""
    
    # Validate file extension
    if not dataset_file.filename.endswith('.csv'):
        raise HTTPException(
            status_code=400,
            detail="File must be CSV (.csv)"
        )
    
    # Generate unique filename
    file_id = str(uuid4())
    file_path = DATASETS_DIR / f"{file_id}.csv"
    
    # Save file
    with file_path.open("wb") as buffer:
        shutil.copyfileobj(dataset_file.file, buffer)
    
    # Validate CSV structure
    try:
        df = pd.read_csv(file_path)
        
        required_columns = ["CONVERSATION_CONTENT", "Mapped_issue"]
        missing = set(required_columns) - set(df.columns)
        
        if missing:
            file_path.unlink()
            raise HTTPException(
                status_code=400,
                detail=f"Missing required columns: {missing}"
            )
        
        # Check for null values
        null_counts = df[required_columns].isnull().sum()
        
        return {
            "file_id": file_id,
            "file_path": str(file_path),
            "sample_size": len(df),
            "columns": list(df.columns),
            "null_counts": null_counts.to_dict(),
            "preview": df.head(3).to_dict('records')
        }
        
    except Exception as e:
        if file_path.exists():
            file_path.unlink()
        raise HTTPException(
            status_code=400,
            detail=f"Invalid CSV: {str(e)}"
        )
```

---

## Frontend Templates

### 1. React Query Hook Template

```typescript
// frontend/src/hooks/useExperiment.ts
import { useQuery, useMutation, useQueryClient } from 'react-query'
import api from '../api/client'

export function useExperiments() {
  return useQuery('experiments', () => api.listExperiments())
}

export function useExperiment(experimentId: string) {
  return useQuery(
    ['experiment', experimentId],
    () => api.getExperiment(experimentId),
    {
      enabled: !!experimentId, // Only run if experimentId exists
    }
  )
}

export function useCreateExperiment() {
  const queryClient = useQueryClient()
  
  return useMutation(
    (data: { name: string; description?: string }) => 
      api.createExperiment(data),
    {
      onSuccess: () => {
        // Invalidate and refetch experiments list
        queryClient.invalidateQueries('experiments')
      },
    }
  )
}

export function useRunEvaluation() {
  const queryClient = useQueryClient()
  
  return useMutation(
    ({ experimentId, data }: { experimentId: string; data: any }) =>
      api.createRun(experimentId, data),
    {
      onSuccess: (response) => {
        // Invalidate experiment to show new run
        queryClient.invalidateQueries(['experiment', response.data.experiment_id])
      },
    }
  )
}
```

### 2. Page Component Template

```typescript
// frontend/src/pages/Dashboard.tsx
import { useParams } from 'react-router-dom'
import { useRunMetrics } from '../hooks/useRun'
import MetricsCard from '../components/MetricsCard'
import F1BarChart from '../components/F1BarChart'
import Loading from '../components/Loading'
import Error from '../components/Error'

export default function Dashboard() {
  const { runId } = useParams<{ runId: string }>()
  const { data, isLoading, error } = useRunMetrics(runId!)

  if (isLoading) return <Loading />
  if (error) return <Error message="Failed to load metrics" />
  if (!data) return <div>No data</div>

  const { overall, per_label } = data

  return (
    <div className="space-y-6">
      <h1 className="text-3xl font-bold">Evaluation Results</h1>

      {/* Overall Metrics */}
      <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
        <MetricsCard
          title="Exact Match"
          value={overall.exact_match}
          description="% of conversations with all labels correct"
        />
        <MetricsCard
          title="Hamming Loss"
          value={overall.hamming_loss}
          description="Average % of wrong labels"
          inverse
        />
        <MetricsCard
          title="Jaccard Score"
          value={overall.jaccard_score}
          description="Average intersection over union"
        />
      </div>

      {/* Per-Label F1 Scores */}
      <div className="bg-white p-6 rounded-lg shadow">
        <h2 className="text-xl font-semibold mb-4">Per-Label F1 Scores</h2>
        <F1BarChart data={per_label} />
      </div>
    </div>
  )
}
```

### 3. Chart Component Template

```typescript
// frontend/src/components/F1BarChart.tsx
import { BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer } from 'recharts'

interface MetricData {
  label: string
  precision: number
  recall: number
  f1_score: number
  support: number
}

interface Props {
  data: MetricData[]
}

export default function F1BarChart({ data }: Props) {
  // Sort by F1 score descending
  const sortedData = [...data].sort((a, b) => b.f1_score - a.f1_score)

  return (
    <ResponsiveContainer width="100%" height={600}>
      <BarChart
        data={sortedData}
        layout="horizontal"
        margin={{ top: 20, right: 30, left: 150, bottom: 20 }}
      >
        <CartesianGrid strokeDasharray="3 3" />
        <XAxis type="number" domain={[0, 1]} />
        <YAxis 
          dataKey="label" 
          type="category" 
          width={140}
          tick={{ fontSize: 12 }}
        />
        <Tooltip 
          content={({ active, payload }) => {
            if (active && payload && payload.length) {
              const data = payload[0].payload as MetricData
              return (
                <div className="bg-white p-4 border border-gray-200 rounded shadow-lg">
                  <p className="font-semibold">{data.label}</p>
                  <p className="text-sm">F1 Score: {data.f1_score.toFixed(3)}</p>
                  <p className="text-sm">Precision: {data.precision.toFixed(3)}</p>
                  <p className="text-sm">Recall: {data.recall.toFixed(3)}</p>
                  <p className="text-sm">Support: {data.support}</p>
                </div>
              )
            }
            return null
          }}
        />
        <Bar 
          dataKey="f1_score" 
          fill="#3b82f6"
          radius={[0, 4, 4, 0]}
        />
      </BarChart>
    </ResponsiveContainer>
  )
}
```

### 4. Form Component Template

```typescript
// frontend/src/components/ExperimentForm.tsx
import { useState } from 'react'
import { useCreateExperiment } from '../hooks/useExperiment'

export default function ExperimentForm() {
  const [name, setName] = useState('')
  const [description, setDescription] = useState('')
  const createMutation = useCreateExperiment()

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    
    try {
      await createMutation.mutateAsync({ name, description })
      alert('Experiment created!')
      setName('')
      setDescription('')
    } catch (error) {
      console.error('Failed to create experiment:', error)
      alert('Failed to create experiment')
    }
  }

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div>
        <label className="block text-sm font-medium text-gray-700">
          Experiment Name *
        </label>
        <input
          type="text"
          value={name}
          onChange={(e) => setName(e.target.value)}
          required
          className="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500"
          placeholder="My experiment"
        />
      </div>

      <div>
        <label className="block text-sm font-medium text-gray-700">
          Description
        </label>
        <textarea
          value={description}
          onChange={(e) => setDescription(e.target.value)}
          rows={3}
          className="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500"
          placeholder="What changes are you testing?"
        />
      </div>

      <button
        type="submit"
        disabled={createMutation.isLoading}
        className="bg-blue-600 text-white px-4 py-2 rounded-md hover:bg-blue-700 disabled:opacity-50 disabled:cursor-not-allowed"
      >
        {createMutation.isLoading ? 'Creating...' : 'Create Experiment'}
      </button>
    </form>
  )
}
```

### 5. Loading/Error Components

```typescript
// frontend/src/components/Loading.tsx
export default function Loading() {
  return (
    <div className="flex items-center justify-center h-64">
      <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
    </div>
  )
}

// frontend/src/components/Error.tsx
interface Props {
  message: string
}

export default function Error({ message }: Props) {
  return (
    <div className="bg-red-50 border border-red-200 rounded-md p-4">
      <p className="text-red-800">{message}</p>
    </div>
  )
}
```

---

## Configuration Templates

### 1. Backend Configuration

```python
# backend/app/config.py
from pydantic_settings import BaseSettings
from pathlib import Path

class Settings(BaseSettings):
    # API Settings
    api_title: str = "HRC Studio API"
    api_version: str = "1.0.0"
    debug: bool = True
    
    # Database
    database_url: str = "sqlite:///./hrc_studio.db"
    
    # OpenAI
    openai_api_key: str
    
    # Storage
    storage_dir: Path = Path("storage")
    
    # CORS
    cors_origins: list[str] = ["http://localhost:5173"]
    
    class Config:
        env_file = ".env"
        case_sensitive = False

settings = Settings()
```

### 2. Frontend Configuration

```typescript
// frontend/src/config.ts
export const config = {
  apiBaseUrl: import.meta.env.VITE_API_BASE_URL || 'http://localhost:8000',
  apiPrefix: '/api/v1',
}

export const getApiUrl = (path: string) => {
  return `${config.apiBaseUrl}${config.apiPrefix}${path}`
}
```

---

## Testing Templates

### 1. Backend Test

```python
# backend/tests/test_api.py
import pytest
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_health_check():
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}

def test_create_experiment():
    response = client.post(
        "/api/v1/experiments",
        json={"name": "Test Experiment", "description": "Test"}
    )
    assert response.status_code == 201
    data = response.json()
    assert data["name"] == "Test Experiment"
    assert "id" in data

def test_list_experiments():
    response = client.get("/api/v1/experiments")
    assert response.status_code == 200
    data = response.json()
    assert "experiments" in data
    assert isinstance(data["experiments"], list)
```

### 2. Frontend Test

```typescript
// frontend/src/components/__tests__/ExperimentForm.test.tsx
import { render, screen, fireEvent } from '@testing-library/react'
import ExperimentForm from '../ExperimentForm'
import { QueryClient, QueryClientProvider } from 'react-query'

const queryClient = new QueryClient()

test('renders experiment form', () => {
  render(
    <QueryClientProvider client={queryClient}>
      <ExperimentForm />
    </QueryClientProvider>
  )
  
  expect(screen.getByLabelText(/experiment name/i)).toBeInTheDocument()
  expect(screen.getByLabelText(/description/i)).toBeInTheDocument()
  expect(screen.getByText(/create experiment/i)).toBeInTheDocument()
})

test('submits form with valid data', async () => {
  render(
    <QueryClientProvider client={queryClient}>
      <ExperimentForm />
    </QueryClientProvider>
  )
  
  const nameInput = screen.getByLabelText(/experiment name/i)
  const submitButton = screen.getByText(/create experiment/i)
  
  fireEvent.change(nameInput, { target: { value: 'Test Experiment' } })
  fireEvent.click(submitButton)
  
  // Add assertions for success
})
```

---

## Utility Functions

### 1. Backend Utilities

```python
# backend/app/utils/validation.py
import yaml
import pandas as pd
from typing import Tuple, List

def validate_yaml_catalog(yaml_content: str) -> Tuple[bool, List[str]]:
    """Validate YAML catalog structure"""
    errors = []
    
    try:
        data = yaml.safe_load(yaml_content)
        
        if not isinstance(data, list):
            errors.append("Root must be a list")
            return False, errors
        
        for idx, group in enumerate(data):
            if "contact_type" not in group:
                errors.append(f"Group {idx}: missing 'contact_type'")
            
            if "issues" not in group or not isinstance(group["issues"], list):
                errors.append(f"Group {idx}: missing or invalid 'issues'")
                continue
            
            for issue_idx, issue in enumerate(group["issues"]):
                required = ["id", "description", "examples", "reasons"]
                for field in required:
                    if field not in issue:
                        errors.append(
                            f"Group {idx}, Issue {issue_idx}: missing '{field}'"
                        )
        
        return len(errors) == 0, errors
        
    except yaml.YAMLError as e:
        errors.append(f"YAML syntax error: {str(e)}")
        return False, errors

def validate_ground_truth_csv(file_path: str) -> Tuple[bool, List[str]]:
    """Validate ground truth CSV structure"""
    errors = []
    
    try:
        df = pd.read_csv(file_path)
        
        required_columns = ["CONVERSATION_CONTENT", "Mapped_issue"]
        missing = set(required_columns) - set(df.columns)
        
        if missing:
            errors.append(f"Missing required columns: {missing}")
            return False, errors
        
        # Check for nulls
        for col in required_columns:
            null_count = df[col].isnull().sum()
            if null_count > 0:
                errors.append(f"Column '{col}' has {null_count} null values")
        
        # Check row count
        if len(df) == 0:
            errors.append("CSV is empty")
        
        return len(errors) == 0, errors
        
    except Exception as e:
        errors.append(f"Error reading CSV: {str(e)}")
        return False, errors
```

### 2. Frontend Utilities

```typescript
// frontend/src/utils/formatting.ts
export function formatPercentage(value: number): string {
  return `${(value * 100).toFixed(1)}%`
}

export function formatCurrency(value: number): string {
  return `$${value.toFixed(2)}`
}

export function formatDuration(seconds: number): string {
  const minutes = Math.floor(seconds / 60)
  const remainingSeconds = seconds % 60
  return `${minutes}m ${remainingSeconds}s`
}

export function truncateText(text: string, maxLength: number): string {
  if (text.length <= maxLength) return text
  return text.slice(0, maxLength) + '...'
}
```

---

**Copy these templates directly into your project and adapt as needed!** 🎯

