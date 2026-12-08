---
name: format-export
harnessId: thesis:format-export
description: |
  This skill provides export configuration and format conversion guidance
  for thesis delivery. Covers PDF generation, HTML export, Markdown cleanup,
  academic formatting standards, and export verification.

  Use when: exporting thesis to PDF or HTML, configuring academic format
  settings, or verifying export quality.
---

# Format Export Skill

## Invocation Triggers
Apply this skill when:
- Exporting thesis to PDF or HTML
- Configuring academic format settings
- Verifying export quality
- Preparing submission-ready documents

## PDF Export

### Pandoc Configuration

#### Standard Academic PDF
```bash
pandoc thesis-[slug].md -o exports/pdf/[slug].pdf \
  --pdf-engine=xelatex \
  -V geometry:margin=1in \
  -V fontsize=12pt \
  -V linestretch=2 \
  -V mainfont="Times New Roman" \
  --number-sections \
  -V toc-title="Table of Contents" \
  --toc
```

#### With Title Page
```bash
pandoc thesis-[slug].md -o exports/pdf/[slug].pdf \
  --pdf-engine=xelatex \
  -V geometry:margin=1in \
  -V fontsize=12pt \
  -V linestretch=2 \
  -V title="[Thesis Title]" \
  -V author="[Author Name]" \
  -V date="[Date]" \
  -V titlepage=true \
  --number-sections \
  --toc
```

#### APA Style Settings
```bash
pandoc thesis-[slug].md -o exports/pdf/[slug].pdf \
  --pdf-engine=xelatex \
  -V geometry:margin=1in \
  -V fontsize=12pt \
  -V linestretch=2 \
  -V mainfont="Times New Roman"
```

### PDF Export Settings

| Setting | Standard | APA | MLA |
|---------|----------|-----|-----|
| Font | Times New Roman 12pt | Times New Roman 12pt | Times New Roman 12pt |
| Margins | 1 inch all | 1 inch all | 1 inch all |
| Line spacing | Double | Double | Double |
| Page numbers | Bottom center | Top right | Top right |
| Title page | Optional | Required | Optional |
| Section numbers | Yes | No | No |

## HTML Export

### Pandoc Configuration

#### Standard HTML
```bash
pandoc thesis-[slug].md -o exports/html/[slug].html \
  --standalone \
  --metadata title="[Thesis Title]" \
  --number-sections \
  --toc
```

#### With Custom CSS

This recipe needs a stylesheet file. If `exports/html/academic.css` does not exist, save the Academic CSS Template below to it first. `--embed-resources` needs Pandoc 2.19 or later.

```bash
pandoc thesis-[slug].md -o exports/html/[slug].html \
  --standalone \
  --metadata title="[Thesis Title]" \
  --number-sections \
  --toc \
  --css=exports/html/academic.css \
  --embed-resources
```

### Academic CSS Template
```css
body {
  max-width: 800px;
  margin: 2em auto;
  font-family: 'Times New Roman', serif;
  font-size: 12pt;
  line-height: 2;
  color: #222;
  padding: 2em;
}
h1, h2, h3 {
  font-family: 'Times New Roman', serif;
}
h1 { font-size: 18pt; }
h2 { font-size: 14pt; }
h3 { font-size: 12pt; }
@media print {
  body { margin: 1in; }
}
```

## Markdown Cleanup

### Pre-Export Markdown Checklist
- [ ] All headings use consistent hierarchy (H1 > H2 > H3)
- [ ] No broken links or images
- [ ] Citations properly formatted
- [ ] References list complete
- [ ] No markdown syntax errors
- [ ] Abstract present (if required)
- [ ] Title/header information complete

### Clean Markdown Export
```bash
# Create a clean copy
cp thesis-[slug].md exports/md/[slug].md
```

Then open `exports/md/[slug].md` and delete any working notes: whole lines wrapped in double square brackets, like `[[check this source]]`.

## Export Verification

### PDF Verification Checklist
- [ ] File opens without errors
- [ ] Page count matches estimate
- [ ] Title page renders correctly (if included)
- [ ] Headings formatted properly
- [ ] Citations render correctly
- [ ] References list formatted
- [ ] No orphaned headings (heading at bottom of page)
- [ ] Page numbers present and correct
- [ ] Margins consistent throughout

### HTML Verification Checklist
- [ ] File opens in browser
- [ ] Renders correctly (check Firefox and Chrome)
- [ ] Navigation/TOC links work
- [ ] Citations formatted
- [ ] References list present
- [ ] Print-friendly view works
- [ ] No broken images or links

## Export Workflow

### Pre-Export
1. Run `/check-citations` to validate citation format
2. Run `/word-count` to verify length
3. Get Format Supervisor approval
4. Get Academic Reviewer approval (if submitting)

### Export
1. Verify source file is current
2. Run pandoc command for target format
3. Verify output file created

### Post-Export
1. Open and visually inspect output
2. Check page count / file size
3. Verify citations render
4. Check title page / header
5. Save to appropriate exports/ subdirectory

## Common Export Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| PDF won't generate | LaTeX not installed | Install texlive or use alternative engine |
| Page count wrong | Font/spacing settings | Check `-V fontsize` and `-V linestretch` |
| Title page missing | No title metadata | Add `-V titlepage=true` |
| Headings not numbered | Missing flag | Add `--number-sections` |
| HTML no styling | No CSS specified | Add `--css` and `--embed-resources --standalone` |
