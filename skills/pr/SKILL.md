---
name: pr
description: "Implement a ticket from GitHub Issues, Linear, Jira or another tracker and open a PR, in any repo: asks about anything unclear first, works in its own git worktree, verifies in the real app with before/after evidence, rates merge risk, and reviews its own PR with fresh subagents before marking it ready. Use when the user gives a ticket (URL, #123, ABC-123), or describes work with no ticket yet, and wants it built as a PR."
argument-hint: "<ticket URL or ID>"
---

# Ticket → PR

Works in any repository. The repo's own docs (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `README`) and the user's standing instructions always win over this skill.

**Code host**, from `git remote get-url origin`: github.com → `gh`; bitbucket.org → the REST API as in [bitbucket.md](bitbucket.md); gitlab → `glab`. The `gh pr …` steps below mean the equivalent on the repo's host.

## 1. Fetch the ticket

| Input | Source | How |
| --- | --- | --- |
| `#123`, `owner/repo#123`, github.com issue URL | GitHub | `gh issue view <n> -R <owner/repo> --comments` |
| linear.app URL | Linear | Linear tools (MCP server or API): the issue and its comments |
| atlassian.net URL | Jira | Jira tools (Atlassian MCP server or REST API): the issue and its comments |
| `ABC-123` | Linear or Jira | Try Linear, then Jira |

**No ticket** (the user describes the work in chat, or it comes from an alert): file one in the repo's tracker following its issue docs, then continue with it as the ticket. With no tracker, the user's description is the ticket.

For any other tracker, or if the ticket can't be read, ask the user to paste it. State the title and link before going on. It's a **bug** if its labels or type say so; otherwise a **feature or improvement**.

## 2. Understand, then ask

Read the repo's docs (including nested `AGENTS.md` / `CLAUDE.md`), the docs the ticket touches, and the code. If anything unclear would change what you build (missing acceptance criteria, conflicting requirements, a product decision), ask the user all the questions at once, each with your recommended answer, before writing code. Otherwise state your assumptions in a line or two and continue.

## 3. Worktree

Always work in a new git worktree, never in the user's checkout. Put worktrees in one `worktrees` folder beside the repo (unless the repo or user says otherwise), so the projects folder stays tidy:

```sh
git fetch origin
git worktree add ../worktrees/<repo>-<ticket-id> -b <type>/<ticket-id>-<short-slug> origin/<default-branch>
```

Remove it (`git worktree remove`) once its PR is merged or closed.

Work only inside that worktree. Name the branch so the tracker links it (see step 7): for Linear, use the issue's own branch name; for Jira, include the issue key in uppercase (e.g. `feature/PROJ-123-short-slug`). Set it up as the repo's docs say (dependencies, generated code, env files) without copying secrets the docs don't mention. Never commit to the default branch.

## 4. Build

**Bug**
1. Reproduce it before changing code and capture BEFORE evidence. If you can't, stop and tell the user what you tried; no speculative fixes.
2. Fix the root cause with the smallest change.
3. Add a regression test that fails before the fix, if the repo's testing rules allow tests.

**Feature or improvement**
1. Capture BEFORE evidence only if you're changing something that exists.
2. Implement the smallest change that meets every acceptance criterion, following the repo's conventions and existing patterns.
3. Test the new behavior, if the repo's testing rules allow tests.

Use a local or disposable database and services, never shared, staging or production ones.

## 5. Verify and capture evidence

Run the real app and check each acceptance criterion, plus empty, error and permission cases where relevant. Capture AFTER evidence with the same flow as BEFORE: video for UI and multi-step flows, screenshots for tiny visual changes, requests/responses or test output for backend work. Stop any servers you started.

Host evidence where the repo's docs say. If they don't, ask the user once where to put it (their own bucket, an image host). Never upload a company's or a private repo's material to a public host without asking. If evidence can't be hosted, say so in the PR and keep the local paths.

Embed images with `<img src="…" width="420">` (side-by-side tables work well for before/after). Code hosts only play videos they host themselves, so for each video upload the mp4 plus an animated GIF preview made with ffmpeg (under ~4.5 MB), show the preview as an `<img>` and put a "▶ Watch the full video" link to the mp4 below it.

## 6. Check

Run every check the repo defines before a PR: the ones its docs list, or else what CI runs (lint, format, typecheck, tests, build). Fix failures until they pass.

## 7. Open the PR

Commit following the repo's commit conventions (start each message with the Jira key for Jira tickets), push, and `gh pr create --draft` against the default branch with the repo's PR template if it has one, adding the sections below that it lacks. It stays a draft until step 8 is done: review bots (Greptile, CodeRabbit…) and preview deployments often skip drafts and start the moment a PR is marked ready, so an early ready PR gets unfinished work reviewed.

- Link the PR to the ticket so it shows on the ticket itself:

  | Tracker | How it links | Fallback if it doesn't show |
  | --- | --- | --- |
  | GitHub | `Fixes #n` (or `Fixes owner/repo#n`) in the PR body; appears under the issue's Development | None needed |
  | Jira | The key (`PROJ-123`, uppercase) in the branch name, every commit message and the PR title; Jira's GitHub or Bitbucket integration shows it in the ticket's Development panel | Comment the PR link on the ticket and tell the user the integration may not be connected for this repo |
  | Linear | The issue's branch name, plus `Fixes ABC-123` in the PR body (moves the ticket when merged) | Attach the PR link to the issue |
  | Other | The ticket ID in the branch and title | Comment the PR link on the ticket, or tell the user |

  Then check the link: re-read the ticket and use the fallback if the PR isn't there.
- Also put the ticket URL in the Problem section.
- Rate the merge risk honestly: **High** for migrations or data changes, auth or permissions, money, or anything hard to undo; **Medium** for shared code or API contract changes; **Low** otherwise.

```markdown
## Merge risk: Low | Medium | High
Why, in one line. Then what the reviewer must check before merging (e.g. a migration that rewrites data, a permission change), with file links, or "Nothing special".

## Problem
What was wrong or needed, with the ticket link.

## Before
Bug: how you reproduced it, with evidence. Feature: what existed before, with evidence, or "New behavior".

## Implementation
Key decisions and why.

## After
Evidence of the new behavior.

## Verification
- [x] Each acceptance criterion and how it was checked
- [x] The repo's checks, tests, runtime checks

## Review: Passed | Open (<short SHA>)
Rounds run and what they found; findings you dismissed and why; for Open, what's left for the reviewer.

## Follow-ups
Out-of-scope problems you noticed.

Fixes #<n>   ← GitHub tickets only
```

## 8. Self-review

Review your own PR, at most 3 rounds. Each round, start two fresh reviewers in parallel that see only the code and the ticket, not your reasoning, and wait for both before going on. If your agent can't start subagents, do the two passes yourself, one after the other, rereading the diff from scratch each time.

- **Standards and spec**: the `code-review` skill against `origin/<default-branch>` if it's installed; otherwise a reviewer briefed to check the diff against the repo's documented conventions and each of the ticket's acceptance criteria.
- **Bugs**: a reviewer that hunts bugs in `git diff origin/<default-branch>...HEAD` with this brief: "Find real defects in this change: wrong logic, missed edge cases and error paths, races, permission or data leaks, data loss, broken API contracts. Read the surrounding code to confirm each one. Report each with file:line, the input that triggers it and the wrong result. No style comments."

Fix every valid finding (with a test where one fits) and note a one-line reason for each one you dismiss. If you changed code, re-run the checks, refresh the evidence if behavior changed, push, and start the next round; stop when a round finds nothing valid. Then set the Review heading to `## Review: Passed (<short head SHA>)` when nothing valid is left, or `## Review: Open (<short head SHA>)` with what's left, and list what you dismissed and why.

Last, once everything is pushed and the description is final, mark the PR ready: `gh pr ready` (Bitbucket: [bitbucket.md](bitbucket.md)).

## 9. Report, then babysit

Tell the user: the PR link, whether it's linked on the ticket, its merge risk and what to check, the worktree path, and anything you skipped or assumed.

Then, if the `babysit` skill is installed, babysit the PR with it in this same session: it handles checks, reviews and conflicts until the PR is done. Otherwise say in the report that nobody is watching the PR.

## Rules

- Stay in the ticket's scope; list anything else under Follow-ups.
- File every ticket (a follow-up, a flaky check, a test failure outside this PR) the way the repo's issue docs ask: labels, milestone, template sections. Give it a priority by how much it hurts users, not how easy it is: P0 critical (data loss, a security hole, wrong money, production down), P1 high (a main flow broken, no workaround), P2 medium (a workaround exists, or a noticeable improvement), P3 low (polish, edge cases, cleanup).
- Never merge (unless the repo's docs set up an auto-merge policy that covers the PR), push to the default branch, or force-push someone else's branch.
- Don't add reviewers to a PR unless the user asks.
- AI attribution in commits and PR text (footers, `Co-Authored-By` trailers): follow the repo's and the user's instructions. This skill adds none of its own.
