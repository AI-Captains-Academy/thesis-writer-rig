# Claude Code Harness

This directory contains the multi-agent harness for Claude Code.

## Structure

```
.claude/
├── agents/          # 11 specialized agent profiles
├── commands/        # Slash command definitions
├── skills/          # Knowledge base modules (SKILL.md files)
├── resources/       # Patterns and reference materials
└── README.md
```

## Agent Team

The harness coordinates 11 specialized agents organized into four functional areas:

### Research & Structure
- **Topic Analyst** - Break down subjects into research questions
- **Thesis Architect** - Define and validate argument structure (stop-the-line authority)

### Writing
- **Academic Writer** - Craft thesis prose in scholarly voice
- **Section Writer** - Draft individual thesis sections with evidence
- **Citation Manager** - Manage bibliography and citation tracking

### Quality & Consistency
- **Argument Editor** - Track logical consistency and argument flow
- **Format Supervisor** - Verify citation format and standards (quality gate)
- **Academic Reviewer** - Ensure academic integrity and rigor

### Publication & Delivery
- **Literature Researcher** - Find academic sources and check their format
- **Publication Coordinator** - Match publications and prepare submissions
- **Project Coordinator** - Initialize projects and coordinate tasks

## Available Commands

| Command | Purpose |
|---------|---------|
| `/start-thesis` | Set up a new thesis project |
| `/research-topic` | Begin deep research on a subject |
| `/research-symposium` | Multi-agent planning session |
| `/research-question` | Refine the central research question |
| `/new-section` | Add a new thesis section |
| `/add-source` | Add a reference source |
| `/abstract` | Generate or refine the abstract |
| `/analyze-argument` | Analyze argument structure |
| `/check-argument` | Check logical consistency |
| `/check-citations` | Validate citation format |
| `/section-list` | List all sections |
| `/word-count` | Current word/page count |
| `/find-publications` | Find matching publications |
| `/export-pdf` | Generate PDF |
| `/export-html` | Generate HTML preview |
| `/export-all` | Generate all formats |
| `/stuck` | Get help when blocked |

### Command Structure

Each command uses **YAML frontmatter** for metadata:

```markdown
---
description: Brief description of what the command does.
---

# /command-name

Full documentation follows...
```

### Adding New Commands

1. Create `command-name.md` in `.claude/commands/`
2. Include YAML frontmatter with `description` field
3. Use `# /command-name` as the first heading
4. Document arguments, workflow, and success criteria

## Skills Library

- **Citation APA** - APA 7th Edition citation reference
- **Thesis Structure** - Structure frameworks and section targets
- **Academic Voice** - Scholarly writing standards
- **Argument Tracking** - Consistency and fallacy detection
- **Source Evaluation** - CRAAP test and source quality
- **Research Methodology** - Literature review methods
- **Publication Matching** - Venue evaluation and submission
- **Format Export** - PDF/HTML export configuration

## Usage

Commands are invoked using slash syntax:

```
/start-thesis The impact of social media on adolescent cognitive development
/research-topic cognitive load theory
/find-publications
```

Agents are invoked by role:

```
Acting as the Thesis Architect, evaluate the argument structure...
Acting as the Literature Researcher, find sources on [subject]...
```

## Integration with Claude Code

This harness works with Claude Code. The root `CLAUDE.md` file loads this harness configuration.

## License

**License:** MIT (see [/LICENSE](/LICENSE))

## See Also

- `AGENTS.md` for team reference
- `.harness/` for project configuration
