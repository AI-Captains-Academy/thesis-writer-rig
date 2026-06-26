---
description: Analyze the argument structure of the thesis.
---

# /analyze-argument

Perform a comprehensive analysis of the thesis argument structure, evaluating claim placement, evidence support, and logical flow.

## Arguments
- `[scope]` - Optional: `full`, `section X`, `intro`, `body`, `conclusion`

## Workflow

### Step 1: Determine Scope
- Default: Full thesis
- Or specific section/area

### Step 2: Run Thesis Architect Analysis

#### Structure Check
```markdown
## Argument Structure Analysis

### Overall Assessment
[PASS / NEEDS WORK / MAJOR REVISION]

### Section Breakdown
| Section | Target Pages | Actual Pages | Status |
|---------|-------------|--------------|--------|
| Introduction | 1 | X | [OK/Short/Long] |
| Literature Review | 1.5 | X | [OK/Short/Long] |
| Body | 4 | X | [OK/Short/Long] |
| Conclusion | 1 | X | [OK/Short/Long] |

### Claim Placement
| Claim | Target Section | Actual Section | Status |
|-------|---------------|----------------|--------|
| Primary argument | Body §1 | §X | [OK/Misplaced] |
| Supporting claim | Body §2 | §X | [OK/Misplaced] |

### Thesis Statement Check
- [ ] Present in introduction
- [ ] Arguable and specific
- [ ] Restated in conclusion (new words)
- [ ] Supported by body sections
```

### Step 3: Run Argument Editor Analysis

#### Logical Flow Check
```markdown
## Logical Flow Analysis

### Chain of Reasoning
1. [Premise] → Section [X] → [Status]
2. [Intermediate claim] → Section [Y] → [Status]
3. [Conclusion] → Section [Z] → [Status]

### Fallacy Check
| Location | Fallacy Type | Severity | Recommendation |
|----------|-------------|----------|----------------|
| §3, para 2 | None | - | - |

### Consistency Check
- [ ] No contradictions between sections
- [ ] Terms used consistently
- [ ] Counter-arguments addressed
```

### Step 4: Generate Report

```markdown
## Argument Analysis: [TITLE]

### Status: [SOUND / X ISSUES]

### Structure Issues
[List or "None found"]

### Logic Issues
[List or "None found"]

### Recommendations
1. [Specific adjustment]
2. [Specific adjustment]
```

## Success Criteria
- [ ] All sections analyzed
- [ ] Claim placement validated
- [ ] Logical flow checked
- [ ] Fallacies identified
- [ ] Report generated
