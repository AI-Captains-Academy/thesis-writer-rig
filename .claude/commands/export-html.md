---
description: Generate an HTML preview of the thesis.
---

# /export-html

Generate an HTML preview of the thesis for web-based reading and sharing.

## Workflow

### Step 1: Pre-Export Validation
- Check markdown structure
- Verify headings hierarchy
- Confirm citations render properly

### Step 2: Execute Export

The Publication Coordinator agent runs the export.

```bash
# Using pandoc
pandoc thesis-[slug].md -o exports/html/[slug].html \
  --standalone \
  --metadata title="[Thesis Title]"
```

### Step 3: Verify Output
- Confirm file created
- Check rendering in browser
- Verify navigation links
- Test print-friendly view

### Step 4: Report Results

```markdown
## HTML Export Complete

File: [filename].html
Size: [X] KB
Status: Success

Ready for web sharing.
```

## Success Criteria
- [ ] HTML file created
- [ ] Renders correctly in browser
- [ ] Headings create navigation
- [ ] Citations formatted
- [ ] File saved to exports/html/
