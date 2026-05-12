# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Youtu-Agent is a Python-based AI agent framework by Tencent Youtu Lab. It uses `uv` for dependency management and requires Python 3.12+.

### Key commands

| Task | Command |
|------|---------|
| Install deps | `uv sync --all-extras --all-packages --group dev` (or `make sync`) |
| Lint | `make lint` |
| Format check | `make format-check` |
| Format fix | `make format` |
| Run tests | `uv run pytest tests/` |
| CLI chat | `uv run python scripts/cli_chat.py --stream --config default` |
| Build docs | `make build-docs` |

### Environment variables

The `utu` package **requires** `UTU_LLM_API_KEY` to be set at module import time (enforced in `utu/utils/env.py`). Without it, even `import utu` and `pytest` collection will fail. A `.env` file in the repo root is loaded automatically via `python-dotenv`.

To run tests or CLI without a real LLM key, set a dummy value in `.env`:
```
UTU_LLM_API_KEY=dummy-key-for-dev
```

Most tests in `tests/utils/test_openai_utils.py`, `tests/tools/test_search_toolkit.py`, and `tests/agents/` are integration tests that require valid API keys (`UTU_LLM_API_KEY`, `SERPER_API_KEY`, `JINA_API_KEY`). Unit tests that don't call external APIs (e.g., `test_config.py::test_load_model_provider_config`, `test_file_utils.py::test_ext`, `test_basic_tools.py::test_run_bash`, `test_arxiv_toolkit.py`) will pass without real keys.

### Pre-commit hooks

The project uses `pre-commit` with `ruff` for linting and formatting. Install hooks with `pre-commit install`. The config is in `.pre-commit-config.yaml`.

### Known test caveats

- `tests/utils/test_agents_utils.py` fails at collection because it references a missing Hydra config `test` (pre-existing issue in the repo).
- `tests/eval/test_db_manager.py` fails at collection because it references missing Hydra config `eval/v00`.
- `tests/utils/test_file_utils.py::test_md5` references a hardcoded local Mac file path (`/Users/frankshi/Downloads/02.mp3`) and will always fail in cloud environments.
- `tests/utils/test_print_utils.py` tests require a TTY and will fail/hang in non-interactive environments.
- Several tool tests need additional env vars: `AUDIO_API_KEY`, `CODESNIP_SERVER_URL`, `REMOTE_SHELL_URL`, `UTU_TOOL_IMAGE_MODEL`, `GOOGLE_API_KEY`.
