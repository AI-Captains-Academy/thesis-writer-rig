---
description: Find matching academic publications for the thesis.
---

# /find-publications

Find academic publications that match the thesis topic, scope, and level, and prepare submission packages.

## Workflow

### Step 1: Build Thesis Profile

Analyze the thesis to extract:
- Main topic and field
- Keywords and key terms
- Research methodology
- Academic level (college)
- Length and format
- Citation style

### Step 2: Run Publication Coordinator

The Publication Coordinator agent:
1. Searches for journals and publications in the field
2. Evaluates venue scope, audience, and requirements
3. Matches thesis to appropriate venues
4. Prepares submission packages

### Step 3: Generate Publication Match Report

```markdown
## Publication Matching: [TITLE]

### Thesis Profile
- Topic: [main subject]
- Field: [academic discipline]
- Keywords: [3-5 terms]
- Level: [college]
- Length: [X pages / Y words]
- Citation style: [APA/MLA/Chicago]

### Matched Publications

| # | Publication | Type | Scope Match | Requirements | Fit |
|---|-------------|------|-------------|--------------|-----|
| 1 | [Journal name] | Student journal | High | APA, 5-15 pp | Excellent |
| 2 | [Journal name] | Conference proc. | Medium | MLA, abstract req. | Good |
| 3 | [Journal name] | Regional journal | High | Chicago, 8-12 pp | Good |

### Recommended Venues

#### 1. [Publication Name] (Best Match)
- **Why**: [reason for match]
- **Scope**: [publication scope]
- **Requirements**: [submission requirements]
- **Deadline**: [if applicable]
- **URL**: [submission link]

#### 2. [Publication Name]
- **Why**: [reason for match]
- **Scope**: [publication scope]
- **Requirements**: [submission requirements]
- **Deadline**: [if applicable]
- **URL**: [submission link]

#### 3. [Publication Name]
- **Why**: [reason for match]
- **Scope**: [publication scope]
- **Requirements**: [submission requirements]
- **Deadline**: [if applicable]
- **URL**: [submission link]

### Submission Preparation
- [ ] Cover letter drafted
- [ ] Abstract finalized
- [ ] Citations match venue requirements
- [ ] Format matches venue template
```

### Step 4: Prepare Cover Letter

Generate a cover letter for the top-recommended venue:

```markdown
## Cover Letter: [Publication Name]

Dear Editor,

I am pleased to submit my manuscript, "[THESIS TITLE]," 
for consideration in [Publication Name].

[Cover letter content based on thesis and venue]

Thank you for your consideration.

Sincerely,
[Author Name]
```

### Step 5: Report Results

```markdown
## Publication Matching Complete

Venues found: [X]
Strong matches: [Y]
Cover letter: [prepared]

Files created:
  exports/publication-matches.md    Full match report
  exports/cover-letter-[venue].md   Cover letter for top match

What's next?
  /export-pdf    Generate PDF for submission
  /export-all    Generate all formats
```

## Success Criteria
- [ ] Thesis profile analyzed
- [ ] Publications searched and evaluated
- [ ] At least 3 matched venues recommended
- [ ] Cover letter prepared for top match
- [ ] Submission requirements documented
