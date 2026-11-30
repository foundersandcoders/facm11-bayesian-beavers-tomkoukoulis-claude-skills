---
name: add-github-pr-reviewers
description: When asked to add reviewers on Founders-and-Coders/Meet_Me_Halfway, send one request per reviewer; batching and `gh pr edit --add-reviewer` dropped reviewers there. For other orgs and repos, feel free to use any method, but always verify that all reviewers have been added to the PR.
---

# Add GitHub PR Reviewers

## Steps

1. **Request each reviewer, one POST each.** On Meet_Me_Halfway, always one request per reviewer. Elsewhere, any method is fine.
   ```bash
   gh api -i -X POST repos/<owner>/<repo>/pulls/<n>/requested_reviewers -f "reviewers[]=<login>" --silent
   ```
   Check the status line. `404` means the PR does not exist: stop and tell the user. `201` means added but open, closed, and merged PRs all return `201`, so remind the user to confirm the PR is still open.
   
3. **Verify.** List the requested reviewers and check that every login is there:
   `gh api repos/<owner>/<repo>/pulls/<n>/requested_reviewers --jq '[.users[].login]'`
   If one is missing, POST that login alone and verify again. If it's missing again, stop and tell the user.

## Logins

Reviewers are GitHub logins. Ask when deriving the login from the name is ambiguous.

For teams, use `-f "team_reviewers[]=<slug>"` and verify with the `teams` key.

## Report

The PR URL, the reviewers now requested (logins), and any login that could not be added, with the error.
