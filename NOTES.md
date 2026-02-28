# api-llm-ocr — Architecture & Operations Notes

## What It Does

Converts PDF documents to Markdown text using a vision-capable LLM. Accepts PDFs via file upload or URL, renders each page to a PNG image, sends the images to a vision model, and returns the extracted text as Markdown.

## Architecture Overview

```
PDF input (upload or URL)
    │
    ▼
PDFService.download_pdf() or read uploaded file
    │
    ▼
PDFService.convert_to_images()          ← PyMuPDF (fitz), multiprocessing
    │  Saves PDF to temp file
    │  Renders each page to PNG (parallel via ProcessPoolExecutor)
    │  Zoom factor configurable (default 2x)
    ▼
PDFService.encode_pages_to_base64()     ← Produces data:image/png;base64,... URLs
    │
    ▼
OCRService.process_pages()              ← Batches pages, runs concurrently with semaphore
    │
    ├─► OCRService._process_batch()     ← Retry logic with exponential backoff
    │       │
    │       ▼
    │   OCRService._call_openai_api()   ← THE SINGLE LLM CALL
    │       │  Builds message payload (system + user + images)
    │       │  Calls chat.completions.create()
    │       │  Extracts text from response
    │       ▼
    │   Returns markdown text per batch
    │
    ▼
Concatenate batch results ("\n\n" separator)
    │
    ▼
OCRResponse (text, status, pages_processed, processing_time_ms)
```

## Model Usage

**One model, one call site.** The entire pipeline uses a single LLM call:

- **File:** `swift_ocr/services/ocr.py:170-171`
- **Call:** `client.chat.completions.create(model=..., messages=...)`
- **Requirement:** Must support **vision** (image input via `image_url` content type in chat messages)
- **Currently configured as:** Azure OpenAI deployment (`AsyncAzureOpenAI` with `openai_deployment_id`)
- **Original model:** `gpt-4-vision` (Azure deployment name)

The model receives:
1. A system prompt (OCR instructions, markdown formatting rules)
2. A user prompt (completeness/formatting instructions)
3. Page images as base64-encoded PNG data URLs

## Client Configuration (Generic OpenAI-Compatible)

**Client class:** `AsyncOpenAI` (from `openai` package — works with any OpenAI-compatible provider)

**Initialization:** `swift_ocr/services/ocr.py:58-67` (lazy, created on first use)
```python
AsyncOpenAI(
    base_url=settings.openai_base_url,
    api_key=settings.openai_api_key,
)
```

**Settings fields** (`swift_ocr/config/settings.py`):
- `openai_api_key` — required, no default
- `openai_base_url` — required, no default, validated to start with http(s)://, trailing slash stripped
- `openai_model` — required, no default (used as `model` param in chat.completions.create)

**Supported providers** (any OpenAI-compatible API):
- Chutes: `https://llm.chutes.ai/v1`
- OpenAI: `https://api.openai.com/v1`
- Together: `https://api.together.xyz/v1`
- Ollama: `http://localhost:11434/v1`

## How It's Invoked

### As a Python module
```bash
python -m swift_ocr
python -m swift_ocr --host 0.0.0.0 --port 8080 --reload --workers 4
```
Entry point: `swift_ocr/__main__.py` → runs uvicorn

### Via uvicorn directly
```bash
uvicorn swift_ocr.app:app --reload
uvicorn main:app --reload          # backward compat (main.py re-exports app)
```

### App factory
`swift_ocr/app.py:create_app()` → returns configured FastAPI instance
- Module-level `app = create_app()` for uvicorn discovery
- Lifespan context manager handles startup logging/shutdown

### CLI arguments (`__main__.py`)
- `--host` (default `0.0.0.0`)
- `--port` (default `8000`)
- `--reload` (flag, for dev)
- `--workers` (default 1, ignored when `--reload`)
- `--version` (prints version and exits)

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/ocr` | Main OCR endpoint — accepts `file` (upload) or `url` (form field) |
| GET | `/health` | Health check — reports config status |
| GET | `/` | Root — same as /health |
| GET | `/docs` | Swagger UI |
| GET | `/redoc` | ReDoc |

### OCR endpoint details
- Accepts `multipart/form-data`
- Fields: `file` (UploadFile, optional) or `url` (str, optional) — exactly one required
- Validates PDF magic bytes (`%PDF`)
- Returns: `{ text, status, pages_processed, processing_time_ms }`

## Dependency Injection

`swift_ocr/api/deps.py` provides:
- `SettingsDep` — `Annotated[Settings, Depends(get_settings)]`
- `PDFServiceDep` — `Annotated[PDFService, Depends(get_pdf_service)]` (lru_cached)
- `OCRServiceDep` — `Annotated[OCRService, Depends(get_ocr_service)]` (lru_cached)

Settings use `@lru_cache` singleton pattern. Call `get_settings.cache_clear()` to reload.

## Key Configuration Parameters

### Required
| Env Var | Settings Field | Description |
|---------|---------------|-------------|
| `OPENAI_API_KEY` | `openai_api_key` | API key for your LLM provider |
| `OPENAI_BASE_URL` | `openai_base_url` | Provider API base URL (e.g. `https://llm.chutes.ai/v1`) |
| `OPENAI_MODEL` | `openai_model` | Vision model name (must support image input) |

### Optional (with defaults)
| Env Var | Settings Field | Default | Range | Description |
|---------|---------------|---------|-------|-------------|
| `BATCH_SIZE` | `batch_size` | 1 | 1-10 | Pages per OCR request |
| `MAX_CONCURRENT_OCR_REQUESTS` | `max_concurrent_ocr_requests` | 5 | 1-50 | Parallel API calls |
| `MAX_CONCURRENT_PDF_CONVERSION` | `max_concurrent_pdf_conversion` | 4 | 1-16 | Parallel PDF rendering |
| `OCR_TEMPERATURE` | `ocr_temperature` | 0.1 | 0.0-2.0 | Model temperature |
| `OCR_MAX_TOKENS` | `ocr_max_tokens` | 4000 | 100-128000 | Max response tokens |
| `OCR_TOP_P` | `ocr_top_p` | 0.95 | 0.0-1.0 | Nucleus sampling |
| `MAX_RETRIES` | `max_retries` | 10 | 1-50 | Retry attempts |
| `RETRY_BASE_DELAY` | `retry_base_delay` | 1.0 | ≥0.1 | Initial retry delay (seconds) |
| `RETRY_MAX_DELAY` | `retry_max_delay` | 120.0 | ≥1.0 | Max retry delay (seconds) |
| `PDF_ZOOM_FACTOR` | `pdf_zoom_factor` | 2 | 1-4 | PDF rendering quality |
| `PDF_DOWNLOAD_TIMEOUT` | `pdf_download_timeout` | 30 | 5-300 | Download timeout (seconds) |
| `HOST` | `host` | `0.0.0.0` | — | Server bind address |
| `PORT` | `port` | 8000 | 1-65535 | Server port |
| `DEBUG` | `debug` | false | — | Debug mode |

## File Map

```
swift_ocr/
├── __init__.py              # Package, exports __version__
├── __main__.py              # CLI entry point (argparse + uvicorn.run)
├── app.py                   # FastAPI app factory, lifespan, CORS
├── config/
│   ├── __init__.py          # Re-exports Settings, get_settings
│   └── settings.py          # Pydantic BaseSettings, all config fields
├── core/
│   ├── exceptions.py        # Custom exception hierarchy
│   ├── logging.py           # Structured logging setup
│   └── retry.py             # Exponential backoff retry utility
├── schemas/
│   ├── __init__.py          # Re-exports schema classes
│   └── ocr.py               # Pydantic models: OCRRequest, OCRResponse, PageImage, etc.
├── services/
│   ├── ocr.py               # OCRService — LLM calls, batching, message building
│   └── pdf.py               # PDFService — download, convert, encode
└── api/
    ├── deps.py              # FastAPI dependency injection
    ├── exceptions.py        # Exception handlers
    ├── router.py            # Route aggregation
    └── routes/
        ├── health.py        # GET /health, GET /
        └── ocr.py           # POST /ocr

main.py                      # Backward compat entry point (re-exports app)
.env.example                 # Environment variable template
pyproject.toml               # Project metadata, dependencies
```

## Dependencies

- `fastapi` — web framework
- `uvicorn[standard]` — ASGI server
- `pydantic` + `pydantic-settings` — config and validation
- `python-dotenv` — .env file loading
- `openai` (≥1.12.0) — LLM client (provides both `AsyncOpenAI` and `AsyncAzureOpenAI`)
- `PyMuPDF` (fitz) — PDF rendering
- `requests` — PDF download
- `python-multipart` — file upload support

## Error Handling

Custom exception hierarchy in `swift_ocr/core/exceptions.py`:
- `ApiLlmOcrError` (base)
  - `ValidationError`
  - `PDFDownloadError`
  - `PDFConversionError`
  - `OCRProcessingError`
  - `RateLimitError`

Rate limit errors (429) trigger retry with exponential backoff. All others fail immediately.

## Prompts

Defined as module-level constants in `swift_ocr/services/ocr.py`:
- `SYSTEM_PROMPT` (lines 22-36) — OCR instructions, markdown formatting rules, image description format
- `USER_PROMPT` (line 38) — Completeness and formatting instructions

Message structure sent to LLM:
1. `system`: SYSTEM_PROMPT
2. `user`: USER_PROMPT
3. `user`: Page number label
4. `user`: Image(s) as `image_url` content blocks
