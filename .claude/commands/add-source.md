---
description: Add a reference source to the bibliography.
---

# /add-source

Add a new reference source to the master bibliography with full metadata and annotation.

## Arguments
- `[citation]` - The source citation (author, title, year, etc.)

## Workflow

### Step 1: Parse Citation

Extract metadata from provided citation:
- Author(s)
- Title
- Year
- Publication/Journal/Publisher
- DOI/URL (if available)
- Type (journal article, book, web source, etc.)

### Step 2: Format per Citation Style

Format the reference entry according to the project's citation style (APA, MLA, or Chicago).

### Step 3: Add to Bibliography

Add formatted entry to `references/bibliography.md`.

### Step 4: Generate Annotation

```markdown
## Source Added: [Author (Year)]

### Formatted Entry (APA)
[Formatted reference]

### Metadata
- Type: [journal article / book / web]
- DOI: [if available]
- Accessed: [date]

### Annotation
[RELEVANCE: Brief note on why this source matters to the thesis]
[KEY FINDING: Main point from source]
```

### Step 5: Report

```markdown
Source added to bibliography:
  [Author (Year)] - [short title]
  Formatted as: [citation style]
  Total sources: [X]

Open each source yourself before you cite it.
```

## Success Criteria
- [ ] Citation metadata extracted
- [ ] Reference formatted per citation style
- [ ] Entry added to bibliography
- [ ] Annotation generated
