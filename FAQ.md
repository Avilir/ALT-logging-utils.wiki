# Frequently Asked Questions (FAQ)

Common questions and answers about ALT-logging-utils.

## Table of Contents

- [General Questions](#general-questions)
- [Installation & Setup](#installation--setup)
- [Usage Questions](#usage-questions)
- [Integration](#integration)
- [Performance](#performance)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

## General Questions

### What is ALT-logging-utils?

ALT-logging-utils is a lightweight Python package that provides standardized logging utilities to reduce code duplication and maintain consistency across projects. It wraps Python's built-in logging module with convenient functions for common logging patterns.

### Why should I use ALT-logging-utils instead of plain logging?

**Benefits:**
- **Consistency**: Standardized log formats across your entire codebase
- **Less Boilerplate**: Pre-built functions for common logging patterns
- **Type Safety**: Full type hints for better IDE support
- **Zero Dependencies**: No external dependencies to manage
- **Best Practices**: Enforces logging best practices automatically

**Example comparison:**
```python
# Without ALT-logging-utils
logger.info("=" * 70)
logger.info(f"Starting test: {test_class}.{test_name}")
logger.info("=" * 70)

# With ALT-logging-utils
log_test_start(logger, test_name, test_class)
```

### Does ALT-logging-utils replace Python's logging module?

No! ALT-logging-utils works *with* Python's logging module, not as a replacement. You still create and configure loggers using the standard logging module. ALT-logging-utils simply provides convenient functions that use your loggers.

### What Python versions are supported?

ALT-logging-utils supports Python 3.8 and higher. We test against:
- Python 3.8
- Python 3.9
- Python 3.10
- Python 3.11
- Python 3.12
- Python 3.13

### Is ALT-logging-utils production-ready?

Yes, ALT-logging-utils is suitable for production use:
- 100% test coverage
- Type-safe with mypy strict mode
- Zero runtime dependencies
- Used in production systems
- Stable API

### What's the performance impact?

Minimal. ALT-logging-utils is a thin wrapper around Python's logging module:
- No string formatting unless the log level is enabled
- No external dependencies or network calls
- Negligible memory overhead
- Same performance characteristics as standard logging

## Installation & Setup

### How do I install ALT-logging-utils?

```bash
# Standard installation
pip install ALT-logging-utils

# In requirements.txt
ALT-logging-utils>=0.1.0

# In pyproject.toml
dependencies = ["ALT-logging-utils>=0.1.0"]
```

### Do I need to configure anything special?

No special configuration needed! Just:
1. Set up your Python loggers as usual
2. Import the functions you need
3. Pass your logger instance to the functions

### Can I use ALT-logging-utils with my existing logging configuration?

Yes! ALT-logging-utils works with any logging configuration:
```python
# Your existing logging setup remains unchanged
logging.config.dictConfig(YOUR_CONFIG)
logger = logging.getLogger(__name__)

# Just start using ALT-logging-utils functions
from alt_logging_utils import log_initialization
log_initialization(logger, "MyApp")
```

### How do I uninstall ALT-logging-utils?

```bash
pip uninstall ALT-logging-utils
```

Since there are no dependencies or configuration files, uninstalling is clean and complete.

## Usage Questions

### How do I choose which function to use?

Match the function to your use case:

| Use Case | Function |
|----------|----------|
| Application startup | `log_initialization()` |
| Configuration display | `log_configuration()` |
| Test execution | `log_test_start()`, `log_test_end()` |
| File operations | `log_saved_file()`, `log_found_file()` |
| Errors with context | `log_error_with_context()` |
| Operation tracking | `log_operation_status()` |
| Debug values | `log_debug_value()` |
| Collection processing | `log_collection_completed()` |

### Can I customize the log format?

The formatting is controlled by your logger configuration, not ALT-logging-utils:

```python
# Configure your formatter
formatter = logging.Formatter(
    '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

# ALT-logging-utils will use your formatter
log_initialization(logger, "MyApp")  # Uses your format
```

### How do I log at different levels?

Many functions accept a `level` parameter:

```python
# Default is INFO
log_saved_file(logger, "file.txt")

# Log at DEBUG level
log_saved_file(logger, "file.txt", level=logging.DEBUG)

# Log at WARNING level
log_saved_file(logger, "file.txt", level=logging.WARNING)
```

### Can I add custom metadata to logs?

Yes! Many functions accept additional metadata:

```python
# log_initialization accepts any keyword arguments
log_initialization(logger, "MyApp", 
    version="1.0.0", 
    environment="production",
    node_id="server-01",
    custom_field="any_value"
)

# log_saved_file accepts metadata dict
log_saved_file(logger, "report.pdf", 
    metadata={
        "generator": "ReportEngine v2",
        "pages": 42,
        "processing_time": 5.2
    }
)

# log_error_with_context accepts context dict
log_error_with_context(logger, exception, {
    "user_id": 12345,
    "session_id": "abc-123",
    "custom_data": {"any": "structure"}
})
```

### How do I use ALT-logging-utils with async code?

ALT-logging-utils functions are synchronous but safe to use in async code:

```python
async def async_operation():
    log_operation_status(logger, "Async Operation", "started")
    
    try:
        result = await some_async_call()
        log_operation_status(logger, "Async Operation", "completed")
        return result
    except Exception as e:
        log_error_with_context(logger, e, {"operation": "async_call"})
        raise
```

For high-performance async applications, consider using a queue-based approach:

```python
import asyncio
from queue import Queue

log_queue = Queue()

async def async_logger_worker():
    """Process logs asynchronously."""
    while True:
        if not log_queue.empty():
            func, args, kwargs = log_queue.get()
            func(*args, **kwargs)
        await asyncio.sleep(0.01)
```

## Integration

### How do I integrate with Django?

```python
# settings.py
LOGGING = {
    'version': 1,
    'handlers': {
        'console': {
            'class': 'logging.StreamHandler',
        },
    },
    'loggers': {
        'django': {
            'handlers': ['console'],
            'level': 'INFO',
        },
    },
}

# views.py
import logging
from alt_logging_utils import log_operation_status, log_error_with_context

logger = logging.getLogger('django.app')

class MyView(View):
    def post(self, request):
        log_operation_status(logger, "MyView.post", "started")
        # Your view logic
```

### How do I integrate with Flask?

```python
# app.py
import logging
from alt_logging_utils import log_initialization, log_error_with_context

app = Flask(__name__)
logger = app.logger

@app.before_first_request
def setup_logging():
    log_initialization(logger, "FlaskApp", "Version 1.0.0")

@app.errorhandler(Exception)
def handle_exception(e):
    log_error_with_context(logger, e, {
        "path": request.path,
        "method": request.method
    })
    return "Internal Error", 500
```

### How do I integrate with pytest?

See our [pytest integration example](Usage-Examples#pytest-integration) for a complete fixture that automatically logs test execution.

### Can I use ALT-logging-utils with structlog?

Yes, but you'll need an adapter since structlog has a different API:

```python
import structlog
from alt_logging_utils import log_operation_status

class StructlogAdapter:
    """Adapter to use ALT-logging-utils with structlog."""
    
    def __init__(self, structlog_logger):
        self.logger = structlog_logger
    
    def info(self, message):
        self.logger.info(message)
    
    def error(self, message):
        self.logger.error(message)
    
    def debug(self, message):
        self.logger.debug(message)

# Usage
struct_logger = structlog.get_logger()
adapter = StructlogAdapter(struct_logger)
log_operation_status(adapter, "Operation", "started")
```

### Can I use it with loguru?

Similar to structlog, you'll need an adapter:

```python
from loguru import logger as loguru_logger

class LoguruAdapter:
    """Adapter for loguru compatibility."""
    
    def __init__(self, loguru_instance):
        self._logger = loguru_instance
    
    def info(self, message):
        self._logger.info(message)
    
    def error(self, message):
        self._logger.error(message)
    
    def debug(self, message):
        self._logger.debug(message)

adapter = LoguruAdapter(loguru_logger)
log_operation_status(adapter, "Task", "completed")
```

## Performance

### Is ALT-logging-utils slower than direct logging?

No significant performance difference. Here's a benchmark:

```python
import timeit

# Direct logging
direct_time = timeit.timeit(
    'logger.info("Starting operation: TestOp")',
    setup='import logging; logger = logging.getLogger()',
    number=100000
)

# ALT-logging-utils
alt_time = timeit.timeit(
    'log_operation_status(logger, "TestOp", "started")',
    setup='import logging; from alt_logging_utils import log_operation_status; logger = logging.getLogger()',
    number=100000
)

# Typical difference: <5% (negligible)
```

### How can I optimize logging performance?

1. **Use appropriate log levels:**
```python
# Don't log at INFO if you only need DEBUG
log_debug_value(logger, "cache_size", len(cache))  # Not INFO
```

2. **Check log level before expensive operations:**
```python
if logger.isEnabledFor(logging.DEBUG):
    expensive_debug_info = calculate_debug_metrics()
    log_debug_value(logger, "metrics", expensive_debug_info)
```

3. **Use lazy formatting:**
```python
# The formatting happens only if DEBUG is enabled
log_debug_value(logger, "result", lambda: f"Computed: {expensive_calculation()}")
```

### Does ALT-logging-utils work with high-volume logging?

Yes, but follow these practices:

1. Use appropriate handlers (e.g., `RotatingFileHandler`)
2. Consider async logging for very high volumes
3. Use batch operations (`log_collection_completed` instead of logging each item)
4. Filter logs appropriately by level

## Troubleshooting

### My logs aren't appearing

Check these common issues:

1. **Logger level:**
```python
# Is your logger level appropriate?
logger.setLevel(logging.DEBUG)  # To see DEBUG messages
```

2. **Handler configuration:**
```python
# Do you have handlers attached?
if not logger.handlers:
    logger.addHandler(logging.StreamHandler())
```

3. **Logger hierarchy:**
```python
# Check parent logger isn't filtering
logging.getLogger().setLevel(logging.DEBUG)
```

### I'm getting "No handlers could be found" warning

Add a basic configuration:
```python
import logging
logging.basicConfig(level=logging.INFO)
```

### How do I debug logging configuration?

```python
import logging.config

# Enable logging debug mode
logging.basicConfig(level=logging.DEBUG)
logging.debug("Debug mode enabled")

# Check logger configuration
logger = logging.getLogger("myapp")
print(f"Logger level: {logger.level}")
print(f"Logger handlers: {logger.handlers}")
print(f"Parent logger: {logger.parent}")
```

### Can I use ALT-logging-utils in a Lambda function?

Yes! It works great in serverless environments:

```python
import logging
from alt_logging_utils import log_initialization, log_operation_status

logger = logging.getLogger()
logger.setLevel(logging.INFO)

def lambda_handler(event, context):
    log_initialization(logger, "Lambda Function",
                      request_id=context.request_id)
    
    log_operation_status(logger, "Processing", "started")
    # Your logic here
    
    return {"statusCode": 200}
```

## Contributing

### How can I contribute to ALT-logging-utils?

See our [Contributing Guide](Contributing) for details. We welcome:
- Bug reports
- Feature requests
- Documentation improvements
- Code contributions

### I found a bug. What should I do?

1. Check [existing issues](https://github.com/avilayani/ALT-logging-utils/issues)
2. Create a new issue with:
   - Python version
   - ALT-logging-utils version
   - Minimal code to reproduce
   - Expected vs actual behavior

### Can I add my own logging functions?

We're open to new functions that:
- Have broad applicability
- Follow existing patterns
- Include tests and documentation
- Don't add dependencies

Submit a PR or open an issue to discuss!

### How do I run the tests locally?

```bash
# Clone the repository
git clone https://github.com/avilayani/ALT-logging-utils.git
cd ALT-logging-utils

# Set up development environment
make setup

# Run tests
make test
```

---

**[← Best Practices](Best-Practices)** | **[Home](Home)** | **[Troubleshooting →](Troubleshooting)**
