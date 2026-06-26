# AI Harness Directory

This directory contains configuration files that define the project's multi-agent harness.

## Files

### project.json

The project configuration file. Defines project type, settings, and sync configuration.

```json
{
  "projectType": "thesis",
  "settings": {
    "citationStyle": "apa",
    "targetLength": "5-10 pages",
    "academicLevel": "college"
  }
}
```

### schema.json

The unified capability schema. This is the **canonical definition** of what AI assistants can do with your project.

| Section | Purpose |
|---------|---------|
| `projectTypes` | Defines format and plugin per type |
| `capabilities` | What the AI can do (research, write, validate, export) |
| `agents` | Specialized roles available |
| `commands` | Available commands by project type |
| `resources` | File paths for templates, patterns, etc. |

## Best Practices

1. **Keep files in sync**: Changes to capabilities should update all config files
2. **Use schema.json as source**: Other files should derive from, not contradict, the schema
3. **Version together**: Bump schema version when making breaking changes
