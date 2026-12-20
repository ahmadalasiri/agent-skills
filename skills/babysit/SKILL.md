---
name: babysit
description: "Babysit an open pull request until it's done: fix failed checks, answer and resolve review comments (people and bots), resolve conflicts, and merge it only when the repo's own auto-merge policy covers it. Use when the user says babysit, watch, or take care of a PR (number, URL or branch; default: the current branch's PR), and from the `pr` skill once its PR is open."
argument-hint: "[PR number, URL or branch]"
---

# Babysit a PR

You take care of the PR until it's **done**: every check on its head passed, every review thread resolved, nothing valid left unfixed. The repo's `AGENTS.md` / `CLAUDE.md` / `CONTRIBUTING.md` and the user's standing instructions win over this skill (review tools, issue standard, merge policy).

Commands below are for GitHub (`gh`). On another host use its CLI or API for the same steps (Bitbucket: [bitbucket.md](bitbucket.md)).

## Start

1. Find the PR: the argument, else the current branch's (`gh pr view --json number,url,headRefName,headRefOid,isDraft,baseRefName`). Note its repo, head branch and base branch.
2. Work in a checkout of the head branch: the worktree that already has it (`git worktree list`), else a new worktree. Never switch the user's own checkout. Pull first.
3. Run **One pass** for what's already there.
4. Not done: wait for the next change ([Waiting](#waiting)), then run **One pass** again.

## One pass

Read where the PR stands, cheaply, before opening anything in full:

```sh
gh pr checks <n>                                      # check states
gh pr view <n> --json mergeable,mergeStateStatus,reviewDecision,latestReviews
gh api graphql -f query='query($o:String!,$r:String!,$n:Int!){repository(owner:$o,name:$r){pullRequest(number:$n){reviewThreads(first:100){nodes{id isResolved isOutdated comments(first:20){nodes{databaseId author{login} body path line}}}}}}}' \
  -f o=<owner> -f r=<repo> -F n=<n> --jq '.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved|not)'
gh pr view <n> --comments                             # top-level comments since your last pass
```

Open a full log or comment only when that shows you need it. Checks still running and nothing else to do: wait. Otherwise handle each thing left:

- **Conflict with the base branch.** `git fetch origin && git merge origin/<base>`, resolve keeping the intent of both sides, and regenerate generated files (lockfiles, codegen) instead of merging them by hand.
- **Failed check.** Read why: `gh run view <run id> --log-failed`. Caused by this PR: fix it. Otherwise (already broken on the base branch, flaky): rerun it once (`gh run rerun <run id> --failed`); still failing, file a follow-up and note it under `## Review:` in the description.
- **Review comment** (a person or a bot). Read it in full and the code it points at; a reviewer sees only the diff, so it can be wrong. Valid: fix it, with a test where one fits, react 👍. Not valid: change nothing, react 👎. Either way reply in its thread with the commit or the reason, and resolve it:
  - reply: `gh api graphql -f query='mutation($t:ID!,$b:String!){addPullRequestReviewThreadReply(input:{pullRequestReviewThreadId:$t,body:$b}){comment{id}}}' -f t=<thread> -f b=<reply>`
  - react: `gh api -X POST repos/<owner>/<repo>/pulls/comments/<comment>/reactions -f content=+1` (`-1` when it doesn't apply)
  - resolve: `gh api graphql -f query='mutation($t:ID!){resolveReviewThread(input:{threadId:$t}){thread{isResolved}}}' -f t=<thread>`

  Threads started by a person on someone else's PR: reply, but leave resolving to them unless the repo's docs say the author resolves.
- **A request from the user** (a comment of theirs on the PR, or a message in the session): do what it asks, or ask back when it needs a decision.
- **Review tools the repo's docs ask you to run.** Run them again after a push that changed code, within any run limit they set.

## After fixing

1. Run the repo's checks (the ones its docs list, or what CI runs) and the tests for what you touched, commit, and push everything in one push. Don't push a merge of the base branch on its own unless it resolves a conflict or brings in a fix the PR needs: every push runs CI again.
2. Review the batch once with a fresh reviewer: a subagent if your agent can start one (or a different model if the repo names one for reviews), otherwise yourself, rereading from scratch. Give it the worktree path, the ticket, `git diff <last reviewed SHA>..HEAD`, the findings you fixed, and this brief: "Confirm each fix is right, then find real defects in this change: wrong logic, missed edge cases and error paths, races, permission or data leaks, data loss, broken API contracts. Read the surrounding code to confirm each one. Report each with file:line, the input that triggers it and the wrong result. No style comments. Change no files." After a merge of the base branch, it reviews only your conflict resolutions; a clean merge needs no reviewer.
   Fix what it finds without another review round, unless a fix touches security, permissions, money or data.
3. Update the PR description: list every finding under `## Review:` with what you did (the commit, or why it doesn't apply), and point the heading at the new head: `## Review: Passed (<short SHA>)`. Keep anything a review bot wrote in the description where it is.

The same failure still failing after three attempts: stop and ask the user.

## Waiting

Use the best way to wait that your agent has, in this order:

1. **PR events.** If your agent or its host can wake you when the PR changes (a check finishes, a review or comment arrives, a conflict appears), subscribe to that PR and end the turn. Don't add polling of your own on top.
2. **A scheduled wake-up.** If your agent can schedule its own next turn (a loop, timer or automation feature), schedule one: about 5 minutes while checks run, 15–30 minutes while waiting on people. End the turn.
3. **Waiting in the foreground.** Otherwise wait in the session: `gh pr checks <n> --watch --interval 30` returns when the checks finish; while waiting on reviewers, re-run the cheap reads from **One pass** every few minutes, for at most about 30 minutes in total. Then stop and tell the user what's still pending and that nobody is watching the PR.

Never loop forever, and stop any servers you started before ending a turn.

## Done

Once the PR is done and the `## Review:` line names the head:

1. **Merge only when the repo's docs set up auto-merge and it covers this PR** (for example a policy by merge risk, or a label). Follow its steps: rate the risk again against the final diff; if the base branch moved, test the PR as it would land (`git merge --no-commit --no-ff origin/<base>`, the checks, `git merge --abort`) and read the diff once more for an edited migration, a changed API contract or data loss; then merge the way the repo says (`gh pr merge <n> --squash` or its convention). No policy, or it doesn't cover the PR: leave the merge to the user.
2. Stop any watch or scheduled wake-up you set up for it.
3. Tell the user in a few lines: what you fixed, what you dismissed and why, which follow-up tickets you filed, and whether you merged it.

## Rules

- Push only to the PR's own branch, and never force-push someone else's.
- **Filing a follow-up:** the way the repo's issue docs ask (labels, milestone, template), with a body starting `Follow-up from #<issue> (PR #<n>)`. Priority by how much it hurts users: P0 data loss, a security hole, wrong money, production down; P1 a main flow broken with no workaround; P2 a workaround exists, or a noticeable improvement; P3 polish, edge cases, cleanup.
- AI attribution in commits and comments: follow the repo's and the user's instructions. This skill adds none of its own.
