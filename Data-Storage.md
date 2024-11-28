# Data Storage 💾

## Overview

Task Tracker CLI uses a simple but effective JSON-based storage system to maintain task data. This document explains the storage structure, location, and how to manage your task data.

## Storage Location

By default, Task Tracker CLI stores its data in:
- Linux/macOS: `~/.task-cli/tasks.json`
- Windows: `%USERPROFILE%\.task-cli\tasks.json`

## Data Structure

### Task Schema
```json
{
    "id": 1,
    "description": "Task description",
    "status": "todo",
    "createdAt": "2024-01-01T10:00:00",
    "updatedAt": "2024-01-01T10:30:00",
    "priority": "medium",
    "tags": ["work", "project"],
    "metadata": {
        "category": "development",
        "deadline": "2024-02-01"
    }
}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| id | Integer | Unique identifier for the task |
| description | String | Task description |
| status | String | Current status (todo/in-progress/done) |
| createdAt | ISO DateTime | Creation timestamp |
| updatedAt | ISO DateTime | Last update timestamp |
| priority | String | Task priority (low/medium/high) |
| tags | Array | List of task tags |
| metadata | Object | Additional task metadata |

## Data Management

### Backup System

Task Tracker CLI automatically creates backups:
1. Before each write operation
2. Daily rolling backups (last 7 days)
3. Weekly backups (last 4 weeks)

### Backup Location
Backups are stored in:
```
~/.task-cli/backups/
├── daily/
│   ├── tasks-2024-01-01.json
│   └── tasks-2024-01-02.json
└── weekly/
    ├── tasks-2024-w01.json
    └── tasks-2024-w02.json
```

## Data Operations

### Export Data
Export your tasks to a custom location:
```shell
task-cli export ~/my-tasks-backup.json
```

### Import Data
Import tasks from a backup or external file:
```shell
task-cli import ~/my-tasks-backup.json
```

### Data Validation
Task Tracker CLI validates:
- JSON structure
- Required fields
- Field types
- Data consistency

## Data Security

### File Permissions
- Data file: read/write for owner only
- Backup directory: read/write for owner only
- Configuration file: read/write for owner only

### Data Integrity
1. Atomic writes using temporary files
2. Checksum verification
3. Backup verification

## Troubleshooting

### Common Issues

1. **Corrupted Data File**
   - Use latest backup
   - Run repair command
   ```shell
   task-cli repair
   ```

2. **Permission Issues**
   - Check file ownership
   - Verify directory permissions
   - Run with appropriate privileges

3. **Missing Data**
   - Check backup files
   - Review operation logs
   - Contact support

## Best Practices

1. **Regular Backups**
   - Export data regularly
   - Keep external backups
   - Test backup restoration

2. **Data Maintenance**
   - Clean up old tasks
   - Archive completed projects
   - Verify data integrity

3. **Storage Management**
   - Monitor disk space
   - Remove unnecessary backups
   - Compress old archives
