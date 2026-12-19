# Huanz Agent Skills

A collection of reusable Agent Skills for software engineering workflows, documentation, and quality assurance.

## Requirements

- Node.js **22.20 or later** and `npx`
- Git access to this repository
- A compatible coding agent, such as Codex, Claude Code, or Cursor

## Install (Interactive)

Run this command from the project where you want to use the skills:

```bash
npx skills add nhhun2005/huanz-agent-skills
```

The Skills CLI discovers the skills available in this repository and guides you through selecting which skills to install, which agents to install them for, and the installation scope. You do **not** need to specify a skill name.

Follow the prompts to:

1. Select one or more skills from the discovered list.
2. Select your coding agent(s), such as Codex.
3. Choose a project-level or global installation, when prompted.
4. Confirm the installation.

> **Tip:** Leave `--skill`, `--all`, and `-y` out of the command to preserve the interactive selection flow. The exact prompts may vary by CLI version and environment.

### View Available Skills Without Installing

```bash
npx skills add nhhun2005/huanz-agent-skills --list
```

### Install Globally

To make installed skills available across projects, use:

```bash
npx skills add nhhun2005/huanz-agent-skills --global
```

This retains interactive skill selection while targeting a global installation.

## Available Skills

Skills are maintained under [`skills/`](./skills/). Each skill has its own `SKILL.md` and may include additional reference files or supporting resources.

| Skill | Description |
| --- | --- |
| [`software-documentation-qa`](./skills/software-documentation-qa/) | Quality assurance for software documentation, UML diagrams, implementation evidence, performance measurements, and report formatting. |

## Manage Installed Skills

```bash
# List installed skills
npx skills list

# Check for available updates
npx skills check

# Update installed skills
npx skills update

# Remove skills interactively
npx skills remove
```

## Repository Structure

```text
huanz-agent-skills/
├── README.md
└── skills/
    └── software-documentation-qa/
        ├── SKILL.md
        └── references/
```

New skills should be placed in their own subdirectory under `skills/`, with a valid `SKILL.md` containing the required metadata and instructions.

## Security

Review a skill's instructions and any bundled scripts before installation. Skills may direct an agent to access local files or execute tools, subject to the agent's permissions.

## References

- [Skills CLI](https://github.com/vercel-labs/skills)
- [Skills CLI command reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)
