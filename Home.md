# Welcome to ALT-logging-utils Wiki

> Generic logging utilities for consistent log formatting across Python projects.

[![PyPI version](https://badge.fury.io/py/ALT-logging-utils.svg)](https://badge.fury.io/py/ALT-logging-utils)
[![Python Support](https://img.shields.io/pypi/pyversions/ALT-logging-utils.svg)](https://pypi.org/project/ALT-logging-utils/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 🚀 Quick Links

- **[Installation Guide](Installation)** - Get started with ALT-logging-utils
- **[Quick Start Tutorial](Quick-Start)** - Learn the basics in 5 minutes
- **[API Reference](API-Reference)** - Detailed function documentation
- **[Usage Examples](Usage-Examples)** - Real-world implementation patterns
- **[Best Practices](Best-Practices)** - Tips for effective logging
- **[FAQ](FAQ)** - Frequently asked questions
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Contributing](Contributing)** - How to contribute to the project

## 📖 Overview

ALT-logging-utils is a lightweight, zero-dependency Python package that provides standardized logging utilities to help maintain consistency across your projects. It's designed to work with Python's built-in logging module while reducing boilerplate code and enforcing best practices.

### Key Features

- 🎯 **Zero Dependencies** - Uses only Python standard library
- 🔧 **Type-Safe** - Full type hints for better IDE support
- 📊 **100% Test Coverage** - Thoroughly tested for reliability
- 🎨 **Consistent Formatting** - Standardized log output across projects
- 🔌 **Flexible Integration** - Works with any logger instance
- 📝 **Rich Documentation** - Comprehensive guides and examples

### What Problems Does It Solve?

1. **Inconsistent Log Formatting** - Different developers format logs differently
2. **Repetitive Code** - Writing the same logging patterns repeatedly
3. **Poor Log Readability** - Logs that are hard to parse and understand
4. **Missing Context** - Errors logged without sufficient debugging information
5. **Visual Noise** - Important messages lost in cluttered output

## 🏗️ Architecture

ALT-logging-utils follows a simple, modular architecture:

```
┌─────────────────┐
│  Your Logger    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ ALT Functions   │
├─────────────────┤
│ • log_test_*    │
│ • log_saved_*   │
│ • log_error_*   │
│ • log_config    │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│ Formatted Logs  │
└─────────────────┘
```

## 🎯 Use Cases

### Testing & QA
- Clear test execution boundaries
- Test suite progress tracking
- Failure context capture

### File Operations
- File I/O tracking
- Path and size logging
- Operation success/failure

### Application Lifecycle
- Service initialization
- Configuration logging
- Shutdown procedures

### Error Handling
- Contextual error information
- Stack trace enhancement
- Debug value capture

### Operations & DevOps
- Status monitoring
- Performance metrics
- Health checks

## 📚 Learning Path

1. **Beginners**: Start with [Installation](Installation) → [Quick Start](Quick-Start)
2. **Intermediate**: Explore [Usage Examples](Usage-Examples) → [Best Practices](Best-Practices)
3. **Advanced**: Dive into [API Reference](API-Reference) → [Contributing](Contributing)

## 🤝 Community

- **Issues**: [GitHub Issues](https://github.com/avilayani/ALT-logging-utils/issues)
- **Discussions**: [GitHub Discussions](https://github.com/avilayani/ALT-logging-utils/discussions)
- **Contributing**: See our [Contributing Guide](Contributing)

## 📈 Project Status

- **Current Version**: 0.1.0
- **Python Support**: 3.8+
- **Stability**: Beta
- **Active Development**: Yes

## 🙏 Acknowledgments

ALT-logging-utils was created to solve real-world logging challenges encountered across multiple Python projects. Thanks to all contributors and users who help make this tool better!

---

**Need help?** Check the [FAQ](FAQ) or [open an issue](https://github.com/avilayani/ALT-logging-utils/issues/new).
