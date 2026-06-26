---
description: Check logical consistency and argument flow across the thesis.
---

# /check-argument

Validate logical consistency across the thesis, checking for fallacies, contradictions, unsupported claims, and dropped threads.

## Arguments
- `[scope]` - Optional: `full`, `section X`

## Workflow

### Step 1: Determine Scope
- Default: Full thesis
- Or specific section

### Step 2: Run Argument Editor Checks

#### Claim-Evidence Check
```markdown
## Claim-Evidence Validation

### [SECTION]
| Claim | Evidence | Status |
|-------|----------|--------|
| [claim text] | (Author, Year) | Supported |
| [claim text] | None | Needs evidence |
| [claim text] | (Author, Year) | Overstated |
```

#### Contradiction Check
```markdown
## Contradiction Check

| Location A | Location B | Issue |
|------------|------------|-------|
| §2, para 3 | §5, para 1 | [description] or "None" |
```

#### Fallacy Check
```markdown
## Fallacy Detection

| Location | Fallacy | Description | Fix |
|----------|---------|-------------|-----|
| §3, para 2 | Hasty generalization | One study treated as proof | Add hedging or more evidence |
```

#### Dropped Thread Check
```markdown
## Dropped Threads

| Thread | Raised at | Resolved at | Status |
|--------|-----------|-------------|--------|
| [sub-argument] | §2 | - | Unresolved |
```

### Step 3: Generate Report

```markdown
## Argument Consistency Report: [TITLE]

### Status: [SOUND / X ISSUES]

### Unsupported Claims
[List or "None found"]

### Contradictions
[List or "None found"]

### Fallacies
[List or "None found"]

### Dropped Threads
[List or "None found"]

### Recommendations
1. [Specific fix]
2. [Specific fix]
```

## Success Criteria
- [ ] All claims checked for evidence
- [ ] Contradictions identified
- [ ] Fallacies detected
- [ ] Dropped threads flagged
- [ ] Report generated
