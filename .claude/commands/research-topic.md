---
description: Begin deep literature research on a subject.
---

# /research-topic

Begin deep literature research on a subject, gathering sources, identifying themes, and mapping the scholarly landscape.

## Arguments
- `[subject]` - The subject to research (uses thesis subject if not provided)

## Workflow

### Step 1: Determine Research Scope
- Default: Subject from thesis project
- Or specific subject provided as argument
- Identify key search terms and subtopics

### Step 2: Run Literature Researcher

The Literature Researcher agent:
1. Develops search strategy with key terms
2. Searches academic databases and sources
3. Evaluates sources with CRAAP test
4. Selects 5-8 quality sources
5. Identifies themes and gaps in literature

### Step 3: Generate Research Brief

```markdown
## Research Brief: [SUBJECT]

### Search Strategy
- Key terms: [list]
- Sources reviewed: [X]
- Sources selected: [Y]

### Key Themes Identified
1. [Theme 1] - [description]
2. [Theme 2] - [description]
3. [Theme 3] - [description]

### Sources Found
| Source | Type | Year | Relevance |
|--------|------|------|-----------|
| [Author (Year)] | Journal article | [year] | High |
| [Author (Year)] | Book | [year] | Medium |

### Literature Gaps
1. [Gap description]
2. [Gap description]

### Suggested Research Question
[Refined question based on findings]
```

### Step 4: Update Bibliography

All discovered sources are added to `references/bibliography.md` by the Citation Manager.

### Step 5: Report Results

```markdown
## Research Complete: [SUBJECT]

Sources found: [X]
Quality sources selected: [Y]
Key themes: [list]
Literature gaps: [list]

Files updated:
  research/briefs/[slug].md    Research brief
  references/bibliography.md   Updated bibliography

Open each source yourself before you cite it.

What's next?
  /new-section [title]     Start writing with evidence
  /analyze-argument         Check your argument structure
  /find-publications        Find matching journals
```

## Success Criteria
- [ ] Search strategy documented
- [ ] Sources evaluated for quality
- [ ] Research brief generated
- [ ] Bibliography updated
- [ ] Themes and gaps identified
