# Best Practices

Guidelines and recommendations for effective use of ALT-logging-utils.

## Table of Contents

- [General Principles](#general-principles)
- [Logger Management](#logger-management)
- [Log Levels](#log-levels)
- [Performance Considerations](#performance-considerations)
- [Security & Privacy](#security--privacy)
- [Error Handling](#error-handling)
- [Testing with Logs](#testing-with-logs)
- [Production Guidelines](#production-guidelines)
- [Anti-Patterns](#anti-patterns)

## General Principles

### 1. Be Consistent

Use the same logging patterns throughout your codebase:

```python
# Good: Consistent pattern across the application
def process_order(order):
    log_operation_status(logger, "Order Processing", "started", 
                        details=f"Order ID: {order.id}")
    # ... processing ...
    log_operation_status(logger, "Order Processing", "completed")

def process_payment(payment):
    log_operation_status(logger, "Payment Processing", "started",
                        details=f"Payment ID: {payment.id}")
    # ... processing ...
    log_operation_status(logger, "Payment Processing", "completed")
```

### 2. Log at Boundaries

Focus logging at system boundaries and important transitions:

```python
# Good: Log at service boundaries
class UserService:
    def create_user(self, user_data):
        # Log API entry
        log_operation_status(logger, "UserService.create_user", "started")
        
        try:
            # Internal methods don't need logging
            validated_data = self._validate(user_data)
            user = self._save_to_db(validated_data)
            
            # Log API exit
            log_operation_status(logger, "UserService.create_user", "completed",
                               details=f"User ID: {user.id}")
            return user
            
        except Exception as e:
            log_error_with_context(logger, e, {"method": "create_user"})
            raise
```

### 3. Provide Context

Always include relevant context in your logs:

```python
# Bad: No context
logger.error("Operation failed")

# Good: Rich context
log_error_with_context(logger, e, {
    "user_id": user.id,
    "operation": "password_reset",
    "ip_address": request.remote_addr,
    "timestamp": datetime.utcnow().isoformat()
})
```

## Logger Management

### Logger Hierarchy

Organize loggers hierarchically to control log output:

```python
# app/services/user.py
logger = logging.getLogger("app.services.user")

# app/services/payment.py
logger = logging.getLogger("app.services.payment")

# app/api/v1/endpoints.py
logger = logging.getLogger("app.api.v1")
```

### Logger Configuration

Configure loggers appropriately for each environment:

```python
# config/logging.py
import logging.config

LOGGING_CONFIG = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'standard': {
            'format': '%(asctime)s [%(levelname)s] %(name)s: %(message)s'
        },
        'detailed': {
            'format': '%(asctime)s [%(levelname)s] %(name)s %(funcName)s:%(lineno)d: %(message)s'
        }
    },
    'handlers': {
        'console': {
            'class': 'logging.StreamHandler',
            'level': 'INFO',
            'formatter': 'standard',
            'stream': 'ext://sys.stdout'
        },
        'file': {
            'class': 'logging.handlers.RotatingFileHandler',
            'level': 'DEBUG',
            'formatter': 'detailed',
            'filename': 'app.log',
            'maxBytes': 10485760,  # 10MB
            'backupCount': 5
        }
    },
    'loggers': {
        'app': {
            'level': 'DEBUG',
            'handlers': ['console', 'file'],
            'propagate': False
        },
        'app.services': {
            'level': 'INFO',
            'handlers': ['file'],
            'propagate': True
        }
    }
}

logging.config.dictConfig(LOGGING_CONFIG)
```

### Logger Injection

Pass loggers explicitly rather than creating them in functions:

```python
# Bad: Creating logger inside function
def process_data(data):
    logger = logging.getLogger(__name__)  # Don't do this
    log_operation_status(logger, "Processing", "started")

# Good: Accept logger as parameter
def process_data(data, logger):
    log_operation_status(logger, "Processing", "started")

# Better: Use class with logger
class DataProcessor:
    def __init__(self, logger):
        self.logger = logger
    
    def process(self, data):
        log_operation_status(self.logger, "Processing", "started")
```

## Log Levels

### Choosing the Right Level

Use appropriate log levels for different scenarios:

```python
# DEBUG: Detailed information for diagnosing problems
log_debug_value(logger, "cache_hit_rate", 0.85)
log_debug_value(logger, "query_plan", query.explain())

# INFO: General informational messages
log_operation_status(logger, "Server", "started")
log_saved_file(logger, "report.pdf", level=logging.INFO)

# WARNING: Something unexpected but not critical
if retry_count > 3:
    logger.warning(f"High retry count: {retry_count}")

# ERROR: Error conditions that should be investigated
log_error_with_context(logger, exception, context)

# CRITICAL: System is in serious trouble
if not database_connection:
    logger.critical("Database connection lost - system unusable")
```

### Dynamic Level Adjustment

Allow runtime log level changes:

```python
class ServiceConfig:
    def __init__(self):
        self.logger = logging.getLogger("service")
    
    def set_debug_mode(self, enabled):
        """Toggle debug logging at runtime."""
        if enabled:
            self.logger.setLevel(logging.DEBUG)
            log_operation_status(self.logger, "Debug Mode", "enabled")
        else:
            self.logger.setLevel(logging.INFO)
            log_operation_status(self.logger, "Debug Mode", "disabled")
```

## Performance Considerations

### 1. Avoid String Formatting in Hot Paths

```python
# Bad: String formatting happens even if DEBUG is disabled
log_debug_value(logger, "result", f"Processed {len(items)} items in {time.time() - start}s")

# Better: Use lazy evaluation
if logger.isEnabledFor(logging.DEBUG):
    log_debug_value(logger, "result", f"Processed {len(items)} items in {time.time() - start}s")
```

### 2. Batch Operations

Log collections efficiently:

```python
# Bad: Logging each item
for item in large_collection:
    log_debug_value(logger, "Processing", item.id)
    process(item)

# Good: Log summary
log_collection_completed(logger, "Processing", len(large_collection))
```

### 3. Async Logging

For high-throughput applications, consider async logging:

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

class AsyncLogger:
    def __init__(self, logger):
        self.logger = logger
        self.executor = ThreadPoolExecutor(max_workers=1)
    
    async def log_operation_async(self, operation, status, details=None):
        """Log operation without blocking."""
        loop = asyncio.get_event_loop()
        await loop.run_in_executor(
            self.executor,
            log_operation_status,
            self.logger, operation, status, details
        )
```

## Security & Privacy

### 1. Sanitize Sensitive Data

Never log sensitive information:

```python
# Bad: Logging sensitive data
log_debug_value(logger, "user_password", user.password)
log_error_with_context(logger, e, {"credit_card": payment.card_number})

# Good: Sanitize or exclude sensitive data
log_debug_value(logger, "user_email", mask_email(user.email))
log_error_with_context(logger, e, {
    "user_id": user.id,
    "payment_method": payment.method,
    "last_four": payment.card_number[-4:]  # Only last 4 digits
})

def mask_email(email):
    """Mask email for logging: u***@example.com"""
    local, domain = email.split('@')
    return f"{local[0]}***@{domain}"
```

### 2. PII Handling

Create helpers for handling personally identifiable information:

```python
class SafeLogger:
    def __init__(self, logger, pii_fields=None):
        self.logger = logger
        self.pii_fields = pii_fields or ['email', 'phone', 'ssn', 'password']
    
    def sanitize_context(self, context):
        """Remove or mask PII from context."""
        safe_context = {}
        for key, value in context.items():
            if key.lower() in self.pii_fields:
                safe_context[key] = "***REDACTED***"
            else:
                safe_context[key] = value
        return safe_context
    
    def log_error_safely(self, error, context):
        """Log error with sanitized context."""
        safe_context = self.sanitize_context(context)
        log_error_with_context(self.logger, error, safe_context)
```

## Error Handling

### 1. Log Errors Once

Avoid duplicate error logging:

```python
# Bad: Logging the same error multiple times
def process_order(order):
    try:
        validate_order(order)
    except ValidationError as e:
        log_error_with_context(logger, e, {"order_id": order.id})
        raise  # Error will be logged again up the stack

# Good: Log at the highest level that has context
def api_endpoint():
    try:
        result = process_order(order)
        return success_response(result)
    except Exception as e:
        log_error_with_context(logger, e, {
            "endpoint": "/api/orders",
            "method": "POST",
            "order_id": order.id
        })
        return error_response(e)
```

### 2. Error Context Hierarchy

Add context as errors propagate:

```python
class OrderProcessor:
    def process_batch(self, orders):
        failed_orders = []
        
        for order in orders:
            try:
                self.process_single(order)
            except Exception as e:
                # Add batch-level context
                log_error_with_context(logger, e, {
                    "batch_id": self.batch_id,
                    "order_id": order.id,
                    "order_position": orders.index(order)
                })
                failed_orders.append(order.id)
        
        if failed_orders:
            log_operation_status(logger, "Batch Processing", "completed",
                               details=f"Failed orders: {len(failed_orders)}")
```

## Testing with Logs

### 1. Capture Logs in Tests

```python
import pytest
import logging
from alt_logging_utils import log_operation_status

@pytest.fixture
def capture_logs():
    """Fixture to capture log messages in tests."""
    import logging
    
    class LogCapture:
        def __init__(self):
            self.records = []
            self.handler = logging.Handler()
            self.handler.emit = self.records.append
        
        def __enter__(self):
            logging.root.addHandler(self.handler)
            return self
        
        def __exit__(self, *args):
            logging.root.removeHandler(self.handler)
        
        def contains(self, message):
            return any(message in record.getMessage() 
                      for record in self.records)
    
    return LogCapture()

def test_operation_logging(capture_logs):
    logger = logging.getLogger("test")
    
    with capture_logs as logs:
        log_operation_status(logger, "Test Op", "completed")
        
    assert logs.contains("Test Op")
    assert logs.contains("completed")
```

### 2. Mock Logging in Unit Tests

```python
from unittest.mock import Mock, patch

def test_error_handling():
    mock_logger = Mock()
    
    # Test that error is logged with correct context
    error = ValueError("Test error")
    context = {"user_id": 123}
    
    with patch('alt_logging_utils.log_error_with_context') as mock_log:
        # Code that triggers error logging
        try:
            raise error
        except Exception as e:
            log_error_with_context(mock_logger, e, context)
        
        # Verify logging was called correctly
        mock_log.assert_called_once_with(mock_logger, error, context)
```

## Production Guidelines

### 1. Structured Logging

For production environments, consider structured logging:

```python
import json
import logging

class StructuredFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            'timestamp': self.formatTime(record),
            'level': record.levelname,
            'logger': record.name,
            'message': record.getMessage(),
            'module': record.module,
            'function': record.funcName,
            'line': record.lineno
        }
        
        # Add extra fields
        if hasattr(record, 'context'):
            log_data['context'] = record.context
        
        return json.dumps(log_data)

# Usage
handler = logging.StreamHandler()
handler.setFormatter(StructuredFormatter())
logger.addHandler(handler)
```

### 2. Log Aggregation

Design logs for aggregation systems:

```python
class MetricsLogger:
    def __init__(self, logger):
        self.logger = logger
    
    def log_metric(self, metric_name, value, tags=None):
        """Log metrics in a format suitable for aggregation."""
        log_data = {
            'metric': metric_name,
            'value': value,
            'timestamp': datetime.utcnow().isoformat(),
            'tags': tags or {}
        }
        
        # Use INFO level for metrics
        self.logger.info(f"METRIC: {json.dumps(log_data)}")

# Usage
metrics = MetricsLogger(logger)
metrics.log_metric('api.response_time', 0.125, {
    'endpoint': '/api/users',
    'method': 'GET',
    'status': 200
})
```

### 3. Log Rotation

Configure appropriate log rotation:

```python
from logging.handlers import RotatingFileHandler, TimedRotatingFileHandler

# Size-based rotation
size_handler = RotatingFileHandler(
    'app.log',
    maxBytes=50*1024*1024,  # 50MB
    backupCount=10
)

# Time-based rotation
time_handler = TimedRotatingFileHandler(
    'app.log',
    when='midnight',
    interval=1,
    backupCount=30
)
```

## Anti-Patterns

### 1. ❌ Don't Log Everything

```python
# Bad: Over-logging
def calculate_total(items):
    log_debug_value(logger, "calculate_total called", True)
    total = 0
    for i, item in enumerate(items):
        log_debug_value(logger, f"Processing item {i}", item.price)
        total += item.price
        log_debug_value(logger, f"Running total", total)
    log_debug_value(logger, "calculate_total returning", total)
    return total

# Good: Log meaningful events
def calculate_total(items):
    total = sum(item.price for item in items)
    if len(items) > 1000:  # Only log for large operations
        log_debug_value(logger, "Large calculation", 
                       f"{len(items)} items, total: {total}")
    return total
```

### 2. ❌ Don't Use Print Statements

```python
# Bad: Using print instead of logging
def debug_function():
    print(f"Debug: value = {value}")  # Don't do this
    
# Good: Use proper logging
def debug_function():
    log_debug_value(logger, "value", value)
```

### 3. ❌ Don't Create Logger Singletons

```python
# Bad: Global logger singleton
_logger = None

def get_logger():
    global _logger
    if _logger is None:
        _logger = logging.getLogger("app")
    return _logger

# Good: Create loggers in modules
logger = logging.getLogger(__name__)
```

### 4. ❌ Don't Format Errors as Strings

```python
# Bad: Losing stack trace
try:
    risky_operation()
except Exception as e:
    logger.error(f"Operation failed: {str(e)}")  # Stack trace lost

# Good: Preserve exception information
try:
    risky_operation()
except Exception as e:
    log_error_with_context(logger, e, {"operation": "risky_operation"})
```

---

**[← Usage Examples](Usage-Examples)** | **[Home](Home)** | **[FAQ →](FAQ)**
