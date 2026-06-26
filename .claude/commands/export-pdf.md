---
description: Generate a formatted PDF from the thesis.
---

# /export-pdf

Generate a formatted PDF from the thesis markdown file.

## Arguments
- `[output]` - Optional: Output filename (default: auto-generated)
- `[options]` - Optional: `draft`, `final`, `anonymous`

## Workflow

### Step 1: Pre-Export Validation
- Check citation format
- Verify title page / header
- Confirm no blocking errors
- Verify word/page count

### Step 2: Prepare Export

Determine settings:
- Title page inclusion
- Citation style formatting
- Font and spacing (12pt, double-spaced)
- Page numbers

### Step 3: Execute Export

#### Using Pandoc (recommended for academic PDF)

```bash
# First-time setup
# Install pandoc and a LaTeX engine

# Export
pandoc thesis-[slug].md -o exports/pdf/[slug].pdf \
  --pdf-engine=xelatex \
  -V geometry:margin=1in \
  -V fontsize=12pt \
  -V linestretch=2 \
  -V titlepage=true
```

#### Using VS Code Markdown to PDF extension

1. Open your `.md` file in VS Code
2. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS)
3. Type "Markdown PDF: Export (pdf)"
4. Choose output location in `exports/pdf/`

### Step 4: Verify Output
- Confirm file created
- Check file size
- Verify page count
- Sample formatting check

### Step 5: Report Results

```markdown
## PDF Export Complete

File: [filename].pdf
Size: [X] KB
Pages: [Y]
Status: Success

Ready for delivery.
```

## Pre-Export Checklist

### Required
- [ ] No citation format errors
- [ ] Title/header present
- [ ] All sections have valid headings
- [ ] Reference list complete

### Recommended
- [ ] Format Supervisor approval
- [ ] Academic Reviewer approval
- [ ] Word count within target

## Success Criteria
- [ ] PDF file created
- [ ] Correct page count
- [ ] Title page present
- [ ] Formatting correct
- [ ] File saved to exports/pdf/
