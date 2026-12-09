# DevOps Coursework — PT300-3F

This repository contains the DevOps coursework project structure and a starter Python CI workflow.

## Project deliverables

The prepared coursework package includes two PDF deliverables:
- Take-Home Activity 1 — Shop Quick DevOps Lifecycle Architecture Case Analysis
- Take-Home Activity 2 — Python CI/CD Pipeline Blueprint and Release Strategy Design

The original PDFs are included in the downloadable project ZIP prepared alongside this repository. Add them to the `docs/` folder if they are not yet present in this GitHub repository.

## Repository structure

```text
.
├── .github/
│   └── workflows/
│       └── python-ci.yml
├── docs/
│   └── (coursework PDF deliverables)
├── .gitignore
├── README.md
└── requirements-dev.txt
```

## CI workflow

The GitHub Actions workflow is a starter template for a Python application. It uses Python 3.11 and includes:
- Flake8 linting
- Bandit static security analysis
- Pytest with an 85% coverage threshold

The checks are skipped when no Python source files are present. Add the application code, tests, and dependencies before treating this as a production pipeline.

## Local setup

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements-dev.txt
``

## Suggested next steps

1. Add the two PDF deliverables under `docs/`.
2. Add Python application source code and tests.
3. Add application dependencies in `requirements.txt`.
4. Configure branch protection to require successful CI checks.
5. Add container build, image scanning, staging deployment, and production approval when the cloud environment is ready.
