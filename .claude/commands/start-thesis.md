---
description: Set up a new thesis project and begin the research and writing pipeline.
---

# /start-thesis

Set up a new thesis project, define scope, and prepare the research pipeline.

## Arguments
- `[subject]` - The subject or topic to research and write about

## Workflow

### Step 1: Welcome Message

```
------------------------------------------------------------
              Welcome to Your Thesis Research Workspace
------------------------------------------------------------

I'm here to help you:
  - Research a subject deeply
  - Write a college-level thesis (5-10 pages)
  - Find matching academic publications
  - Export to PDF, HTML, and more

Let's get you started!
------------------------------------------------------------
```

### Step 2: Entry Point Detection

Ask what they're starting with:

```
What are you starting with today?

  1. Starting fresh - I have a subject but no research yet
  2. Existing research - I have sources and notes already
  3. Outline or draft - I have an outline or partial draft
  4. Continuing work - I've already started a project here

Just type a number or describe what you have!
```

### Step 3: Branch by Entry Point

#### Option 1: Starting Fresh

1. Ask for subject (or use provided argument)
2. Ask for research question (optional - can derive from subject)
3. Ask for citation style preference (default: APA)
4. Create complete workspace from template:
   - Create `thesis-[slug].md` from `templates/thesis-template.md`
   - Create `references/bibliography.md` from `templates/bibliography-template.md`
   - Create `research/briefs/` directory
   - Create `research/notes/` directory
   - Initialize project structure
5. Run Topic Analyst to decompose subject into research questions
6. Run Thesis Architect to validate thesis structure

Display completion:
```
Your workspace is ready!

Created:
  thesis-[slug].md             Your thesis document with structure
  references/bibliography.md   Master bibliography (empty)
  research/briefs/             Research briefs directory
  research/notes/              Working notes directory

What's next?
  /research-topic [subject]    Begin deep research
  /research-symposium          Multi-agent planning session
  Just tell me                 Describe your research question

Tip: The more specific your research question, the better the thesis!
```

#### Option 2: Existing Research

1. Ask user to paste or share their research notes
2. Read and analyze the content using Topic Analyst approach:
   - Identify key themes
   - Extract source citations
   - Map research question
3. Create project with:
   - Bibliography populated from notes
   - Research briefs from organized notes
   - Thesis file ready for drafting

Display:
```
I've analyzed your research!

Found:
  - Sources: [X] sources identified
  - Key themes: [list]
  - Suggested research question: [description]

Created:
  thesis-[slug].md - Ready for your first section
  references/bibliography.md - Your sources organized

Ready to start writing?
  /new-section [title]    Begin with your first section
  /research-symposium     Plan the thesis with all agents
```

#### Option 3: Outline or Draft

1. Ask user to paste or share their outline/draft
2. Read and analyze using Thesis Architect approach:
   - Identify argument structure
   - Map sections to thesis structure
   - Identify gaps
3. Create project with populated structure

#### Option 4: Continuing Work

1. Scan for existing `thesis-*.md` files
2. Read thesis and analyze state
3. Show current status

```
Welcome back!

"[Thesis Title]"
  Words: ~[X]
  Sections: [Y]
  Last section: [section title]
  Sources: [Z] in bibliography

Pick up where you left off:
  /section-list        See all sections
  /word-count          Check word count
  /check-argument      Validate argument flow

What would you like to work on?
```

### Step 4: Git Setup

For new projects:
- Tell the user that the workspace saves a first commit in this folder
- Run `git init`
- Create initial commit with message: "Initial thesis setup"

### Step 5: Confirm Next Steps

Always end with 2-3 clear options for what to do next.

## Success Criteria
- [ ] User understands what the workspace does
- [ ] Appropriate project structure created
- [ ] Git initialized, and user told about the first commit
- [ ] User knows their immediate next step
- [ ] No technical jargon shown to user
