# API Reference

Complete reference for all functions, constants, and exceptions in ALT-logging-utils.

## Table of Contents

- [Core Functions](#core-functions)
  - [Initialization & Configuration](#initialization--configuration)
  - [Test Logging](#test-logging)
  - [File Operations](#file-operations)
  - [Error Handling](#error-handling)
  - [Status & Progress](#status--progress)
  - [Debug Utilities](#debug-utilities)
- [Constants](#constants)
- [Exceptions](#exceptions)
- [Type Definitions](#type-definitions)

## Core Functions

### Initialization & Configuration

#### `log_initialization(logger, component, details=None)`

Logs the initialization of a component with optional details.

**Parameters:**
- `logger` (Logger): Logger instance to use
- `component` (str): Name of the component being initialized
- `details` (Optional[str]): Optional additional details about the initialization

**Example:**
```python
log_initialization(logger, "DataService", "Version 2.1.0 - Production environment on port 8080")
```

**Output:**
```
INFO - Initialized DataService: Version 2.1.0 - Production environment on port 8080
```

---

#### `log_configuration(logger, component, **config_items)`

Logs configuration settings for a component.

**Parameters:**
- `logger` (Logger): Logger instance to use
- `component` (str): Name of the component being configured
- `**config_items`: Configuration key-value pairs as keyword arguments

**Example:**
```python
log_configuration(logger, "Database", 
                 connection="postgresql://localhost/mydb",
                 cache_size=1000,
                 debug_mode=False)
```

**Output:**
```
INFO - Database configured
DEBUG - connection: postgresql://localhost/mydb
DEBUG - cache_size: 1000
DEBUG - debug_mode: False
```

---

### Test Logging

#### `log_test_start(logger, test_name, test_class=None)`

Logs the start of a test with visual separators.

**Parameters:**
- `logger` (Logger): Logger instance to use
- `test_name` (str): Name of the test
- `test_class` (Optional[str]): Name of the test class

**Example:**
```python
log_test_start(logger, "test_user_creation", "UserTestCase")
```

**Output:**
```
INFO - ========================================
INFO - Starting test: UserTestCase.test_user_creation
INFO - ========================================
```

---

#### `log_test_end(logger, test_name, success=True)`

Logs the end of a test.

**Parameters:**
- `logger` (Logger): Logger instance to use
- `test_name` (str): Name of the test
- `success` (bool): Whether the test passed (default: True)

**Example:**
```python
log_test_end(logger, "test_user_creation", success=True)
```

**Output:**
```
INFO - Test test_user_creation completed successfully
```

---

### File Operations

#### `log_saved_file(logger, filepath, size=None, metadata=None, level=logging.INFO)`

Logs that a file has been saved.

**Parameters:**
- `logger` (Logger): Logger instance to use
- `filepath` (Union[str, Path]): Path to the saved file
- `size` (Optional[int]): File size in bytes
- `metadata` (Optional[Dict[str, Any]]): Additional metadata
- `level` (int): Log level (default: INFO)

**Example:**
```python
log_saved_file(logger, "output/report.pdf", size=1024000, 
               metadata={"pages": 42, "format": "A4"})
```

---

#### `log_found_file(logger, filepath, size=None, level=logging.INFO)`

Logs that a file was found.

**Parameters:**
- `logger` (Logger): Logger instance to use
- `filepath` (Union[str, Path]): Path to the found file
- `size` (Optional[int]): File size in bytes
- `level` (int): Log level (default: INFO)

**Example:**
```python
log_found_file(logger, "/data/input.csv", size=5242880)
```

---

#### `log_file_operation_error(logger, filepath, operation, error)`

Logs an error that occurred during a file operation.

**Parameters:**
- `logger` (Logger): Logger instance to use
- `filepath` (Union[str, Path]): Path to the file
- `operation` (str): Operation that failed (e.g., "read", "write", "delete")
- `error` (Exception): The exception that occurred

**Example:**
```python
try:
    file.unlink()
except Exception as e:
    log_file_operation_error(logger, file, "delete", e)
```

---

### Error Handling

#### `log_error_with_context(logger, error, context=None)`

Logs an error with additional context information.

**Parameters:**
- `logger` (Logger): Logger instance to use
- `error` (Exception): The exception to log
- `context` (Optional[Dict[str, Any]]): Additional context information

**Example:**
```python
try:
    process_order(order_id)
except Exception as e:
    log_error_with_context(logger, e, {
        "order_id": order_id,
        "customer_id": customer_id,
        "timestamp": datetime.now().isoformat()
    })
```

**Output:**
```
ERROR - Error in process_order: Invalid payment method
ERROR - Error type: ValueError
ERROR - Context: {'order_id': '12345', 'customer_id': '67890', 'timestamp': '2024-01-15T10:30:45'}
```

---

### Status & Progress

#### `log_operation_status(logger, operation, status, details=None)`

Logs the status of an operation with automatic level selection.

**Parameters:**
- `logger` (Logger): Logger instance to use
- `operation` (str): Name of the operation
- `status` (str): Status (e.g., "started", "completed", "failed", "skipped")
- `details` (Optional[str]): Additional details

**Status to Level Mapping:**
- "completed", "success" → INFO
- "failed", "error" → ERROR
- "warning", "skipped" → WARNING
- Others → INFO

**Example:**
```python
log_operation_status(logger, "Database Migration", "started")
# ... migration code ...
log_operation_status(logger, "Database Migration", "completed", 
                    details="Migrated 1,234 records in 5.2s")
```

---

#### `log_collection_completed(logger, collection_type, count, level=logging.INFO)`

Logs the completion of processing a collection of items.

**Parameters:**
- `logger` (Logger): Logger instance to use
- `collection_type` (str): Type of collection processed
- `count` (int): Number of items processed
- `level` (int): Log level (default: INFO)

**Example:**
```python
log_collection_completed(logger, "User Import", 500)
```

**Output:**
```
INFO - Completed processing 500 User Import items
```

---

### Debug Utilities

#### `log_debug_value(logger, name, value, prefix="")`

Logs a debug value with optional prefix.

**Parameters:**
- `logger` (Logger): Logger instance to use
- `name` (str): Name of the value
- `value` (Any): Value to log
- `prefix` (str): Optional prefix for the log message

**Example:**
```python
log_debug_value(logger, "cache_size", len(cache), prefix="[CACHE] ")
```

**Output:**
```
DEBUG - [CACHE] cache_size: 42
```

---

## Constants

Constants defined in `alt_logging_utils.constants`:

```python
LOG_SEPARATOR_LENGTH = 60  # Length of separator lines
LOG_SEPARATOR_CHAR = "="   # Character used for separators
LOG_SUBSEPARATOR_CHAR = "-"  # Character used for sub-separators
```

**Usage Example:**
```python
from alt_logging_utils import LOG_SEPARATOR_LENGTH, LOG_SEPARATOR_CHAR

# Create custom separator
separator = LOG_SEPARATOR_CHAR * LOG_SEPARATOR_LENGTH
logger.info(separator)
```

## Exceptions

Custom exceptions defined in `alt_logging_utils.exceptions`:

### `ALTLoggingUtilsError`

Base exception for all ALT-logging-utils errors.

```python
class ALTLoggingUtilsError(Exception):
    """Base exception for ALT-logging-utils."""
    pass
```

### `ConfigurationError`

Raised when configuration is invalid.

```python
class ConfigurationError(ALTLoggingUtilsError):
    """Raised when configuration is invalid."""
    pass
```

### `ValidationError`

Raised when validation fails.

```python
class ValidationError(ALTLoggingUtilsError):
    """Raised when validation fails."""
    pass
```

### `LoggerError`

Raised when there's an issue with the logger instance.

```python
class LoggerError(ALTLoggingUtilsError):
    """Raised when there's an issue with the logger instance."""
    pass
```

### `FormattingError`

Raised when formatting operations fail.

```python
class FormattingError(ALTLoggingUtilsError):
    """Raised when formatting operations fail."""
    pass
```

**Exception Usage Example:**
```python
from alt_logging_utils import LoggerError

def validate_logger(logger):
    if not hasattr(logger, 'info'):
        raise LoggerError("Invalid logger: missing 'info' method")
```

## Type Definitions

ALT-logging-utils uses Python type hints throughout. Common types:

```python
from typing import Any, Dict, Optional, Union
from pathlib import Path
from logging import Logger

# Common type aliases used internally
FilePath = Union[str, Path]
Context = Dict[str, Any]
LogLevel = int
```

## Function Signatures Summary

```python
# Initialization & Configuration
log_initialization(logger: Logger, component: str, details: Optional[str] = None) -> None
log_configuration(logger: Logger, component: str, **config_items: Any) -> None

# Test Logging
log_test_start(logger: Logger, test_name: str, test_class: Optional[str] = None) -> None
log_test_end(logger: Logger, test_name: str, success: bool = True) -> None

# File Operations
log_saved_file(logger: Logger, filepath: Union[str, Path], size: Optional[int] = None, 
               metadata: Optional[Dict[str, Any]] = None, level: int = INFO) -> None
log_found_file(logger: Logger, filepath: Union[str, Path], size: Optional[int] = None, 
               level: int = INFO) -> None
log_file_operation_error(logger: Logger, filepath: Union[str, Path], 
                        operation: str, error: Exception) -> None

# Error Handling
log_error_with_context(logger: Logger, error: Exception, 
                      context: Optional[Dict[str, Any]] = None) -> None

# Status & Progress
log_operation_status(logger: Logger, operation: str, status: str, 
                    details: Optional[str] = None) -> None
log_collection_completed(logger: Logger, collection_type: str, count: int, 
                        level: int = INFO) -> None

# Debug Utilities
log_debug_value(logger: Logger, name: str, value: Any, prefix: str = "") -> None
```

---

**[← Quick Start](Quick-Start)** | **[Home](Home)** | **[Usage Examples →](Usage-Examples)**
