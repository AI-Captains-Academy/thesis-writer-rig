# Git Workflow Guide

## Branch Strategy

```
main
├── draft/v1                 # Major version branches
│   ├── section/intro        # Section-specific work
│   ├── section/litreview    # Section-specific work
│   ├── section/analysis     # Section-specific work
│   └── revision/argument    # Revision passes
├── draft/v2
└── ...
```

### Branch Naming
- `draft/v1`, `draft/v2` — Major drafts
- `section/[name]` — Section-specific work
- `revision/[type]` — Revision passes (argument, citations, style)
- `research/[topic]` — Research and source gathering

## Commit Format

```
type(scope): description

Types:
- research: Research and source gathering
- section: New section content
- argument: Argument changes
- citation: Citation work
- revision: Revision pass
- notes: Annotation updates
- format: Formatting fixes
- docs: Documentation
```

### Examples
```
research(litreview): Add 5 sources on cognitive load theory
section(intro): Draft research question and thesis statement
section(litreview): Complete thematic synthesis paragraph
argument(body): Strengthen evidence in section 3
citation(references): Fix APA format for Jones (2022)
revision(conclusion): Expand implications discussion
format(global): Fix heading hierarchy
```

## Commit Checkpoints

Commit at these natural breakpoints:
- Completed research batch (sources gathered)
- Completed section draft
- Citation format pass
- Argument revision pass
- Before major restructuring
- End of writing session

## Workflow Example

```bash
# Start a new section
git checkout -b section/literature-review

# Write the section
# ... (work with agents) ...

# Commit the draft
git add thesis-cognitive-load.md references/bibliography.md
git commit -m "section(litreview): Draft literature review with 4 sources"

# Continue revising
# ... (revise with agents) ...

# Commit revision
git add thesis-cognitive-load.md
git commit -m "revision(litreview): Tighten synthesis paragraph"

# Merge to draft branch
git checkout draft/v1
git merge section/literature-review
git branch -d section/literature-review
```

## Key Principles

1. **Commit often**: Small, logical commits are better than large ones
2. **Use branches**: Keep main clean for stable drafts
3. **Track sources**: Include bibliography changes in commits
4. **Message clarity**: "section(intro): Draft thesis statement" not "updates"
5. **Research commits**: Commit source-gathering separately from writing
