# context7-fetcher

CLI tool to search [context7.com](https://context7.com) and download `llms.txt` docs.

## Install

Requires Python >=3.13. `pyproject.toml` still has `uv-cli-template` metadata and only lists `typer`, so install the runtime deps directly for now:

```bash
uv venv
uv pip install typer rich requests pydantic
```

## Usage

```bash
PYTHONPATH=src python -m context7_fetch search nextjs
```

Prints a table sorted by stars, then prompts for a row index to save `<title>.txt` (up to `100_000` tokens) or `exit`.

`trending` is currently a stub.

### Python client

```python
from context7_fetch.context7.client import Client

client = Client()
results = client.search("fastapi")
docs = client.fetch_docs("https://context7.com/websites/nextjs")
```

## License

MIT ([LICENSE](LICENSE))