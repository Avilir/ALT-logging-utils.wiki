# Contributing to ALT-logging-utils

Thank you for your interest in contributing to ALT-logging-utils! This guide will help you get started.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Development Workflow](#development-workflow)
- [Coding Standards](#coding-standards)
- [Testing Guidelines](#testing-guidelines)
- [Documentation](#documentation)
- [Submitting Changes](#submitting-changes)
- [Release Process](#release-process)

## Code of Conduct

By participating in this project, you agree to:
- Be respectful and inclusive
- Welcome newcomers and help them get started
- Focus on constructive criticism
- Accept feedback gracefully
- Put the project's best interests first

## How Can I Contribute?

### Reporting Bugs

Before creating a bug report, please check existing issues to avoid duplicates.

**Good bug reports include:**
- Clear, descriptive title
- Steps to reproduce
- Expected behavior
- Actual behavior
- Python version and OS
- Minimal code example
- Error messages/tracebacks

**Bug Report Template:**
```markdown
## Description
Brief description of the bug

## Steps to Reproduce
1. Install ALT-logging-utils version X.Y.Z
2. Run this code:
   ```python
   # Minimal example
   ```
3. See error

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- Python version: 3.x.x
- ALT-logging-utils version: X.Y.Z
- OS: Windows/macOS/Linux

## Additional Context
Any other relevant information
```

### Suggesting Features

Feature suggestions are welcome! Please:
- Check if it's already suggested
- Explain the use case
- Provide examples
- Consider implementation approach

**Feature Request Template:**
```markdown
## Feature Description
What you want to add

## Use Case
Why this would be useful

## Example Usage
```python
# How it would work
```

## Alternatives Considered
Other approaches you've thought about

## Additional Context
Any other information
```

### Contributing Code

We accept contributions for:
- Bug fixes
- New features
- Performance improvements
- Documentation updates
- Test improvements

## Development Setup

### 1. Fork and Clone

```bash
# Fork on GitHub, then:
git clone https://github.com/YOUR_USERNAME/ALT-logging-utils.git
cd ALT-logging-utils
git remote add upstream https://github.com/avilayani/ALT-logging-utils.git
```

### 2. Set Up Development Environment

Using Make (recommended):
```bash
make setup
```

Or manually:
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install in development mode
pip install -e ".[dev]"

# Install pre-commit hooks
pre-commit install
```

### 3. Verify Setup

```bash
# Run all checks
make all

# Or individually:
make test        # Run tests
make lint        # Check code style
make format      # Format code
make type-check  # Check types
```

## Development Workflow

### 1. Create a Branch

```bash
# Update main branch
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feature/your-feature-name
# Or for bugs:
git checkout -b fix/issue-description
```

### 2. Make Changes

Follow these principles:
- **Zero Dependencies**: Don't add external dependencies
- **Type Hints**: Add type hints to all functions
- **Docstrings**: Use Google-style docstrings
- **Tests**: Write tests for new code
- **No Breaking Changes**: Maintain backward compatibility

### 3. Test Your Changes

```bash
# Run full test suite
make test

# Run specific test
pytest tests/test_logging_utils.py::test_specific_function

# Check coverage
pytest --cov=alt_logging_utils --cov-report=html
# Open htmlcov/index.html
```

### 4. Code Quality

```bash
# Run all quality checks
make all

# Fix issues automatically
make fix-all
```

### 5. Commit Your Changes

Follow conventional commits:
```bash
# Features
git commit -m "feat: add log_performance function"

# Bug fixes
git commit -m "fix: correct log level in log_operation_status"

# Documentation
git commit -m "docs: update API reference for new function"

# Tests
git commit -m "test: add edge cases for log_error_with_context"

# Refactoring
git commit -m "refactor: simplify log_initialization logic"
```

## Coding Standards

### Python Style

We use `ruff` for linting and formatting:

```python
# Good: Clear, typed, documented
def log_performance(
    logger: Logger,
    operation: str,
    duration: float,
    level: int = logging.INFO
) -> None:
    """Log performance metrics for an operation.
    
    Args:
        logger: Logger instance to use
        operation: Name of the operation
        duration: Duration in seconds
        level: Log level (default: INFO)
        
    Example:
        >>> log_performance(logger, "Database Query", 0.125)
        INFO - Performance: Database Query completed in 0.125s
    """
    message = f"Performance: {operation} completed in {duration:.3f}s"
    logger.log(level, message)
```

### Type Hints

Always use type hints:

```python
from typing import Optional, Dict, Any, Union
from pathlib import Path
from logging import Logger

# Good: Fully typed
def process_file(
    filepath: Union[str, Path],
    options: Optional[Dict[str, Any]] = None
) -> bool:
    """Process a file with given options."""
    ...

# Bad: No type hints
def process_file(filepath, options=None):
    ...
```

### Constants

Define constants appropriately:

```python
# In constants.py
LOG_SEPARATOR_LENGTH: int = 60
LOG_SEPARATOR_CHAR: str = "="
DEFAULT_ENCODING: str = "utf-8"
```

### Error Handling

Use custom exceptions when appropriate:

```python
from alt_logging_utils.exceptions import ValidationError

def validate_logger(logger: Any) -> None:
    """Validate logger has required methods."""
    required_methods = ['debug', 'info', 'warning', 'error']
    
    for method in required_methods:
        if not hasattr(logger, method):
            raise LoggerError(f"Logger missing required method: {method}")
```

## Testing Guidelines

### Test Structure

```python
import pytest
from unittest.mock import Mock, call
from alt_logging_utils import log_new_function

class TestLogNewFunction:
    """Tests for log_new_function."""
    
    def test_basic_usage(self):
        """Test basic function usage."""
        mock_logger = Mock()
        
        log_new_function(mock_logger, "test")
        
        mock_logger.info.assert_called_once_with("Expected message")
    
    def test_with_custom_level(self):
        """Test function with custom log level."""
        mock_logger = Mock()
        
        log_new_function(mock_logger, "test", level=logging.DEBUG)
        
        mock_logger.debug.assert_called_once()
    
    def test_edge_cases(self):
        """Test edge cases and error conditions."""
        # Test with None, empty strings, etc.
    
    @pytest.mark.parametrize("input,expected", [
        ("test1", "output1"),
        ("test2", "output2"),
    ])
    def test_various_inputs(self, input, expected):
        """Test with various inputs."""
        mock_logger = Mock()
        
        log_new_function(mock_logger, input)
        
        mock_logger.info.assert_called_with(expected)
```

### Coverage Requirements

- Maintain 100% test coverage
- Test all code paths
- Include edge cases
- Test error conditions

## Documentation

### Docstring Format

Use Google-style docstrings:

```python
def log_complex_operation(
    logger: Logger,
    operation: str,
    data: Dict[str, Any],
    *,
    timeout: Optional[float] = None,
    retries: int = 3
) -> bool:
    """Log a complex operation with timeout and retry support.
    
    This function logs the execution of a complex operation that may
    require multiple attempts and has a timeout constraint.
    
    Args:
        logger: Logger instance to use for output
        operation: Name of the operation being performed
        data: Operation data to be logged
        timeout: Optional timeout in seconds. If None, no timeout is applied
        retries: Number of retry attempts (default: 3)
        
    Returns:
        bool: True if operation succeeded, False otherwise
        
    Raises:
        ValidationError: If retries is less than 0
        LoggerError: If logger is invalid
        
    Example:
        >>> result = log_complex_operation(
        ...     logger,
        ...     "DataSync",
        ...     {"source": "api", "records": 1000},
        ...     timeout=30.0
        ... )
        >>> if result:
        ...     print("Operation succeeded")
            
    Note:
        The operation will be retried automatically if it fails,
        with exponential backoff between attempts.
    """
```

### Updating Documentation

When adding features:
1. Update API documentation in code
2. Add examples to docstrings
3. Update README.md if needed
4. Update wiki pages if applicable
5. Update CHANGELOG.md

## Submitting Changes

### Pull Request Process

1. **Update your branch:**
```bash
git fetch upstream
git rebase upstream/main
```

2. **Push your changes:**
```bash
git push origin feature/your-feature-name
```

3. **Create Pull Request:**
- Go to GitHub
- Click "New Pull Request"
- Select your branch
- Fill out the PR template

### PR Requirements

Your PR must:
- ✅ Pass all CI checks
- ✅ Maintain 100% test coverage
- ✅ Include tests for new code
- ✅ Update documentation
- ✅ Follow coding standards
- ✅ Have a clear description
- ✅ Link related issues

### PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement
- [ ] Code refactoring

## Related Issues
Fixes #123

## Testing
- [ ] All tests pass
- [ ] Added new tests
- [ ] Coverage maintained at 100%

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-reviewed code
- [ ] Commented complex parts
- [ ] Updated documentation
- [ ] No breaking changes
```

### Code Review

Be prepared to:
- Explain your design decisions
- Make requested changes
- Discuss alternative approaches
- Be patient and respectful

## Release Process

Releases are managed by maintainers:

1. **Version Bump:**
```bash
# Update version in:
# - src/alt_logging_utils/__init__.py
# - pyproject.toml
# - CHANGELOG.md
```

2. **Create Release:**
```bash
git tag -a v0.2.0 -m "Release version 0.2.0"
git push upstream v0.2.0
```

3. **Publish to PyPI:**
```bash
make build
make publish-prod
```

## Getting Help

- Check [documentation](https://github.com/avilayani/ALT-logging-utils/wiki)
- Ask in [discussions](https://github.com/avilayani/ALT-logging-utils/discussions)
- Review [existing PRs](https://github.com/avilayani/ALT-logging-utils/pulls)

## Recognition

Contributors are recognized in:
- GitHub contributors page
- Release notes
- Project documentation

Thank you for contributing! 🎉

---

**[← Troubleshooting](Troubleshooting)** | **[Home](Home)**
