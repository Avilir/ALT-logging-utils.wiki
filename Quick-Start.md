# Quick Start Tutorial

Get up and running with ALT-logging-utils in 5 minutes!

## Table of Contents
- [Basic Setup](#basic-setup)
- [Your First Log](#your-first-log)
- [Common Patterns](#common-patterns)
- [Complete Example](#complete-example)
- [Next Steps](#next-steps)

## Basic Setup

### 1. Install the Package

```bash
pip install ALT-logging-utils
```

### 2. Set Up Your Logger

```python
import logging
import sys

# Configure logging (customize as needed)
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[logging.StreamHandler(sys.stdout)]
)

# Create your logger
logger = logging.getLogger(__name__)
```

### 3. Import What You Need

```python
from alt_logging_utils import (
    log_initialization,
    log_test_start,
    log_test_end,
    log_saved_file,
    log_error_with_context,
    log_operation_status
)
```

## Your First Log

Let's start with a simple initialization log:

```python
# Log application startup
log_initialization(logger, "MyApp", "Version 1.0.0 - Development environment")
```

Output:
```
2024-01-15 10:30:45 - __main__ - INFO - ========== Initializing MyApp ==========
2024-01-15 10:30:45 - __main__ - INFO - Version: 1.0.0
2024-01-15 10:30:45 - __main__ - INFO - Environment: development
```

## Common Patterns

### Pattern 1: Test Execution

```python
def test_user_authentication():
    # Mark test start
    log_test_start(logger, "test_user_authentication")
    
    try:
        # Your test code
        user = authenticate("alice@example.com", "password123")
        assert user is not None
        
        # Mark successful completion
        log_test_end(logger, "test_user_authentication", success=True)
        
    except Exception as e:
        # Mark failure
        log_test_end(logger, "test_user_authentication", success=False)
        raise
```

### Pattern 2: File Operations

```python
from pathlib import Path

def save_report(data, filename):
    filepath = Path(f"reports/{filename}")
    
    # Write file
    filepath.write_text(data)
    
    # Log the save operation
    log_saved_file(logger, filepath, size=len(data), level=logging.INFO)
```

### Pattern 3: Error Handling

```python
def process_payment(order_id, amount):
    try:
        # Process payment logic
        payment_gateway.charge(amount)
        
    except Exception as e:
        # Log error with context
        log_error_with_context(
            logger, 
            e, 
            context={
                "order_id": order_id,
                "amount": amount,
                "payment_method": "credit_card",
                "timestamp": datetime.now().isoformat()
            }
        )
        raise
```

### Pattern 4: Operation Status

```python
def backup_database():
    operation = "Database Backup"
    
    # Log start
    log_operation_status(logger, operation, "started")
    
    try:
        # Perform backup
        backup_file = perform_backup()
        
        # Log success with details
        log_operation_status(
            logger, 
            operation, 
            "completed",
            details=f"Backup size: {backup_file.stat().st_size / 1024 / 1024:.1f}MB"
        )
        
    except Exception as e:
        # Log failure
        log_operation_status(logger, operation, "failed", details=str(e))
        raise
```

## Complete Example

Here's a complete example that demonstrates multiple logging utilities:

```python
import logging
import sys
from pathlib import Path
from datetime import datetime
from alt_logging_utils import (
    log_initialization,
    log_configuration,
    log_operation_status,
    log_found_file,
    log_collection_completed,
    log_saved_file,
    log_error_with_context,
    log_debug_value
)

# Set up logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger("data_processor")

class DataProcessor:
    def __init__(self, config):
        # Log initialization
        log_initialization(logger, "DataProcessor", "Version 2.0.0")
        
        # Log configuration
        log_configuration(logger, "DataProcessor",
                         input_dir=config["input_dir"],
                         output_dir=config["output_dir"],
                         batch_size=config.get("batch_size", 1000))
        
        self.config = config
        self.input_dir = Path(config["input_dir"])
        self.output_dir = Path(config["output_dir"])
    
    def process_files(self):
        """Process all CSV files in the input directory."""
        operation = "File Processing"
        
        try:
            # Start operation
            log_operation_status(logger, operation, "started")
            
            # Find input files
            csv_files = list(self.input_dir.glob("*.csv"))
            for file in csv_files:
                log_found_file(logger, file, file.stat().st_size)
            
            log_collection_completed(logger, "CSV Discovery", len(csv_files))
            
            if not csv_files:
                log_operation_status(logger, operation, "completed", 
                                   details="No files to process")
                return
            
            # Process each file
            processed_count = 0
            for file in csv_files:
                try:
                    log_debug_value(logger, "Processing", str(file))
                    
                    # Process file (your logic here)
                    result = self._process_single_file(file)
                    
                    # Save result
                    output_file = self.output_dir / f"processed_{file.name}"
                    output_file.write_text(result)
                    log_saved_file(logger, output_file)
                    
                    processed_count += 1
                    
                except Exception as e:
                    log_error_with_context(logger, e, {
                        "file": str(file),
                        "stage": "file_processing"
                    })
                    # Continue with next file
            
            # Log completion
            log_operation_status(logger, operation, "completed",
                               details=f"Processed {processed_count}/{len(csv_files)} files")
            
        except Exception as e:
            log_operation_status(logger, operation, "failed")
            raise
    
    def _process_single_file(self, file):
        """Process a single file (placeholder for actual logic)."""
        # Your processing logic here
        return f"Processed content of {file.name}"

# Usage
if __name__ == "__main__":
    config = {
        "input_dir": "./data/input",
        "output_dir": "./data/output",
        "batch_size": 100,
        "parallel": True
    }
    
    processor = DataProcessor(config)
    processor.process_files()
```

## Best Practices Summary

1. **Always pass logger instances** - Don't create loggers inside utility functions
2. **Use appropriate log levels** - INFO for important events, DEBUG for details
3. **Provide context for errors** - Include relevant data in error logs
4. **Be consistent** - Use the same patterns throughout your codebase
5. **Don't over-log** - Log meaningful events, not every line of code

## What You've Learned

✅ How to set up basic logging with ALT-logging-utils  
✅ Common logging patterns for different scenarios  
✅ Error handling with context  
✅ Operation status tracking  
✅ File operation logging  

## Next Steps

Ready to dive deeper? Check out:

- 📖 [API Reference](API-Reference) - Detailed function documentation
- 💡 [Usage Examples](Usage-Examples) - More real-world examples
- 🎯 [Best Practices](Best-Practices) - Advanced tips and patterns
- 🔧 [Troubleshooting](Troubleshooting) - Common issues and solutions

---

**[← Installation](Installation)** | **[Home](Home)** | **[API Reference →](API-Reference)**
