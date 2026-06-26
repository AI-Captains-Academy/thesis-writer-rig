# Agent Team Reference

This project uses an 11-agent team for collaborative academic research and thesis development.

## Team Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                      PROJECT COORDINATOR                        │
│                    (Coordination & Workflow)                     │
└─────────────────────────────────────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
        ▼                       ▼                       ▼
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│ RESEARCH &    │     │ WRITING       │     │ QUALITY &     │
│ STRUCTURE     │     │               │     │ CONSISTENCY   │
├───────────────┤     ├───────────────┤     ├───────────────┤
│ Topic Analyst │     │ Academic      │     │ Argument      │
│ Thesis        │     │   Writer      │     │   Editor      │
│   Architect*  │     │ Section       │     │ Format        │
│               │     │   Writer      │     │   Supervisor* │
│               │     │ Citation      │     │ Academic      │
│               │     │   Manager     │     │   Reviewer    │
└───────────────┘     └───────────────┘     └───────────────┘
                                                    │
                              ┌─────────────────────┘
                              ▼
                    ┌───────────────┐
                    │ PUBLICATION   │
                    │ & DELIVERY    │
                    ├───────────────┤
                    │ Literature    │
                    │   Researcher  │
                    │ Publication   │
                    │   Coordinator │
                    └───────────────┘

* Has veto/gate authority
```

## Agents as UX: The Researcher's Interface

Researchers don't need to learn CLI commands. They just talk.

The agents handle all tooling. The CLI is infrastructure, not interface.

### How It Works

```
Researcher (conversation)
       ↓
   AI Agent (understands intent)
       ↓
   Thesis Agents (domain expertise + authority)
       ↓
   Tools (execution)
       ↓
   Output (PDF, HTML, validated thesis, submission packages)
```

### Example Interactions

| Researcher Says | Agent Runs |
|-----------------|------------|
| "Find sources on cognitive load theory" | Literature Researcher gathers sources |
| "Check my argument flow" | Argument Editor runs consistency check |
| "Format my citations in APA" | Format Supervisor validates citations |
| "Find journals for my thesis" | Publication Coordinator matches venues |
| "Generate a PDF" | Publication Coordinator exports to PDF |

### Which Agents Use Web Tools?

| Agent | Tools Used |
|-------|------------|
| **Literature Researcher** | WebSearch, WebFetch for academic sources |
| **Publication Coordinator** | WebSearch, WebFetch for venue matching |
| **Format Supervisor** | File validation, citation format checks |

Other agents focus on craft (argument, writing, citations) and don't need web tools.

## Agent Profiles

### Research & Structure

| Agent | Role | Authority |
|-------|------|-----------|
| **Topic Analyst** | Break down subjects into research questions and subtopics | Domain |
| **Thesis Architect** | Define and validate argument structure | **VETO** (structure) |

### Writing

| Agent | Role | Authority |
|-------|------|-----------|
| **Academic Writer** | Craft thesis prose in academic voice | Domain |
| **Section Writer** | Draft individual thesis sections with evidence | Domain |
| **Citation Manager** | Manage bibliography, citations, and annotations | Domain |

### Quality & Consistency

| Agent | Role | Authority |
|-------|------|-----------|
| **Argument Editor** | Track logical consistency and argument flow | Domain |
| **Format Supervisor** | Verify citation format and document standards | **GATE** (quality) |
| **Academic Reviewer** | Ensure academic integrity and rigor | Domain |

### Publication & Delivery

| Agent | Role | Authority |
|-------|------|-----------|
| **Literature Researcher** | Find and verify academic sources | Domain |
| **Publication Coordinator** | Match publications and prepare submissions | Domain |
| **Project Coordinator** | Initialize projects, coordinate tasks | Workflow |

## Invocation Patterns

### Direct Invocation
```
Acting as the Thesis Architect, evaluate the argument structure of this thesis.
```

### Task-Based Routing
The Project Coordinator routes tasks to appropriate agents based on context:
- Research → Literature Researcher
- Section drafting → Section Writer
- Citation check → Format Supervisor
- Publication matching → Publication Coordinator

### Multi-Agent Collaboration
Complex tasks may involve multiple agents:
```
Topic Analyst → Thesis Architect → Literature Researcher → Section Writer → Argument Editor
```

## Authority Levels

### Domain Authority
Agent has expertise and decision-making power within their specialty.

### Gate Authority (Format Supervisor)
Controls quality checkpoints:
- Pre-submission citation validation
- Document format compliance
- Export readiness verification

### Veto Authority (Thesis Architect)
Can halt work when:
- Argument structure is fundamentally broken
- Logic fails or contains fallacies
- Thesis lacks clear direction or research question

## Equal Voice Principle

Within their domains, all agents have equal voice:
- Each agent's expertise is respected
- Cross-domain discussions welcome collaboration
- Veto authority used sparingly and with justification

## Agent Contributions to CI

The CI pipeline validates work from specialized agents:

| Agent | CI Responsibility |
|-------|-------------------|
| **Format Supervisor** | Citation format validation - APA, MLA, Chicago compliance |
| **Academic Reviewer** | Academic integrity check - plagiarism, source verification |
| **Publication Coordinator** | Export artifact verification - PDF, HTML generation |
| **Argument Editor** | Consistency checks - logical flow, evidence tracking |

## See Also

- `.claude/agents/` - Agent definitions
- `CLAUDE.md` - Claude Code instructions
