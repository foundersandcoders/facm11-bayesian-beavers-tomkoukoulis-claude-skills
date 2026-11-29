# Software Engineering Claude Skills

A shared collection of Claude Code Skills for software engineering work. Each Skill is a directory containing a `SKILL.md` file. Rather than copying Skills into `~/.claude/skills/`, you install them as **symlinks** that point back to this repository, so every Skill stays up to date with `git pull`.

## Prerequisites

- [Claude Code](https://claude.com/claude-code) installed.
- This repository cloned locally, for example:

  ```bash
  git clone https://github.com/foundersandcoders/facm11-bayesian-beavers-tomkoukoulis-claude-skills.git ~/projects/facm11-bayesian-beavers-tomkoukoulis-claude-skills
  ```

- The `install-skill-as-symlink` Skill installed (see below).

## Step 1: Install the installer Skill

The `install-skill-as-symlink` Skill is the tool that installs every other Skill in this repository. Install it first, by hand:

```bash
mkdir -p ~/.claude/skills
ln -s ~/projects/facm11-bayesian-beavers-tomkoukoulis-claude-skills/install-skill-as-symlink ~/.claude/skills/install-skill-as-symlink
```

Start a new Claude Code session afterwards so it picks up the Skill.

## Step 2: Install other Skills with it

In Claude Code, ask for the Skill by name:

- `Install the <skill-name> skill using install-skill-as-symlink.`
- `Show me which skills are available to install.`
- `Install all skills from the central repository.`

The installer will:

1. List the **available** Skills (directories in this repo with a `SKILL.md`), the **installed** ones, and any **orphans** in `~/.claude/skills/` that no longer match a Skill in the repo.
2. Show the Skills it plans to install, with their source and destination paths.
3. Wait for your confirmation before creating anything.
4. Create absolute symlinks such as `~/.claude/skills/<skill-name>` → `~/projects/facm11-bayesian-beavers-tomkoukoulis-claude-skills/<skill-name>`.
5. Verify each symlink resolves to a directory containing `SKILL.md`.

It never overwrites an existing file, directory or symlink. If a destination already exists and points somewhere else, it reports the conflict and leaves it alone.

## Installing manually

If you prefer not to use the installer, create the symlink yourself. Use the Skill's directory name for both the link and the target:

```bash
ln -s ~/projects/facm11-bayesian-beavers-tomkoukoulis-claude-skills/<skill-name> ~/.claude/skills/<skill-name>
```

Check it resolves to a Skill:

```bash
ls ~/.claude/skills/<skill-name>/SKILL.md
```

## Updating

Because Skills are symlinks, pulling the latest changes updates every installed Skill:

```bash
cd ~/projects/facm11-bayesian-beavers-tomkoukoulis-claude-skills
git pull
```

## Removing a Skill

Delete only the symlink. This leaves the source Skill in the repository untouched:

```bash
rm ~/.claude/skills/<skill-name>
```

## Contributing a Skill

1. Create a directory at the top level of this repository named after your Skill.
2. Add a `SKILL.md` with a YAML front matter block containing `name` and `description`, followed by the instructions.
3. Create a branch, commit, push, and open a pull request against `main` for review.

Directories without a `SKILL.md`, hidden directories and `.git` are not treated as Skills.
