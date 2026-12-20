# Agent skills

Skills for AI coding agents (Claude Code, Codex, Gemini CLI, Cursor and any agent that reads `SKILL.md` skills).

## Install

```sh
npx skills add ahmadalasiri/agent-skills
```

Or install one skill:

```sh
npx skills add ahmadalasiri/agent-skills --skill pr-review
```

## Skills

### pr-review

Reviews a pull request on **GitHub** or **Bitbucket Cloud** the way a senior teammate would, and leaves the findings on the PR as **draft comments** that only you can see. Nothing is published until you say so.

- Reads the PR, its existing comments, the linked ticket (GitHub issue or Jira) and the repo's conventions, in a separate worktree so your checkout is untouched.
- Checks correctness, security, data and migrations, design, compatibility, tests, readability and operations, and verifies every finding before keeping it.
- Every comment opens with a priority (P0–P3) and a category, quotes the code, explains why it matters, and proposes a fix. A summary comment gives the counts and a verdict.
- **Re-review**: after the developer pushes changes, it checks each of your earlier findings against the new code (fixed, partly fixed, not fixed, answered), reviews only what changed, and tells you whether you can approve.

Usage, in your agent:

```
Review https://github.com/owner/repo/pull/123
Check PR 123 again
Publish the drafts
```

Requirements:

- GitHub: the [`gh` CLI](https://cli.github.com/), signed in (`gh auth login`).
- Bitbucket Cloud: an [Atlassian API token](https://id.atlassian.com/manage-profile/security/api-tokens) with Bitbucket scopes (read repositories; read and write pull requests), in `BITBUCKET_EMAIL` and `BITBUCKET_API_TOKEN`.
- `git`, `jq` and `curl`.

The same requirements apply to `pr` and `babysit`.

By default it asks before publishing anything. If you want clean PRs (nothing above P3) published and approved without asking, say so in your request or in your agent's standing instructions.

### pr

Takes a ticket (GitHub issue, Linear, Jira, or a description in chat) to a finished pull request.

- Asks about anything unclear before writing code, then works in its own git worktree so your checkout is untouched.
- Reproduces bugs first, builds the smallest change, runs the real app and captures before/after evidence.
- Runs the repo's checks, opens the PR as a draft with a merge-risk rating and a full description, and links it on the ticket.
- Reviews its own PR with fresh reviewers (standards and spec, then bugs) for up to three rounds before marking it ready.

```
Implement https://github.com/owner/repo/issues/42
Build PROJ-123 as a PR
```

### babysit

Takes an open PR to the finish line: fixes failed checks, answers and resolves review comments (people and bots like Greptile or CodeRabbit), resolves conflicts, and reviews its own fixes. It merges only if the repo's docs set up an auto-merge policy that covers the PR; otherwise it leaves the merge to you. It waits using your agent's PR events or scheduled wake-ups when available, and otherwise waits in the session for a bounded time.

```
Babysit PR 57
Take care of this branch's PR
```

`pr` hands its PR to `babysit` when both are installed.

## License

MIT
