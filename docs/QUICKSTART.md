# Quick Start Guide

> **Time to first success**: ~10 minutes

## Prerequisites

- [Claude Code](https://code.claude.com/docs/en/setup) installed and configured
- [Git](https://git-scm.com/downloads), to copy the harness
- A text editor (VS Code recommended)
- For PDF and HTML export only: [Pandoc](https://pandoc.org/installing.html). PDF export also needs a LaTeX engine with `xelatex`.

## Setup

### 1. Get the Template

```bash
git clone https://github.com/AI-Captains-Academy/thesis-writer-rig.git
cd thesis-writer-rig
```

### 2. Start Claude Code

```bash
claude
```

### 3. Start Your Thesis

Inside Claude Code, type:

```
/start-thesis The impact of social media on adolescent cognitive development
```

Your AI team is now active. All 11 agents, 8 skills, and 17 commands work out of the box.

## The Workflow

### Step 1: Set Up Project
```
/start-thesis [your subject]
```
Creates the project structure, defines scope, and prepares research pipeline.

### Step 2: Plan the Thesis (Optional but Recommended)
```
/research-symposium
```
Convenes multiple agents to plan the thesis direction before writing begins.

### Step 3: Research the Topic
```
/research-topic [your subject]
```
The Literature Researcher agent finds and evaluates academic sources.

### Step 4: Write the Thesis
```
/new-section Introduction
/new-section Literature Review
/new-section [Body Section 1]
```
`/new-section` adds the heading and a section brief with suggested sources. It does not write the section. To get a draft, ask in plain words, for example: "draft this section".

### Step 5: Check Quality
```
/check-argument
/check-citations
```
The Argument Editor checks logical flow. The Format Supervisor validates citations.

### Step 6: Find Publications
```
/find-publications
```
The Publication Coordinator matches your thesis to appropriate academic venues.

### Step 7: Export
```
/export-pdf
```
Generates a formatted PDF ready for submission.

## Tips

- **Be specific**: "The effect of Instagram on attention span in adolescents aged 13-17" is better than "social media effects"
- **Research before writing**: Run `/research-topic` before drafting sections
- **Check early and often**: Run `/check-argument` after each section, not just at the end
- **Find publications early**: Run `/find-publications` during revision, not after

## Optional Checks

The Markdown and spelling checks are optional. No command uses them. They need [Node.js](https://nodejs.org/) 18 or later:

```bash
npm install
```

The check commands are listed in [REFERENCE.md](REFERENCE.md#validation-commands).

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "No sources found" | Broaden your search terms or try `/research-symposium` for strategy |
| "Argument is weak" | Run `/analyze-argument` to identify specific issues |
| "Citations are wrong" | Run `/check-citations` to validate format |
| "Too many/few pages" | Run `/word-count` to check and adjust |
| "Not sure what to do" | Run `/stuck` for context-aware guidance |
| PDF won't generate | Install pandoc and a LaTeX engine (see export-pdf command) |
