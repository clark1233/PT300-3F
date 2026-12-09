# DevOps Coursework — PT300-3F

This repository contains the project documentation structure and a starter Python CI workflow for the DevOps coursework.

## Coursework deliverables

The two original PDF deliverables are:
1. **Take-Home Activity 1** — DevOps Lifecycle Architecture Case Analysis (Shop Quick)
2. **Take-Home Activity 2** — CI/CD Pipeline Blueprint and Release Strategy Design

The repository currently contains the project setup files and workflow. The original PDFs are not yet committed here; they are available in the prepared ZIP package shared in the ChatGPT conversation and should be added to `docs/`.

## Repository structure

```text
.
├── .github/
│   └── workflows/
│       └── python-ci.yml
├── docs/
│   └── README.md
├── .gitignore
├── README.md
└── requirements-dev.txt
```

## CI workflow

The GitHub Actions workflow is a starter template for a Python application. It uses Python 3.11 and includes:
- Flake8 linting
- Bandit static security analysis
- Pytest with an 85% coverage threshold

Checks are skipped when no Python source files are present. Add the application code, tests, and dependencies before treating this as a production pipeline.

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

1. Add both coursework PDFs under `docs/`.
2. Add Python application source code and tests.
3. Add application dependencies in `requirements.txt`.
4. Configure branch protection to require successful CI checks.
5. Add container build, image scanning, staging deployment, and production approval when the cloud environment is ready.
