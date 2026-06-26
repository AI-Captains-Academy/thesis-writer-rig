---
description: Get context-aware help when blocked or unsure what to do next.
---

# /stuck

Analyze the current project state and provide context-aware guidance on what to do next.

## Workflow

### Step 1: Analyze Project State

Read current state:
1. Check thesis file for progress
2. Check bibliography for sources
3. Check research briefs
4. Check git status
5. Check section completion status

### Step 2: Diagnose Blockage

Identify what's blocking progress:

```markdown
## Diagnosis: [THESIS TITLE]

### Current State
- Sections complete: [X]/[Y]
- Word count: [X] words ([Y] pages)
- Sources in bibliography: [Z]
- Last activity: [description]

### Identified Blockage
[Specific description of what's preventing progress]
```

### Step 3: Provide Actionable Guidance

```markdown
## Recommended Next Steps

### Option 1: [Most likely help]
[Specific action to take]
Command: /[relevant command]

### Option 2: [Alternative]
[Specific action to take]
Command: /[relevant command]

### Option 3: [Alternative]
[Specific action to take]
Command: /[relevant command]
```

### Common Blockages and Solutions

| Blockage | Solution |
|----------|----------|
| No sources yet | Run `/research-topic [subject]` |
| Research question too broad | Run `/research-question` to refine |
| Can't structure argument | Run `/research-symposium` for planning |
| Citations messy | Run `/check-citations` |
| Argument feels weak | Run `/check-argument` |
| Don't know where to submit | Run `/find-publications` |
| Need to check length | Run `/word-count` |
| Not sure what sections exist | Run `/section-list` |

## Success Criteria
- [ ] Project state analyzed
- [ ] Blockage identified
- [ ] 2-3 actionable options provided
- [ ] Relevant commands suggested
