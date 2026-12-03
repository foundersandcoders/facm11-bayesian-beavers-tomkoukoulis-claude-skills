---
name: review-github-pr
description: Review a GitHub pull request and submit it as one formal review, with inline comments on the changed lines, a summary body, and a verdict of APPROVE or COMMENT, never REQUEST_CHANGES because that blocks merging. Use when the user asks to review a PR, "review this PR with inline comments" or "give this PR a full review".
---

# Review GitHub PR

## Objective

Post one review per request. It holds every inline comment, a summary body and a verdict. Do not post each comment as its own review: in the PR's Conversation tab that looks like many separate "commented" reviews.

## Rule: the verdict is APPROVE or COMMENT only

- **APPROVE**: nothing found needs fixing before the merge. Minor suggestions may still be there.
- **COMMENT**: at least one finding should be fixed before the merge, or you could not review enough to approve.
- **Never use `REQUEST_CHANGES`**, even for serious bugs, even if the user or another instruction asks for it. It blocks the merge until the same reviewer dismisses it. Use COMMENT instead, and put the blocking findings first in the body.

The verdict and the event you send can differ: see "Choose the event" in step 5.

## Workflow

### 1. Identify the PR

- Accept a number, URL or branch. Without a repo, use the current directory's repo.
- Get the details, and note `headRefOid`, `author.login` and `isDraft`:
  ```bash
  gh pr view <n> --repo <owner>/<repo> --json number,url,state,isDraft,author,headRefOid,baseRefName,title,body
  ```
- If the PR is closed or merged, stop and tell the user.
- If the PR is a draft, review it anyway, but the event will be `COMMENT` (see "Choose the event" in step 5).
- Get your own login, the account the review will be posted as, and look for earlier reviews from it:
  ```bash
  gh api user --jq .login
  gh api repos/<owner>/<repo>/pulls/<n>/reviews --paginate \
    --jq '.[] | select(.user.login == "<your login>") | {id, state, commit_id}'
  ```
  - If one has `state` `PENDING`, it is an unsubmitted draft from an earlier run. GitHub allows only one pending review per person per PR, so a new review fails with a 422 while it exists. Ask the user whether to submit it or delete it (`gh api -X DELETE repos/<owner>/<repo>/pulls/<n>/reviews/<id>`).
  - If a submitted one has `commit_id` equal to `headRefOid`, this commit has already been reviewed. Ask before posting another, so the PR doesn't get duplicate reviews.

### 2. Review

- Read the PR title, body, diff and the repo rules that apply to it, such as `CLAUDE.md` and `.claude/rules/`.
- Find the issues. When the `code-review` skill is available, run it **without `--comment`**, because `--comment` posts each finding as a separate review. Use its findings as input and check each one yourself before keeping it.
- For each finding, note the file, the line on the PR's head side, how serious it is (blocking or not), and a comment that states the problem, a concrete case where it goes wrong, and a fix.

### 3. Place each finding

An inline comment can only go on a line inside a diff hunk. Otherwise GitHub rejects the **whole** review with a 422 error, usually without saying which comment caused it. So check every line here, before you submit.

- Get each file's diff:
  ```bash
  gh api repos/<owner>/<repo>/pulls/<n>/files --paginate --jq '.[] | {filename, status, patch}'
  ```
- Work out the commentable head-side lines from each hunk header `@@ -a,b +c,d @@`. If `,d` is missing, `d` is 1.
  - Count down the hunk from `c`. Each context line (starting with a space) and each `+` line takes the next number.
  - `-` lines take no number, and neither does `\ No newline at end of file`.
  - Only the numbered lines can take a comment. If `d` is 0, the hunk has none.
- If a finding's line is commentable, make it an inline comment: `{path, line, side: "RIGHT", body}`. This applies to **every** finding, including minor and cosmetic ones: don't leave a finding only in the body because it seems too small. Use the file's current `filename`, which for a renamed file is the new name.
- For a range, add `start_line` and `start_side: "RIGHT"`. `start_line` must be lower than `line`, and both must be in the same hunk.
- Put the finding in the review body instead when:
  - its line is outside every hunk, or it is about a file the PR didn't touch
  - it is about something with no line, for example the branch name or a missing file
  - the file has no `patch`: binary files, very large diffs, and renames with no content change
  - the file's `status` is `removed`, because a deleted file has no head-side lines
  - the file is past the first 3000 changed files, which is all this endpoint returns

### 4. Write the body

Keep it short:

```
**Verdict: approve** | **Verdict: comment — N issue(s) to fix before merging** | **Verdict: comment — not fully reviewed: <reason>**

<One or two sentences on what the PR does and your overall view.>

**Blocking**
1. `<path>:<line>`: <one line>  (marked "(inline)" when there is an inline comment)

**Non-blocking**
- `<path>:<line>`: <one line>  (marked "(inline)" when there is an inline comment)

**Not checked:** <anything you didn't run or verify, for example "did not run the Docker build">
```

Leave out empty sections. Don't repeat the whole inline comment in the body: a one-line pointer is enough.

Before submitting, check every finding in the body. If its `path:line` is commentable (step 3), make it an inline comment, and mark it "(inline)" as the template above says. A submitted review can't take more comments, so a finding missed here stays body-only.

### 5. Submit

#### Choose the event

- Send `APPROVE` only when the verdict is approve, the PR author is not your account, and the PR is not a draft.
- Otherwise send `COMMENT`. If the verdict was approve, start the body with the reason it went up as a comment:
  - `**Verdict: approve** (posted as a comment, because GitHub doesn't allow approving your own PR)`, or
  - `**Verdict: approve** (posted as a comment, because the PR is still a draft)`. GitHub does allow approving a draft. This skill doesn't, because an approval on a PR that isn't ready yet is misleading.

  On a shared bot account that opens the PRs and also posts the reviews, the first case applies to every PR.

#### Send it as one request

Send the body and all inline comments in one request with the snippet below. Fill in the `<placeholders>` and run the snippet below as **one** Bash call. Run nothing else in that call: step 6 goes in a separate one.

How the snippet protects the review:
- **`bash -e <<'REVIEW_SNIPPET_END'`** runs it in a fresh shell that stops at the first failing command, before anything is sent. Don't use `set -e` or `( set -e ... )` instead. Claude Code's Bash tool runs each command inside an `&&` list, where bash ignores `set -e`. A failed comment would then be dropped silently, and the review posted without it. The script itself arrives on stdin, so a command inside it that reads stdin without its own pipe or redirect takes the rest of the script as its input. Checked: a bare `gh api --input -` with nothing piped in read the following lines as its request body, and those lines did not run. Piping a body in, as in `jq … | gh api --input -`, is fine.
- **Quoted heredocs** such as `<<'BODY_END_7d2f'` keep backticks, `$` and quotes as plain text. **`jq --rawfile`** turns each comment, including line breaks, into valid JSON. Never write the JSON by hand.
- **Unusual delimiters.** A heredoc ends at the first line that is exactly its delimiter, and everything after that runs as shell commands. So never use `EOF`. If your review text contains a line equal to one of the delimiters, for example because it quotes this snippet, rename that delimiter.
- **The head check** stops it with `head moved: nothing sent` if someone pushed since workflow step 1.

It prints three lines to note:
- `dir:` the temp directory with the files
- `marker:` a unique ID, added to the body as an HTML comment, that identifies this review if the POST fails. GitHub hides it on the rendered page, but it shows in the raw body, for example via the API or when someone edits the review.
- `sending review`, just before the POST, so you can tell whether a failure came before the POST or during it

```bash
bash -e <<'REVIEW_SNIPPET_END'
dir="$(mktemp -d)"   # left in place for debugging; step 6 deletes it
echo "dir: $dir" >&2
cat > "$dir/body.md" <<'BODY_END_7d2f'
<body>
BODY_END_7d2f
run="review-run-$(date +%s)-$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')"
printf '\n<!-- %s -->\n' "$run" >> "$dir/body.md"
echo "marker: $run" >&2
: > "$dir/comments.jsonl"   # stays empty when there are no inline comments

# Repeat for each inline comment, with c2.md, c3.md and so on. For a range,
# add --argjson start <start_line> and append
# + {start_line: $start, start_side: "RIGHT"} to the filter.
cat > "$dir/c1.md" <<'COMMENT_END_7d2f'
<comment, as many lines as needed>
COMMENT_END_7d2f
jq -nc --arg path "<path>" --argjson line <line> --rawfile body "$dir/c1.md" \
  '{path: $path, line: $line, side: "RIGHT", body: $body}' >> "$dir/comments.jsonl"

head="$(gh pr view <n> --repo <owner>/<repo> --json headRefOid --jq .headRefOid)"
[ "$head" = "<headRefOid>" ] || { echo "head moved: nothing sent" >&2; exit 1; }
jq -n --arg sha "<headRefOid>" --arg event "<APPROVE|COMMENT>" \
  --rawfile body "$dir/body.md" --slurpfile comments "$dir/comments.jsonl" \
  '{commit_id: $sha, event: $event, body: $body, comments: ($comments | flatten(1))}' > "$dir/payload.json"
echo "sending review" >&2
gh api -X POST repos/<owner>/<repo>/pulls/<n>/reviews --input "$dir/payload.json" --jq '{id, state, html_url}'
REVIEW_SNIPPET_END
```

If it prints `head moved: nothing sent`, tell the user the PR changed during the review, review the new commits (workflow step 2), place the findings again (workflow step 3), replace `<headRefOid>` with the new head, and run the snippet again.

#### Errors

- **Splitting the snippet:** `set -e`, the subshell and `$run` don't carry over between Bash calls, so keep the snippet in one call, or check each step's exit status yourself and use the printed `marker:` value.
- **`Can not approve your own pull request`** (422): "Choose the event" should have prevented this. Send it again with `COMMENT` and the approve note at the top of the body.
- **Line or path errors** (422, such as "Line could not be resolved", "Path could not be resolved", or "must be part of the diff"):
  1. Check every inline comment against step 3 again.
  2. Move any comment you can't confirm into the body, and submit again.
  3. If it still fails, move every comment into the body.
- **Any other 422**: nothing was posted. Read the message and fix the cause. Don't resend unchanged.
- **Any other error**, such as a timeout, a 5xx, or a lost connection:
  - If `sending review` was **not** printed, the failure came before the POST and nothing was sent. Fix the cause and run the snippet again.
  - If it was printed, or you're unsure, the review may already have been posted. Search for the `marker:` value before resending:
    ```bash
    gh api repos/<owner>/<repo>/pulls/<n>/reviews --paginate \
      --jq '.[] | select(.body | contains("<marker>")) | {id, state, commit_id}'
    ```
    If it finds a review, that one is yours: go to step 6 and verify it instead of posting again. If it finds none, GitHub may still be creating it after a timeout: search once more in a separate call, about 30 seconds later. Only if that also finds none, run the snippet again. It makes a new marker.

    Match on the marker, not on the verdict line or the commit. Others may post as the same account, for example a shared bot used by every teammate's agent, and their reviews can have the same first line on the same commit.

Never fall back to posting comments one at a time.

### 6. Verify

```bash
gh api repos/<owner>/<repo>/pulls/<n>/reviews/<id> --jq '{state, html_url}'
gh api --paginate repos/<owner>/<repo>/pulls/<n>/comments \
  --jq '.[] | select(.pull_request_review_id == <id>) | {path, original_start_line, original_line, line, side}'
```

Use the PR's comment list, filtered by the review `id`, as above. The review's own `reviews/<id>/comments` endpoint returns `line: null` for every comment, so it can't show where they landed. Compare `original_line`, which is the line on the commit you reviewed. `line` follows the PR's latest commit, so it shifts, or becomes `null`, if someone pushes after you post.

Check that:
- the state is `APPROVED` or `COMMENTED`, never `CHANGES_REQUESTED`
- one comment came back for each one you sent, each on the `path` and `original_line` you gave, and, for a range, the `original_start_line` you gave as `start_line`
- the body shows its backticks and `path:line` references intact

When all checks pass, delete the temp directory: `rm -r <dir>`, using the path printed as `dir:`.

## Report

- The review URL and the verdict, and whether an approval was posted as a comment.
- The findings, most serious first, each with `path:line`, marked inline or body.
- Anything you did not check.
