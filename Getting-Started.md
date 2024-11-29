# Getting Started 🚀

## Prerequisites

Before installing Task Tracker CLI, ensure you have:
- Python 3.10 or higher
- pip (Python package installer)

## Installation Options

### Via pip (Recommended)
```shell
pip install task-tracker-cli
```

### From Source
1. Clone the repository:
```shell
git clone <repository-url>
cd roadmaps-python-task-tracker
```

2. Install in development mode:
```shell
# Install with development dependencies
pip install -e ".[dev]"

# Or install just the application
pip install -e .
```

### Build from Source
```shell
# Install build dependencies
pip install build

# Build the package
python -m build

# Install the built package
pip install dist/task_cli-0.1.0-py3-none-any.whl
```

## First Steps

1. Create your first task:
```shell
task-cli add "My first task"
```

2. List your tasks:
```shell
task-cli list
```

3. Update task status:
```shell
task-cli mark-progress 1
```

## Verifying Installation

To verify that Task Tracker CLI is installed correctly:

1. Check the version (Not implemented yet):
```shell
task-cli --version
```

2. View help information:
```shell
# Run task-cli without parameters to display help
task-cli
```

## Configuration

Task Tracker CLI works out of the box with default settings. However, you can customize:

- Storage location (default: `~/.task-cli/tasks.json`)
- Default task status (default: `todo`)
- Date format (default: ISO format)

## Next Steps
- Read the [User Guide](User-Guide) for detailed usage instructions
- Check out the [Development Guide](Development-Guide) if you want to contribute

## Need Help?

If you encounter any issues during installation or setup:
- Double-check the installation steps above
- Make sure you meet all prerequisites
- Report installation issues on our GitHub repository
