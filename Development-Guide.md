# Development Guide 🛠️

## Setting Up Development Environment

### Prerequisites
- Python 3.10 or higher
- pip (Python package installer)
- Git

### Initial Setup
1. Clone the repository:
```shell
git clone <repository-url>
cd roadmaps-python-task-tracker
```

2. Create a virtual environment:
```shell
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install development dependencies:
```shell
pip install -e ".[dev]"
```

## Project Structure

```
task-tracker-cli/
├── src/
│   └── task_cli/
│       ├── __init__.py
│       ├── __main__.py
│       └── task_cli.py
├── tests/
│   ├── test_task_cli_pytest.py
│   └── test_task_cli_unittests.py
├── README.md
└── pyproject.toml
```

## Testing

### Running Tests

#### Using unittest
```shell
python -m unittest tests/test_task_cli_unittests.py -v
```

#### Using pytest
```shell
# Run basic tests
pytest tests/test_task_cli_pytest.py -v

# Run with coverage
pytest tests/test_task_cli_pytest.py --cov=src/task_cli

# Generate coverage report
pytest tests/test_task_cli_pytest.py --cov=src/task_cli --cov-report=html
```

### Writing Tests

1. Create test files in the `tests/` directory
2. Follow the existing test structure
3. Use appropriate assertions
4. Include both positive and negative test cases

Example test:
```python
def test_add_task():
    task = Task("Test task")
    assert task.description == "Test task"
    assert task.status == "todo"
```

## Code Style

### Guidelines
- Follow PEP 8 style guide
- Use type hints
- Write descriptive docstrings
- Keep functions focused and small

### Using Code Formatters
```shell
# Format code with black
black src/ tests/

# Check types with mypy
mypy src/

# Lint with flake8
flake8 src/ tests/
```

## Building and Distribution

### Building the Package
```shell
python -m build
```

### Creating a Release
1. Update version in `pyproject.toml`
2. Create changelog entry
3. Create git tag
4. Build distribution
5. Upload to PyPI

## Contributing

### Workflow
1. Fork the repository
2. Create a feature branch
3. Make changes
4. Run tests
5. Submit pull request

### Pull Request Guidelines
- Reference related issues
- Include test coverage
- Update documentation
- Follow code style guidelines

## Documentation

The project's documentation is available in multiple formats:

- **API Documentation**: Available on [Read the Docs](https://roadmaps-python-task-tracker.readthedocs.io/)
- **User Guide**: Available in this wiki
- **Source Code Documentation**: Available in docstrings and through Sphinx

### Building Documentation Locally
```shell
# Generate API documentation
pdoc --html src/task_cli

# Build wiki pages
mkdocs build
```

### Documentation Structure
- API Reference
- User Guide
- Development Guide
- Contributing Guide

## Documentation Development

### Documentation Tools
The project uses several tools for documentation:
- **Sphinx** - For generating comprehensive API documentation
- **sphinx-autoapi** - For automatic API documentation generation
- **twine** and **build** - For package building and publishing

### Building Documentation
1. Install documentation dependencies:
```shell
pip install -e ".[docs]"
```

2. Build the documentation:
```shell
cd docs
make html
```

The documentation will be available in `docs/_build/html`.

### Commit Messages
The project follows the Conventional Commits specification. Please refer to the README for detailed commit message guidelines.

## Debugging

### Using debugger
```python
import pdb; pdb.set_trace()
```

### Logging
```python
import logging
logging.debug("Debug message")
```

## Performance Profiling

### Using cProfile
```shell
python -m cProfile -o output.prof script.py
```

### Memory Profiling
```shell
python -m memory_profiler script.py
```

## Security

### Guidelines
- Never store sensitive data in code
- Use secure random for IDs
- Validate all inputs
- Handle errors gracefully

## Release Process

1. Version Bump
   - Update version in `pyproject.toml`
   - Update changelog

2. Testing
   - Run all tests
   - Check coverage
   - Verify documentation

3. Build and Deploy
   - Build distribution
   - Upload to PyPI
   - Create release tag

4. Post-Release
   - Update documentation
   - Announce release
   - Monitor issues
