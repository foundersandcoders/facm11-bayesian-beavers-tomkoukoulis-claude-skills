---
name: resolve-github-pr-threads
description: Resolve the review threads on a GitHub pull request whose findings are fixed in the commit that is pushed, and leave the rest open. Use when the user asks to resolve comments or review threads on a PR, usually after pushing fixes, for example "fix the issues, resolve the relevant comments, and re-review".
---

# Resolve GitHub PR Threads

## Objective

Close the review threads whose findings are fixed, so the PR's Conversation tab shows only what is still open. Each closed thread gets a reply that names the commit that fixed it.

## Rules

- **Check each thread against the code on the PR's head before resolving it.** Read the current code at the thread's path and line on that commit. Don't resolve on a fix agent's word alone, and don't resolve because a thread is marked outdated: outdated only means its line moved.
- **Resolve only what you checked.** If a thread is not fixed, or you are not sure, leave it open and say why.
- **A fix in another PR doesn't count.** Only a fix on this PR's head makes a thread fixed. For a thread fixed in another PR, reply with a link to that PR and leave the thread open. Don't resolve it.
- **Don't resolve a thread that is deliberately not changed** unless the user agrees. Reply with the reason and ask, when you can ask the user. A background run can't ask, so it posts nothing and puts the reason and the drafted reply in the report.
- **Don't change code, don't push, don't unresolve, and don't post reviews.** This skill only replies to threads and resolves them.

## Workflow

### 1. Identify the PR and its head

- Accept a number, URL or branch, as for `review-github-pr`.
- Get the head and base commits and the URL from GitHub. Checks read files at the head commit, or at the base commit for LEFT-side threads (step 3), so you don't need a local checkout:
  ```bash
  gh pr view <n> --repo <owner>/<repo> --json state,url,headRefOid,baseRefOid --jq '{state, url, headRefOid, baseRefOid}'
  ```
- If the PR is closed or merged, stop and tell the user.

### 2. List the unresolved threads

Use GraphQL, because the REST API can't tell whether a thread is resolved. The query takes an `$after` cursor, so page through every thread. Start by making the run's directory:

```bash
mktemp -d
```

```bash
gh api graphql -F owner=<owner> -F repo=<repo> -F number=<n> -f query='
query($owner: String!, $repo: String!, $number: Int!, $after: String) {
  repository(owner: $owner, name: $repo) {
    pullRequest(number: $number) {
      reviewThreads(first: 100, after: $after) {
        pageInfo { hasNextPage endCursor }
        nodes { id isResolved isOutdated path line originalLine diffSide
          comments(first: 50) { totalCount nodes { databaseId author { login } body } } }
      }
    }
  }
}' > <dir>/pages.jsonl
```

Note the path that `mktemp -d` printed. Shell variables don't carry between Bash calls, so copy that path as text into every command in this run, where this section writes `<dir>`. Both files go inside it: pages go to `<dir>/pages.jsonl`, and open threads go to `<dir>/open.json`. The command above is the first page, written with `>`, and it takes no `after`. While `hasNextPage` is true, run the same command again with `-F after=<endCursor>` from the last page, and append that page to `<dir>/pages.jsonl` with `>>`. The file is how the pages reach later steps. Check the exit status of every page fetch. If any page's command exits nonzero, stop the run and report that the fetch failed. Don't run the jq step below, because a failed fetch can leave a file that looks like an empty listing. When every page is in, keep the unresolved threads:

```bash
jq -s '[.[].data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved | not)]' <dir>/pages.jsonl > <dir>/open.json
```

`<dir>/open.json` is the array of unresolved threads. To get one thread in a later call, use its `id` from step 2: `jq -c --arg id <thread id> '.[] | select(.id == $id)' <dir>/open.json`.

Read the first comment of each thread for the finding. The first comment is the finding, and `comments(first: 50)` is enough to see it and any replies. If `totalCount` is over 50, the replies past the first 50 aren't listed, so the reply check in step 4 can't see them: treat that thread as unsure and leave it open.

### 3. Check each thread

For each unresolved thread:

1. Read the finding in the first comment.
2. Read the code the thread is about. `line` is a number on the side named by `diffSide`, so check `diffSide` first:
   - **`RIGHT`**: `line` is a line of the head file. Read the head at `headRefOid`, around `line`. If `line` is null, the line is no longer in the diff, so start from `originalLine` (the line on the commit that was reviewed) and search for the code in the same file.
   - **`LEFT`**: `line` and `originalLine` are line numbers in the base file, not the head, so don't read the head at `line`. Read the base at `baseRefOid`, around `originalLine`, to see the code the finding is about. Then search the head file for that code. If the search finds exactly one match, check that match. If it finds none or several, leave the thread open as Unsure and say so. A line the PR removed usually finds none.

   For a base read, put `<baseRefOid>` in place of `<headRefOid>` in the command below. Encode the path first, because a path can contain characters that break a URL, and read the file with the raw media type. The default JSON response has an empty `content` for files over 1 MB, so don't use it:
   ```bash
   path_enc=$(printf '%s' '<path>' | jq -rR @uri)
   gh api -H 'Accept: application/vnd.github.raw' "repos/<owner>/<repo>/contents/$path_enc?ref=<headRefOid>" | cat -n | sed -n '<start>,<end>p'
   ```
   If the output is empty, the file couldn't be read: leave the thread open as Unsure.
   If the code moved, search for it in the same file. If the search finds exactly one match, that is the code. If it finds several, the code is not identified: leave the thread open as Unsure and name each candidate line in the report. If `path` no longer exists at the head, look at the PR's file list (`gh api --paginate repos/<owner>/<repo>/pulls/<n>/files`) to see whether it was renamed or removed. A rename gives a `previous_filename`.
3. Decide one of:
   - **Fixed**: the code at the head no longer has the problem. Find the commit that made the change. List the commits that touched the file up to the head, newest first, with every page. The `path=` filter doesn't follow renames, so if the file has a `previous_filename`, list that name as well:
     ```bash
     path_enc=$(printf '%s' '<path>' | jq -rR @uri)
     gh api --paginate "repos/<owner>/<repo>/commits?sha=<headRefOid>&path=$path_enc" --jq '.[] | "\(.sha[0:7]) \(.commit.message | split("\n")[0])"'
     ```
     The fixing commit is the newest one whose change removes the problem. Check its change to the file with `gh api repos/<owner>/<repo>/commits/<sha> --jq '.files[] | select(.filename == "<path>") | .patch'`. GitHub leaves `patch` out for large or binary diffs. When it's missing, get the parent with `gh api repos/<owner>/<repo>/commits/<sha> --jq '.parents[0].sha'`, read the file at the parent and at `<sha>` with the raw command from item 2, and compare them. If several commits each made part of the change, write "fixed in several commits". If no commit matches, the thread is Unsure: leave it open.
   - **Fixed in another PR**: the code at the head still has the problem, but another open PR's head doesn't. List the open PRs with `--limit 1000`. If the list has 1000 entries, it may be cut off, so treat "Not fixed" as Unsure. Then run the step 3 read against each one's `headRefOid`:
     ```bash
     gh pr list --repo <owner>/<repo> --state open --limit 1000 --json number,url,headRefOid --jq '.[] | "\(.number) \(.url) \(.headRefOid)"'
     ```
     The PR's `url` is its link. Check the open PRs before deciding "Not fixed".
   - **Not fixed**: no fix in this PR or any other open PR you checked.
   - **Deliberately not changed**: the finding was reviewed and rejected, with a reason. If you can ask the user, reply with the reason and ask before resolving (step 4). If the run can't ask (a background run), leave the thread open, post nothing, and put the reason and the drafted reply in the report.
   - **Unsure**: leave it open, and say what you couldn't confirm.

### 4. Reply and resolve

Handle each thread in one Bash call, because shell variables don't carry between calls. In that call, set `thread_id` and `body`, and run the duplicate check before posting. The `thread` variable comes from the step 2 file. Use this for every reply:

```bash
thread_id=<thread id>
body=<reply text, from the case below>
thread=$(jq -c --arg id "$thread_id" '.[] | select(.id == $id)' <dir>/open.json)
if [ -z "$thread" ]; then
  echo "thread not found in the open list: no reply posted" >&2
  false
else
  if ! me=$(gh api user --jq .login) || [ -z "$me" ]; then
    echo "could not read the login, so the duplicate check can't run: no reply posted" >&2
    false
  elif printf '%s' "$thread" | jq -e --arg me "$me" --arg body "$body" 'any(.comments.nodes[]; .author.login == $me and .body == $body)' >/dev/null; then
    echo "already replied"
  else
    gh api graphql -f query='
mutation($id: ID!, $body: String!) {
  addPullRequestReviewThreadReply(input: {pullRequestReviewThreadId: $id, body: $body}) { comment { id } }
}' -f id="$thread_id" -f body="$body" || { echo "reply failed: thread left open" >&2; false; }
  fi
fi
```

The block exits nonzero when the thread isn't in the open list, the login lookup failed, or the reply failed, so a command chained after it with `&&` doesn't run. If the check prints "already replied", the reply is skipped. Set `body` for each case:

- **Fixed**: name the commit that made the fix. Set `sha=<short sha>` and `what="<one line on what changed>"`, then build the body with this line (the backticks are inside single quotes, so the shell keeps them):

  ```bash
  body=$(printf 'Fixed in `%s`: %s' "$sha" "$what")
  ```

  If several commits made it, use `body=$(printf 'Fixed in several commits: %s' "$what")` instead. Run the reply template, and chain the resolve after its `fi` with `&&` in the same call, so the thread is resolved only when the reply succeeded or was already there. A thread whose reply failed or wasn't found stays open and goes in the report. A thread that already has the reply is still resolved:
  ```bash
  gh api graphql -f query='
  mutation($id: ID!) {
    resolveReviewThread(input: {threadId: $id}) { thread { isResolved } }
  }' -f id="$thread_id"
  ```
- **Fixed in another PR**: `body="Fix is in [PR #<N>](<PR url>), which is still open. Leaving this open."` Run the reply template. Don't resolve.
- **Deliberately not changed**, when you can ask the user: `body="Not changing this: <reason>. Leaving it open for a decision."` Run the reply template, and ask the user before resolving. When the run can't ask, post nothing; put the reason and this text in the report.
- **Not fixed, or unsure**: post nothing. Leave the thread open, and list it in the report with the reason.

Use the thread's `id` from step 2, not its comment id. Pass the body with `-f`, which sends the value as written. `-F` reads a value that starts with `@` as a file, so don't use `-F` for the body. Inside double quotes, escape `$`, `` ` `` and `"` in the text.

**Long batches:** a run with many threads can go past the Bash time limit. For more than a few threads, run the per-thread calls as one script with `run_in_background`, tell the user it has started, and report when it finishes. A background run can't ask the user, so its deliberately-unchanged threads get no post (see step 3).

### 5. Verify

Read the threads again, with the query from step 2 (all pages), and check:
- each thread you resolved now has `isResolved` true
- each thread you replied to, or left open, still has `isResolved` false
- each reply you posted is on the right thread, so `comments` includes it

### 6. Report

- The threads resolved, each with `path:line`, the fixing commit or "fixed in several commits", and a few words on the fix.
- The threads left open, each with `path:line`, its status (fixed in another PR with its link, not fixed, deliberately not changed, or unsure, with what you couldn't confirm), and whether a reply was posted.
- Anything you did not check.

### 7. Clean up

After the report, remove the run's directory from step 2 with `rm -r <dir>`. Do this when the run finishes, and also when it stops early after step 2 (for example, a failed page fetch), before you report the stop. The directory holds only this run's page and thread files.
