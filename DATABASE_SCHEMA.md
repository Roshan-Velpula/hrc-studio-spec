# 🗄️ Database Schema - HRC Studio

## Overview

SQLite database with 6 main tables for managing experiments, runs, catalogs, predictions, and metrics.

## Complete SQL Schema

```sql
-- Experiments table: Top-level container for evaluation attempts
CREATE TABLE experiments (
    id TEXT PRIMARY KEY,  -- UUID
    name TEXT NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status TEXT NOT NULL DEFAULT 'draft',  -- draft, running, completed, failed
    CHECK (status IN ('draft', 'running', 'completed', 'failed'))
);

-- Catalog versions: Stores YAML catalog snapshots
CREATE TABLE catalog_versions (
    id TEXT PRIMARY KEY,  -- UUID
    experiment_id TEXT NOT NULL,
    version_name TEXT NOT NULL,
    yaml_content TEXT NOT NULL,
    yaml_hash TEXT NOT NULL UNIQUE,  -- SHA256 of content
    is_production BOOLEAN DEFAULT FALSE,
    file_path TEXT NOT NULL,  -- storage/catalogs/{id}.yaml
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (experiment_id) REFERENCES experiments(id) ON DELETE CASCADE
);

CREATE INDEX idx_catalog_experiment ON catalog_versions(experiment_id);
CREATE INDEX idx_catalog_hash ON catalog_versions(yaml_hash);

-- Evaluation runs: Actual execution of evaluation pipeline
CREATE TABLE evaluation_runs (
    id TEXT PRIMARY KEY,  -- UUID
    experiment_id TEXT NOT NULL,
    catalog_version_id TEXT NOT NULL,
    ground_truth_dataset TEXT NOT NULL,  -- storage/datasets/{id}.csv
    model_id TEXT NOT NULL,  -- gpt-4o, gpt-4.1-mini, etc.
    sample_size INTEGER NOT NULL,
    status TEXT NOT NULL DEFAULT 'queued',  -- queued, running, completed, failed
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    duration_seconds INTEGER,
    total_cost_usd REAL,
    error_message TEXT,
    metadata TEXT,  -- JSON string
    CHECK (status IN ('queued', 'running', 'completed', 'failed')),
    FOREIGN KEY (experiment_id) REFERENCES experiments(id) ON DELETE CASCADE,
    FOREIGN KEY (catalog_version_id) REFERENCES catalog_versions(id)
);

CREATE INDEX idx_run_experiment ON evaluation_runs(experiment_id);
CREATE INDEX idx_run_status ON evaluation_runs(status);
CREATE INDEX idx_run_completed ON evaluation_runs(completed_at);

-- Predictions: Individual conversation predictions
CREATE TABLE predictions (
    id TEXT PRIMARY KEY,  -- UUID
    run_id TEXT NOT NULL,
    conversation_id TEXT NOT NULL,  -- SAV_LINE_ID from CSV
    conversation_content TEXT NOT NULL,
    ground_truth TEXT NOT NULL,  -- JSON array: ["issue1", "issue2"]
    predicted_issues TEXT NOT NULL,  -- JSON array: ["issue1", "issue3"]
    model_response TEXT,  -- Full LLM response (optional)
    prompt_cost_usd REAL,
    completion_cost_usd REAL,
    total_cost_usd REAL,
    latency_ms INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (run_id) REFERENCES evaluation_runs(id) ON DELETE CASCADE
);

CREATE INDEX idx_prediction_run ON predictions(run_id);
CREATE INDEX idx_prediction_conversation ON predictions(conversation_id);

-- Evaluation metrics: Aggregated evaluation results
CREATE TABLE evaluation_metrics (
    id TEXT PRIMARY KEY,  -- UUID
    run_id TEXT NOT NULL,
    metric_type TEXT NOT NULL,  -- 'overall' or 'per_label'
    metric_name TEXT NOT NULL,  -- 'exact_match', 'hamming_loss', 'f1_score', etc.
    metric_value REAL NOT NULL,
    label TEXT,  -- NULL for overall metrics, issue name for per_label
    support INTEGER,  -- Number of examples for this label (per_label only)
    additional_data TEXT,  -- JSON string for extra info
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CHECK (metric_type IN ('overall', 'per_label')),
    FOREIGN KEY (run_id) REFERENCES evaluation_runs(id) ON DELETE CASCADE
);

CREATE INDEX idx_metric_run ON evaluation_metrics(run_id);
CREATE INDEX idx_metric_type_label ON evaluation_metrics(metric_type, label);

-- Comparisons: Track intentional A/B comparisons
CREATE TABLE comparisons (
    id TEXT PRIMARY KEY,  -- UUID
    name TEXT NOT NULL,
    baseline_run_id TEXT NOT NULL,
    experiment_run_id TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    notes TEXT,
    FOREIGN KEY (baseline_run_id) REFERENCES evaluation_runs(id),
    FOREIGN KEY (experiment_run_id) REFERENCES evaluation_runs(id)
);

CREATE INDEX idx_comparison_baseline ON comparisons(baseline_run_id);
CREATE INDEX idx_comparison_experiment ON comparisons(experiment_run_id);
```

## SQLAlchemy Models

### models/experiment.py

```python
from datetime import datetime
from sqlalchemy import Column, String, DateTime, Enum as SQLEnum
from sqlalchemy.orm import relationship
from .base import Base
import enum

class ExperimentStatus(str, enum.Enum):
    DRAFT = "draft"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"

class Experiment(Base):
    __tablename__ = "experiments"
    
    id = Column(String, primary_key=True)
    name = Column(String, nullable=False)
    description = Column(String)
    created_at = Column(DateTime, default=datetime.utcnow)
    status = Column(SQLEnum(ExperimentStatus), default=ExperimentStatus.DRAFT, nullable=False)
    
    # Relationships
    catalog_versions = relationship("CatalogVersion", back_populates="experiment", cascade="all, delete-orphan")
    runs = relationship("EvaluationRun", back_populates="experiment", cascade="all, delete-orphan")
```

### models/catalog_version.py

```python
from datetime import datetime
from sqlalchemy import Column, String, DateTime, Boolean, ForeignKey, Text
from sqlalchemy.orm import relationship
from .base import Base

class CatalogVersion(Base):
    __tablename__ = "catalog_versions"
    
    id = Column(String, primary_key=True)
    experiment_id = Column(String, ForeignKey("experiments.id", ondelete="CASCADE"), nullable=False)
    version_name = Column(String, nullable=False)
    yaml_content = Column(Text, nullable=False)
    yaml_hash = Column(String, unique=True, nullable=False)
    is_production = Column(Boolean, default=False)
    file_path = Column(String, nullable=False)
    created_at = Column(DateTime, default=datetime.utcnow)
    
    # Relationships
    experiment = relationship("Experiment", back_populates="catalog_versions")
    runs = relationship("EvaluationRun", back_populates="catalog_version")
```

### models/evaluation_run.py

```python
from datetime import datetime
from sqlalchemy import Column, String, DateTime, Integer, Float, ForeignKey, Text, Enum as SQLEnum
from sqlalchemy.orm import relationship
from .base import Base
import enum

class RunStatus(str, enum.Enum):
    QUEUED = "queued"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"

class EvaluationRun(Base):
    __tablename__ = "evaluation_runs"
    
    id = Column(String, primary_key=True)
    experiment_id = Column(String, ForeignKey("experiments.id", ondelete="CASCADE"), nullable=False)
    catalog_version_id = Column(String, ForeignKey("catalog_versions.id"), nullable=False)
    ground_truth_dataset = Column(String, nullable=False)
    model_id = Column(String, nullable=False)
    sample_size = Column(Integer, nullable=False)
    status = Column(SQLEnum(RunStatus), default=RunStatus.QUEUED, nullable=False)
    started_at = Column(DateTime)
    completed_at = Column(DateTime)
    duration_seconds = Column(Integer)
    total_cost_usd = Column(Float)
    error_message = Column(Text)
    metadata = Column(Text)  # JSON string
    
    # Relationships
    experiment = relationship("Experiment", back_populates="runs")
    catalog_version = relationship("CatalogVersion", back_populates="runs")
    predictions = relationship("Prediction", back_populates="run", cascade="all, delete-orphan")
    metrics = relationship("EvaluationMetric", back_populates="run", cascade="all, delete-orphan")
```

### models/prediction.py

```python
from datetime import datetime
from sqlalchemy import Column, String, DateTime, Float, Integer, ForeignKey, Text
from sqlalchemy.orm import relationship
from .base import Base

class Prediction(Base):
    __tablename__ = "predictions"
    
    id = Column(String, primary_key=True)
    run_id = Column(String, ForeignKey("evaluation_runs.id", ondelete="CASCADE"), nullable=False)
    conversation_id = Column(String, nullable=False)
    conversation_content = Column(Text, nullable=False)
    ground_truth = Column(Text, nullable=False)  # JSON array
    predicted_issues = Column(Text, nullable=False)  # JSON array
    model_response = Column(Text)
    prompt_cost_usd = Column(Float)
    completion_cost_usd = Column(Float)
    total_cost_usd = Column(Float)
    latency_ms = Column(Integer)
    created_at = Column(DateTime, default=datetime.utcnow)
    
    # Relationships
    run = relationship("EvaluationRun", back_populates="predictions")
```

### models/evaluation_metric.py

```python
from datetime import datetime
from sqlalchemy import Column, String, DateTime, Float, Integer, ForeignKey, Text, Enum as SQLEnum
from sqlalchemy.orm import relationship
from .base import Base
import enum

class MetricType(str, enum.Enum):
    OVERALL = "overall"
    PER_LABEL = "per_label"

class EvaluationMetric(Base):
    __tablename__ = "evaluation_metrics"
    
    id = Column(String, primary_key=True)
    run_id = Column(String, ForeignKey("evaluation_runs.id", ondelete="CASCADE"), nullable=False)
    metric_type = Column(SQLEnum(MetricType), nullable=False)
    metric_name = Column(String, nullable=False)
    metric_value = Column(Float, nullable=False)
    label = Column(String)  # NULL for overall metrics
    support = Column(Integer)
    additional_data = Column(Text)  # JSON string
    created_at = Column(DateTime, default=datetime.utcnow)
    
    # Relationships
    run = relationship("EvaluationRun", back_populates="metrics")
```

### models/comparison.py

```python
from datetime import datetime
from sqlalchemy import Column, String, DateTime, ForeignKey, Text
from .base import Base

class Comparison(Base):
    __tablename__ = "comparisons"
    
    id = Column(String, primary_key=True)
    name = Column(String, nullable=False)
    baseline_run_id = Column(String, ForeignKey("evaluation_runs.id"), nullable=False)
    experiment_run_id = Column(String, ForeignKey("evaluation_runs.id"), nullable=False)
    created_at = Column(DateTime, default=datetime.utcnow)
    notes = Column(Text)
```

### models/base.py

```python
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()
```

## Database Connection Setup

### database.py

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, Session
from contextlib import contextmanager
from typing import Generator
from .models.base import Base
from .config import settings

# Create engine
engine = create_engine(
    settings.database_url,
    connect_args={"check_same_thread": False} if "sqlite" in settings.database_url else {},
    echo=settings.debug  # Log SQL queries in debug mode
)

# Create session factory
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

def init_db():
    """Initialize database tables"""
    Base.metadata.create_all(bind=engine)

@contextmanager
def get_db() -> Generator[Session, None, None]:
    """Get database session with automatic cleanup"""
    db = SessionLocal()
    try:
        yield db
        db.commit()
    except Exception:
        db.rollback()
        raise
    finally:
        db.close()

# FastAPI dependency
def get_db_session() -> Generator[Session, None, None]:
    """FastAPI dependency for database sessions"""
    with get_db() as session:
        yield session
```

## Data Access Patterns

### Repository Pattern Example

```python
from sqlalchemy.orm import Session
from typing import List, Optional
from uuid import uuid4
from .models.experiment import Experiment, ExperimentStatus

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
        self.session.commit()
        self.session.refresh(experiment)
        return experiment
    
    def get_by_id(self, experiment_id: str) -> Optional[Experiment]:
        """Get experiment by ID"""
        return self.session.query(Experiment).filter(
            Experiment.id == experiment_id
        ).first()
    
    def list_all(self, limit: int = 100, offset: int = 0) -> List[Experiment]:
        """List all experiments with pagination"""
        return self.session.query(Experiment).offset(offset).limit(limit).all()
    
    def update_status(self, experiment_id: str, status: ExperimentStatus) -> Experiment:
        """Update experiment status"""
        experiment = self.get_by_id(experiment_id)
        if not experiment:
            raise ValueError(f"Experiment {experiment_id} not found")
        
        experiment.status = status
        self.session.commit()
        self.session.refresh(experiment)
        return experiment
    
    def delete(self, experiment_id: str) -> bool:
        """Delete experiment (cascades to runs, predictions, metrics)"""
        experiment = self.get_by_id(experiment_id)
        if not experiment:
            return False
        
        self.session.delete(experiment)
        self.session.commit()
        return True
```

## Query Examples

### Get All Metrics for a Run

```python
from sqlalchemy.orm import Session
from .models.evaluation_metric import EvaluationMetric, MetricType

def get_run_metrics(session: Session, run_id: str):
    """Get all metrics for a run, organized by type"""
    
    # Overall metrics
    overall_metrics = session.query(EvaluationMetric).filter(
        EvaluationMetric.run_id == run_id,
        EvaluationMetric.metric_type == MetricType.OVERALL
    ).all()
    
    # Per-label metrics (sorted by F1 descending)
    per_label_metrics = session.query(EvaluationMetric).filter(
        EvaluationMetric.run_id == run_id,
        EvaluationMetric.metric_type == MetricType.PER_LABEL,
        EvaluationMetric.metric_name == "f1_score"
    ).order_by(EvaluationMetric.metric_value.desc()).all()
    
    return {
        "overall": overall_metrics,
        "per_label": per_label_metrics
    }
```

### Get False Positives for a Label

```python
import json
from sqlalchemy.orm import Session
from .models.prediction import Prediction

def get_false_positives(session: Session, run_id: str, label: str, limit: int = 10):
    """Get conversations where label was predicted but not in ground truth"""
    
    predictions = session.query(Prediction).filter(
        Prediction.run_id == run_id
    ).all()
    
    false_positives = []
    for pred in predictions:
        ground_truth = json.loads(pred.ground_truth)
        predicted = json.loads(pred.predicted_issues)
        
        if label in predicted and label not in ground_truth:
            false_positives.append(pred)
            if len(false_positives) >= limit:
                break
    
    return false_positives
```

### Compare Two Runs

```python
from sqlalchemy.orm import Session
from .models.evaluation_metric import EvaluationMetric, MetricType

def compare_runs(session: Session, baseline_run_id: str, experiment_run_id: str):
    """Compare metrics between two runs"""
    
    # Get per-label F1 scores for both runs
    baseline_metrics = session.query(EvaluationMetric).filter(
        EvaluationMetric.run_id == baseline_run_id,
        EvaluationMetric.metric_type == MetricType.PER_LABEL,
        EvaluationMetric.metric_name == "f1_score"
    ).all()
    
    experiment_metrics = session.query(EvaluationMetric).filter(
        EvaluationMetric.run_id == experiment_run_id,
        EvaluationMetric.metric_type == MetricType.PER_LABEL,
        EvaluationMetric.metric_name == "f1_score"
    ).all()
    
    # Create lookup dictionaries
    baseline_dict = {m.label: m.metric_value for m in baseline_metrics}
    experiment_dict = {m.label: m.metric_value for m in experiment_metrics}
    
    # Calculate deltas
    comparisons = []
    all_labels = set(baseline_dict.keys()) | set(experiment_dict.keys())
    
    for label in all_labels:
        baseline_value = baseline_dict.get(label, 0.0)
        experiment_value = experiment_dict.get(label, 0.0)
        delta = experiment_value - baseline_value
        
        comparisons.append({
            "label": label,
            "baseline_f1": baseline_value,
            "experiment_f1": experiment_value,
            "delta": delta,
            "improved": delta > 0
        })
    
    # Sort by delta (biggest improvements first)
    comparisons.sort(key=lambda x: x["delta"], reverse=True)
    
    return comparisons
```

## Migration Strategy

### Initial Migration

```python
# migrations/init.py
from app.database import engine
from app.models.base import Base

def run_migration():
    """Create all tables"""
    Base.metadata.create_all(bind=engine)
    print("✅ Database initialized")

if __name__ == "__main__":
    run_migration()
```

### Adding Sample Data

```python
# migrations/seed.py
from app.database import get_db
from app.models.catalog_version import CatalogVersion
from uuid import uuid4
import hashlib

def seed_production_catalog():
    """Add production catalog from HRC codebase"""
    with get_db() as session:
        # Read production catalog
        with open("/Users/roshan.velpula/care-ml-dags/care_ml/itc_help_request_classification/domain/resources/issues.yaml", "r") as f:
            prod_yaml = f.read()
        
        yaml_hash = hashlib.sha256(prod_yaml.encode()).hexdigest()
        
        # Create catalog version
        catalog = CatalogVersion(
            id=str(uuid4()),
            experiment_id="production",  # Special ID for production
            version_name="production-v2.3.1",
            yaml_content=prod_yaml,
            yaml_hash=yaml_hash,
            is_production=True,
            file_path=f"storage/catalogs/production.yaml"
        )
        
        session.add(catalog)
        session.commit()
        print(f"✅ Production catalog seeded: {catalog.id}")

if __name__ == "__main__":
    seed_production_catalog()
```

## Database Maintenance

### Cleanup Old Runs

```python
from datetime import datetime, timedelta
from sqlalchemy.orm import Session
from app.models.evaluation_run import EvaluationRun

def cleanup_old_runs(session: Session, days: int = 30):
    """Delete runs older than N days"""
    cutoff_date = datetime.utcnow() - timedelta(days=days)
    
    old_runs = session.query(EvaluationRun).filter(
        EvaluationRun.completed_at < cutoff_date
    ).all()
    
    for run in old_runs:
        session.delete(run)  # Cascades to predictions and metrics
    
    session.commit()
    print(f"🗑️  Deleted {len(old_runs)} old runs")
```

### Backup Database

```bash
# Simple SQLite backup
cp hrc_studio.db hrc_studio_backup_$(date +%Y%m%d).db

# Or use SQLite backup command
sqlite3 hrc_studio.db ".backup hrc_studio_backup.db"
```

## Database File Location

```
backend/
├── hrc_studio.db          # Main database file
├── hrc_studio.db-shm      # Shared memory file (transient)
└── hrc_studio.db-wal      # Write-ahead log (transient)
```

## Schema Validation Checklist

- [ ] All tables have primary keys
- [ ] Foreign keys properly reference parent tables
- [ ] ON DELETE CASCADE for dependent data
- [ ] Indexes on frequently queried columns
- [ ] Check constraints for enum values
- [ ] Timestamps default to CURRENT_TIMESTAMP
- [ ] JSON fields for flexible data stored as TEXT
- [ ] UUIDs used for all IDs (not auto-increment)

**Next**: Review `HRC_INTEGRATION.md` to understand how to use existing HRC components! 📦

