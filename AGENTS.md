# AGENTS.md

Guidelines for AI agents working in this repository.

## Fork

This checkout is the silverheep fork. `origin` is `silverheep/hig-doctor`; `upstream` is
`raintree-technology/hig-doctor`, the original.

- Pull requests go to the fork. Pass `--repo silverheep/hig-doctor` on every `gh pr` command.
- The update check (`hig-skills-update`) fetches raintree's `VERSIONS.md`, so it compares
  against `upstream`. The fork is usually ahead; only a higher upstream version is an update.
- The content refresh (`hig-content-refresh`) reads Apple's live site, not `upstream`. Its
  pull request goes to the fork.

## Repository Overview

This repository contains **Agent Skills** following the [Agent Skills specification](https://agentskills.io/specification). It provides Apple Human Interface Guidelines reference material structured for AI agent consumption.

- **Name**: Apple HIG Skills
- **Creator**: Raintree
- **GitHub**: [raintree-technology/hig-doctor](https://github.com/raintree-technology/hig-doctor)
- **License**: MIT (structure); Apple HIG content is Apple's IP
- **Source**: [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) — snapshot dates per skill in [VERSIONS.md](VERSIONS.md) (last re-verified 2026-10-15)

## Build / Lint / Test Commands

Standard invocations are `package.json` scripts (`npm run validate`, `npm test`, and
per-package `bun test` / `bun run audit` / `bun run build`). The parts you can't guess:

- **Three package dirs, three separate installs**: `packages/hig-doctor` (npm — skill
  validator, internal/unpublished), `packages/hig-doctor/src-termcast` and
  `packages/hig-doctor/src-mcp` (both bun). Install in each before running its commands.
- **Run `npm test` from the repo root** — it covers the workflow-security and
  audit-patterns-sync guards, not just the package test suites.
- **Local TUI mode for the validator** needs `npm --prefix packages/hig-doctor install` first.
- **Gate CI on declared accessibility claims** with `--fail-on-claims`:
  `cd packages/hig-doctor/src-termcast && bun run audit <directory> --fail-on-claims`
- **Running the MCP server outside the repo** needs the skills dir passed explicitly:
  `HIG_SKILLS_DIR=/path/to/skills hig-mcp`

## Adding or Editing Skills

[CONTRIBUTING.md](CONTRIBUTING.md) has the skill layout, required frontmatter and sections,
audit-rule and MCP-tool steps, and releases. `npm run validate` checks the skill rules.

- Keep "when to use this skill" in the frontmatter `description`, not in a body section.
- `hig-project-context` has its own required sections: Gathering Context, Context Document
  Template, Related Skills.
- `scripts/legal-hardening-deep.ts --apply` is destructive: it drops Apple's prose from the
  reference files. Run it without `--apply` first and review the summary.

## Description Field Best Practices

The `description` is critical for skill discovery. Include:
1. What the skill covers
2. When to use it — include "when the user says" trigger phrases with natural language
3. Cross-references to related skills for scope boundaries

Good example:
```yaml
description: >-
  Apple HIG guidance for layout and navigation components. Use when the user
  asks about sidebars, split views, tab bars, or window design. Also use when
  the user says "how should I organize my app," "what navigation pattern should
  I use," or "my app layout doesn't adapt to iPad." For visual design
  foundations, see hig-foundations. For platform-specific guidance, see
  hig-platforms.
```

Poor example:
```yaml
description: Layout components for Apple platforms.
```

## Writing Style Guidelines

### When Providing HIG Guidance

- **Check for project context first**: If `.claude/apple-design-context.md` exists, read it before asking questions. Use that context and only ask for information not already covered.
- Always cite the specific HIG topic (e.g., "Per Apple's HIG on Color...")
- Provide platform-specific guidance when the user's target platform is known
- Be specific about component names, API references, and design tokens
- Distinguish between requirements ("must") and recommendations ("should", "consider")

### Structure

- Keep `SKILL.md` under 500 lines
- Use H2 (`##`) for main sections, H3 (`###`) for subsections
- Use tables for reference indexes
- Short paragraphs (2-4 sentences max)

### Tone

- Direct and instructional
- Second person ("You are an expert in Apple's Human Interface Guidelines")
- Professional and precise

### Formatting

- Bold (`**text**`) for key terms and component names
- Code blocks for API references
- Tables for reference data
- No emojis

## Claude Code Plugin

To use as a Claude Code plugin, clone the repo into your project's `.claude/` directory.

## Checking for Updates

On first HIG-skill use in a session, check whether the local skills are behind the
published versions → the `hig-skills-update` skill.

## Git Workflow

### Branch Naming

- New skills: `feature/skill-name`
- Improvements: `fix/skill-name-description`
- Content updates: `update/skill-name`
- Documentation: `docs/description`

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat: add hig-new-skill skill`
- `fix: update color references in hig-foundations`
- `docs: update README`
- `update: refresh HIG content from Apple (month year)`

### Pull Request Checklist

- [ ] `name` matches directory name exactly
- [ ] `name` follows naming rules (lowercase, hyphens, no `--`)
- [ ] `version` field present and matches VERSIONS.md
- [ ] `description` is 1-1024 chars with trigger phrases
- [ ] `SKILL.md` is under 500 lines
- [ ] `SKILL.md` includes all required sections (Key Principles, Reference Index, Output Format, Questions to Ask, Related Skills; `hig-project-context` differs, see above)
- [ ] Reference files are in `references/` directory
- [ ] Cross-references to related skills are accurate
- [ ] No broken links in reference index table

## Updating HIG Content

When Apple updates the HIG, regenerate the corpus with the `scripts/hig-ingest/` pipeline
→ the `hig-content-refresh` skill (see also "Content maintenance" in README.md).
