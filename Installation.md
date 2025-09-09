# Installation Guide

This guide covers all installation methods for ALT-logging-utils.

## Table of Contents
- [Requirements](#requirements)
- [Quick Install](#quick-install)
- [Installation Methods](#installation-methods)
- [Development Installation](#development-installation)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)

## Requirements

- **Python**: 3.8 or higher
- **Dependencies**: None! (Zero runtime dependencies)
- **Operating System**: Any (Windows, macOS, Linux)

### Python Version Check

```bash
python --version
# or
python3 --version
```

If you need to install Python, visit [python.org](https://www.python.org/downloads/).

## Quick Install

For most users, a simple pip install is all you need:

```bash
pip install ALT-logging-utils
```

## Installation Methods

### 1. From PyPI (Recommended)

Standard installation:
```bash
pip install ALT-logging-utils
```

Specific version:
```bash
pip install ALT-logging-utils==0.1.0
```

Upgrade existing installation:
```bash
pip install --upgrade ALT-logging-utils
```

### 2. From GitHub (Latest Development)

Latest development version:
```bash
pip install git+https://github.com/avilayani/ALT-logging-utils.git
```

Specific branch or tag:
```bash
# From main branch
pip install git+https://github.com/avilayani/ALT-logging-utils.git@main

# From specific tag
pip install git+https://github.com/avilayani/ALT-logging-utils.git@v0.1.0
```

### 3. From Source

Clone and install:
```bash
git clone https://github.com/avilayani/ALT-logging-utils.git
cd ALT-logging-utils
pip install .
```

Editable installation (for development):
```bash
git clone https://github.com/avilayani/ALT-logging-utils.git
cd ALT-logging-utils
pip install -e .
```

### 4. In Virtual Environment (Recommended)

Using venv:
```bash
# Create virtual environment
python -m venv myproject-env

# Activate it
# On Linux/macOS:
source myproject-env/bin/activate
# On Windows:
myproject-env\Scripts\activate

# Install ALT-logging-utils
pip install ALT-logging-utils
```

Using conda:
```bash
# Create conda environment
conda create -n myproject python=3.8

# Activate it
conda activate myproject

# Install ALT-logging-utils
pip install ALT-logging-utils
```

### 5. In requirements.txt

Add to your `requirements.txt`:
```
ALT-logging-utils>=0.1.0
```

Then install:
```bash
pip install -r requirements.txt
```

### 6. In pyproject.toml

For modern Python projects:
```toml
[project]
dependencies = [
    "ALT-logging-utils>=0.1.0",
]
```

## Development Installation

For contributors and developers:

### Full Development Setup

```bash
# Clone the repository
git clone https://github.com/avilayani/ALT-logging-utils.git
cd ALT-logging-utils

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install with development dependencies
pip install -e ".[dev]"

# Install pre-commit hooks
pre-commit install
```

### Using Make (Recommended)

If you have Make installed:
```bash
# Clone the repository
git clone https://github.com/avilayani/ALT-logging-utils.git
cd ALT-logging-utils

# Run automated setup
make setup
```

This will:
- Create a virtual environment
- Install all dependencies
- Set up pre-commit hooks
- Run initial quality checks

## Verification

### Basic Verification

```python
# Check installation
import alt_logging_utils
print(alt_logging_utils.__version__)
```

### Function Import Test

```python
# Import all main functions
from alt_logging_utils import (
    log_initialization,
    log_test_start,
    log_test_end,
    log_error_with_context,
    log_saved_file
)

# Test basic functionality
import logging
logger = logging.getLogger(__name__)
log_initialization(logger, "TestApp", "Version 1.0.0")
```

### Command Line Verification

```bash
# Check package info
pip show ALT-logging-utils

# List installed files
pip show --files ALT-logging-utils
```

## Troubleshooting

### Common Issues

#### 1. Import Error: Module Not Found

```python
# Error: ModuleNotFoundError: No module named 'alt_logging_utils'
```

**Solutions:**
- Verify installation: `pip list | grep ALT-logging-utils`
- Check Python path: `python -c "import sys; print(sys.path)"`
- Ensure correct virtual environment is activated

#### 2. Wrong Python Version

```bash
# Error: ALT-logging-utils requires Python >=3.8
```

**Solutions:**
- Upgrade Python to 3.8 or higher
- Use pyenv or conda to manage Python versions
- Create virtual environment with correct Python version

#### 3. Permission Denied

```bash
# Error: Permission denied
```

**Solutions:**
- Use `pip install --user ALT-logging-utils`
- Use virtual environment (recommended)
- On Linux/macOS: Use `sudo pip install` (not recommended)

#### 4. SSL Certificate Error

```bash
# Error: SSL: CERTIFICATE_VERIFY_FAILED
```

**Solutions:**
- Update certificates: `pip install --upgrade certifi`
- Use trusted host: `pip install --trusted-host pypi.org ALT-logging-utils`

### Getting Help

If you encounter issues:

1. Check the [FAQ](FAQ) page
2. Search [existing issues](https://github.com/avilayani/ALT-logging-utils/issues)
3. Ask in [Discussions](https://github.com/avilayani/ALT-logging-utils/discussions)
4. [Open a new issue](https://github.com/avilayani/ALT-logging-utils/issues/new)

## Next Steps

- 📚 Continue to [Quick Start](Quick-Start) guide
- 🔍 Explore [API Reference](API-Reference)
- 💡 See [Usage Examples](Usage-Examples)

---

**[← Back to Home](Home)** | **[Quick Start →](Quick-Start)**
