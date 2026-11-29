---
name: install-skill-as-symlink
description: Install a Claude Code Skill from the central skill repository by symlinking it into ~/.claude/skills/. Use when the user asks to install, add, register, or link a Skill, including short requests like "install <skill-name>" or "install <skill-name> skill".
---

# Install Skill as Symlink

## Objective

Make Skills from the central Git repository available to Claude Code through symlinks.

## Locations

- Source repository: ~/projects/facm11-bayesian-beavers-tomkoukoulis-claude-skills/
- Claude Skills directory: ~/.claude/skills/

## Workflow

### 1. Inspect

- Check that the source repository exists and is accessible.
- Inspect its immediate subdirectories.
- A valid Skill must be a directory containing a SKILL.md file.
- Do not treat hidden directories or the .git directory as Skills.

### 2. Report current status

Display three sections:

- **Available Skills**: Skills present in the source repository that are not yet installed.
- **Installed Skills**: Skills already correctly symlinked to their corresponding source directories.
- **Installed Orphan Skills**: Skills present in ~/.claude/skills/ that are not represented by a valid Skill in the source repository. Include their symlink targets or indicate whether they are regular directories or files.

### 3. Determine what to install

- If the user specifies a Skill, select only that Skill.
- If the user requests all Skills, select all valid Skills that are not already installed.
- If no specific Skill is requested, ask which Skills they want to install.
- Never install anything without explicit user confirmation.
- Before asking for confirmation, show the selected Skills and their source and destination paths.
- When the user requests all Skills, ask for confirmation once for the entire operation, not individually.

### 4. Install

- Create ~/.claude/skills/ if it does not exist, and report that.
- For each confirmed Skill, create a symlink using the Skill directory name.
- Use absolute symlink targets, expanding ~ to the actual home directory.
- Skip Skills that are already correctly installed, and report that.
- If a destination exists but points elsewhere, report the conflict and do not modify it.

### 5. Verify

- Verify that each created symlink exists, resolves to its intended source directory, and that directory contains a SKILL.md file.
- Report any failures.

## Safety Rules

- Never overwrite existing files, directories or symlinks.
- Never delete or modify source Skills.
- Never delete orphaned Skills automatically.
- Never create symlinks for directories without a SKILL.md.
- Never install the central repository itself as a Skill.
- Never resolve conflicts by making assumptions. Ask the user first.

## Final Report

Summarise:

- Skills discovered
- Skills installed
- Skills already installed
- Installed orphan Skills.
- Conflicts or errors
- Verification results
