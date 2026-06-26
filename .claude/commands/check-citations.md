---
description: Validate citation format and bibliography consistency.
---

# /check-citations

Validate all citations in the thesis for format compliance, reference list completeness, and consistency.

## Arguments
- `[style]` - Optional: `apa`, `mla`, `chicago` (uses project default if not specified)

## Workflow

### Step 1: Determine Citation Style
- Default: Style from `.harness/project.json` (APA)
- Or style specified as argument

### Step 2: Run Format Supervisor Validation

#### In-Text Citation Check
```markdown
## In-Text Citation Validation

### [CITATION STYLE]

| Location | Citation | Issue |
|----------|----------|-------|
| §1, para 2 | (Smith, 2023) | OK |
| §3, para 1 | (Jones) | Missing year |
| §4, para 3 | (Brown et al., 2021, p. 45) | OK |
```

#### Reference List Check
```markdown
## Reference List Validation

### Entries: [X]
### Cited in text: [Y]
### Uncited entries: [Z]

| Reference | Issue |
|-----------|-------|
| Smith, J. (2023). Title... | OK |
| Jones, A. (2022). Title... | Not cited in text |
| [missing] | Cited as (Wilson, 2020) but not in list |
```

#### Format Consistency Check
```markdown
## Format Consistency

- [ ] All in-text citations follow [style] format
- [ ] All reference entries follow [style] format
- [ ] Alphabetical order correct
- [ ] Hanging indent applied (if required)
- [ ] DOIs included where available
- [ ] Italicization correct (books, journals)
```

### Step 3: Generate Report

```markdown
## Citation Validation: [TITLE]

### Citation Style: [APA / MLA / Chicago]
### Status: [PASS / X ERRORS]

### Errors Found
1. [Location]: [issue] → [fix]
2. [Location]: [issue] → [fix]

### Warnings
1. [non-breaking issue]

### Statistics
- In-text citations: [X]
- Reference entries: [Y]
- Uncited entries: [Z]
- Missing references: [W]

### Ready for Export: [YES / NO]
```

## Success Criteria
- [ ] All in-text citations checked
- [ ] Reference list validated
- [ ] Uncited entries flagged
- [ ] Missing references identified
- [ ] Format consistency verified
- [ ] Report generated
