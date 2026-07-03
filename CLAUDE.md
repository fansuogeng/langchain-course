# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Status

Early-stage scaffold. The repo is a fresh `uv` project for a LangChain course: `main.py` is a hello-world entry point and there is no application code, tests, or documented architecture yet. Expect to establish structure as the course progresses rather than to discover an existing one.

## Environment & Commands

Managed with [`uv`](https://docs.astral.sh/uv/). Requires Python 3.13 (pinned in `.python-version`).

```bash
uv sync              # install/update dependencies from uv.lock into .venv
uv run main.py       # run the entry point
uv add <package>     # add a dependency (updates pyproject.toml + uv.lock)
```

Formatting (both are dependencies, run via uv):

```bash
uv run black .       # format
uv run isort .       # sort imports
```

There is no test runner or linter configured yet, and no `README` content. Add these as the project grows.

## Key facts

- **LangChain 1.x** (`langchain>=1.3.11`) — a major version with API differences from the widely-documented 0.x line. Verify APIs against the installed version rather than assuming 0.x patterns.
- **OpenAI** is the model provider (`langchain-openai`). `python-dotenv` is present, so expect secrets (e.g. `OPENAI_API_KEY`) to be loaded from a `.env` file — none is committed; create one locally.
