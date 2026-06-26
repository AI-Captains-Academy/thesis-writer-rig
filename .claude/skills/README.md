# Thesis Research Skills

These skills are part of the **Thesis Research Harness** knowledge system.

## License

**License:** MIT (see [/LICENSE](/LICENSE))

## Skills Included

| Skill | Purpose |
|-------|---------|
| citation-apa | APA 7th Edition citation format reference |
| thesis-structure | Thesis structure frameworks and section targets |
| academic-voice | Academic voice and scholarly writing standards |
| argument-tracking | Argument consistency and fallacy detection |
| source-evaluation | CRAAP test and source quality assessment |
| research-methodology | Literature review methods and search strategies |
| publication-matching | Venue evaluation and submission preparation |
| format-export | PDF/HTML export configuration and verification |

## Usage

Skills are loaded by agents when needed. Each skill is a SKILL.md file with:

```yaml
---
name: skill-name
harnessId: thesis:skill-name
description: |
  What the skill covers and when to use it.
---
```

## Capability Identification

All capabilities use a canonical identifier (`harnessId`) for registry:

| Source | Namespace | Example |
|--------|-----------|---------|
| This harness | `thesis:` | `thesis:citation-apa` |
| Plugins | `{plugin}:` | `journal-apa:advanced-format` |

## See Also

- `.claude/agents/` - Agent definitions that load these skills
- `/docs/REFERENCE.md` - Full reference documentation
