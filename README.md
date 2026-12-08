# Thesis Writer

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-Full_Support-blueviolet?style=flat-square&logo=anthropic" alt="Claude Code">
</p>

Built for a college-level thesis of 5 to 10 pages (1,250 to 3,000 words).

---

## What if AI worked like a real research team?

When you're writing a thesis, you don't ask one person to research the literature, draft the argument, check the citations, AND find the right journal. You build a team of specialists who each bring their expertise.

**That's exactly what this harness does for AI.**

Instead of asking one AI to do everything, this system deploys multiple AI specialists—each with their own job, expertise, and responsibilities.

---

## The Problem

When you ask ChatGPT or Claude to help write a thesis, you get... decent results. But here's what's missing:

- **No research depth** — It doesn't know when to gather sources vs. when to synthesize
- **No specialization** — It's a generalist pretending to be an academic expert
- **No teamwork** — There's no one to catch logical fallacies or check citations
- **No standards** — Every session starts from scratch, no persistent bibliography

It's like hiring one intern to do everything instead of building a real research team.

---

## The Solution: An 11-Person AI Research Team

This harness gives you a complete academic research team:

| Team Member | What They Do |
|-------------|--------------|
| **Thesis Architect** | Makes sure your argument structure works (can veto broken arguments) |
| **Academic Writer** | Writes in scholarly voice with proper academic tone |
| **Section Writer** | Drafts individual sections with evidence integration |
| **Argument Editor** | Catches logical fallacies and consistency issues |
| **Format Supervisor** | Ensures proper citation format (must approve before finalization) |
| **Literature Researcher** | Finds academic sources and checks their format |
| **Topic Analyst** | Breaks down subjects into research questions |
| **Academic Reviewer** | Ensures academic integrity and rigor |
| **Publication Coordinator** | Finds matching journals and prepares submissions |
| **Project Coordinator** | Coordinates workflow and tracks progress |
| **Citation Manager** | Manages bibliography and citation tracking |

Each one knows their job. Each one has expertise. And they work together.

---

## How It Works

### Like a University Research Department

In academia, research teams have structure:

1. **The principal investigator** has final say on research direction
2. **Senior researchers** can push back on weak arguments
3. **Research assistants** gather literature and draft sections
4. **The format editor** makes sure citations meet standards before submission

Our AI team works the same way.

### Some Team Members Can Say "Stop"

Not everyone on the team is equal. Some have special authority:

- **The Thesis Architect** can veto changes that break the argument structure
- **The Format Supervisor** must approve citations before anything is final

This prevents the AI from making mistakes that would slip through a single-AI system.

---

## Requirements

- [Claude Code](https://code.claude.com/docs/en/setup) installed and configured
- [Git](https://git-scm.com/downloads), to copy the harness
- For PDF and HTML export only: [Pandoc](https://pandoc.org/installing.html). PDF export also needs a LaTeX engine with `xelatex`.

---

## Quick Start

> **Time to first success**: ~10 minutes

Copy the harness and open it in Claude Code:

```bash
git clone https://github.com/AI-Captains-Academy/thesis-writer-rig.git
cd thesis-writer-rig
claude
```

Then, inside Claude Code, type:

```
/start-thesis <your topic>
```

For example: `/start-thesis The impact of social media on adolescent cognitive development`

Your AI team is now active. All 11 agents, 8 skills, and 17 commands work out of the box. The Thesis Architect ensures argument structure. The Literature Researcher gathers sources. The Format Supervisor catches citation issues. They work together automatically.

The harness is built for a college-level thesis of 5 to 10 pages (1,250 to 3,000 words).

`/start-thesis` saves a first commit in this folder. Your thesis, sources, and notes live in your copy, so keep that copy private: do not push it to a public repository.

---

## Optional Checks

The Markdown and spelling checks are optional. No command uses them. They need [Node.js](https://nodejs.org/) 18 or later:

```bash
npm install
```

The check commands are listed in [docs/REFERENCE.md](docs/REFERENCE.md#validation-commands).

---

## What You Get

| Feature | Description |
|---------|-------------|
| **11 Specialized Agents** | Each with clear responsibilities and authority |
| **17 Commands** | `/start-thesis`, `/research-topic`, `/find-publications`, and more |
| **8 Knowledge Skills** | Citation formats, thesis structures, academic voice, argument tracking |
| **Validation Stack** | Citation format, spelling, markdown checks |
| **Export Formats** | PDF, HTML, Markdown |
| **Publication Matching** | Finds similar academic publications for your thesis |

---

## The Pipeline

```
1. /start-thesis [subject]     → Set up project, define scope
2. /research-symposium         → Multi-agent planning session
3. /research-topic [subject]   → Deep literature research
4. /new-section [title]        → Add a section, then ask in plain words: "draft this section"
5. /check-argument             → Validate logical flow
6. /check-citations            → Verify citation format
7. /find-publications          → Match with academic venues
8. /export-pdf                 → Generate final PDF
```

---

## Documentation

| Document | Purpose |
|----------|---------|
| [docs/QUICKSTART.md](docs/QUICKSTART.md) | Step-by-step setup guide |
| [AGENTS.md](AGENTS.md) | Complete agent team reference |
| [docs/REFERENCE.md](docs/REFERENCE.md) | Commands, skills, structure |
| [docs/WORKFLOW.md](docs/WORKFLOW.md) | Git workflow guide |

---

## Beyond Theses

The same pattern works for any field that needs structured research and writing:

| Academic | Policy | Industry | Medical |
|----------|--------|----------|---------|
| Thesis Architect | Policy Architect | Report Architect | Research Architect |
| Academic Writer | Policy Analyst | Technical Writer | Medical Writer |
| Format Supervisor | Standards Reviewer | Compliance Editor | IRB Reviewer |

The architecture is universal.

---

## License

MIT License - see [LICENSE](LICENSE) for details.
