---
name: learn-from-skill-use
description: Review a Skill after it has been used, and when the run taught something that would make that Skill better, ask the user to let you add the lesson to the Skill's SKILL.md. Use after any other Skill was used in this session, even if the user did not ask for it, and when the user asks to improve a Skill based on how it went.
---

# Learn from Skill Use

## Objective

Make each Skill better every time it is used. When a run shows a gap, a mistake or a better way, record the lesson in that Skill's `SKILL.md`, but only with the user's permission.

## Rule

Never edit a Skill's files without the user's explicit approval. Ask first, every time there is a lesson to record.

## Workflow

### 1. Find the Skills used

- List each Skill used in this session, including the ones loaded through the Skill tool and any whose instructions you followed.
- For each one, find its `SKILL.md` path.
- Skills are often symlinks into the central repository. Resolve the real path with `readlink -f <path>` and note it. That real path is where any edit goes.

### 2. Look for lessons

A lesson is something that would change how the Skill should be followed next time. Look for:

- An instruction that was wrong, unclear, out of date or missing a step.
- A command, path or flag that failed, and the fix that worked.
- An edge case the Skill did not cover.
- A correction the user made, or a preference they stated about how the Skill should work.
- A check that was worth running and was not in the Skill.

Do not record:

- Facts about this one task (a specific PR, file or result).
- Anything personal to the user, and any keys, tokens or passwords.
- Something the Skill already says.
- A guess. Only record what the run showed.

### 3. If there is no lesson

Say so in one line in your final message, for example "No lessons from the fight-the-fog run." Do not ask.

### 4. If there is a lesson, ask

Use AskUserQuestion, one question per Skill, with all of that Skill's lessons in it. The question must stand on its own. Include:

- The Skill name and the real path of its `SKILL.md`.
- Each proposed lesson, worded as the exact text that would be added or changed.
- Where in the file it would go.

Offer these options:

- **Add these lessons** (recommended when the lesson is clearly correct)
- **Add with changes** (the user states the wording or placement in their reply)
- **Do not add** (leave the Skill unchanged)

### 5. Apply only what was approved

- Keep the edit small. Change the step that is wrong, or add the missing step in its natural place. Add a short `## Lessons` section only when no existing section fits.
- Write lessons as instructions, not as a story about the run. For example: "Run `gh pr edit --add-reviewer` once per reviewer and check each one was added."
- Keep exact any command, path or flag, as the rest of the Skill does.
- Do not change the front matter `name` or the directory name.
- Edit the file at its real path, not through the symlink.
- If the Skill lives in a git repository, follow that repository's own rules for branches, commits and pull requests before committing. If the repository's rules are unclear, ask.

### 6. Verify

- Re-read the changed section and check the Skill still makes sense as a whole.
- Confirm the file still starts with its front matter and that `name` and `description` are intact.

## Final Report

Summarise in a few lines:

- Which Skills were reviewed.
- Which lessons were proposed, and which were approved.
- The file changed, and where the change lives (path, branch or PR), if any.
