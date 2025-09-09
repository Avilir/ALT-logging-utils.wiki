# Usage Examples

Real-world examples demonstrating ALT-logging-utils in various scenarios.

## Table of Contents

- [Web Applications](#web-applications)
  - [Flask API](#flask-api)
  - [FastAPI Service](#fastapi-service)
  - [Django Views](#django-views)
- [Data Processing](#data-processing)
  - [ETL Pipeline](#etl-pipeline)
  - [Batch Processing](#batch-processing)
  - [Stream Processing](#stream-processing)
- [Testing Frameworks](#testing-frameworks)
  - [Pytest Integration](#pytest-integration)
  - [Unittest Integration](#unittest-integration)
  - [Test Fixtures](#test-fixtures)
- [DevOps & Operations](#devops--operations)
  - [Health Checks](#health-checks)
  - [Deployment Scripts](#deployment-scripts)
  - [Monitoring](#monitoring)
- [Error Handling Patterns](#error-handling-patterns)
  - [Retry Logic](#retry-logic)
  - [Circuit Breaker](#circuit-breaker)
  - [Graceful Degradation](#graceful-degradation)

## Web Applications

### Flask API

Complete Flask application with comprehensive logging:

```python
from flask import Flask, request, jsonify
import logging
from datetime import datetime
from alt_logging_utils import (
    log_initialization,
    log_configuration,
    log_operation_status,
    log_error_with_context,
    log_debug_value
)

app = Flask(__name__)
logger = logging.getLogger(__name__)

# Initialize on startup
@app.before_first_request
def initialize():
    log_initialization(logger, "UserAPI", "Version 1.2.0 - Production environment")
    
    log_configuration(logger, "UserAPI",
                     database_url=app.config.get('DATABASE_URL'),
                     cache_enabled=app.config.get('CACHE_ENABLED', False),
                     rate_limit=app.config.get('RATE_LIMIT', 100))

@app.route('/api/users/<int:user_id>', methods=['GET'])
def get_user(user_id):
    request_id = request.headers.get('X-Request-ID', 'unknown')
    
    try:
        log_operation_status(logger, f"GET /api/users/{user_id}", "started",
                           details=f"Request-ID: {request_id}")
        
        # Fetch user (example)
        user = db.get_user(user_id)
        
        if not user:
            log_operation_status(logger, f"GET /api/users/{user_id}", 
                               "completed", details="User not found")
            return jsonify({"error": "User not found"}), 404
        
        log_operation_status(logger, f"GET /api/users/{user_id}", 
                           "completed", details="User found")
        return jsonify(user)
        
    except Exception as e:
        log_error_with_context(logger, e, {
            "endpoint": f"/api/users/{user_id}",
            "method": "GET",
            "request_id": request_id,
            "user_id": user_id,
            "client_ip": request.remote_addr
        })
        return jsonify({"error": "Internal server error"}), 500

@app.errorhandler(500)
def handle_error(error):
    log_error_with_context(logger, error, {
        "path": request.path,
        "method": request.method,
        "timestamp": datetime.utcnow().isoformat()
    })
    return jsonify({"error": "Internal server error"}), 500
```

### FastAPI Service

Modern async API with structured logging:

```python
from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import JSONResponse
import logging
from typing import Optional
from alt_logging_utils import (
    log_initialization,
    log_operation_status,
    log_error_with_context,
    log_saved_file,
    log_debug_value
)

app = FastAPI()
logger = logging.getLogger("api")

@app.on_event("startup")
async def startup_event():
    log_initialization(logger, "OrderService", 
                      "Version 3.0.0 - 4 workers, async mode enabled")

@app.post("/orders")
async def create_order(order: OrderModel, request: Request):
    operation = "Create Order"
    
    try:
        log_operation_status(logger, operation, "started")
        log_debug_value(logger, "order_items", len(order.items))
        
        # Validate inventory
        for item in order.items:
            if not await check_inventory(item.product_id, item.quantity):
                log_operation_status(logger, operation, "failed",
                                   details=f"Insufficient inventory for {item.product_id}")
                raise HTTPException(status_code=400, 
                                  detail="Insufficient inventory")
        
        # Create order
        order_id = await create_order_record(order)
        
        # Generate invoice
        invoice_path = await generate_invoice(order_id)
        log_saved_file(logger, invoice_path, 
                      metadata={"order_id": order_id})
        
        log_operation_status(logger, operation, "completed",
                           details=f"Order {order_id} created")
        
        return {"order_id": order_id, "status": "created"}
        
    except HTTPException:
        raise
    except Exception as e:
        log_error_with_context(logger, e, {
            "operation": operation,
            "customer_id": order.customer_id,
            "order_total": order.total,
            "payment_method": order.payment_method
        })
        raise HTTPException(status_code=500, detail="Order creation failed")

@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    log_error_with_context(logger, exc, {
        "url": str(request.url),
        "method": request.method,
        "headers": dict(request.headers)
    })
    return JSONResponse(
        status_code=500,
        content={"detail": "Internal server error"}
    )
```

### Django Views

Django view with comprehensive logging:

```python
from django.views import View
from django.http import JsonResponse
from django.core.cache import cache
import logging
from alt_logging_utils import (
    log_operation_status,
    log_error_with_context,
    log_debug_value,
    log_collection_completed
)

logger = logging.getLogger('django.app')

class DataExportView(View):
    def post(self, request):
        export_id = request.POST.get('export_id')
        operation = f"Data Export {export_id}"
        
        try:
            log_operation_status(logger, operation, "started")
            
            # Check cache
            cached_result = cache.get(f"export_{export_id}")
            if cached_result:
                log_debug_value(logger, "cache_hit", True)
                return JsonResponse(cached_result)
            
            # Gather data
            log_operation_status(logger, operation, "gathering_data")
            
            users = User.objects.filter(active=True)
            orders = Order.objects.filter(export_batch=export_id)
            
            log_collection_completed(logger, "Users", users.count())
            log_collection_completed(logger, "Orders", orders.count())
            
            # Process export
            result = process_export(users, orders)
            
            # Cache result
            cache.set(f"export_{export_id}", result, timeout=3600)
            
            log_operation_status(logger, operation, "completed",
                               details=f"Exported {len(result['data'])} records")
            
            return JsonResponse(result)
            
        except Exception as e:
            log_error_with_context(logger, e, {
                "export_id": export_id,
                "user": request.user.username,
                "request_path": request.path
            })
            return JsonResponse({"error": "Export failed"}, status=500)
```

## Data Processing

### ETL Pipeline

Complete ETL pipeline with detailed logging:

```python
import logging
from pathlib import Path
from datetime import datetime
from alt_logging_utils import (
    log_initialization,
    log_configuration,
    log_operation_status,
    log_found_file,
    log_saved_file,
    log_collection_completed,
    log_error_with_context,
    log_debug_value
)

logger = logging.getLogger("etl")

class ETLPipeline:
    def __init__(self, config):
        log_initialization(logger, "ETLPipeline", 
                         f"Pipeline: {config['name']} - Version 2.0.0")
        log_configuration(logger, "ETLPipeline",
                         source_format=config.get('source_format'),
                         destination_type=config.get('destination_type'),
                         batch_size=config.get('batch_size', 1000))
        
        self.config = config
        self.stats = {"extracted": 0, "transformed": 0, "loaded": 0}
    
    def run(self):
        """Execute the complete ETL pipeline."""
        pipeline_start = datetime.now()
        
        try:
            log_operation_status(logger, "ETL Pipeline", "started")
            
            # Extract
            raw_data = self.extract()
            
            # Transform
            transformed_data = self.transform(raw_data)
            
            # Load
            self.load(transformed_data)
            
            # Report statistics
            duration = (datetime.now() - pipeline_start).total_seconds()
            log_operation_status(logger, "ETL Pipeline", "completed",
                               details=f"Duration: {duration:.2f}s, "
                                      f"Records: {self.stats['loaded']}")
            
        except Exception as e:
            log_operation_status(logger, "ETL Pipeline", "failed")
            log_error_with_context(logger, e, {
                "stage": "pipeline",
                "stats": self.stats,
                "duration": (datetime.now() - pipeline_start).total_seconds()
            })
            raise
    
    def extract(self):
        """Extract data from sources."""
        log_operation_status(logger, "Extract Phase", "started")
        
        all_data = []
        source_dir = Path(self.config['source_dir'])
        
        # Find all data files
        for pattern in self.config['file_patterns']:
            files = list(source_dir.glob(pattern))
            for file in files:
                log_found_file(logger, file, file.stat().st_size)
                
                try:
                    data = self.read_file(file)
                    all_data.extend(data)
                    self.stats['extracted'] += len(data)
                    
                except Exception as e:
                    log_error_with_context(logger, e, {
                        "file": str(file),
                        "stage": "extract"
                    })
                    if self.config.get('stop_on_error', False):
                        raise
        
        log_collection_completed(logger, "Extracted Records", 
                               self.stats['extracted'])
        log_operation_status(logger, "Extract Phase", "completed")
        
        return all_data
    
    def transform(self, data):
        """Transform the data."""
        log_operation_status(logger, "Transform Phase", "started")
        
        transformed = []
        errors = 0
        
        for record in data:
            try:
                # Apply transformations
                if self.validate_record(record):
                    transformed_record = self.apply_transformations(record)
                    transformed.append(transformed_record)
                    self.stats['transformed'] += 1
                else:
                    errors += 1
                    log_debug_value(logger, "Invalid record", record)
                    
            except Exception as e:
                errors += 1
                log_error_with_context(logger, e, {
                    "record_id": record.get('id'),
                    "stage": "transform"
                })
        
        log_collection_completed(logger, "Transformed Records", 
                               self.stats['transformed'])
        
        if errors > 0:
            log_operation_status(logger, "Transform Phase", "completed",
                               details=f"Errors: {errors}")
        else:
            log_operation_status(logger, "Transform Phase", "completed")
        
        return transformed
    
    def load(self, data):
        """Load data to destination."""
        log_operation_status(logger, "Load Phase", "started")
        
        batch_size = self.config.get('batch_size', 1000)
        total_batches = (len(data) + batch_size - 1) // batch_size
        
        for i in range(0, len(data), batch_size):
            batch = data[i:i + batch_size]
            batch_num = i // batch_size + 1
            
            log_debug_value(logger, f"Loading batch {batch_num}/{total_batches}", 
                          len(batch))
            
            try:
                self.write_batch(batch)
                self.stats['loaded'] += len(batch)
                
            except Exception as e:
                log_error_with_context(logger, e, {
                    "batch_number": batch_num,
                    "batch_size": len(batch),
                    "stage": "load"
                })
                raise
        
        # Save summary
        summary_file = Path(self.config['output_dir']) / "etl_summary.json"
        self.save_summary(summary_file)
        log_saved_file(logger, summary_file, 
                      metadata={"records": self.stats['loaded']})
        
        log_collection_completed(logger, "Loaded Records", self.stats['loaded'])
        log_operation_status(logger, "Load Phase", "completed")
```

### Batch Processing

Batch processor with progress tracking:

```python
import logging
from concurrent.futures import ThreadPoolExecutor, as_completed
from alt_logging_utils import (
    log_operation_status,
    log_collection_completed,
    log_error_with_context,
    log_debug_value
)

logger = logging.getLogger("batch_processor")

class BatchProcessor:
    def __init__(self, worker_count=4):
        self.worker_count = worker_count
        self.processed = 0
        self.failed = 0
    
    def process_items(self, items, process_func):
        """Process items in parallel batches."""
        operation = "Batch Processing"
        
        log_operation_status(logger, operation, "started",
                           details=f"Items: {len(items)}, Workers: {self.worker_count}")
        
        with ThreadPoolExecutor(max_workers=self.worker_count) as executor:
            # Submit all tasks
            future_to_item = {
                executor.submit(process_func, item): item 
                for item in items
            }
            
            # Process results as they complete
            for future in as_completed(future_to_item):
                item = future_to_item[future]
                
                try:
                    result = future.result()
                    self.processed += 1
                    
                    # Log progress every 100 items
                    if self.processed % 100 == 0:
                        log_debug_value(logger, "Progress", 
                                      f"{self.processed}/{len(items)}")
                    
                except Exception as e:
                    self.failed += 1
                    log_error_with_context(logger, e, {
                        "item_id": getattr(item, 'id', 'unknown'),
                        "worker": "batch_processor"
                    })
        
        # Final summary
        log_collection_completed(logger, "Processed Items", self.processed)
        
        if self.failed > 0:
            log_operation_status(logger, operation, "completed",
                               details=f"Processed: {self.processed}, Failed: {self.failed}")
        else:
            log_operation_status(logger, operation, "completed")
        
        return self.processed, self.failed
```

## Testing Frameworks

### Pytest Integration

Custom pytest fixtures with logging:

```python
import pytest
import logging
from datetime import datetime
from alt_logging_utils import (
    log_test_start,
    log_test_end,
    log_debug_value,
    log_saved_file
)

logger = logging.getLogger("tests")

@pytest.fixture(autouse=True)
def log_test_progress(request):
    """Automatically log test execution."""
    test_name = request.node.name
    test_file = request.node.parent.name
    
    # Log test start
    log_test_start(logger, test_name, test_file)
    start_time = datetime.now()
    
    yield
    
    # Log test end
    duration = (datetime.now() - start_time).total_seconds()
    
    # Check test result
    if hasattr(request.node, 'rep_call'):
        success = request.node.rep_call.passed
    else:
        success = True
    
    log_test_end(logger, test_name, success=success)
    log_debug_value(logger, f"{test_name} duration", f"{duration:.3f}s")

@pytest.fixture
def test_data_generator():
    """Generate test data with logging."""
    def generate(record_count=100):
        log_debug_value(logger, "Generating test data", record_count)
        
        data = []
        for i in range(record_count):
            data.append({
                "id": i,
                "name": f"Test User {i}",
                "email": f"user{i}@test.com",
                "created": datetime.now().isoformat()
            })
        
        return data
    
    return generate

@pytest.fixture
def temp_file_tracker(tmp_path):
    """Track temporary files created during tests."""
    created_files = []
    
    def track_file(filename, content):
        filepath = tmp_path / filename
        filepath.write_text(content)
        created_files.append(filepath)
        log_saved_file(logger, filepath, size=len(content))
        return filepath
    
    yield track_file
    
    # Cleanup
    log_debug_value(logger, "Test files created", len(created_files))
```

### Test Class Example

Complete test class with comprehensive logging:

```python
import unittest
import logging
from pathlib import Path
from alt_logging_utils import (
    log_test_start,
    log_test_end,
    log_operation_status,
    log_debug_value,
    log_error_with_context
)

logger = logging.getLogger("test.integration")

class DatabaseIntegrationTest(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        """Set up test database."""
        log_operation_status(logger, "Test Database Setup", "started")
        
        try:
            cls.db = TestDatabase()
            cls.db.create_schema()
            cls.db.load_fixtures()
            log_operation_status(logger, "Test Database Setup", "completed")
            
        except Exception as e:
            log_operation_status(logger, "Test Database Setup", "failed")
            log_error_with_context(logger, e, {"stage": "setup"})
            raise
    
    def setUp(self):
        """Set up each test."""
        self.test_name = self._testMethodName
        log_test_start(logger, self.test_name, self.__class__.__name__)
    
    def tearDown(self):
        """Clean up after each test."""
        # Determine test result
        success = not hasattr(self, '_outcome') or \
                  all(not error for _, error in self._outcome.errors)
        
        log_test_end(logger, self.test_name, success=success)
    
    def test_user_creation(self):
        """Test creating a new user."""
        log_operation_status(logger, "User Creation", "started")
        
        user_data = {
            "username": "testuser",
            "email": "test@example.com",
            "role": "standard"
        }
        log_debug_value(logger, "User data", user_data)
        
        user = self.db.create_user(**user_data)
        
        self.assertIsNotNone(user.id)
        self.assertEqual(user.username, user_data["username"])
        
        log_operation_status(logger, "User Creation", "completed",
                           details=f"User ID: {user.id}")
    
    def test_bulk_import(self):
        """Test bulk user import."""
        import_size = 1000
        log_operation_status(logger, "Bulk Import Test", "started",
                           details=f"Size: {import_size}")
        
        try:
            users = []
            for i in range(import_size):
                users.append({
                    "username": f"bulk_user_{i}",
                    "email": f"bulk{i}@example.com"
                })
            
            result = self.db.bulk_create_users(users)
            
            self.assertEqual(result.created_count, import_size)
            
            log_operation_status(logger, "Bulk Import Test", "completed",
                               details=f"Created: {result.created_count}")
            
        except Exception as e:
            log_error_with_context(logger, e, {
                "test": "bulk_import",
                "import_size": import_size
            })
            raise
```

## DevOps & Operations

### Health Checks

Service health check with detailed logging:

```python
import logging
from datetime import datetime
from alt_logging_utils import (
    log_operation_status,
    log_debug_value,
    log_error_with_context
)

logger = logging.getLogger("healthcheck")

class HealthChecker:
    def __init__(self, services):
        self.services = services
    
    def check_all(self):
        """Run all health checks."""
        log_operation_status(logger, "Health Check", "started")
        
        results = {
            "status": "healthy",
            "timestamp": datetime.utcnow().isoformat(),
            "services": {}
        }
        
        for service_name, checker in self.services.items():
            try:
                start = datetime.now()
                status = checker()
                duration = (datetime.now() - start).total_seconds()
                
                results["services"][service_name] = {
                    "status": "healthy",
                    "response_time": duration
                }
                
                log_debug_value(logger, f"{service_name} health", "OK", 
                              prefix="[HEALTH] ")
                
            except Exception as e:
                results["services"][service_name] = {
                    "status": "unhealthy",
                    "error": str(e)
                }
                results["status"] = "unhealthy"
                
                log_error_with_context(logger, e, {
                    "service": service_name,
                    "check_type": "health"
                })
        
        status_detail = f"{len([s for s in results['services'].values() if s['status'] == 'healthy'])}/{len(self.services)} healthy"
        log_operation_status(logger, "Health Check", "completed",
                           details=status_detail)
        
        return results
    
    def check_database(self):
        """Check database connectivity."""
        db.execute("SELECT 1")
        return True
    
    def check_cache(self):
        """Check cache service."""
        cache.set("health_check", "ok", timeout=1)
        value = cache.get("health_check")
        if value != "ok":
            raise Exception("Cache read/write failed")
        return True
    
    def check_filesystem(self):
        """Check filesystem access."""
        test_file = Path("/tmp/health_check.txt")
        test_file.write_text("ok")
        test_file.unlink()
        return True
```

### Deployment Script

Deployment automation with comprehensive logging:

```python
import logging
import subprocess
from pathlib import Path
from alt_logging_utils import (
    log_initialization,
    log_operation_status,
    log_saved_file,
    log_error_with_context,
    log_debug_value,
    log_collection_completed
)

logger = logging.getLogger("deploy")

class Deployer:
    def __init__(self, config):
        log_initialization(logger, "Deployment System",
                         f"Version 1.0.0 - Target: {config['environment']}")
        self.config = config
    
    def deploy(self):
        """Execute full deployment."""
        try:
            log_operation_status(logger, "Deployment", "started",
                               details=f"Target: {self.config['environment']}")
            
            # Pre-deployment checks
            self.run_pre_checks()
            
            # Backup current version
            backup_path = self.backup_current()
            
            # Deploy new version
            self.deploy_code()
            
            # Run migrations
            self.run_migrations()
            
            # Restart services
            self.restart_services()
            
            # Post-deployment verification
            self.verify_deployment()
            
            log_operation_status(logger, "Deployment", "completed",
                               details="All steps successful")
            
        except Exception as e:
            log_operation_status(logger, "Deployment", "failed")
            log_error_with_context(logger, e, {
                "environment": self.config['environment'],
                "version": self.config['version']
            })
            
            # Rollback
            self.rollback(backup_path)
            raise
    
    def run_command(self, cmd, description):
        """Run shell command with logging."""
        log_operation_status(logger, description, "started")
        log_debug_value(logger, "Command", cmd)
        
        try:
            result = subprocess.run(cmd, shell=True, capture_output=True, 
                                  text=True, check=True)
            
            log_operation_status(logger, description, "completed")
            return result.stdout
            
        except subprocess.CalledProcessError as e:
            log_error_with_context(logger, e, {
                "command": cmd,
                "return_code": e.returncode,
                "stderr": e.stderr
            })
            raise
```

## Error Handling Patterns

### Retry Logic

Retry mechanism with exponential backoff:

```python
import time
import logging
from functools import wraps
from alt_logging_utils import (
    log_operation_status,
    log_error_with_context,
    log_debug_value
)

logger = logging.getLogger("retry")

def retry_with_logging(max_attempts=3, backoff_factor=2, 
                      exceptions=(Exception,)):
    """Decorator for retry logic with logging."""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            operation = f"{func.__name__}"
            last_exception = None
            
            for attempt in range(max_attempts):
                try:
                    if attempt > 0:
                        wait_time = backoff_factor ** attempt
                        log_debug_value(logger, "Retry wait", f"{wait_time}s")
                        time.sleep(wait_time)
                    
                    log_operation_status(logger, operation, "attempt",
                                       details=f"Attempt {attempt + 1}/{max_attempts}")
                    
                    result = func(*args, **kwargs)
                    
                    if attempt > 0:
                        log_operation_status(logger, operation, "recovered",
                                           details=f"Succeeded on attempt {attempt + 1}")
                    
                    return result
                    
                except exceptions as e:
                    last_exception = e
                    log_error_with_context(logger, e, {
                        "function": operation,
                        "attempt": attempt + 1,
                        "max_attempts": max_attempts,
                        "will_retry": attempt < max_attempts - 1
                    })
            
            log_operation_status(logger, operation, "failed",
                               details="All retry attempts exhausted")
            raise last_exception
        
        return wrapper
    return decorator

# Usage example
@retry_with_logging(max_attempts=3, exceptions=(ConnectionError, TimeoutError))
def fetch_external_data(url):
    """Fetch data from external service."""
    response = requests.get(url, timeout=5)
    response.raise_for_status()
    return response.json()
```

### Circuit Breaker

Circuit breaker pattern with logging:

```python
import logging
from datetime import datetime, timedelta
from enum import Enum
from alt_logging_utils import (
    log_operation_status,
    log_error_with_context,
    log_debug_value
)

logger = logging.getLogger("circuit_breaker")

class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

class CircuitBreaker:
    def __init__(self, failure_threshold=5, recovery_timeout=60, 
                 expected_exception=Exception):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.expected_exception = expected_exception
        
        self.failure_count = 0
        self.last_failure_time = None
        self.state = CircuitState.CLOSED
        
        log_debug_value(logger, "Circuit breaker initialized",
                       f"threshold={failure_threshold}, timeout={recovery_timeout}s")
    
    def call(self, func, *args, **kwargs):
        """Execute function with circuit breaker protection."""
        operation = f"Circuit breaker: {func.__name__}"
        
        if self.state == CircuitState.OPEN:
            if self._should_attempt_reset():
                self.state = CircuitState.HALF_OPEN
                log_operation_status(logger, operation, "half_open",
                                   details="Attempting reset")
            else:
                log_operation_status(logger, operation, "rejected",
                                   details="Circuit open")
                raise Exception("Circuit breaker is OPEN")
        
        try:
            result = func(*args, **kwargs)
            self._on_success()
            return result
            
        except self.expected_exception as e:
            self._on_failure()
            log_error_with_context(logger, e, {
                "circuit_state": self.state.value,
                "failure_count": self.failure_count,
                "threshold": self.failure_threshold
            })
            raise
    
    def _should_attempt_reset(self):
        """Check if we should try to reset the circuit."""
        return (self.last_failure_time and 
                datetime.now() - self.last_failure_time > 
                timedelta(seconds=self.recovery_timeout))
    
    def _on_success(self):
        """Handle successful call."""
        if self.state == CircuitState.HALF_OPEN:
            log_operation_status(logger, "Circuit breaker", "closed",
                               details="Service recovered")
        
        self.failure_count = 0
        self.state = CircuitState.CLOSED
    
    def _on_failure(self):
        """Handle failed call."""
        self.failure_count += 1
        self.last_failure_time = datetime.now()
        
        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN
            log_operation_status(logger, "Circuit breaker", "open",
                               details=f"Threshold reached: {self.failure_count} failures")
```

---

**[← API Reference](API-Reference)** | **[Home](Home)** | **[Best Practices →](Best-Practices)**
