# code-to-knowledge

A Claude Code skill repository for turning existing codebases into modular knowledge bases with:

- Markdown documentation
- Mermaid architecture / class / sequence / ER diagrams
- startup and environment guidance
- `TODO(debt)` markers
- optional VitePress preview plus local editor API scaffolding

## Repository layout

```text
.claude/
  commands/
    code-to-knowledge.md
  skills/
    project-knowledgebase-automation/
      SKILL.md
      references/
        project-analysis.md
        web-preview-stack.md
```

## Install in Claude Code

### Option 1. Project-local

Copy or symlink this repository's `.claude/` directory into the target project.

```bash
cp -R .claude /path/to/your/project/
```

### Option 2. User-level

Copy the skill into your user Claude directory so it is available across projects.

```bash
mkdir -p ~/.claude/skills
cp -R .claude/skills/project-knowledgebase-automation ~/.claude/skills/
```

If you also want the slash command:

```bash
mkdir -p ~/.claude/commands
cp .claude/commands/code-to-knowledge.md ~/.claude/commands/
```

## Use in Claude Code

### Natural language

Ask Claude Code to use `project-knowledgebase-automation` to analyze the repository and generate a modular knowledge base.

### Slash command

If you install the included command, run:

```text
/code-to-knowledge
```

You can also pass a focus area:

```text
/code-to-knowledge modeling_go1.py
```

## What this skill is optimized for

- Java and Spring Boot repositories
- Node.js service repositories
- Python service / ML / robotics / evaluation repositories
- codebases that already have partial docs and need a cleaner, navigable knowledge system

## Notes

- The skill explicitly reuses existing docs when possible instead of blindly rewriting them.
- The web-preview guidance includes VitePress, local edit APIs, Mermaid UTF-8 handling, and large-diagram viewing strategies.
