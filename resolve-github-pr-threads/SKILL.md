---
name: resolve-github-pr-threads
description: Resolve the review threads on a GitHub pull request whose findings are fixed in the commit that is pushed, and leave the rest open. Use when the user asks to resolve comments or review threads on a PR, usually after pushing fixes, for example "fix the issues, resolve the relevant comments, and re-review".
---

# Resolve GitHub PR Threads

## Objective

Close the review threads whose findings are fixed, so the PR's Conversation tab shows only what is still open. Each closed thread gets a reply that names the commit that fixed it.

## Rules

- **Check each thread against the code on the pushed commit before resolving it.** Read the current code at the thread's path and line on that commit. Don't resolve on a fix agent's word alone, and don't resolve because a thread is marked outdated: outdated only means its line moved.
- **Resolve only what you checked.** If a thread is not fixed, or you are not sure, leave it open and say why.
- **A fix in another PR doesn't count.** Only a fix on this PR's pushed head makes a thread fixed. If the fix is in another PR, or on a branch not merged into this PR's head, leave the thread open and name where the fix is.
- **Don't resolve a thread that is deliberately not changed** unless the user agrees. Reply with the reason, then ask.
- **Don't change code, don't push, don't unresolve, and don't post reviews.** This skill only replies to threads and resolves them.

## Workflow

### 1. Identify the PR and the pushed commit

- Accept a number, URL or branch, as for `review-github-pr`.
- Get the head commit on GitHub, and check it matches the commit you are checking against:
  ```bash
  gh pr view <n> --repo <owner>/<repo> --json state,headRefOid
  git rev-parse HEAD   # in the branch's worktree
  ```
- If the PR is closed or merged, stop and tell the user.
- If `HEAD` isn't `headRefOid`, the fixes aren't pushed yet. Stop and tell the user. Don't resolve anything against a commit GitHub doesn't have.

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
2. Read the current code at `path`, around `originalLine` (the line on the commit that was reviewed), on the pushed commit:
   ```bash
   git show <headRefOid>:<path> | sed -n '<start>,<end>p'
   ```
   If the code moved, search for it. If `path` no longer exists, check whether the file was renamed or removed in the diff.
3. Decide one of:
   - **Fixed**: the code on the pushed commit no longer has the problem. Name the commit that fixed it.
   - **Not fixed**: the problem is still there. Leave the thread open.
   - **Deliberately not changed**: the finding was reviewed and rejected, with a reason. Ask the user before resolving.
   - **Unsure**: leave it open, and say what you couldn't confirm.

### 4. Reply, then resolve

For each **fixed** thread, reply first, so the thread records why it was closed, then resolve it:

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

Use the thread's `id` from step 2, not its comment id. Use `-F` for the values, so a body with quotes or backticks is sent as text.

### 5. Verify

Read the threads again, with the query from step 2, and check:
- each thread you resolved now has `isResolved` true
- each thread you left open still has `isResolved` false
- each reply you posted is on the right thread, so `comments` includes it

### 6. Report

- The threads resolved, each with `path:line`, the fixing commit and a few words on the fix.
- The threads still open, each with `path:line` and why: not fixed, unsure, or waiting for the user's decision on a deliberately unchanged finding.
- Anything you did not check.
