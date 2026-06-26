---
name: citation-apa
harnessId: thesis:citation-apa
description: |
  This skill provides complete APA 7th Edition citation format reference.
  Covers in-text citations, reference list entries, book/journal/web formats,
  DOIs, and special cases.

  Use when: writing or editing citations, validating APA format, creating
  reference lists, or checking citation consistency.
---

# APA 7th Edition Citation Skill

## Invocation Triggers
Apply this skill when:
- Writing or editing APA citations
- Validating citation format
- Creating reference lists
- Checking citation consistency

## In-Text Citations

### Basic Formats
```markdown
Single author: (Smith, 2023)
Two authors: (Smith & Jones, 2023)
Three+ authors: (Smith et al., 2023)
Organization: (American Psychological Association [APA], 2023)
No author: ("Title of Article," 2023)
Direct quote: (Smith, 2023, p. 45)
Block quote: (Smith, 2023, pp. 45-46)
```

### Narrative Citations
```markdown
Smith (2023) argues that...
Smith and Jones (2023) found...
Smith et al. (2023) reported...
```

### Special Cases
| Situation | Format |
|-----------|--------|
| Two authors in narrative | Smith and Jones (2023) |
| Two authors in parenthetical | (Smith & Jones, 2023) |
| Secondary source | (as cited in Smith, 2023) |
| Personal communication | (J. Smith, personal communication, January 1, 2023) |
| No date | (Smith, n.d.) |
| In press | (Smith, in press) |

## Reference List Entries

### Books
```markdown
Author, A. A. (Year). Title of book. Publisher.
Author, A. A. (Year). Title of book (Edition ed.). Publisher.
Author, A. A., & Author, B. B. (Year). Title of book. Publisher.
Editor, E. E. (Ed.). (Year). Title of book. Publisher.
```

### Journal Articles
```markdown
Author, A. A. (Year). Title of article. Journal Name,
Volume(Issue), Pages. https://doi.org/xxxxx

Author, A. A., Author, B. B., & Author, C. C. (Year).
Title of article. Journal Name, Volume(Issue), Pages.
https://doi.org/xxxxx
```

### Books and Journal Formatting Rules
- **Book titles**: Italicized, sentence case
- **Journal names**: Italicized, title case
- **Article titles**: Sentence case, not italicized
- **Volume**: Italicized
- **Issue**: In parentheses, not italicized
- **DOI**: As URL (https://doi.org/...)

### Web Sources
```markdown
Author, A. A. (Year, Month Day). Title of page. Site Name.
https://www.example.com/page

Organization. (Year, Month Day). Title of page.
https://www.example.com/page
```

### Other Source Types
| Type | Format |
|------|--------|
| Chapter in book | Author. (Year). Chapter title. In Editor (Ed.), Book title (pp. X-Y). Publisher. |
| Dissertation | Author. (Year). Title (Doctoral dissertation). Institution. |
| Conference paper | Author. (Year). Paper title. In Proceedings (pp. X-Y). Publisher. |
| Report | Author/Org. (Year). Title (Report No. X). Publisher. |
| Newspaper | Author. (Year, Month Day). Title. Newspaper, p. X. |

## Reference List Formatting

### Order
- Alphabetical by first author's last name
- If no author, by title (ignore "The," "A," "An")

### Hanging Indent
```
Smith, J. (2023). Title of work. Publisher.
    Jones, A. (2022). Another title. Publisher.
```

### APA 7th Reference Checklist
- [ ] Entries alphabetical by first author
- [ ] Hanging indent applied
- [ ] DOIs included as URLs when available
- [ ] Book titles in italics, sentence case
- [ ] Journal names in italics, title case
- [ ] Article titles in sentence case, not italicized
- [ ] Volume italicized, issue in parentheses
- [ ] All authors listed (up to 20), then et al.
- [ ] Year in parentheses after author
