# Troubleshooting Guide

Solutions to common issues when using ALT-logging-utils.

## Table of Contents

- [Installation Issues](#installation-issues)
- [Import Errors](#import-errors)
- [Logging Output Issues](#logging-output-issues)
- [Configuration Problems](#configuration-problems)
- [Type Checking Errors](#type-checking-errors)
- [Performance Issues](#performance-issues)
- [Integration Problems](#integration-problems)
- [Common Error Messages](#common-error-messages)

## Installation Issues

### Problem: Installation fails with "No matching distribution"

**Error:**
```
ERROR: Could not find a version that satisfies the requirement ALT-logging-utils
```

**Solutions:**
1. Check your Python version:
```bash
python --version  # Must be 3.8 or higher
```

2. Update pip:
```bash
python -m pip install --upgrade pip
```

3. Check PyPI availability:
```bash
pip search ALT-logging-utils  # If available
# Or check https://pypi.org/project/ALT-logging-utils/
```

4. Install from GitHub if PyPI is down:
```bash
pip install git+https://github.com/avilayani/ALT-logging-utils.git
```

### Problem: Permission denied during installation

**Error:**
```
ERROR: Could not install packages due to an EnvironmentError: [Errno 13] Permission denied
```

**Solutions:**
1. Use `--user` flag:
```bash
pip install --user ALT-logging-utils
```

2. Use virtual environment (recommended):
```bash
python -m venv myenv
source myenv/bin/activate  # On Windows: myenv\Scripts\activate
pip install ALT-logging-utils
```

3. Fix permissions (Linux/macOS):
```bash
sudo chown -R $USER ~/.local
```

## Import Errors

### Problem: ModuleNotFoundError

**Error:**
```python
ModuleNotFoundError: No module named 'alt_logging_utils'
```

**Solutions:**
1. Verify installation:
```bash
pip list | grep ALT-logging-utils
```

2. Check Python path:
```python
import sys
print(sys.path)
# Ensure your site-packages is in the path
```

3. Reinstall:
```bash
pip uninstall ALT-logging-utils
pip install ALT-logging-utils
```

4. Check virtual environment:
```bash
which python  # Should point to your venv
which pip     # Should also point to your venv
```

### Problem: ImportError for specific functions

**Error:**
```python
from alt_logging_utils import some_function
ImportError: cannot import name 'some_function'
```

**Solutions:**
1. Check available functions:
```python
import alt_logging_utils
print(dir(alt_logging_utils))
```

2. Update to latest version:
```bash
pip install --upgrade ALT-logging-utils
```

3. Check function name spelling:
```python
# Common mistakes
# Wrong: log_initilization (typo)
# Right: log_initialization

# Wrong: logTestStart (camelCase)
# Right: log_test_start
```

## Logging Output Issues

### Problem: No logs appearing

**Diagnosis Script:**
```python
import logging
from alt_logging_utils import log_initialization

# Check 1: Basic logging config
print(f"Root logger level: {logging.root.level}")
print(f"Root handlers: {logging.root.handlers}")

# Check 2: Create test logger
logger = logging.getLogger("test")
print(f"Test logger level: {logger.level}")
print(f"Test logger handlers: {logger.handlers}")

# Check 3: Try basic logging
logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger("test")
log_initialization(logger, "Test")
```

**Solutions:**

1. Add basic configuration:
```python
import logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
```

2. Check logger hierarchy:
```python
logger = logging.getLogger("myapp.module")
# This inherits from "myapp" logger
# Make sure parent isn't filtering
```

3. Add handler explicitly:
```python
logger = logging.getLogger("myapp")
handler = logging.StreamHandler()
handler.setLevel(logging.DEBUG)
logger.addHandler(handler)
logger.setLevel(logging.DEBUG)
```

### Problem: Logs appearing multiple times

**Cause:** Multiple handlers attached or propagation issues

**Solutions:**
1. Check for duplicate handlers:
```python
logger = logging.getLogger("myapp")
print(f"Handlers: {logger.handlers}")
print(f"Propagate: {logger.propagate}")
```

2. Clear existing handlers:
```python
logger.handlers.clear()
# Or
logger.handlers = []
```

3. Disable propagation:
```python
logger.propagate = False
```

4. Use `logging.config.dictConfig` with `disable_existing_loggers`:
```python
logging.config.dictConfig({
    'version': 1,
    'disable_existing_loggers': False,
    # ... rest of config
})
```

### Problem: Wrong log levels appearing

**Example:** DEBUG logs not showing when expected

**Solutions:**
1. Check effective level:
```python
logger = logging.getLogger("myapp")
print(f"Logger level: {logger.level}")
print(f"Effective level: {logger.getEffectiveLevel()}")
```

2. Set level explicitly:
```python
logger.setLevel(logging.DEBUG)
# Also check handlers
for handler in logger.handlers:
    handler.setLevel(logging.DEBUG)
```

3. Check parent logger:
```python
parent = logger.parent
while parent:
    print(f"Parent {parent.name} level: {parent.level}")
    parent = parent.parent
```

## Configuration Problems

### Problem: Logger configuration not taking effect

**Debug function:**
```python
def debug_logger_config(logger_name):
    """Debug logger configuration."""
    logger = logging.getLogger(logger_name)
    
    print(f"Logger: {logger_name}")
    print(f"  Level: {logger.level} ({logging.getLevelName(logger.level)})")
    print(f"  Effective Level: {logger.getEffectiveLevel()}")
    print(f"  Propagate: {logger.propagate}")
    print(f"  Handlers: {len(logger.handlers)}")
    
    for i, handler in enumerate(logger.handlers):
        print(f"  Handler {i}: {type(handler).__name__}")
        print(f"    Level: {handler.level}")
        print(f"    Formatter: {handler.formatter}")
    
    if logger.parent:
        print(f"  Parent: {logger.parent.name}")
```

**Solutions:**
1. Apply configuration after imports:
```python
# Wrong order
import logging
logger = logging.getLogger("myapp")  # Gets unconfigured logger
logging.basicConfig(level=logging.DEBUG)  # Too late!

# Correct order
import logging
logging.basicConfig(level=logging.DEBUG)  # Configure first
logger = logging.getLogger("myapp")  # Now gets configured logger
```

2. Use `force=True` for `basicConfig`:
```python
logging.basicConfig(level=logging.DEBUG, force=True)
```

### Problem: Custom formatter not working

**Solutions:**
1. Check formatter is attached:
```python
import logging
from alt_logging_utils import log_initialization

# Create formatter
formatter = logging.Formatter(
    '%(asctime)s | %(levelname)s | %(message)s'
)

# Create handler with formatter
handler = logging.StreamHandler()
handler.setFormatter(formatter)

# Create logger with handler
logger = logging.getLogger("myapp")
logger.addHandler(handler)
logger.setLevel(logging.INFO)

# Test
log_initialization(logger, "MyApp")
```

## Type Checking Errors

### Problem: mypy errors with ALT-logging-utils

**Error:**
```
error: Module "alt_logging_utils" has no attribute "log_initialization"
```

**Solutions:**
1. Install type stubs:
```bash
# ALT-logging-utils includes py.typed, so this shouldn't be needed
# But if issues persist:
pip install types-alt-logging-utils  # If available
```

2. Add type ignore (temporary):
```python
from alt_logging_utils import log_initialization  # type: ignore
```

3. Create stub file `.pyi`:
```python
# alt_logging_utils.pyi
from logging import Logger
from typing import Any, Dict, Optional
from pathlib import Path

def log_initialization(logger: Logger, component: str, **kwargs: Any) -> None: ...
def log_error_with_context(logger: Logger, error: Exception, 
                          context: Optional[Dict[str, Any]] = None) -> None: ...
# ... other functions
```

## Performance Issues

### Problem: Logging causing performance degradation

**Diagnosis:**
```python
import time
import logging
from alt_logging_utils import log_debug_value

logger = logging.getLogger("perf_test")
logger.setLevel(logging.DEBUG)

# Measure impact
data = list(range(10000))
start = time.time()
for item in data:
    log_debug_value(logger, "item", item)
end = time.time()
print(f"Time with logging: {end - start:.2f}s")
```

**Solutions:**
1. Use appropriate log levels:
```python
# Only log summaries for large operations
log_collection_completed(logger, "Processing", len(data))
# Instead of logging each item
```

2. Check level before expensive operations:
```python
if logger.isEnabledFor(logging.DEBUG):
    expensive_info = calculate_debug_metrics()
    log_debug_value(logger, "metrics", expensive_info)
```

3. Use sampling for high-volume logs:
```python
import random

class SamplingLogger:
    def __init__(self, logger, sample_rate=0.01):
        self.logger = logger
        self.sample_rate = sample_rate
    
    def should_log(self):
        return random.random() < self.sample_rate
    
    def debug_value(self, name, value):
        if self.should_log():
            log_debug_value(self.logger, name, value)
```

### Problem: Memory usage growing with logging

**Solutions:**
1. Use rotating handlers:
```python
from logging.handlers import RotatingFileHandler

handler = RotatingFileHandler(
    'app.log',
    maxBytes=10*1024*1024,  # 10MB
    backupCount=5
)
logger.addHandler(handler)
```

2. Limit message size:
```python
def truncate_for_logging(data, max_length=1000):
    """Truncate large data for logging."""
    str_data = str(data)
    if len(str_data) > max_length:
        return str_data[:max_length] + "... (truncated)"
    return str_data

# Use it
log_debug_value(logger, "large_data", truncate_for_logging(huge_object))
```

## Integration Problems

### Problem: Conflicts with existing logging setup

**Solutions:**
1. Use child loggers:
```python
# Instead of using root logger
root_logger = logging.getLogger()

# Use app-specific logger
app_logger = logging.getLogger("myapp")
```

2. Isolate ALT-logging-utils usage:
```python
class LoggingMixin:
    """Mixin to isolate ALT-logging-utils usage."""
    
    @property
    def logger(self):
        if not hasattr(self, '_logger'):
            self._logger = logging.getLogger(self.__class__.__name__)
        return self._logger
    
    def log_operation(self, operation, status, details=None):
        from alt_logging_utils import log_operation_status
        log_operation_status(self.logger, operation, status, details)
```

### Problem: Async logging issues

**Error:** Logs appear out of order or are missing

**Solutions:**
1. Use thread-safe handlers:
```python
import logging
import queue
from logging.handlers import QueueHandler, QueueListener

# Create queue
log_queue = queue.Queue()

# Create queue handler
queue_handler = QueueHandler(log_queue)
logger.addHandler(queue_handler)

# Create listener with actual handlers
console_handler = logging.StreamHandler()
listener = QueueListener(log_queue, console_handler)
listener.start()

# Don't forget to stop listener on shutdown
# listener.stop()
```

## Common Error Messages

### "Logger has no attribute 'x'"

**Cause:** Passing wrong object as logger

**Fix:**
```python
# Wrong
log_initialization("myapp", "MyApp")  # String not logger

# Right
logger = logging.getLogger("myapp")
log_initialization(logger, "MyApp")
```

### "TypeError: expected str, bytes or os.PathLike"

**Cause:** Wrong type for filepath parameter

**Fix:**
```python
# Wrong
log_saved_file(logger, 123)  # Number not path

# Right
log_saved_file(logger, "file.txt")
# Or
log_saved_file(logger, Path("file.txt"))
```

### "KeyError in log formatting"

**Cause:** Logger format string expects fields not provided

**Fix:**
```python
# If your formatter expects 'funcName'
formatter = logging.Formatter('%(funcName)s - %(message)s')

# Ensure it's available
logger.info("Message", extra={'funcName': 'my_function'})
```

## Still Need Help?

If you're still experiencing issues:

1. **Check the examples**: Review our [Usage Examples](Usage-Examples)
2. **Search issues**: Look through [GitHub Issues](https://github.com/avilayani/ALT-logging-utils/issues)
3. **Ask for help**: Post in [GitHub Discussions](https://github.com/avilayani/ALT-logging-utils/discussions)
4. **Report bugs**: [Create an issue](https://github.com/avilayani/ALT-logging-utils/issues/new) with:
   - Python version
   - ALT-logging-utils version
   - Minimal code to reproduce
   - Full error message/traceback
   - What you expected vs what happened

---

**[← FAQ](FAQ)** | **[Home](Home)** | **[Contributing →](Contributing)**
