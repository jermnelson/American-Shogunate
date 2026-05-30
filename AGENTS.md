## Project

*American Shogunate* is a graphic novel by Jeremy Nelson set in 2028, following a near-future U.S. political scenario. This repo holds the project scaffolding, assets, and supporting scripts.

## Setup & Commands

Requires Python 3.13. Uses `uv` for dependency management.

```bash
# Install dependencies
uv sync

# Run main script
uv run python main.py
```

## Structure

- `main.py` — entry point (currently minimal scaffolding)
- `static/` — image assets for the graphic novel
- `pyproject.toml` — project metadata and dependencies
