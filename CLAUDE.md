# CLAUDE.md

> **Thesis Research Harness** — a multi-agent system for academic research, thesis writing, and publication matching.

This file provides guidance to Claude Code when working with this academic research project.

## Project Overview

This is a **Thesis Research Harness** project. Check `.harness/project.json` for the project configuration. The harness researches a subject, writes a college-level thesis (5-10 pages), and finds similar academic publications for submission.

## Multi-Agent Harness

This project uses an 11-agent team for collaborative academic research and writing. See `AGENTS.md` for the complete team reference.

### Agents as UX

Researchers don't need to learn CLI commands. **Agents handle all research, writing, validation, and publication matching.**

- When a researcher asks to research, the Literature Researcher gathers sources
- When a researcher asks to write, the Academic Writer drafts the thesis
- When a researcher asks to find publications, the Publication Coordinator matches venues

The tools are infrastructure for agents, not interface for humans.

### Harness Location
- **Agents**: `.claude/agents/` - 11 specialized agent profiles
- **Commands**: `.claude/commands/` - Slash command definitions
- **Skills**: `.claude/skills/` - Knowledge base modules
- **Hooks**: `.claude/hooks/` - Hook configurations

### Agent Invocation
```
Acting as the Thesis Architect, evaluate the argument structure of this thesis...
Acting as the Literature Researcher, find sources on [subject]...
```

## Quick Reference

### Capability Schema
See `.harness/schema.json` for full capability definitions.

### Project Configuration
- **Type & Settings**: `.harness/project.json`
- **Templates**: `templates/`
- **Patterns**: `.claude/resources/patterns/`
- **References**: `references/`
- **Research**: `research/`
- **Exports**: `exports/`

---

## Commands

### Workflow
```
/start-thesis [subject]     - Set up a new thesis project
/research-topic [subject]   - Begin deep research on a subject
/find-publications          - Find matching academic publications
/stuck                      - Get help when blocked
```

### Writing
```
/new-section [title]        - Add a new thesis section
/add-source [citation]      - Add a reference source
/abstract                   - Generate or refine the abstract
```

### Analysis
```
/analyze-argument           - Analyze argument structure
/check-argument             - Check logical consistency
/check-citations            - Validate citation format
/section-list               - List all sections
/word-count                 - Current word/page count
```

### Export
```
/export-pdf                 - Generate PDF
/export-html                - Generate HTML preview
/export-all                 - Generate all formats
```

### Research Methodology
```
/research-symposium         - Convene multi-agent research planning session
/research-question          - Refine the central research question
```

---

## Academic Format Reference

### Thesis Structure
```markdown
# [Title]

## Abstract
[150-250 word summary]

## 1. Introduction
[Research question, context, thesis statement]

## 2. Literature Review
[Survey of existing scholarship]

## 3. Methodology
[Research methods and approach]

## 4. Analysis / Body Sections
[Argument development with evidence]

## 5. Discussion
[Interpretation and implications]

## 6. Conclusion
[Summary, limitations, future directions]

## References
[Formatted bibliography]
```

### Citation Styles
- **APA**: `(Author, Year)` in-text; full reference in References
- **MLA**: `(Author Page)` in-text; Works Cited page
- **Chicago**: Footnotes or `(Author Year, Page)`; Bibliography page
- Default: APA 7th edition unless specified

---

## Repository Structure

```
thesis-[slug].md             Main thesis document
research/                    Research notes, source materials
  ├── briefs/                Research briefs per topic
  └── notes/                 Working notes
references/                  Source tracking
  └── bibliography.md        Master bibliography
exports/                     Generated outputs
  ├── pdf/
  ├── html/
  └── md/
templates/                   Outline, abstract, brief templates
docs/                        Project documentation
.harness/                    Project configuration
  ├── project.json           Type, settings
  └── schema.json            Capability definitions
```

---

## Validation

Run validation before finalizing:
```bash
npm run validate              # Full validation
npm run validate:citations    # Citation format check
npm run lint:md               # Markdown linting
npm run lint:spell            # Spell check
```

Pre-commit hooks run automatically on staged files.

---

## Git Workflow

### Branch Strategy
- `main` - Stable drafts only
- `draft/v1`, `draft/v2` - Major versions
- `section/[name]` - Section-specific work
- `revision/[type]` - Revision passes (argument, citations, style)

### Commit Format
```
type(scope): description

Types: research, section, argument, citation, revision, notes, format, docs

Examples:
research(litreview): add 5 new sources on cognitive load
section(intro): draft research question and thesis statement
revision(argument): strengthen evidence in section 3
```

---

## Key Principles

1. **Research before writing**: Run `/research-topic` before drafting
2. **Validate citations**: Run `/check-citations` before finalizing
3. **Check argument flow**: Run `/check-argument` before submission
4. **Match publications early**: Run `/find-publications` during revision
5. **Export often**: Check your work in final format

---

## Optional: Publication Plugins

**The base harness is complete.** All 11 agents, 8 skills, and 16 commands work out of the box. You can start researching immediately with `/start-thesis`.

For enhanced workflows (journal-specific formatting, conference submission), you can optionally install plugins:

```bash
# Journal formatting plugins (future)
/plugin install journal-apa@github.com/example/journal-plugins/apa
```

---

## Publication Integration

This project integrates with academic databases via the Publication Coordinator:
- **arXiv**: Pre-print server matching
- **Google Scholar**: Citation and venue discovery
- **Semantic Scholar**: Topic-based publication matching
- **Crossref**: DOI and metadata verification

See the Publication Coordinator agent for details on publication matching.
