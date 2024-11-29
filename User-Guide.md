# User Guide 📖

## Basic Commands

### Task Creation
```shell
# Add a new task
task-cli add "Complete the project documentation"

# Add a task with priority
task-cli add "Urgent bug fix" --priority high
```

### Task Listing
```shell
# List all tasks
task-cli list

# List by status
task-cli list todo
task-cli list in-progress
task-cli list done

# List with filters
task-cli list --priority high #TODO: Feature is not yet implemented
task-cli list --created-after 2024-01-01 #TODO: Feature is not yet implemented
```

### Task Updates
```shell
# Edit description
task-cli edit <task-id> "Updated description"

# Update status
task-cli mark-todo <task-id>
task-cli mark-progress <task-id>
task-cli mark-done <task-id>

# Remove a task
task-cli rm <task-id>
# or
task-cli remove <task-id>
```

## Advanced Usage

### Task Details
```shell
# View detailed information about a task
task-cli show <task-id> #TODO: Feature is not yet implemented

# View task history
task-cli history <task-id> #TODO: Feature is not yet implemented
```

### Batch Operations
```shell
# Mark multiple tasks as done
task-cli mark-done 1 2 3 #TODO: Feature is not yet implemented

# Delete multiple tasks
task-cli delete 1 2 3 #TODO: Feature is not yet implemented
```

### Data Management
```shell
# Export tasks to JSON
task-cli export tasks.json #TODO: Feature is not yet implemented

# Import tasks from JSON
task-cli import tasks.json #TODO: Feature is not yet implemented

# Backup tasks
task-cli backup #TODO: Feature is not yet implemented
```

## Tips and Tricks

### Using Filters #TODO: Feature is not yet implemented
- Filter by date range: `task-cli list --from 2024-01-01 --to 2024-01-31`
- Filter by priority: `task-cli list --priority high`
- Filter by keyword: `task-cli list --search "bug"`

### Customizing Output #TODO: Feature is not yet implemented
- JSON format: `task-cli list --format json`
- Table format: `task-cli list --format table`
- Ticket format: `task-cli list --format ticket`


## Common Issues

### Task Not Found
If you get a "Task not found" error:
1. Check if the task ID is correct
2. Use `task-cli list` to see all available tasks
3. Ensure you're using the correct task ID

### Permission Issues
If you encounter permission errors:
1. Check if the storage directory exists
2. Verify file permissions
3. Run with appropriate privileges if needed

### Data File Issues
If the data file becomes corrupted:
1. Check the backup file
2. Use `task-cli repair` to attempt repair
3. Contact support if issues persist

## Best Practices

1. **Regular Backups**
   - Use `task-cli backup` regularly
   - Keep backups in a safe location
   - Test backup restoration periodically

2. **Task Organization**
   - Use clear, descriptive task names
   - Update task status regularly
   - Add relevant details when creating tasks

3. **Maintenance**
   - Clean up completed tasks periodically
   - Archive old tasks
   - Keep the task list manageable

## Getting Help

- Use `task-cli` for command overview #TODO: Feature is not yet implemented
- Use `task-cli <command>` for specific command help #TODO: Feature is not yet implemented
- Visit our [Troubleshooting](Troubleshooting) page
- Check our [FAQ](FAQ) for common questions
