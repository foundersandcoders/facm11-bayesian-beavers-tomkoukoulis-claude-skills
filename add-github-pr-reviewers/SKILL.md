---
name: add-github-pr-reviewers
description: Request reviewers on a GitHub pull request using the REST API (gh api), so that every reviewer is kept. Use when the user asks to add, request or assign reviewers on a PR, including "add <name> as a reviewer on PR <n>" or "add reviewers to PR <n>". Prefer this over `gh pr edit --add-reviewer`, which can drop reviewers that were already requested.
---

# Add GitHub PR Reviewers

## Objective

Request one or more reviewers on a GitHub pull request, and confirm that all of them are on the request list afterwards.

## Why not `gh pr edit --add-reviewer`

In our use, `gh pr edit <n> --add-reviewer <user>` left the PR with only the most recently added reviewer. Each call seemed to replace the list rather than extend it. The REST endpoint `POST /repos/{owner}/{repo}/pulls/{n}/requested_reviewers` adds reviewers and keeps the existing ones. Use it.

## Inputs

- **Repository.** `owner/repo`. Default: the repo of the current directory, from `gh repo view --json nameWithOwner --jq .nameWithOwner`.
- **PR number.** The number of the pull request.
- **Reviewers.** GitHub usernames (logins), not display names. If the user gives a name, ask for the login. Do not guess a login from a name.

## Workflow

### 1. Check the PR is open

```bash
gh pr view <n> --json state,author,url --jq '{state, author: .author.login, url}'
```

If the state is not `OPEN`, stop and tell the user.

### 2. Record the reviewers already requested

```bash
gh api repos/<owner>/<repo>/pulls/<n>/requested_reviewers --jq '[.users[].login]'
```

Note them so you can check nothing was lost later.

### 3. Request each reviewer in a separate call

Send one POST per reviewer, each with a single login. Do not batch several logins into one request. In our use, a batch POST with two logins kept only one of them, while a POST for one login on its own worked.

```bash
for login in <login1> <login2>; do
  gh api -X POST repos/<owner>/<repo>/pulls/<n>/requested_reviewers \
    -f "reviewers[]=$login" --silent
done
```

The POST adds to the existing requests, so the reviewers from step 2 are kept. Do not re-send them.

Note: a reviewer who has already submitted a review may no longer appear in `requested_reviewers`. That is expected, so do not re-add them unless the user asks.

### 4. Verify

```bash
gh api repos/<owner>/<repo>/pulls/<n>/requested_reviewers --jq '[.users[].login]'
```

Check that every login from step 2 and every new login is in the list. If one is missing, send a separate POST for that login alone, then verify again.

Use the REST endpoint for verification. Do not rely on `gh pr view --json reviewRequests`, which showed partial lists in our use.

## Team reviewers

If the user asks for a team instead of a person, send a separate POST with `-f 'team_reviewers[]=<team-slug>'`, the same as for a person. Verify teams with the `teams` key in the GET response.

## Report

Tell the user:
- the PR URL,
- the reviewers now requested, as logins,
- any reviewers that were already requested and kept,
- any login you could not add, with the error.
