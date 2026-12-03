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
- **Don't resolve a thread that is deliberately not changed** unless the user agrees. Reply with the reason, then ask.
- **Don't change code, don't push, don't unresolve, and don't post reviews.** This skill only replies to threads and resolves them.

## Workflow

### 1. Identify the PR and its head

- Accept a number, URL or branch, as for `review-github-pr`.
- Get the head commit and the URL from GitHub. Every check in this skill reads files at that commit, so you don't need a local checkout:
  ```bash
  gh pr view <n> --repo <owner>/<repo> --json state,url,headRefOid --jq '{state, url, headRefOid}'
  ```
- If the PR is closed or merged, stop and tell the user.

### 2. List the unresolved threads

Use GraphQL, because the REST API can't tell whether a thread is resolved. The query takes an `$after` cursor, so page through every thread:

```bash
gh api graphql -F owner=<owner> -F repo=<repo> -F number=<n> -f query='
query($owner: String!, $repo: String!, $number: Int!, $after: String) {
  repository(owner: $owner, name: $repo) {
    pullRequest(number: $number) {
      reviewThreads(first: 100, after: $after) {
        pageInfo { hasNextPage endCursor }
        nodes { id isResolved isOutdated path line originalLine
          comments(first: 50) { totalCount nodes { databaseId author { login } body } } }
      }
    }
  }
}'
```

The first page takes no `after`. While `hasNextPage` is true, run the same command again with `-F after=<endCursor>` from the last page, and collect the `nodes` from every page.

Keep the threads where `isResolved` is false. Read the first comment of each for the finding. The first comment is the finding, and `comments(first: 50)` is enough to see it and any replies. If `totalCount` is over 50, the replies past the first 50 aren't listed, so the reply check in step 4 can't see them: treat that thread as unsure and leave it open.

### 3. Check each thread

For each unresolved thread:

1. Read the finding in the first comment.
2. Read the current code at `path`, around `line` (the thread's line on the head commit), at `headRefOid`. If `line` is null, the line is no longer in the diff, so start from `originalLine` (the line on the commit that was reviewed) and search for the code in the same file. Encode the path first, because a path can contain characters that break a URL:
   ```bash
   path_enc=$(printf '%s' '<path>' | jq -rR @uri)
   gh api "repos/<owner>/<repo>/contents/$path_enc?ref=<headRefOid>" --jq .content | base64 -d | cat -n | sed -n '<start>,<end>p'
   ```
   If the code moved, search for it in the same file. If `path` no longer exists at the head, look at the PR's file list (`gh api repos/<owner>/<repo>/pulls/<n>/files`) to see whether it was renamed or removed.
3. Decide one of:
   - **Fixed**: the code at the head no longer has the problem. Find the commit that made the change. List the commits that touched the file up to the head, newest first:
     ```bash
     gh api "repos/<owner>/<repo>/commits?sha=<headRefOid>&path=$path_enc" --jq '.[] | "\(.sha[0:7]) \(.commit.message | split("\n")[0])"'
     ```
     The fixing commit is the newest one whose patch removes the problem. Check its diff for the file with `gh api repos/<owner>/<repo>/commits/<sha> --jq '.files[] | select(.filename == "<path>") | .patch'`. If several commits each made part of the change, write "fixed in several commits".
   - **Fixed in another PR**: the code at the head still has the problem, but another PR's head doesn't. List the open PRs, then run the step 3 read against each one's `headRefOid`:
     ```bash
     gh pr list --repo <owner>/<repo> --state open --json number,url,headRefOid --jq '.[] | "\(.number) \(.url) \(.headRefOid)"'
     ```
     The PR's `url` is its link. Check the open PRs before deciding "Not fixed".
   - **Not fixed**: no fix in this PR or any other open PR you checked.
   - **Deliberately not changed**: the finding was reviewed and rejected, with a reason. If you can ask the user, reply with the template in step 4 and ask before resolving. If the run can't ask (a background run), leave the thread open, post nothing, and put the reason and the drafted reply in the report.
   - **Unsure**: leave it open, and say what you couldn't confirm.

### 4. Reply, then resolve or comment

Put each reply's text in a shell variable, and pass it with `-f body="$body"` (see the note at the end of this step).

**Skip duplicates first.** A rerun would otherwise post the same reply again. Get this account's login, then check the thread's comments from step 2 (`$thread` is that thread's JSON):

```bash
me=$(gh api user --jq .login)
printf '%s' "$thread" | jq -e --arg me "$me" --arg body "$body" 'any(.comments.nodes[]; .author.login == $me and .body == $body)' >/dev/null && echo "already replied"
```

If that prints "already replied", skip posting the reply. A fixed thread that is still unresolved is still resolved.

For a **fixed** thread, reply first, so the thread records why it was closed, then resolve it. Name the commit that made the fix. If several commits made it, write "fixed in several commits" instead of naming one:

```bash
sha=<short sha>
what="<one line on what changed>"
body=$(printf 'Fixed in `%s`: %s' "$sha" "$what")
gh api graphql -f query='
mutation($id: ID!, $body: String!) {
  addPullRequestReviewThreadReply(input: {pullRequestReviewThreadId: $id, body: $body}) { comment { id } }
}' -F id=<thread id> -f body="$body"

gh api graphql -f query='
mutation($id: ID!) {
  resolveReviewThread(input: {threadId: $id}) { thread { isResolved } }
}' -F id=<thread id>
```

For a thread **fixed in another PR**, reply with a link to that PR and leave the thread open:

```bash
body="Resolved in [PR #<N>](<PR url>)."
gh api graphql -f query='
mutation($id: ID!, $body: String!) {
  addPullRequestReviewThreadReply(input: {pullRequestReviewThreadId: $id, body: $body}) { comment { id } }
}' -F id=<thread id> -f body="$body"
```

For a thread with **no fix** in this PR or any other, reply "Can't find a fix in any of the PRs." and leave the thread open.

For a thread that is **deliberately not changed**, when you can ask the user, reply with the reason and ask before resolving:

```bash
body="Not changing this: <reason>. Leaving it open for a decision."
```

When the run can't ask, don't post this; leave the thread open and put the reason and this text in the report.

Use the thread's `id` from step 2, not its comment id. Pass the body with `-f`, which sends the value as written. `-F` reads a value that starts with `@` as a file, so don't use `-F` for the body. Inside double quotes, escape `$`, `` ` `` and `"` in the text.

**Long batches:** a run with many threads can go past the Bash time limit. For more than a few threads, run the loop with `run_in_background`, tell the user it has started, and report when it finishes.

### 5. Verify

Read the threads again, with the query from step 2 (all pages), and check:
- each thread you resolved now has `isResolved` true
- each thread you commented on, or left open, still has `isResolved` false
- each reply you posted is on the right thread, so `comments` includes it

### 6. Report

- The threads resolved, each with `path:line`, the fixing commit or "fixed in several commits", and a few words on the fix.
- The threads commented on and left open, each with `path:line` and whether it was fixed in another PR (with its link) or not fixed anywhere.
- Anything you did not check.
