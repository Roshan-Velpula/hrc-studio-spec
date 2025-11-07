# 🔌 HRC Integration Guide

## Overview

This document explains how to integrate existing HRC (Help Request Classification) components into HRC Studio. The goal is to **reuse, not rewrite** the battle-tested classification logic.

## HRC Codebase Location

**Path**: `/Users/roshan.velpula/care-ml-dags/care_ml/itc_help_request_classification/`

## Components to Reuse

### 1. YamlIssueCatalogRepository

**Purpose**: Parse YAML catalog and create structured Python objects

**Original File**: `adapters/repositories/yaml_issue_catalog_repository.py`

**What it does**:
- Parses `issues.yaml` file
- Creates `IssueGroup` objects (contact_type + issues)
- Generates Python Enum of all issue IDs
- Computes catalog version and hash
- Creates issue-to-contact-type mapping

**How to integrate**:

```python
# backend/app/core/hrc/catalog_repository.py
from pathlib import Path
from typing import List, Dict
from enum import Enum
import yaml
import hashlib
from pydantic import BaseModel

# Copy these domain models from HRC
class Issue(BaseModel):
    id: str
    description: str
    examples: List[str] = []
    reasons: List[str] = []
    keywords: List[str] = []
    notes: List[str] = []

class IssueGroup(BaseModel):
    contact_type: str
    issues: List[Issue]
    instructions: List[str] = []
    thinking: List[str] = []

class YamlIssueCatalogRepository:
    def __init__(self, yaml_content: str):
        """Initialize with YAML content (string, not file path)"""
        self.yaml_content = yaml_content
        self._groups = None
        self._issue_enum = None
    
    def groups(self) -> List[IssueGroup]:
        """Parse YAML and return list of IssueGroup objects"""
        if self._groups is None:
            raw_data = yaml.safe_load(self.yaml_content)
            self._groups = [IssueGroup(**group) for group in raw_data]
        return self._groups
    
    def issue_enum(self) -> type[Enum]:
        """Generate Python Enum of all issue IDs"""
        if self._issue_enum is None:
            all_issues = {}
            for group in self.groups():
                for issue in group.issues:
                    all_issues[issue.id.upper()] = issue.id
            self._issue_enum = Enum("CustomerIssue", all_issues)
        return self._issue_enum
    
    def issue_to_contact_map(self) -> Dict[str, str]:
        """Map issue ID to contact_type"""
        mapping = {}
        for group in self.groups():
            for issue in group.issues:
                mapping[issue.id] = group.contact_type
        return mapping
    
    def catalog_version(self) -> str:
        """Get catalog version (first 8 chars of hash)"""
        return self.catalog_hash()[:8]
    
    def catalog_hash(self) -> str:
        """Compute SHA256 hash of catalog content"""
        return hashlib.sha256(self.yaml_content.encode()).hexdigest()
```

**Usage Example**:
```python
# Load catalog from database
catalog_yaml = session.query(CatalogVersion).get(catalog_id).yaml_content

# Parse catalog
catalog_repo = YamlIssueCatalogRepository(catalog_yaml)
groups = catalog_repo.groups()
issue_enum = catalog_repo.issue_enum()
issue_map = catalog_repo.issue_to_contact_map()

print(f"Catalog version: {catalog_repo.catalog_version()}")
print(f"Found {len(groups)} contact types")
print(f"Found {len(list(issue_enum))} issues")
```

---

### 2. YamlPromptRepository

**Purpose**: Build LLM system prompt from catalog

**Original File**: `adapters/repositories/yaml_prompt_repository.py`

**What it does**:
- Takes parsed catalog (IssueGroup objects)
- Converts to JSON structure for LLM
- Builds system prompt with instructions
- Computes prompt hash for reproducibility

**How to integrate**:

```python
# backend/app/core/hrc/prompt_repository.py
import hashlib
import json
from typing import List
from .catalog_repository import IssueGroup

class Prompt(str):
    """Simple wrapper for prompt string"""
    pass

class YamlPromptRepository:
    def __init__(self, catalog_repo):
        """Initialize with catalog repository"""
        self.catalog_repo = catalog_repo
    
    def load(self) -> Prompt:
        """Build system prompt from catalog"""
        blocks = []
        
        for group in self.catalog_repo.groups():
            block = self._build_group_block(group)
            blocks.append(block)
        
        all_blocks = "\n\n".join(blocks)
        
        system_prompt = f"""
<System>
You are a strict claim classifier. The claim can have multiple issues.

**Global Instructions:**
- Return ALL issues that apply to this conversation
- Use exact issue IDs from the list below
- If no issues match, return an empty list
- Base your classification ONLY on keywords, phrases, or explicit mentions in the text
- Never infer or guess issues not explicitly mentioned

Choose the issues that closely match this claim from this list:

{all_blocks}
</System>
        """
        
        # Clean whitespace
        lines = [" ".join(line.split()) for line in system_prompt.split("\n")]
        cleaned = "\n".join(lines)
        
        return Prompt(cleaned)
    
    def _build_group_block(self, group: IssueGroup) -> str:
        """Convert IssueGroup to JSON block"""
        group_dict = {}
        
        # Add optional group-level fields
        if group.instructions:
            group_dict["instructions"] = group.instructions
        if group.thinking:
            group_dict["thinking"] = group.thinking
        
        # Add issues as nested dictionary
        issues_dict = {}
        for issue in group.issues:
            issue_data = {
                "description": issue.description,
                "examples": issue.examples,
                "reasons": issue.reasons
            }
            if issue.keywords:
                issue_data["keywords"] = issue.keywords
            if issue.notes:
                issue_data["notes"] = issue.notes
            
            issues_dict[issue.id] = issue_data
        
        group_dict["issues"] = issues_dict
        
        return json.dumps({group.contact_type: group_dict}, indent=2)
    
    def compute_hash(self, prompt: Prompt) -> str:
        """Compute SHA256 hash of prompt"""
        return hashlib.sha256(str(prompt).encode()).hexdigest()
```

**Usage Example**:
```python
catalog_repo = YamlIssueCatalogRepository(yaml_content)
prompt_repo = YamlPromptRepository(catalog_repo)

# Build prompt
prompt = prompt_repo.load()
prompt_hash = prompt_repo.compute_hash(prompt)

print(f"Prompt length: {len(prompt)} chars")
print(f"Prompt hash: {prompt_hash[:16]}...")
```

---

### 3. build_llm_output_schema

**Purpose**: Generate Pydantic model for LLM structured output

**Original File**: `domain/domain_services/llm_schema_builder.py`

**What it does**:
- Takes issue enum from catalog
- Creates dynamic Pydantic BaseModel
- Defines output structure for OpenAI structured output API

**How to integrate**:

```python
# backend/app/core/hrc/schema_builder.py
from pydantic import BaseModel, Field
from typing import List

def build_llm_output_schema(catalog_repo) -> type[BaseModel]:
    """
    Create a Pydantic model based on the issue catalogue.
    This schema enforces structured output from OpenAI.
    """
    
    IssueEnum = catalog_repo.issue_enum()
    
    # Dynamic BaseModel
    class LLMOutputSchema(BaseModel):
        AI_CUSTOMER_ISSUE: List[IssueEnum] = Field(  # type: ignore
            default_factory=list,
            description="List every issue that applies to this conversation."
        )
    
    return LLMOutputSchema
```

**Usage Example**:
```python
catalog_repo = YamlIssueCatalogRepository(yaml_content)
schema = build_llm_output_schema(catalog_repo)

# Use with OpenAI
from openai import OpenAI
client = OpenAI()

completion = client.beta.chat.completions.parse(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": str(prompt)},
        {"role": "user", "content": conversation}
    ],
    response_format=schema
)

issues = completion.choices[0].message.parsed.AI_CUSTOMER_ISSUE
print(f"Classified issues: {issues}")
```

---

### 4. OpenAIPredictionClient

**Purpose**: Batch predictions with concurrent API calls

**Original File**: `adapters/openai_prediction_client.py`

**What it does**:
- Takes list of conversation prompts
- Makes concurrent OpenAI API calls
- Returns DataFrame with predictions, costs, errors
- Includes error rate checking

**How to integrate**:

```python
# backend/app/core/hrc/prediction_client.py
import pandas as pd
from pydantic import BaseModel
from typing import List
from openai import OpenAI
from concurrent.futures import ThreadPoolExecutor, as_completed
import logging

logger = logging.getLogger(__name__)

class Prompt(str):
    pass

class OpenAIPredictionClient:
    def __init__(
        self, 
        model_id: str,
        max_concurrent: int = 50,
        timeout: float = 90.0
    ):
        self.model_id = model_id
        self.max_concurrent = max_concurrent
        self.timeout = timeout
        self.client = OpenAI()
    
    def predict_batch(
        self,
        messages: List[Prompt],
        pydantic_model: type[BaseModel],
        system_prompt: Prompt
    ) -> pd.DataFrame:
        """
        Get predictions for batch of conversations.
        Returns DataFrame with columns:
        - AI_CUSTOMER_ISSUE: list of predicted issues
        - prompt_cost_usd: cost of input tokens
        - completion_cost_usd: cost of output tokens
        - total_cost_usd: total cost
        - error: bool, True if prediction failed
        """
        
        results = []
        
        with ThreadPoolExecutor(max_workers=self.max_concurrent) as executor:
            future_to_idx = {
                executor.submit(
                    self._predict_single,
                    message,
                    pydantic_model,
                    system_prompt
                ): idx
                for idx, message in enumerate(messages)
            }
            
            for future in as_completed(future_to_idx):
                idx = future_to_idx[future]
                try:
                    result = future.result(timeout=self.timeout)
                    results.append((idx, result))
                except Exception as e:
                    logger.error(f"Prediction failed for message {idx}: {e}")
                    results.append((idx, {
                        "AI_CUSTOMER_ISSUE": [],
                        "error": True,
                        "prompt_cost_usd": 0.0,
                        "completion_cost_usd": 0.0,
                        "total_cost_usd": 0.0
                    }))
        
        # Sort by original order
        results.sort(key=lambda x: x[0])
        df = pd.DataFrame([r[1] for r in results])
        
        # Check error rate
        error_rate = df["error"].sum() / len(df) if "error" in df.columns else 0
        if error_rate > 0.05:  # 5% threshold
            logger.warning(f"High error rate: {error_rate:.2%}")
        
        return df
    
    def _predict_single(
        self,
        message: Prompt,
        pydantic_model: type[BaseModel],
        system_prompt: Prompt
    ) -> dict:
        """Single prediction with structured output"""
        
        try:
            completion = self.client.beta.chat.completions.parse(
                model=self.model_id,
                messages=[
                    {"role": "system", "content": str(system_prompt)},
                    {"role": "user", "content": str(message)}
                ],
                response_format=pydantic_model
            )
            
            parsed = completion.choices[0].message.parsed
            usage = completion.usage
            
            # Calculate costs (example rates, adjust as needed)
            prompt_cost = (usage.prompt_tokens / 1_000_000) * 2.50  # $2.50 per 1M input tokens
            completion_cost = (usage.completion_tokens / 1_000_000) * 10.00  # $10 per 1M output tokens
            
            return {
                "AI_CUSTOMER_ISSUE": [issue.value for issue in parsed.AI_CUSTOMER_ISSUE],
                "error": False,
                "prompt_cost_usd": prompt_cost,
                "completion_cost_usd": completion_cost,
                "total_cost_usd": prompt_cost + completion_cost
            }
        
        except Exception as e:
            logger.error(f"OpenAI API error: {e}")
            return {
                "AI_CUSTOMER_ISSUE": [],
                "error": True,
                "prompt_cost_usd": 0.0,
                "completion_cost_usd": 0.0,
                "total_cost_usd": 0.0
            }
```

**Usage Example**:
```python
# Prepare messages
messages = [Prompt(conv["content"]) for conv in conversations]

# Create client
client = OpenAIPredictionClient(
    model_id="gpt-4o",
    max_concurrent=50,
    timeout=90.0
)

# Get predictions
predictions_df = client.predict_batch(
    messages=messages,
    pydantic_model=schema,
    system_prompt=prompt
)

print(f"Processed {len(predictions_df)} conversations")
print(f"Total cost: ${predictions_df['total_cost_usd'].sum():.2f}")
print(f"Error rate: {predictions_df['error'].mean():.2%}")
```

---

### 5. ConversationBatchService

**Purpose**: Clean and format conversations for LLM

**Original File**: `domain/domain_services/conversation_preprocessing_service.py`

**What it does**:
- Removes auto-generated footer content
- Wraps in `<Conversation>` tags
- Preserves DataFrame order

**How to integrate**:

```python
# backend/app/core/hrc/preprocessing.py
import re
import pandas as pd
from typing import List

class Prompt(str):
    pass

class ConversationBatchService:
    def __init__(self, conversations_df: pd.DataFrame):
        """
        Initialize with DataFrame containing CONVERSATION_CONTENT column
        """
        self.conversations_df = conversations_df.copy()
    
    def prepare_for_llm_processing(self) -> List[Prompt]:
        """
        Clean and format conversations.
        Returns list of Prompt objects in same order as DataFrame.
        """
        # Apply cleaning
        self.conversations_df["CONVERSATION_CONTENT"] = \
            self.conversations_df["CONVERSATION_CONTENT"].apply(self._remove_auto_footer)
        
        # Wrap in tags
        prompts = [
            self._wrap_in_tags(content)
            for content in self.conversations_df["CONVERSATION_CONTENT"]
        ]
        
        return prompts
    
    @staticmethod
    def _remove_auto_footer(conversation: str) -> str:
        """Remove auto-generated footer content"""
        # Remove from dashed line to next "New message" marker
        text = re.sub(r"-{5,}.*?(?=\[\s*New message)", "", conversation, flags=re.DOTALL)
        # Remove dashed line to end if no marker
        text = re.sub(r"-{5,}.*$", "", text, flags=re.DOTALL)
        return text
    
    @staticmethod
    def _wrap_in_tags(content: str) -> Prompt:
        """Wrap conversation in XML tags"""
        return Prompt(f"<Conversation>\n{content}\n</Conversation>")
```

**Usage Example**:
```python
# Load ground truth CSV
df = pd.read_csv("ground_truth.csv")

# Preprocess
service = ConversationBatchService(df)
messages = service.prepare_for_llm_processing()

print(f"Prepared {len(messages)} messages")
print(f"Sample: {messages[0][:200]}...")
```

---

## Full Integration Example

### Complete Evaluation Pipeline

```python
# backend/app/services/evaluation_engine.py
import pandas as pd
from typing import List, Dict
from sklearn.preprocessing import MultiLabelBinarizer
from sklearn.metrics import accuracy_score, hamming_loss, jaccard_score, classification_report

from app.core.hrc.catalog_repository import YamlIssueCatalogRepository
from app.core.hrc.prompt_repository import YamlPromptRepository
from app.core.hrc.schema_builder import build_llm_output_schema
from app.core.hrc.prediction_client import OpenAIPredictionClient
from app.core.hrc.preprocessing import ConversationBatchService

class EvaluationEngine:
    def run_evaluation(
        self,
        ground_truth_df: pd.DataFrame,
        catalog_yaml: str,
        model_id: str
    ) -> Dict:
        """
        Run full evaluation pipeline using HRC components.
        
        Args:
            ground_truth_df: DataFrame with CONVERSATION_CONTENT and Mapped_issue columns
            catalog_yaml: YAML catalog content as string
            model_id: OpenAI model ID (e.g., "gpt-4o")
        
        Returns:
            Dictionary with predictions, metrics, costs
        """
        
        # Step 1: Parse catalog
        catalog_repo = YamlIssueCatalogRepository(catalog_yaml)
        print(f"✅ Parsed catalog: {len(list(catalog_repo.issue_enum()))} issues")
        
        # Step 2: Build prompt
        prompt_repo = YamlPromptRepository(catalog_repo)
        prompt = prompt_repo.load()
        print(f"✅ Built prompt: {len(prompt)} characters")
        
        # Step 3: Generate schema
        schema = build_llm_output_schema(catalog_repo)
        print(f"✅ Generated schema: {schema.__name__}")
        
        # Step 4: Preprocess conversations
        service = ConversationBatchService(ground_truth_df)
        messages = service.prepare_for_llm_processing()
        print(f"✅ Preprocessed {len(messages)} conversations")
        
        # Step 5: Get predictions
        client = OpenAIPredictionClient(model_id=model_id, max_concurrent=50)
        predictions_df = client.predict_batch(messages, schema, prompt)
        print(f"✅ Got predictions: {len(predictions_df)} rows")
        
        # Step 6: Calculate metrics
        ground_truth = ground_truth_df["Mapped_issue"].apply(
            lambda x: sorted(x.split(",")) if isinstance(x, str) else []
        ).tolist()
        
        predictions = predictions_df["AI_CUSTOMER_ISSUE"].tolist()
        
        metrics = self._calculate_metrics(ground_truth, predictions)
        print(f"✅ Calculated metrics: Exact Match = {metrics['overall']['exact_match']:.3f}")
        
        # Step 7: Combine results
        result = {
            "predictions": predictions_df,
            "metrics": metrics,
            "total_cost": predictions_df["total_cost_usd"].sum(),
            "error_rate": predictions_df["error"].mean() if "error" in predictions_df.columns else 0,
            "catalog_version": catalog_repo.catalog_version(),
            "prompt_hash": prompt_repo.compute_hash(prompt)
        }
        
        return result
    
    def _calculate_metrics(
        self,
        ground_truth: List[List[str]],
        predictions: List[List[str]]
    ) -> Dict:
        """Calculate multi-label metrics"""
        
        mlb = MultiLabelBinarizer()
        y_true = mlb.fit_transform(ground_truth)
        y_pred = mlb.transform(predictions)
        
        # Overall metrics
        overall = {
            "exact_match": float(accuracy_score(y_true, y_pred)),
            "hamming_loss": float(hamming_loss(y_true, y_pred)),
            "jaccard_score": float(jaccard_score(y_true, y_pred, average='samples', zero_division=0))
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
                "precision": report[label]["precision"],
                "recall": report[label]["recall"],
                "f1_score": report[label]["f1-score"],
                "support": int(report[label]["support"])
            })
        
        return {
            "overall": overall,
            "per_label": per_label
        }
```

---

## File Organization

```
backend/app/core/hrc/
├── __init__.py
├── catalog_repository.py       # YamlIssueCatalogRepository
├── prompt_repository.py        # YamlPromptRepository
├── schema_builder.py           # build_llm_output_schema
├── prediction_client.py        # OpenAIPredictionClient
└── preprocessing.py            # ConversationBatchService
```

---

## Testing Integration

```python
# tests/test_hrc_integration.py
import pytest
from app.core.hrc.catalog_repository import YamlIssueCatalogRepository

def test_catalog_parsing():
    """Test catalog parsing with real production YAML"""
    with open("/Users/roshan.velpula/care-ml-dags/care_ml/itc_help_request_classification/domain/resources/issues.yaml") as f:
        yaml_content = f.read()
    
    repo = YamlIssueCatalogRepository(yaml_content)
    groups = repo.groups()
    issue_enum = repo.issue_enum()
    
    assert len(groups) > 0
    assert len(list(issue_enum)) > 0
    assert repo.catalog_version()

def test_prompt_building():
    """Test prompt generation"""
    # Test with minimal catalog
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
    assert len(prompt) > 0
```

---

## Troubleshooting

### Issue: Import errors

**Problem**: `ModuleNotFoundError: No module named 'care_ml'`

**Solution**: Copy HRC files into your project, don't import from original location.

### Issue: YAML parsing fails

**Problem**: `yaml.scanner.ScannerError`

**Solution**: Validate YAML syntax before parsing. Use `yaml.safe_load()` to test.

### Issue: OpenAI rate limits

**Problem**: `RateLimitError: Rate limit reached`

**Solution**: Reduce `max_concurrent` parameter. Start with 10-20 for testing.

### Issue: Missing OPENAI_API_KEY

**Problem**: `openai.OpenAIError: No API key provided`

**Solution**: Set environment variable:
```bash
export OPENAI_API_KEY="your-key-here"
```

---

## Integration Checklist

Before implementing:
- [ ] Read and understand each HRC component's purpose
- [ ] Verify HRC codebase is accessible at specified path
- [ ] Copy domain models (Issue, IssueGroup, Prompt, etc.)
- [ ] Test catalog parsing with production YAML
- [ ] Test prompt building with sample catalog
- [ ] Test schema generation with sample catalog
- [ ] Verify OpenAI API key is available
- [ ] Test prediction client with single conversation
- [ ] Test full pipeline end-to-end

**Next**: Read `API_SPEC.md` to understand the REST API design! 🚀

