# CLAUDE.md

## Project Overview

**article_to_speech** is a Python project for converting written articles into speech/audio. The repository is currently in its initial skeleton state with no source code implemented yet.

## Repository Structure

```
article_to_speech/
├── .gitignore          # Standard Python .gitignore
├── README.md           # Project readme (minimal)
└── CLAUDE.md           # This file
```

## Tech Stack

- **Language:** Python
- **Version Control:** Git (default branch: `main`)

## Development Setup

No dependencies or build tooling are configured yet. When setting up:

1. Create a virtual environment: `python -m venv venv`
2. Activate it: `source venv/bin/activate`
3. Install dependencies once a `requirements.txt` or `pyproject.toml` is added

## Current State

This is a fresh project scaffold. The following have **not yet been set up**:

- Source code / package structure
- Dependency management (`requirements.txt` / `pyproject.toml`)
- Testing framework (pytest expected based on `.gitignore`)
- Linting / formatting configuration
- CI/CD pipelines
- Environment variable configuration (`.env` is gitignored)

## Conventions

- Environment files (`.env`) are gitignored — never commit secrets
- Virtual environments should use `venv/` or `.venv/` (both gitignored)
- Python bytecode and build artifacts are gitignored
