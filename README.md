# Healthcare CRM Intelligence Pipeline

## Executive Summary

The **Healthcare CRM Intelligence Pipeline** is an internal Siemens Healthineers project designed to unify, validate, and flow CRM data across the **Lead-to-Cash (L2C)** lifecycle. It supports a single view of commercial operations—from lead capture through quote, order, delivery, and revenue recognition.

This pipeline is a core component of the L2C vision: enabling consistent, high-quality data for analytics, reporting, and decision support across sales, service, and finance.

---

## Technical Excellence

| Component | Purpose |
|-----------|---------|
| **uv** | Hermetic, reproducible environment and dependency management. Lockfile-driven installs ensure identical environments across dev, CI, and production. |
| **Ruff** | Fast linting and formatting with Python 3.12+ support. Enforces code quality and style without extra tooling. |
| **Pydantic** | Runtime data validation and serialization. Schemas ensure CRM data conforms to L2C domain models and integration contracts. |

Strict type hints (PEP 484), conventional commits, and pre-commit hooks support maintainable, audit-friendly code.

---

## Getting Started

### Prerequisites

- **Python 3.12+**
- **uv** ([install guide](https://docs.astral.sh/uv/getting-started/installation/))

### Setup

```bash
# Clone the repository and enter the project directory
cd healthcare-crm-pipeline

# Create virtual environment and install dependencies (hermetic, lockfile-based)
uv sync

# Install pre-commit hooks (lint, format, and security checks)
uv run pre-commit install
```

### Verify Installation

```bash
uv run python main.py
```

---

## Project Structure

```
healthcare-crm-pipeline/
├── main.py              # Entry point
├── pyproject.toml       # Project metadata and dependencies
├── uv.lock              # Locked dependency versions
└── .pre-commit-config.yaml
```

---

*Siemens Healthineers — Engineering for life.*
