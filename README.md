# context7-fetcher

A Python CLI tool and client wrapper for searching projects on [context7.com](https://context7.com) and downloading their `llms.txt` documentation locally.

## Features

- **Search projects** via the public Context7 API (`/api/search`, no authentication required).
- **Rich results table** sorted by star count, showing trust score, title, source type (`repo` / `website`), stars, token count, snippet count, source URL, and `llms.txt` URL.
- **Interactive doc download** that fetches `https://context7.com<project>/llms.txt?tokens=100000` and saves it as `<title>.txt`.
- **Typed API models** built with Pydantic v2 (`SourceType`, `RunState`, `Settings`, `Version`, `ProjectRecord`, `SearchResults`).

## Project Structure

```text
src/
└── context7_fetch/
    ├── __init__.py
    ├── __main__.py          # Allows `python -m context7_fetch`
    ├── main.py              # Typer CLI (`search`, `trending`)
    └── context7/
        ├── __init__.py
        ├── client.py        # Context7 HTTP client (`search`, `fetch_docs`)
        └── models.py        # Pydantic response models
```

## Requirements

- Python `>=3.13` (per [pyproject.toml](pyproject.toml))
- Runtime packages imported by the code: `typer`, `rich`, `requests`, `pydantic`

> **Note:** `pyproject.toml` still carries template metadata (`name = "uv-cli-template"`, script entry point `package.main:app`) and only declares `typer>=0.16.1`. Until it is updated, install the remaining dependencies manually when running the CLI.

## Setup

Using `uv`:

```bash
uv venv
uv pip install typer rich requests pydantic
```

Or to install the configured dev tools as well (`pytest`, `ruff`, `pyrefly`, `pre-commit`):

```bash
uv sync --group dev
uv pip install rich requests pydantic
```

## Usage

Run the CLI as a module (with `src` on `PYTHONPATH`):

```bash
PYTHONPATH=src python -m context7_fetch --help
```

### Search and Download Docs

```bash
PYTHONPATH=src python -m context7_fetch search nextjs
```

This displays matching projects in a table sorted by stars (highest first), then prompts:

```text
Do you want to download the docs? (number/exit)
```

- Enter a row index (`#`) to fetch its `llms.txt` (up to `100_000` tokens by default) and save it to `<title>.txt` in the current directory.
- Enter `exit` to quit without downloading.

### Trending (Not Yet Implemented)

```bash
PYTHONPATH=src python -m context7_fetch trending
```

Currently a placeholder command (`TODO: fetch trending projects`).

### Python Client

You can also use `Client` directly:

```python
from context7_fetch.context7.client import Client

client = Client()
results = client.search("fastapi")

for record in results.results:
    print(record.settings.title, record.settings.project)

docs = client.fetch_docs("https://context7.com/websites/nextjs", limit=100_000)
```

## Known TODOs

- Implement the `trending` command (`src/context7_fetch/main.py`).
- Add batch doc downloads (`src/context7_fetch/main.py`).
- Update `pyproject.toml` package name, script entry point (`context7_fetch.main:app`), and missing runtime dependencies (`rich`, `requests`, `pydantic`).
- Replace placeholder tests and documentation (`tests/`, `docs/index.md`).

## License

MIT License. See [LICENSE](LICENSE).