# CI/CD Pipeline — Vinyfire

## 1. Overview

Vinyfire uses **5 modular GitHub Actions workflows** split into **3 triggers** (`pr.yml`, `dev.yml`, `main.yml`) and **2 reusable workflows** (`ci.yml`, `cd.yml`).

```mermaid
flowchart LR
    PR["Pull Request (dev / main)"] --> pr_yml["pr.yml"] --> ci["ci.yml (Lint, Tests, Coverage, Build Check)"]
    DEV["Push / Merge on dev"] --> dev_yml["dev.yml"] --> ci2["ci.yml"] --> cd_dev["cd.yml (Build + Artifacts)"]
    MAIN["Push / Merge on main"] --> main_yml["main.yml"] --> ci3["ci.yml"] --> cd_main["cd.yml (Build + Release + PyPI)"]
```

---

## 2. Triggers (3 workflows)

| Workflow | Trigger | Actions |
| :--- | :--- | :--- |
| `pr.yml` | Pull Request targeting `dev` or `main` | Runs `ci.yml` as required checks before merging |
| `dev.yml` | Push / Merge on `dev` | Runs `ci.yml`, then `cd.yml` (`publish_release: false`, `publish_pypi: false`) |
| `main.yml` | Push / Merge on `main` | Runs `ci.yml`, then `cd.yml` (`publish_release: true`, `publish_pypi: true`) |

---

## 3. Reusable Workflows (`workflow_call`)

### 3.1. `ci.yml` — Quality & Tests
Runs on every PR and every push to `dev` or `main`:
1. **Lint & Format**: `ruff check` and `ruff format --check`
2. **Tests & Coverage**: `pytest --cov=vinyfire` (generates coverage report)
3. **Build Check**: `python -m build` to verify the package builds cleanly

### 3.2. `cd.yml` — Delivery & Deployment
Runs after `ci.yml` succeeds on `dev` or `main`:

```mermaid
flowchart TD
    Start["cd.yml triggered"] --> Build["python -m build (.whl + .tar.gz)"]
    Build --> Artifacts["Upload Build & Coverage Artifacts"]
    Artifacts --> CheckRelease{"publish_release == true?"}
    CheckRelease -->|Yes| Release["Create GitHub Release (.whl + .tar.gz)"]
    CheckRelease -->|No| CheckPyPI
    Release --> CheckPyPI{"publish_pypi == true?"}
    CheckPyPI -->|Yes| PyPI["Publish to PyPI (pipx install vinyfire)"]
    PyPI --> Done["End"]
    CheckPyPI -->|No| Done
```

---

## 4. Directory Structure

All 5 workflow files live in `.github/workflows/`.
