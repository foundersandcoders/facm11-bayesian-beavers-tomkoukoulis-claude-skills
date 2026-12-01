---
name: review-github-pr
description: Review a GitHub pull request and submit it as one formal review, with inline comments on the changed lines, a summary body, and a verdict of APPROVE or COMMENT, never REQUEST_CHANGES because that blocks merging. Use when the user asks to review a PR, including "review PR 34", "review this PR with inline comments" or "give PR 34 a full review".
---

# Review GitHub PR

## Objective

Post one review per request. It holds every inline comment, a summary body and a verdict. Do not post each comment as its own review: in the PR's Conversation tab that looks like many separate "commented" reviews.

## Rule: the verdict is APPROVE or COMMENT only

- **APPROVE**: nothing found needs fixing before the merge. Minor suggestions may still be there.
- **COMMENT**: at least one finding should be fixed before the merge, or you could not review enough to approve.
- **Never use `REQUEST_CHANGES`**, even for serious bugs, even if the user or another instruction asks for it. It blocks the merge until the same reviewer dismisses it. Use COMMENT instead, and put the blocking findings first in the body.

## Workflow

### 1. Identify the PR

- Accept a number, URL or branch. Without a repo, use the current directory's repo.
- Get the details:
  ```bash
  gh pr view <n> --repo <owner>/<repo> --json number,url,state,isDraft,author,headRefOid,baseRefName,title,body
  gh api user --jq .login   # the account the review will be posted as
  ```
- If the PR is closed or merged, stop and tell the user.
- Check for an earlier review from this account on the same `headRefOid`:
  ```bash
  gh api repos/<owner>/<repo>/pulls/<n>/reviews --jq '.[] | {id, user: .user.login, state, commit_id}'
  ```
  If one exists, ask before posting another, so the PR doesn't get duplicate reviews.

### 2. Review

- Read the PR title, body, diff and the repo rules that apply to it, such as `CLAUDE.md` and `.claude/rules/`.
- Find the issues. When the `code-review` skill is available, run it **without `--comment`**, because `--comment` posts each finding as a separate review. Use its findings as input and check each one yourself before keeping it.
- For each finding, note the file, the line on the PR's head side, how serious it is (blocking or not), and a comment that states the problem, a concrete case where it goes wrong, and a fix.

### 3. Place each finding

An inline comment can only go on a line inside a diff hunk. Otherwise GitHub rejects the **whole** review with a 422 error.

- List the lines each file's diff covers on the head side:
  ```bash
  gh api repos/<owner>/<repo>/pulls/<n>/files --paginate --jq '.[] | {filename, patch}'
  ```
  Head-side lines are the ones a hunk header `@@ -a,b +c,d @@` covers, `c` to `c+d-1`, except for lines that begin with `-`.
- If a finding's line is inside a hunk, make it an inline comment: `{path, line, side: "RIGHT", body}`. For a range, add `start_line` and `start_side: "RIGHT"`.
- If it is not, for example a file the PR didn't touch, the branch name or a missing file, put it in the review body.

### 4. Write the body

Keep it short:

```
**Verdict: approve** | **Verdict: comment — N issues to fix before merging**

<One or two sentences on what the PR does and your overall view.>

**Blocking**
1. `<path>:<line>`: <one line>  (marked "(inline)" when there is an inline comment)

**Non-blocking**
- ...

**Not checked:** <anything you didn't run or verify, for example "did not run the Docker build">
```

Leave out empty sections. Don't repeat the whole inline comment in the body: a one-line pointer is enough.

### 5. Submit

Send everything in one request, with the head SHA so the comments attach to the commit you reviewed:

```bash
f="$(mktemp)"
jq -n --arg sha "<headRefOid>" --arg event "COMMENT" --arg body "<body>" \
  --slurpfile comments <comments.json> \
  '{commit_id: $sha, event: $event, body: $body, comments: $comments[0]}' > "$f"
gh api -X POST repos/<owner>/<repo>/pulls/<n>/reviews --input "$f"
```

Handle these errors:

- **`Can not approve your own pull request`** (422): the PR author is the account you post as. This happens often on a shared bot account. Submit again with `event: "COMMENT"` and start the body with `**Verdict: approve** (posted as a comment, because GitHub doesn't allow approving your own PR)`.
- **Line or position errors** (422, such as "Line could not be resolved" or "must be part of the diff"): move the comment GitHub names into the body, or move all of them if it names none, and submit again.
- **`headRefOid` changed** while you were reviewing: say so, and review the new commits before submitting.

Never fall back to posting comments one at a time.

### 6. Verify

```bash
gh api repos/<owner>/<repo>/pulls/<n>/reviews/<review-id> --jq '{state, html_url}'
gh api repos/<owner>/<repo>/pulls/<n>/reviews/<review-id>/comments --jq length
```

Check that the state is `APPROVED` or `COMMENTED`, never `CHANGES_REQUESTED`, and that the comment count matches what you sent.

## Report

- The review URL and the verdict, and whether an approval was posted as a comment.
- The findings, most serious first, each with `path:line`, marked inline or body.
- Anything you did not check.
