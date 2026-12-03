---
name: handoff
description: Write a short handoff note (under 300 words) that lets a fresh session pick up the work. Covers the goal, decisions and reasons, files changed (paths only), what is done and verified, what is left, and the first command to run next. Use when the user asks for a handoff, a handover, a summary to continue in a new session, or a note to save tokens before compacting or restarting.
---

# Handoff

## Objective

Write one handoff note that a new session can act on without reading this conversation. The note replaces the history, so it must carry the facts that matter and drop everything else.

## Output

Write a handoff note under 300 words: goal, decisions and reasons, files changed (paths only), what is done and verified, what is left, and the first command to run next.

The note has these sections, in this order:

1. **Goal**: what the user wants done, in one or two sentences.
2. **Decisions and reasons**: each decision made, with the reason it was made. Skip decisions that were never in doubt.
3. **Files changed**: paths only, one per line, preceded by the branch or worktree name and path if the work lives in one. No contents, no diffs.
4. **Done and verified**: what is finished, and how you checked it (the test, build, or read-through you ran). Say "not verified" if you did not check.
5. **Left to do**: what remains, in the order it should be done.
6. **First command**: the single command to run next, in a code block.

## Rules

- Drop tool output, failed attempts that no longer matter, and file contents the next session can re-read.
- Keep only the reasons a future session would need to avoid repeating a dead end.
- Do not invent verification. If a step was not run, say so under "Done and verified".
- If the work lives in a branch or worktree, include its name and path as the first line under "Files changed" so the next session knows where to look. This is the only non-path line allowed there.
- Never put secrets in the note: no keys, tokens, or passwords. If one is already in the note, remove it before you send.
- Write the note as the final message, or to a file if the user names one. Do not write a file unless asked.
