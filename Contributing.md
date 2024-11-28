# Contributing Guide 🤝

We're excited that you're interested in contributing to Task Tracker CLI! This document provides guidelines and instructions for contributing to the project.

## Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code.

## How Can I Contribute?

### Reporting Bugs 🐛

1. Check if the bug has already been reported
2. Create a new issue using the bug report template
3. Include:
   - Clear title and description
   - Steps to reproduce
   - Expected vs actual behavior
   - System information

### Suggesting Enhancements ✨

1. Check existing suggestions/issues
2. Create a new issue using the feature request template
3. Include:
   - Clear use case
   - Expected behavior
   - Alternative solutions considered

### Pull Requests 📥

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests
5. Submit pull request

## Development Process

### Setting Up Development Environment

1. Clone the repository:
```shell
git clone <repository-url>
cd roadmaps-python-task-tracker
```

2. Create virtual environment:
```shell
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```shell
pip install -e ".[dev]"
```

### Code Style 📝

We follow these guidelines:
- PEP 8 style guide
- Type hints
- Descriptive variable names
- Comprehensive docstrings

### Testing 🧪

All changes must include tests:
```shell
# Run tests
pytest tests/

# Check coverage
pytest --cov=src/task_cli
```

### Documentation 📚

Update documentation for any changes:
- Code comments
- Docstrings
- README updates
- Wiki updates

## Pull Request Process

1. **Branch Naming**
   - feature/description
   - bugfix/description
   - docs/description

2. **Commit Messages**
   - Clear and descriptive
   - Reference issues
   - Use present tense

3. **Review Process**
   - Code review by maintainers
   - CI checks must pass
   - Documentation updated
   - Tests added/updated

4. **Merge Requirements**
   - Approved by maintainer
   - CI checks passing
   - Documentation complete
   - Tests passing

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
├── docs/
├── README.md
└── pyproject.toml
```

## Communication

### Getting Help
- GitHub Issues
- Discussions board
- Project wiki

### Community
- Be respectful
- Be constructive
- Help others
- Share knowledge

## Recognition

Contributors are recognized in:
- README.md
- CONTRIBUTORS.md
- Release notes

## Additional Resources

- [Development Guide](Development-Guide)
- [Code of Conduct](Code-of-Conduct)
- [Project Roadmap](Roadmap)

Thank you for contributing to Task Tracker CLI! 🎉
