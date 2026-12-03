---
name: handoff
description: Write a short handoff note (under 300 words) that lets a fresh session pick up the work. Covers the goal, decisions and reasons, files changed (paths only), what is done and verified, what is left, and the first command to run next. Use when the user asks for a handoff, a handover, a summary to continue in a new session, or a note to save tokens before compacting or restarting.
---

# Handoff

## Objective

Write one handoff note that a new session can act on without reading this conversation. The note replaces the history, so it must carry the facts that matter and drop everything else.

## Output

Write a handoff note under 300 words, with the sections below in this order. Each section has a word budget. The budgets total 275. The first-command budget includes its code block, or for `none` its one-line explanation, so with the six headings (14 words) the note stays under 300 words.

1. **Goal** (30 words max): what the user wants done, in one or two sentences.
2. **Decisions and reasons** (70 words max): each decision that was in doubt. Skip decisions that were never in doubt. Give a reason only when it stops a dead end from being repeated; otherwise state the decision alone.
3. **Files changed** (50 words max): paths only, one per line, preceded by the branch or worktree name and path if the work lives in one. No contents, no diffs. If no files changed (analysis or review), write `none` as the only path line.
4. **Done and verified** (60 words max): what is finished, and how you checked it (the test, build, or read-through you ran). Say "not verified" if you did not check.
5. **Left to do** (50 words max): what remains, in the order it should be done.
6. **First command** (15 words max, counting the code block, or for `none` the one-line explanation): the single command to run next, in a code block. If nothing is left, write `none` in place of the code block and say in one line why the work is complete or blocked.

## Rules

- Drop tool output, failed attempts that no longer matter, and file contents the next session can re-read.
- In "Decisions and reasons", keep only the reasons a future session would need to avoid repeating a dead end.
- Do not invent verification. If a step was not run, say so under "Done and verified".
- If the work lives in a branch or worktree, include its name and path as the first line under "Files changed" so the next session knows where to look. The branch line and `none` are the only non-path lines allowed there. If no files changed, `none` is the only path line.
- Never put secrets in the note: no keys, tokens, or passwords. If one is already in the note, remove it before you send.
- Write the note as the final message, or to a file if the user names one. Do not write a file unless asked.
