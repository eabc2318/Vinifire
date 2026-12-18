# Dependencies & Tooling — Vinyfire

## 1. Development & Quality Tools

| Category | Tool | Purpose |
| :--- | :--- | :--- |
| **Linter & Formatter** | `ruff` | Fast Python linting and code formatting (`ruff check`, `ruff format`) |
| **Testing** | `pytest` | Unit and integration test runner |
| **Coverage** | `pytest-cov` | Test coverage reporting |
| **Build** | `build` | Builds `.whl` and `.tar.gz` distribution packages (`python -m build`) |
| **Documentation** | `pdoc` + `Markdown` / `Mermaid` | Auto-generated API docs from Python docstrings (Javadoc equivalent) + `docs/` |

---

## 2. Runtime Dependencies

*To be finalized during implementation (e.g., CLI framework such as `typer` or `argparse`, HTTP client such as `httpx` or `requests`).*

---

## 3. Installation (For Contributors)

```bash
# Install dev dependencies
pip install -e ".[dev]"

# Run linter & formatter check
ruff check .
ruff format --check .

# Run tests with coverage
pytest --cov=vinyfire
```
