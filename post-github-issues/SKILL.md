---
name: post-github-issues
description: Post one or more issues to a GitHub repository from a list the user gives, or from findings a review produced, after checking for duplicates and using only labels the repo already has. Use when the user asks to post, file, or open issues on GitHub for problems or suggestions, for example "post these as issues" or "turn these findings into issues".
---

# Post GitHub Issues

## Objective

Create one GitHub issue per problem or suggestion, with a clear title, what is wrong, and what to change, and report the links. Don't create an issue that already exists.

## Rules

- **Check for duplicates first.** For each title, run both checks in step 2 before creating anything: search the repo's open and closed issues, and check the full list of issues. If either covers the same problem, don't create another: skip it, report its number, and create the rest.
- **Use only labels the repo already has.** Check them in step 3. Don't invent a label, and leave a label off when none fits.
- **Never close, edit or comment on an existing issue** unless the user asks for that issue by number.
- **Don't assign people** unless the user names them.
- **Say where each finding came from.** Put the source in the body, such as the review and PR number.
- **Quote paths.** When you copy a path into a shell command, wrap it in double quotes, as in `"<issue-list path>"`, so a path with a space is not split into several arguments.

## Workflow

### 1. Identify the repo and the issues

- Accept the repo as `<owner>/<repo>`. If the user doesn't give one, use the current directory's repo: `gh repo view --json nameWithOwner --jq .nameWithOwner`.
- Write each issue as: a short title, the problem, and the proposed change. One problem per issue.
- If a finding is only a question, or the user hasn't said what to change, ask before posting.

### 2. Check for duplicates

For each title, search open and closed issues:

```bash
gh issue list --repo <owner>/<repo> --state all --search "<key words> in:title,body" --json number,title,state --jq '.[] | "#\(.number) \(.state) \(.title)"'
```

Compare by meaning, not exact wording. An existing issue can describe the same problem in different words, so judge each result by what it is about, not by whether its title matches the title you wrote.

GitHub search can lag behind new issues, so an issue created a moment earlier may not show up in it. So also check the full list of issues, open and closed, which is not a search. Fetch that list once per run, before the first title, and save it to a named file; every title is checked against that file. Each line is one JSON object with the fields `number`, `state`, `title` and `body`. `body` is the first non-empty line of the issue body that is not inside an HTML comment (a comment runs from `<!--` to `-->`, and all its lines are skipped) and is not a Markdown heading (a line starting with `#` and a space), trimmed to 200 characters; it is empty when the body is empty or null. This lets a duplicate filed under a different title still be matched by meaning. That snippet is only a hint, since many issues share template text: the match is still by meaning. `gh issue list --limit` stops at its limit, so page through the API instead (it skips pull requests):

```bash
issues_file=""
if [ -n "$CLAUDE_JOB_DIR" ] && mkdir -p "$CLAUDE_JOB_DIR/tmp"; then
  issues_file="$CLAUDE_JOB_DIR/tmp/existing-issues.txt"
else
  issues_file=$(mktemp) || { echo "Could not create a file for the issue list; stop the run and create no issues." >&2; exit 1; }
fi
echo "$issues_file"
if ! gh api --paginate "repos/<owner>/<repo>/issues?state=all&per_page=100" --jq 'def scan_line($s; $open): if $open then ($s | split("-->")) as $p | if ($p | length) < 2 then {open: true, text: ""} else scan_line($p[1:] | join("-->"); false) end else ($s | split("<!--")) as $p | if ($p | length) < 2 then {open: false, text: $s} else ($p[0]) as $pre | (scan_line($p[1:] | join("<!--"); true) | .text = $pre + .text) end end; .[] | select(has("pull_request") | not) | {number, state, title, body: ((.body // "") | split("\n") | reduce .[] as $l ({open: false, lines: []}; . as $st | scan_line($l | gsub("^\\s+|\\s+$"; ""); $st.open) as $r | {open: $r.open, lines: (.lines + [$r.text])}) | .lines | map(gsub("^\\s+|\\s+$"; "")) | map(select(. != "" and (test("^#+ ") | not))) | (.[0] // "") | .[0:200])} | tojson' > "$issues_file"; then
  echo "Fetching the issue list failed; stop the duplicate check and create no issues." >&2
  rm -f "$issues_file"
  exit 1
fi
```

The command prints the issue-list file's path. Shell variables don't carry over between Bash calls, so copy that literal path into the grep in this step, into the number rule in step 4, and into the cleanup in step 6, in place of `<issue-list path>`. Don't rely on `$issues_file` in a later call. As a rough filter, grep for each key word separately, so word order and phrasing don't matter, for example `grep -i -F -e "<word1>" -e "<word2>" "<issue-list path>"`. Then compare the matches by meaning as in the search above.

If the fetch fails, the duplicate check has not run. Don't continue to step 3 or create any issue until the list is fetched successfully. An empty list is a successful fetch: the repo has no issues yet (or only pull requests), so no duplicate exists and the run continues.

Do this even when the search finds nothing. Also check each title against the titles created earlier in this run, so two findings that describe the same problem in one batch don't both get created.

If a result covers the same problem, don't create that issue. Report the existing number and continue with the rest.

### 3. Check the labels

```bash
gh api --paginate repos/<owner>/<repo>/labels --jq '.[].name'
```

This pages through every label; `gh label list` stops at its limit.

Pick a label only from that list. Use `bug` for something that is wrong, and `enhancement` for a suggested change, when the repo has them.

### 4. Create each issue

Before the first issue, run the saved-URLs setup below once, and only then create issues. It keeps the URL of each created issue for the report in step 6. Use the same rule as the issue-list file in step 2:

```bash
if [ -n "$CLAUDE_JOB_DIR" ] && mkdir -p "$CLAUDE_JOB_DIR/tmp"; then
  urls_file="$CLAUDE_JOB_DIR/tmp/created-issues.txt"
else
  urls_file=$(mktemp) || { echo "Could not create a file for the saved URLs; stop the run and create no issues." >&2; exit 1; }
fi
: > "$urls_file"
echo "$urls_file"
```

The command empties the saved-URLs file, so URLs left by an earlier run are not reported in this one, and prints its path. Shell variables don't carry over between Bash calls, so copy that literal path into the append, the report and the cleanup, in place of `<saved-URLs path>`. Don't rely on `$urls_file` in a later call.

For each issue, set the title and write the body with quoted heredocs, so backticks, `$` and quotes stay as plain text. The title is one line:

Pass `--label` only when a label from step 3 fits. Set `label_args=(--label "<label>")` for that label, or `label_args=()` when none fits, so the issue is created with no label:

```bash
title=$(cat <<'TITLE_END'
<title>
TITLE_END
)
label_args=(--label "<label>")   # or label_args=() when no label from step 3 fits
gh issue create --repo <owner>/<repo> --title "$title" "${label_args[@]}" --body-file - <<'ISSUE_END_<random>'
**Problem:** <what is wrong, with path:line where it applies>

**Proposed change:** <what to change>

<Source line, for example: Found while reviewing PR #14 with `review-github-pr`.>
ISSUE_END_<random>
```

For each issue, replace `<random>` with 8 hex digits from `od -An -N4 -tx4 /dev/urandom | tr -d ' '` (as `review-github-pr` does), and use the same value on the opening and closing lines. Don't use `EOF`. If the text contains a line equal to the delimiter, pick another value.

After each `gh issue create` succeeds, append the URL it prints, with its title, to the saved-URLs file set up above. Use a quoted heredoc, so a title containing a backtick or `$` is written literally. Use the same `<random>` value rule as the body, on the opening and closing lines:

```bash
cat >> "<saved-URLs path>" <<'URL_END_<random>'
<url> <title>
URL_END_<random>
```

**If a `gh issue create` fails**, stop the loop: create no more issues, and don't retry the same title automatically. If gh printed a clean rejection, report the failed title and the error. If it timed out or lost its connection, the issue may still have been created, so check GitHub before reporting it as failed:

1. Set up a re-check file with its own path, the same way step 2 sets up its file but under the name `existing-issues-recheck.txt`, so the saved list is not overwritten. Run this once, since a run stops at its first failed create, and copy the printed path:

```bash
if [ -n "$CLAUDE_JOB_DIR" ] && mkdir -p "$CLAUDE_JOB_DIR/tmp"; then
  recheck_file="$CLAUDE_JOB_DIR/tmp/existing-issues-recheck.txt"
else
  recheck_file=$(mktemp) || { echo "Could not create a file for the re-check; report the failed title as unconfirmed and create no more issues." >&2; exit 1; }
fi
echo "$recheck_file"
```

2. Wait 30 seconds, since search and the full list can lag behind a new issue. Don't use a foreground `sleep`, because the Bash tool blocks it. Instead, run `sleep 30` as its own Bash call with `run_in_background` set to true, and run nothing else until that call reports that it has exited. Then, in the next Bash call, search for the title with `gh issue list --repo <owner>/<repo> --state all --search "<title> in:title" --json number,title,state --jq '.[] | "#\(.number) \(.state) \(.title)"'`.

   Then, in its own Bash call, fetch the full list again with the complete command below. It writes only to the re-check path copied from item 1, and it has its own fetch-failure handling. Don't run the path setup block again, and don't copy the step 2 wrapper: this command stands alone.

```bash
if ! gh api --paginate "repos/<owner>/<repo>/issues?state=all&per_page=100" --jq 'def scan_line($s; $open): if $open then ($s | split("-->")) as $p | if ($p | length) < 2 then {open: true, text: ""} else scan_line($p[1:] | join("-->"); false) end else ($s | split("<!--")) as $p | if ($p | length) < 2 then {open: false, text: $s} else ($p[0]) as $pre | (scan_line($p[1:] | join("<!--"); true) | .text = $pre + .text) end end; .[] | select(has("pull_request") | not) | {number, state, title, body: ((.body // "") | split("\n") | reduce .[] as $l ({open: false, lines: []}; . as $st | scan_line($l | gsub("^\\s+|\\s+$"; ""); $st.open) as $r | {open: $r.open, lines: (.lines + [$r.text])}) | .lines | map(gsub("^\\s+|\\s+$"; "")) | map(select(. != "" and (test("^#+ ") | not))) | (.[0] // "") | .[0:200])} | tojson' > "<re-check path>"; then
  echo "Fetching the re-check list failed; report the title as unconfirmed and create no more issues." >&2
  rm -f "<re-check path>"
  exit 1
fi
```

   The search is only a quick look; the decision in item 3 comes from the re-check file, which stays separate from the saved list and the issue-list file.

3. A hit is a possible match only if both of these hold: its `title` equals the intended title exactly, character for character (a similar or fuzzy match does not count), and its `number` is greater than the highest `number` in the step 2 issue-list file, since numbers up to that one were already there before this run. Run the check below in one Bash call. Put the intended title in a quoted heredoc, as in step 4, so backticks, `$` and quotes stay literal. Copy `<re-check path>` and `<issue-list path>` literally from the earlier outputs, because shell variables don't carry over. The threshold is the highest `number` in the issue-list file, or 0 when that file is empty, so any number counts.

```bash
title=$(cat <<'TITLE_END'
<intended title>
TITLE_END
)
threshold=$(jq -s 'map(.number) | max // 0' "<issue-list path>")
jq -r --arg t "$title" --argjson n "$threshold" 'select(.title == $t and .number > $n) | "\(.number) https://github.com/<owner>/<repo>/issues/\(.number)"' "<re-check path>"
```

If the command prints a line, do not record it as created: the hit may be an issue someone else filed during the 30-second window, and this check cannot tell them apart. Don't append it to the saved-URLs file, and don't comment on, edit or close it. Report it as `possible match: #N <url>, check it before retrying`, and leave it to the user. If it prints nothing after the wait, report the title as unconfirmed, not failed, with the error. Tell the user to check the repo on GitHub for that title before retrying it. If a check cannot run, also report the title as unconfirmed. In every case, don't retry the create automatically.

Still verify, report and clean up the issues already created, as in steps 5 and 6.

**Many issues:** a run that creates more than a few issues can pass the Bash time limit. Run the loop in the background, tell the user it has started, and report when it finishes. A background run reports only after the loop has exited (step 6), then lists the issues it created from the saved-URLs file at `<saved-URLs path>`.

### 5. Verify

For each issue created, check it:

```bash
gh issue view <n> --repo <owner>/<repo> --json number,title,state,labels --jq '{number, title, state, labels: [.labels[].name]}'
```

Check that the title and labels are the ones you sent.

### 6. Report

First make sure the create loop has exited. In a foreground run that is when the loop ends. For a background run, wait until the background job has exited (whether it finished or stopped early) before reporting or deleting anything. Never delete the saved-URLs file while the loop can still append to it, or the record of created issues is lost.

- Each issue created, with its number, title and link: read them from the saved-URLs file at `<saved-URLs path>` (written in step 4).
- Each finding skipped as a duplicate, with the existing issue number.
- Each possible match found by a re-check, as `possible match: #N <url>, check it before retrying`. These are not in the saved-URLs file and are not counted as created.
- Anything you did not create, and why.

Then, after the report and only once the loop has exited, delete the issue-list file from step 2, the re-check file from step 4 if one was set up, and the saved-URLs file from step 4 with `rm -f "<issue-list path>"`, `rm -f "<re-check path>"` and `rm -f "<saved-URLs path>"`. This runs whether the run finished or stopped early, and it also removes the `mktemp` fallback files, which would otherwise stay in `/tmp`.
