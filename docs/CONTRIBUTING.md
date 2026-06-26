# Contributing

We welcome contributions to the Thesis Research Harness.

## How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Make your changes
4. Run validation (`npm run validate`)
5. Commit with conventional format (`type(scope): description`)
6. Submit a pull request

## Contribution Areas

- **New agents** — Add specialized agents for specific disciplines
- **New skills** — Add knowledge modules for specific citation styles or fields
- **New commands** — Add workflow commands for new use cases
- **Templates** — Improve thesis, bibliography, or cover letter templates
- **Documentation** — Improve guides and reference docs
- **Bug fixes** — Fix issues in existing agents, commands, or skills

## Style Guidelines

- All agents follow the standard agent file structure (Identity, Core Responsibilities, Output Format, Tools Available)
- All commands use YAML frontmatter with `description` field
- All skills use YAML frontmatter with `name`, `harnessId`, and `description` fields
- Markdown formatting throughout
- No proprietary formats

## Commit Format

```
type(scope): description

Types: feat, fix, docs, refactor, chore, skill, command, agent
```

## Pull Request Process

1. Ensure your branch is up to date with main
2. Run validation
3. Write a clear PR description
4. Link any related issues
5. Wait for review

## Code of Conduct

Be respectful, constructive, and inclusive. We're building tools for academic research.
