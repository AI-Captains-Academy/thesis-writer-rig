---
description: List all thesis sections with status and word estimates.
---

# /section-list

List all sections in the thesis with their status, word count estimates, and notes.

## Workflow

### Step 1: Parse Thesis Structure

Read the thesis file and extract all section headings and their content.

### Step 2: Generate Section List

```markdown
## Section List: [TITLE]

### Total Sections: [X]
### Total Words: [Y] (~[Z] pages)
### Target: 5-10 pages

| # | Section | Words | Pages | Status | Notes |
|---|---------|-------|-------|--------|-------|
| 1 | Introduction | [X] | [Y] | Complete | Thesis statement present |
| 2 | Literature Review | [X] | [Y] | In Progress | 3 sources integrated |
| 3 | Analysis | [X] | [Y] | Not Started | - |
| 4 | Conclusion | [X] | [Y] | Not Started | - |

### Status Legend
- **Complete**: Section is drafted and reviewed
- **In Progress**: Section is being written
- **Draft**: Section has content but needs revision
- **Not Started**: Section heading exists only
- **Missing**: Expected section not yet created
```

### Step 3: Identify Missing Sections

Check against expected thesis structure:
- [ ] Introduction present?
- [ ] Literature Review present?
- [ ] Body/Analysis sections present?
- [ ] Conclusion present?
- [ ] References present?

## Success Criteria
- [ ] All sections listed with metadata
- [ ] Word/page counts estimated
- [ ] Missing sections identified
- [ ] Status tracked
