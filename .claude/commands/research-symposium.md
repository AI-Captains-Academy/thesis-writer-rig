---
description: Convene a multi-agent research planning session before thesis writing begins.
---

# /research-symposium

Convene a collaborative planning session where multiple specialized agents contribute their perspectives before thesis writing begins.

## Usage

```
/research-symposium
```

## What It Does

1. **Gathers Context:** Collects subject, research question, existing material, and scope
2. **Convenes Agents:** Runs specialized agents in parallel:
   - **Topic Analyst** - Research question and subtopic decomposition
   - **Thesis Architect** - Argument structure and section design
   - **Academic Writer** - Voice and tone guidelines
   - **Section Writer** - Evidence integration strategy
   - **Academic Reviewer** - Academic integrity and rigor requirements
   - **Literature Researcher** - Source landscape and gap analysis
3. **Synthesizes Direction:** Combines best ideas into unified thesis direction
4. **Outputs Document:** Creates `research-direction.md` to guide writing

## When to Use

- Starting a new thesis
- Beginning a major revision
- When research direction is uncertain
- When you want expert perspectives before committing to an approach

## Required Input

- **Subject/Topic:** What is the thesis about?
- **Research Question:** What question will the thesis answer?
- **Existing Material:** Any previous research, notes, drafts
- **Target Length:** 5-10 pages (default)
- **Citation Style:** APA, MLA, or Chicago (default: APA)

## Output

A `research-direction.md` file containing:
- Individual agent perspectives and recommendations
- Synthesized unified thesis direction
- Required sections list
- Voice and tone guidelines
- Source requirements
- Quality benchmarks for review

## Example

```
/research-symposium

I want to write a thesis on the impact of social media on
adolescent cognitive development. I have some preliminary
research on attention spans but need to develop a full
argument. Target is 8 pages in APA format.
```

## Integration

The Research Symposium output directly informs:
- Research question refinement
- Literature review priorities
- Section structure decisions
- Evidence gathering direction
- Citation requirements
- Quality benchmarks for review

## See Also

- `/research-question` - Refine the central research question
- `/analyze-argument` - Validate argument structure
- `/check-argument` - Check logical consistency
