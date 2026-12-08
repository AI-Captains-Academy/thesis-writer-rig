---
description: Generate all export formats (PDF, HTML, Markdown) at once.
---

# /export-all

Generate all output formats for the thesis in one pass: PDF, HTML, and clean Markdown.

## Workflow

### Step 1: Run Pre-Export Validation
- Check citations
- Verify structure
- Confirm word count
- Get Format Supervisor approval

### Step 2: Export All Formats

The Publication Coordinator agent runs the exports in sequence:
1. PDF export (via `/export-pdf` workflow)
2. HTML export (via `/export-html` workflow)
3. Markdown export (clean copy with metadata)

### Step 3: Generate Export Report

```markdown
## Export Report: [TITLE]

### Export Date: [YYYY-MM-DD]
### Version: [X.Y]

### Files Generated
| Format | Filename | Size | Pages |
|--------|----------|------|-------|
| PDF | [name].pdf | [X KB] | [Y] |
| HTML | [name].html | [X KB] | - |
| MD | [name].md | [X KB] | - |

### Verification
- [ ] PDF opens and renders correctly
- [ ] HTML displays in browser
- [ ] Page count verified
- [ ] Citations formatted properly

### Delivery Status
All formats ready for delivery.
```

## Success Criteria
- [ ] PDF generated and verified
- [ ] HTML generated and verified
- [ ] Markdown copy created
- [ ] Export report generated
- [ ] All files saved to exports/
