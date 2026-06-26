---
description: Calculate current word count and page estimate.
---

# /word-count

Estimate the current word count and page count of the thesis.

## Workflow

### Step 1: Count Words

Read the thesis file and count total words (excluding markdown syntax, headings, and reference list).

### Step 2: Estimate Pages

- Standard: 250-300 words per page (double-spaced, 12pt)
- Calculate: words / 275 = estimated pages

### Step 3: Section Breakdown

```markdown
## Word Count: [TITLE]

### Total Words: [X]
### Estimated Pages: [Y]
### Target: 5-10 pages
### Status: [Within range / Under / Over]

### Section Breakdown
| Section | Words | % of Total | Target |
|---------|-------|------------|--------|
| Introduction | [X] | [Y]% | ~15% |
| Literature Review | [X] | [Y]% | ~20% |
| Body/Analysis | [X] | [Y]% | ~45% |
| Conclusion | [X] | [Y]% | ~15% |
| Abstract | [X] | [Y]% | ~5% |

### References
- Sources cited: [X]
- Bibliography entries: [Y]

### Recommendations
1. [If under target: "Expand [section] to reach target"]
2. [If over target: "Trim [section] to fit target"]
3. [If within range: "Length is on target"]
```

## Success Criteria
- [ ] Total word count calculated
- [ ] Page estimate generated
- [ ] Section breakdown provided
- [ ] Status relative to target reported
