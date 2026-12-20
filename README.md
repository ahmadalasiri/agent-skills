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

By default it asks before publishing anything. If you want clean PRs (nothing above P3) published and approved without asking, say so in your request or in your agent's standing instructions.

## License

MIT
