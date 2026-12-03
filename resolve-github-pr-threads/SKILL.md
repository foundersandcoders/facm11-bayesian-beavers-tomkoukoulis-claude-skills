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

Use GraphQL, because the REST API can't tell whether a thread is resolved. Paginate if `hasNextPage` is true.

```bash
gh api graphql -F owner=<owner> -F repo=<repo> -F number=<n> -f query='
query($owner: String!, $repo: String!, $number: Int!) {
  repository(owner: $owner, name: $repo) {
    pullRequest(number: $number) {
      reviewThreads(first: 100) {
        pageInfo { hasNextPage endCursor }
        nodes { id isResolved isOutdated path line originalLine
          comments(first: 50) { nodes { databaseId author { login } body } } }
      }
    }
  }
}' 
```

Keep the threads where `isResolved` is false. Read the first comment of each for the finding.

### 3. Check each thread

For each unresolved thread:

1. Read the finding in the first comment.
2. Read the current code at `path`, around `originalLine` (the line on the commit that was reviewed), at `headRefOid`:
   ```bash
   gh api "repos/<owner>/<repo>/contents/<path>?ref=<headRefOid>" --jq .content | base64 -d | cat -n | sed -n '<start>,<end>p'
   ```
   If the code moved, search for it in the same file. If `path` no longer exists at the head, look at the PR's file list (`gh api repos/<owner>/<repo>/pulls/<n>/files`) to see whether it was renamed or removed.
3. Decide one of:
   - **Fixed**: the code at the head no longer has the problem. Find the commit or commits that made the change.
   - **Fixed in another PR**: the code at the head still has the problem, but another PR's head doesn't. Find that PR and its link.
   - **Not fixed**: no fix in this PR or any other PR you checked.
   - **Deliberately not changed**: the finding was reviewed and rejected, with a reason. Ask the user before resolving.
   - **Unsure**: leave it open, and say what you couldn't confirm.

### 4. Reply, then resolve or comment

For a **fixed** thread, reply first, so the thread records why it was closed, then resolve it. Name the commit that made the fix. If several commits made it, write "fixed in several commits" instead of naming one:

```bash
gh api graphql -f query='
mutation($id: ID!, $body: String!) {
  addPullRequestReviewThreadReply(input: {pullRequestReviewThreadId: $id, body: $body}) { comment { id } }
}' -F id=<thread id> -F body='Fixed in `<sha>`: <one line on what changed>'

gh api graphql -f query='
mutation($id: ID!) {
  resolveReviewThread(input: {threadId: $id}) { thread { isResolved } }
}' -F id=<thread id>
```

For a thread **fixed in another PR**, reply with a link to that PR and leave the thread open:

```bash
gh api graphql -f query='
mutation($id: ID!, $body: String!) {
  addPullRequestReviewThreadReply(input: {pullRequestReviewThreadId: $id, body: $body}) { comment { id } }
}' -F id=<thread id> -F body='Resolved in [PR #<N>](<PR url>).'
```

For a thread with **no fix** in this PR or any other, reply "Can't find a fix in any of the PRs." and leave the thread open.

Use the thread's `id` from step 2, not its comment id. Use `-F` for the values, so a body with quotes or backticks is sent as text.

**Long batches:** a run with many threads can go past the Bash time limit. For more than a few threads, run the loop with `run_in_background`, tell the user it has started, and report when it finishes.

### 5. Verify

Read the threads again, with the query from step 2, and check:
- each thread you resolved now has `isResolved` true
- each thread you commented on, or left open, still has `isResolved` false
- each reply you posted is on the right thread, so `comments` includes it

### 6. Report

- The threads resolved, each with `path:line`, the fixing commit or "fixed in several commits", and a few words on the fix.
- The threads commented on and left open, each with `path:line` and whether it was fixed in another PR (with its link) or not fixed anywhere.
- Anything you did not check.
