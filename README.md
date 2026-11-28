# Claude Skills for Research

A collection of Claude skills for academic and technical research workflows.

## What is a Claude skill?

A skill is a folder of instructions (and optionally scripts or reference files) that teaches Claude how to do a specific task. Every skill has a `SKILL.md` file with a short YAML header:

```markdown
---
name: my-skill
description: What the skill does and when Claude should use it.
---

# Instructions
...
```

Claude reads the `name` and `description` of every installed skill. When a request matches a skill's description, Claude loads the full instructions and follows them. You don't have to call a skill by name, though you can.

## Repository structure

```text
.
├── skills/
│   ├── <skill-name>.md     # single-file skill (the contents of a SKILL.md)
│   └── <skill-name>.zip    # packaged skill (folder with SKILL.md + extra files)
└── README.md
```

Skills come in two forms:

- **`.md` files**: the whole skill is one file. To install it, rename it to `SKILL.md` and put it in a folder named after the skill.
- **`.zip` files**: ready-to-install packages. Each one holds a skill folder with `SKILL.md` and any supporting files.

## Getting the skills

Clone the repository:

```bash
git clone <repository-url>
cd "Claude Skills"
```

Or download the file you need straight from the `skills/` folder.

## Installing skills in Claude

### Claude.ai and the Claude desktop app

1. Open **Settings → Capabilities** and make sure **Code execution and file creation** is turned on (skills need it).
2. In the **Skills** section, choose **Upload skill**.
3. Upload a `.zip` file from `skills/`.
4. Turn the skill on with its toggle.

To upload a single-file `.md` skill, package it first:

```bash
mkdir literature-review
cp skills/literature-review.md literature-review/SKILL.md
zip -r literature-review.zip literature-review
```

On Windows (PowerShell):

```powershell
New-Item -ItemType Directory literature-review
Copy-Item skills\literature-review.md literature-review\SKILL.md
Compress-Archive literature-review literature-review.zip
```

Then upload the `.zip`.

> Skills availability depends on your Claude plan, and on Team/Enterprise plans an admin may need to enable it. Menu names can change between app versions.

### Claude Code

Claude Code loads skills from folders on disk, so there's no upload step:

| Scope | Location |
| --- | --- |
| Personal (all projects) | `~/.claude/skills/<skill-name>/SKILL.md` |
| Project (shared via git) | `.claude/skills/<skill-name>/SKILL.md` |

**Single-file skill:**

```bash
mkdir -p ~/.claude/skills/literature-review
cp skills/literature-review.md ~/.claude/skills/literature-review/SKILL.md
```

**Packaged skill:**

```bash
unzip skills/research-pdf-reader.zip -d ~/.claude/skills/
```

Check that the result is `~/.claude/skills/<skill-name>/SKILL.md` and not nested one folder deeper.

On Windows, `~/.claude` is `C:\Users\<you>\.claude`.

Restart Claude Code or start a new session to pick up new skills. Run `/skills` to see what's installed. You can also call a skill directly with `/<skill-name>`.

### Claude API

Skills can also be uploaded through the Claude API and attached to requests that use the code execution tool. See the [Agent Skills documentation](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for details.

## Using a skill

After you install a skill, ask Claude to do the task as you normally would. For example:

> "Help me plan a systematic literature review on vision transformers for medical imaging."

If the request matches the skill's description, Claude uses the skill on its own. To make sure it does, name the skill in your prompt, or in Claude Code type `/<skill-name>`.

## Customizing a skill

Skills are plain Markdown, so you can edit them:

- Change the `description` to adjust when Claude uses the skill.
- Edit the body to change how Claude does the task.
- Add reference files or scripts next to `SKILL.md` and point to them from the instructions.

Re-zip the folder and upload it again (Claude.ai), or save the file (Claude Code), to apply your changes.

## Contributing

1. Add the skill to `skills/`, either as a single `.md` file or as a `.zip` containing a folder with `SKILL.md`.
2. Include a clear `name` and a specific `description` in the YAML header.
3. Test the skill in Claude before opening a pull request.
