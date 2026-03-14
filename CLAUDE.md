# CLAUDE.md

## Project Overview

Annual pipeline that compares LEED-certified NYC buildings against NYC energy performance grades (LL33) and Local Law 97 (LL97) emissions data. Fetches data from USGBC and NYC Open Data, matches buildings across datasets, computes metrics, and generates a markdown report with charts.

## Setup

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
```

## Running the Pipeline

```bash
# Full pipeline for a given year
python scripts/10_run_all.py --year 2026

# Skip re-downloading data
python scripts/10_run_all.py --year 2026 --skip-download

# Use manual mapping overrides
python scripts/10_run_all.py --year 2026 --use-manual-mapping
```

## Project Structure

- `src/leed_ll97_report/` — core library (io, normalize, matching, metrics, charts, report)
- `scripts/` — numbered pipeline steps (00–10), run in order
- `scripts/00_config.py` — central config: paths, URLs, matching thresholds
- `data/` — generated at runtime (raw, interim, cleaned, matched, outputs); gitignored except outputs structure
- `viewer/` — static HTML viewer with pre-built `data.csv` (273 matched buildings)
- `report_templates/` — markdown report template
- `docs/` — methodology, data dictionary, QA checklist
- `notebooks/` — Jupyter notebooks for manual review

## Key Technical Details

- Python >=3.11, managed via `pyproject.toml`
- Linter: `ruff` (line-length 100, target py311)
- Tests: `pytest`
- Matching uses `rapidfuzz` for fuzzy address/name matching and `usaddress` for address parsing
- NYC Open Data accessed via Socrata SODA API (CSV downloads)
- LEED data from USGBC's public Elasticsearch endpoint
- Environment variables in `.env` (see `.env.example`): API tokens are optional

## Coding Conventions

- Run `ruff check src/ scripts/` before committing
- Run `pytest` to verify changes
- Keep `scripts/00_config.py` as the single source of truth for paths, URLs, and thresholds
- All data paths are relative to the project root via `ROOT_DIR` in config
