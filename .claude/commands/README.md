# Thesis Research Commands

These commands are part of the **Thesis Research Harness** multi-agent system.

## License

**License:** MIT (see [/LICENSE](/LICENSE))

## Command Structure

Each command uses **YAML frontmatter** for metadata:

```markdown
---
description: Brief description of what the command does.
---

# /command-name

Full documentation follows...
```

## Commands by Category

### Workflow

| Command | Description |
|---------|-------------|
| `/start-thesis` | Set up a new thesis project |
| `/research-topic` | Begin deep research on a subject |
| `/find-publications` | Find matching academic publications |
| `/stuck` | Get context-aware help when blocked |

### Writing

| Command | Description |
|---------|-------------|
| `/new-section` | Add a new thesis section with structure |
| `/add-source` | Add a reference source to bibliography |
| `/abstract` | Generate or refine the thesis abstract |

### Analysis

| Command | Description |
|---------|-------------|
| `/analyze-argument` | Analyze argument structure |
| `/check-argument` | Check logical consistency |
| `/check-citations` | Validate citation format |
| `/section-list` | List all sections with status |
| `/word-count` | Current word/page count |

### Research Methodology

| Command | Description |
|---------|-------------|
| `/research-symposium` | Convene multi-agent research planning session |
| `/research-question` | Refine the central research question |

### Export

| Command | Description |
|---------|-------------|
| `/export-pdf` | Generate formatted PDF |
| `/export-html` | Generate HTML preview |
| `/export-all` | Generate all formats at once |

## Usage

Commands are invoked in Claude Code with a forward slash:

```
/start-thesis The impact of social media on adolescent cognitive development
/research-topic cognitive load theory
/find-publications
```

## Adding New Commands

1. Create `command-name.md` in this directory
2. Include YAML frontmatter with `description` field
3. Use `# /command-name` as the first heading
4. Document arguments, workflow, and success criteria
