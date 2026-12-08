# Reference Guide

## Commands Reference

### Workflow Commands

| Command | Arguments | Description |
|---------|----------|-------------|
| `/start-thesis` | `[subject]` | Set up a new thesis project |
| `/research-topic` | `[subject]` | Begin deep literature research |
| `/research-symposium` | — | Multi-agent planning session |
| `/research-question` | `[question]` | Refine the central research question |
| `/find-publications` | — | Find matching academic publications |
| `/stuck` | — | Get context-aware help |

### Writing Commands

| Command | Arguments | Description |
|---------|----------|-------------|
| `/new-section` | `[title]` | Add a new thesis section |
| `/add-source` | `[citation]` | Add a reference source |
| `/abstract` | `[action]` | Generate or refine abstract |

### Analysis Commands

| Command | Arguments | Description |
|---------|----------|-------------|
| `/analyze-argument` | `[scope]` | Analyze argument structure |
| `/check-argument` | `[scope]` | Check logical consistency |
| `/check-citations` | `[style]` | Validate citation format |
| `/section-list` | — | List all sections with status |
| `/word-count` | — | Current word/page count |

### Export Commands

| Command | Arguments | Description |
|---------|----------|-------------|
| `/export-pdf` | `[output]` | Generate PDF |
| `/export-html` | — | Generate HTML preview |
| `/export-all` | — | Generate all formats |

## Skills Reference

| Skill | Description | Used By |
|-------|-------------|---------|
| `citation-apa` | APA 7th Edition citation format | Citation Manager, Format Supervisor |
| `thesis-structure` | Thesis structure frameworks | Thesis Architect, Topic Analyst |
| `academic-voice` | Academic writing standards | Academic Writer, Section Writer |
| `argument-tracking` | Argument consistency systems | Argument Editor |
| `source-evaluation` | CRAAP test and source quality | Literature Researcher, Academic Reviewer |
| `research-methodology` | Literature review methods | Literature Researcher, Topic Analyst |
| `publication-matching` | Venue evaluation and submission | Publication Coordinator |
| `format-export` | Export configuration | Publication Coordinator |

## Agents Reference

### Research & Structure

| Agent | Role | Authority |
|-------|------|-----------|
| Topic Analyst | Research question and subtopic decomposition | Domain |
| Thesis Architect | Argument structure validation | **VETO** |

### Writing

| Agent | Role | Authority |
|-------|------|-----------|
| Academic Writer | Scholarly voice and prose | Domain |
| Section Writer | Section drafting with evidence | Domain |
| Citation Manager | Bibliography and citation tracking | Domain |

### Quality & Consistency

| Agent | Role | Authority |
|-------|------|-----------|
| Argument Editor | Logical consistency and flow | Domain |
| Format Supervisor | Citation format and standards | **GATE** |
| Academic Reviewer | Academic integrity and rigor | Domain |

### Publication & Delivery

| Agent | Role | Authority |
|-------|------|-----------|
| Literature Researcher | Source discovery and verification | Domain |
| Publication Coordinator | Venue matching and export | Domain |
| Project Coordinator | Workflow coordination | Workflow |

## Repository Structure

```
thesis-[slug].md             Main thesis document
research-direction.md        Thesis direction from /research-symposium
research/                    Research notes and briefs
  ├── briefs/                Research briefs per topic
  └── notes/                 Working notes
references/                  Source tracking
  └── bibliography.md        Master bibliography
exports/                     Generated outputs
  ├── pdf/                   PDF exports
  ├── html/                  HTML exports
  └── md/                    Markdown exports
templates/                   Outline and brief templates
docs/                        Project documentation
.claude/                     Claude Code harness
  ├── agents/                11 agent profiles
  ├── commands/              17 command definitions
  ├── skills/                8 knowledge modules
  └── resources/patterns/    Pattern references
.harness/                    Project configuration
  ├── project.json           Type, settings
  └── schema.json            Capability definitions
```

## Citation Styles

### APA 7th Edition (Default)
- In-text: `(Smith, 2023)` or `(Smith, 2023, p. 45)` for quotes
- References: `Author, A. A. (2023). Title. Publisher.`
- Reference list: Alphabetical, hanging indent

### MLA 9th Edition
- In-text: `(Smith 45)`
- Works Cited: `Smith, John. Title. Publisher, 2023.`
- Works Cited: Alphabetical

### Chicago 17th Edition
- Footnotes: `1. John Smith, Title (Publisher, 2023), 45.`
- Bibliography: `Smith, John. Title. Publisher, 2023.`
- Bibliography: Alphabetical

## Validation Commands

```bash
npm run validate              # Full validation
npm run validate:citations    # Citation format check
npm run lint:md               # Markdown linting
npm run lint:spell            # Spell check
```
