---
name: pr-review
description: Review someone's pull request on Bitbucket or GitHub and leave the findings on it as draft comments, each opening with its priority (P0–P3), then publish them once the user confirms; or re-review it after the developer's changes and say whether it can be approved. Use when the user gives a PR (URL or number) to review or check again, or asks to publish, edit or drop the drafts of a review in progress.
---

# PR review

Review a pull request the way a senior teammate would, post every finding as a **draft** comment on the PR (visible only to the user), and publish only when the user says so. The comments go out under the user's name: write them in the user's voice, first person, with no signature or mention of who drafted them.

The host decides the API: `github.com` → [github.md](github.md), `bitbucket.org` → [bitbucket.md](bitbucket.md). A bare number means a PR on the current repo's `origin`.

**Re-review**: when the user asks to check a PR again, or the PR already carries their review comments, gather context (step 1), then follow [re-review.md](re-review.md) instead of steps 2–5.

## 1. Gather context

- PR metadata: title, description, author, source and destination branches and their head commits, state. A merged or declined PR: tell the user and stop.
- Every existing comment, the user's own pending ones included. A point someone already raised is not raised again; old drafts of the user's are shown to them before adding more.
- The linked ticket: a Jira key (`ABC-123`) in the title, branch or description → read it with whatever Jira access you have (an Atlassian connector or the Jira API), or ask the user for it; a GitHub issue → `gh issue view`. The ticket is the spec the change is reviewed against.
- The code, checked out without touching the user's working tree: use the current repo if its `origin` is the PR's repo, or another local clone the user points you to, else `git clone --filter=blob:none` into a temp dir. Fetch both branches (see the host file for forks) and add a detached worktree at the PR head under `$TMPDIR/pr-review/<repo>-<id>`. The diff is `git diff <dest>...<head>` (merge-base, so only the PR's changes).
- The repo's conventions: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, lint configs, and the patterns of the code around each change.

Done when you can state in two sentences what the PR changes and why, and which ticket requirement each part serves.

## 2. Review

Read every changed line, then enough of the surrounding code (callers, callees, tests, the schema) to judge it in context: a diff alone hides the bugs that live at its edges. Go through the [rubric](#rubric) for the whole change. When the diff is large (roughly 800+ changed lines, or several unrelated areas), split it by area across parallel subagents if your agent can start them (otherwise review the areas one after another), each given its files, the ticket, the conventions and this file's rubric and priority scale, and asked for findings with file, new-side line and evidence.

Then **verify** every candidate finding, yours and the subagents': re-read the code path, check the caller really can pass that value, run the relevant test or a quick script when it's cheap. Drop what you can't confirm, or turn it into a question. A false positive costs the author time and costs the user credibility; ten real findings beat fifteen with three wrong.

Done when every changed file has been read in full context, every rubric item considered, and every remaining finding verified.

## 3. Draft the comments

- **Inline** for anything tied to code: anchor it on the changed line (new side; old side only for a removed line), a range for multi-line issues. One comment per issue; the same issue in several places → one comment that lists the other places.
- **One summary** comment: what the PR does well (specifically, one or two lines), the counts per priority, the verdict (ready to merge / merge after the P0–P2 fixes / needs another pass; P3s never hold it back), and any concern that has no single line (design, missing tests overall, ticket mismatch).
- Every comment opens with its tag, in the [comment format](#comment-format). The summary opens with the counts per priority.
- Language: the PR description's language; English when unsure.

Post them all as drafts (host file: Bitbucket `pending: true`, GitHub a pending review), then remove the worktree.

## 4. Hand back for confirmation

**Clean PR, approve directly (opt-in)**: only when the user has said they want clean PRs approved without asking (in this request, or in their standing instructions), and the verified findings are nothing or only P3s: publish the drafts (the summary and any P3s), approve the PR, check both took, then report to the user what was published and that it's approved. Skip the confirmation below. Without that opt-in, a clean PR goes through the confirmation like any other. Anything at P0–P2 always goes back to the user.

Otherwise, show the user: the PR link, the verdict, and a table of the drafts (`#`, tag, `file:line`, title), with the full text of P0 and P1 comments. Ask them to confirm publishing, or to say what to change, drop or add. End the turn there: nothing is published without the user's explicit go-ahead in a later message.

Edits the user asks for: change or delete the draft on the PR, show the updated table, ask again.

## 5. Publish

On confirmation, publish exactly the drafts the user saw, then fetch them back and check none is still a draft. Approve or request changes only when the user says so (or on an opted-in clean PR, step 4); an approval always comes with replying on and resolving the user's finding threads ([re-review.md](re-review.md), "Approve"). Reply with the PR link and what was published.

## Priority scale

| Level | Meaning | Merge |
| --- | --- | --- |
| **P0** | Breaks production, loses or corrupts data, opens a security hole, or the main path does the wrong thing | Must fix before merge |
| **P1** | A real bug in a reachable case, a broken contract (API, schema, migration), a serious performance regression, risky logic without tests, the ticket's requirement not met | Should fix before merge |
| **P2** | Maintainability, design, performance that matters, an unlikely edge case, an error ignored | Fix before merge, or a follow-up ticket the reviewer accepts |
| **P3** | Dead code, naming, style, scope, polish | Nice to have; never blocks |

The level alone carries the severity: everywhere you write it (comments, the summary, the table you show the user), it is just `P1`, followed by the category.

Rate by impact times likelihood, not by how sure or how loud you feel. A question gets the priority its worst plausible answer would deserve. Keep P3s to two at most, only the ones clearly worth the author's time; drop the rest; skip anything a linter or formatter in the repo's CI already enforces.

## Rubric

- **Correctness**: does it do what the ticket asks, in every case? Edge cases (empty, null, zero, large, unicode, time zones), error paths, off-by-ones, concurrency and race conditions, retries and idempotency, transactions and partial failure.
- **Security**: authentication and authorization on every new endpoint or query, tenant or ownership scoping, injection (SQL, shell, template), secrets in code or logs, input validation, unsafe deserialization, PII exposure.
- **Data**: migrations reversible and safe on a live table (locks, backfills, defaults), queries using indexes, N+1 queries, unbounded result sets.
- **Design**: does it belong where it is, follow the repo's architecture and patterns, reuse what exists instead of duplicating it? Is it more complex than the problem needs?
- **API and compatibility**: breaking changes to public contracts, response shapes, config, events; callers updated.
- **Tests**: new behaviour and the bug fixed are covered, tests assert outcomes rather than implementation, they would fail if the code were wrong.
- **Readability**: names say what things are, comments say why, no dead code, debug output or commented-out blocks.
- **Operations**: logging and errors useful in production, performance under real data sizes, feature flags or config needed for rollout.

## Comment format

````
**[P1 · Performance] <title: the problem, stated as a claim>**

```go
<the offending line or lines, copied from the diff>
```

<why it matters: the concrete input or path that goes wrong and its effect; numbers when you measured (rows scanned, seconds, counts)>

Please <the fix>.
````

- **Tag**: `[<level> · <category>]`, always both. The category names the kind of problem in one or two words: Bug, Security, Performance, Data integrity, Data exposure, Breaking change, Reliability, Migration, Config, Tests, Design, Dead code, Scope, Docs, Nit.
- **Title**: bold together with the tag, a short claim the author can understand without reading on ("Number matching can merge two people").
- **Quote** the code the comment is about whenever it has a line; Bitbucket's overview and the notification emails show the comment without the diff. Skip the quote for comments about a whole file or the PR.
- **P3 is a suggestion, not a request**: it ends with "Nice to have: …" instead of "Please …", stays short, and asks nothing of the author. A one-sentence P3 can put the tag and the sentence on one line: `**[P3 · Dead code]** Nice to have: drop the else after the return; it can't be reached.`
- The summary opens with `**Review summary: 1 P1 · 3 P2 · 2 P3**`.

Write about the code, not the person ("this query", not "you forgot"); be direct and kind; explain the why so the author learns, not just complies; end P0–P2 with a concrete "Please …", but leave the author room to choose another fix. Questions are real questions ("What volume do we expect? If it can exceed …"), not disguised orders.
