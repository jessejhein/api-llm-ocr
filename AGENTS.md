# AGENTS.md - Guidelines for AI Coding Agents

## Project Overview

api-llm-ocr is a Python FastAPI service that converts PDFs to Markdown using OpenAI Vision APIs. It uses PyMuPDF for PDF processing and supports parallel processing with configurable batching.

## Build/Lint/Test Commands

### Setup
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install -e ".[dev]"  # Install dev dependencies
```

### Running the Server
```bash
uvicorn swift_ocr.app:app --reload
python -m swift_ocr --host 0.0.0.0 --port 8000 --workers 4
```

### Linting & Formatting
```bash
ruff check .              # Run linter
ruff check --fix .        # Auto-fix linting issues
ruff format .             # Format code
ruff format --check .     # Check formatting without changes
```

### Type Checking
```bash
mypy swift_ocr/           # Run type checker
```

### Testing
```bash
pytest                    # Run all tests
pytest tests/test_ocr.py  # Run a single test file
pytest tests/test_ocr.py::test_function_name  # Run a single test
pytest -v                 # Verbose output
pytest --cov=swift_ocr    # Run with coverage
pytest -k "pattern"       # Run tests matching pattern
```

### Pre-commit (Optional)
```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

## Code Style Guidelines

### Imports

Imports are organized by ruff/isort with the following order:
1. Standard library
2. Third-party packages
3. Local imports from `swift_ocr`

```python
# Standard library
import asyncio
from typing import List, Optional

# Third-party
from fastapi import APIRouter, Depends
from pydantic import BaseModel, Field

# Local
from swift_ocr.config import Settings
from swift_ocr.core.exceptions import OCRProcessingError
from swift_ocr.core.logging import get_logger
```

### Formatting

- Line length: 100 characters (enforced by ruff)
- Indentation: 4 spaces
- Use double quotes for strings
- Trailing commas in multi-line structures

### Type Hints

All functions must have complete type hints. The project uses strict mypy:

```python
def process_pages(
    self,
    pages: List[PageImage],
    *,
    batch_size: Optional[int] = None,
) -> str:
    ...

async def _get_pdf_bytes(
    pdf_service: PDFServiceDep,
    file: Optional[UploadFile],
    url: Optional[str],
) -> bytes:
    ...
```

### Naming Conventions

- **Modules**: snake_case (e.g., `pdf_service.py`)
- **Classes**: PascalCase (e.g., `OCRService`, `PDFService`)
- **Functions/Methods**: snake_case (e.g., `process_pages`, `convert_to_images`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `SYSTEM_PROMPT`, `USER_PROMPT`)
- **Private methods**: Prefix with underscore (e.g., `_process_batch`)
- **Type aliases**: Suffix with `Dep` for dependencies (e.g., `SettingsDep`, `OCRServiceDep`)

### Pydantic Models

Use Pydantic v2 syntax with `model_config` and `Field`:

```python
class OCRResponse(BaseModel):
    model_config = ConfigDict(
        json_schema_extra={"example": {"text": "...", "status": "success"}}
    )
    
    text: str = Field(..., description="Extracted text in Markdown format")
    status: OCRStatus = Field(default=OCRStatus.SUCCESS)
    pages_processed: Optional[int] = Field(default=None, ge=0)
```

### Error Handling

Use custom exceptions from `swift_ocr.core.exceptions`. Never raise generic exceptions:

```python
from swift_ocr.core.exceptions import (
    OCRProcessingError,
    PDFDownloadError,
    ValidationError,
)

# Raise with context
raise OCRProcessingError(
    "Failed to process batch",
    batch_info=f"pages {start}-{end}",
    context={"error": str(e)},
)

raise ValidationError(
    "Invalid PDF file",
    field="file",
)
```

Exception handlers are registered in `swift_ocr/api/exceptions.py`.

### Logging

Use the structured logger from `swift_ocr.core.logging`:

```python
from swift_ocr.core.logging import get_logger

logger = get_logger(__name__)

logger.info(f"Processing {len(pages)} pages")
logger.debug(f"Extracted {len(text):,} characters")
logger.error(f"Error: {e}", extra={"context": {...}})
logger.exception(f"Unexpected error: {e}")  # Includes stack trace
```

### Dependency Injection

Use FastAPI's `Depends` with type aliases for cleaner signatures:

```python
from swift_ocr.api.deps import SettingsDep, OCRServiceDep, PDFServiceDep

@router.post("/ocr")
async def ocr_endpoint(
    settings: SettingsDep,
    pdf_service: PDFServiceDep,
    ocr_service: OCRServiceDep,
) -> OCRResponse:
    ...
```

### Docstrings

Use triple-quoted docstrings with Args, Returns, and Raises sections:

```python
def process_pages(
    self,
    pages: List[PageImage],
    *,
    batch_size: Optional[int] = None,
) -> str:
    """
    Process multiple pages and extract text.
    
    Args:
        pages: List of page images to process
        batch_size: Number of pages per OCR request (default from settings)
        
    Returns:
        Extracted text in Markdown format
        
    Raises:
        OCRProcessingError: If text extraction fails
    """
```

### Service Classes

Services are classes initialized with settings:

```python
class OCRService:
    def __init__(self, settings: Settings) -> None:
        self.settings = settings
        self._client: Optional[AsyncAzureOpenAI] = None
    
    @property
    def client(self) -> AsyncAzureOpenAI:
        """Get or create client (lazy initialization)."""
        if self._client is None:
            self._client = AsyncAzureOpenAI(...)
        return self._client
```

### Async Patterns

Use `asyncio.Semaphore` for concurrency limits, `asyncio.gather` for parallel execution:

```python
semaphore = asyncio.Semaphore(max_concurrent)
results = await asyncio.gather(*tasks, return_exceptions=True)
```

### Configuration

All configuration via `pydantic-settings` in `swift_ocr/config/settings.py`. Access settings through dependency injection, never import directly in services.

## Project Structure

```
swift_ocr/
  __main__.py       # CLI entry point
  app.py            # FastAPI app factory
  config/settings.py   # Pydantic settings
  core/
    exceptions.py   # Custom exception hierarchy
    logging.py      # Structured logging
    retry.py        # Exponential backoff utilities
  schemas/ocr.py    # Pydantic request/response models
  services/
    ocr.py          # Vision API OCR service
    pdf.py          # PDF conversion service
  api/
    deps.py         # Dependency injection
    exceptions.py   # FastAPI exception handlers
    router.py       # Route aggregation
    routes/
      health.py     # Health check endpoints
      ocr.py        # OCR endpoints
```

## Key Dependencies

- FastAPI 0.109+ with lifespan context managers
- Pydantic v2 (use `model_config`, `Field`, `field_validator`)
- OpenAI SDK 1.12+ (AsyncAzureOpenAI client)
- PyMuPDF (imported as `fitz`) for PDF processing
- pytest with pytest-asyncio for testing
