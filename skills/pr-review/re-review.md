# Re-review

The user reviewed this PR before, the developer pushed changes or replied, and the user wants to know: **can I approve now, or what's still left?** Step 1 of SKILL.md still applies (context, a worktree at the new head), and so do its priority scale, rubric and comment format; this file replaces steps 2–5.

## 1. Find the earlier review

- **The user's findings**: their top-level comments on the PR (not replies), each with its tag, file, line and text. Identify the user by their account (host file); if they never commented, there's nothing to re-review: run a normal review instead.
- **The developer's replies** under each finding, and whether the thread is resolved.
- **The reviewed commit**: the PR's head when the review was posted (host file: Bitbucket's activity, GitHub's review `commit_id`). Fetch it too.
- **What changed since**: the commits after the reviewed one (`git log --no-merges <reviewed>..<head>`) and the change they make to the PR, compared on the PR's own diff so a merge of the destination branch doesn't show up as the developer's work:

```sh
git diff <reviewed> <head> -- $(git diff --name-only <dest>...<head>)   # skim
git range-diff <dest>...<reviewed> <dest>...<head>                      # when history was rewritten
```

Done when every earlier finding has its thread, and you can say which files and lines changed since the review.

## 2. Check each finding against the code

Judge every finding at the new head, from the code, not from the reply: a "fixed" reply with the bug still there is **Not fixed**.

| Status | When |
| --- | --- |
| **Fixed** | The code no longer has the problem; say where (commit, `file:line`). |
| **Partly fixed** | Some places or cases fixed, others not; name what's left. |
| **Not fixed** | Unchanged, or changed without removing the problem. |
| **Answered** | The developer explains why the code is right, or why it's out of scope with a follow-up ticket. Say whether the answer holds: verify the claim in the code; a reasonable answer counts as resolved, a wrong one stays **Not fixed** with the reason. |
| **No reply** | Untouched and unanswered. |

Rerun the check that proved a finding (the test, script or query) when it's cheap: a finding proven by a test is fixed when that test passes.

## 3. Review the new changes

Run the rubric over everything changed since the reviewed commit: fixes often break something next to them (a new edge case, a missing test for the fix, a changed contract). New findings use the same priority scale and comment format, and must come from the new changes; leave the untouched parts of the PR alone, since they were reviewed already.

## 4. Verdict

- **Approve**: no open P0, P1 or P2. Open P3s never block; list them as optional.
- **Approve after small fixes**: only P2s are open and each is small; say exactly what.
- **Changes needed**: any open P0 or P1, or a P2 that isn't small.

"Open" means Not fixed, Partly fixed, No reply, or an answer that doesn't hold.

## 5. Hand back

**Approve verdict, act directly (opt-in)**: only when the user has said they want approvable re-reviews closed without asking, and the verdict is **Approve** (no open P0–P2, and the new changes added nothing above P3), do the closing round below ("Approve") without asking: reply, resolve, approve. Post any new P3s as published comments first. Then report to the user what was posted and that it's approved. Without that opt-in, and for every other verdict, go back to the user as follows.

Show the user: the PR link, the verdict, a table of the earlier findings (`#`, tag, title, status, one-line evidence), then any new findings in the usual table. Post nothing yet; offer what fits the verdict, and do only what the user picks:

- reply on each fixed thread ("Fixed in `abc1234`, thanks.") and resolve it;
- reply on threads that are still open with what's left;
- post the new findings as drafts (SKILL.md step 3 onward);
- approve, or request changes.

End the turn there.

**"Approve" means the whole closing round**: when the user says approve, reply on every one of their open finding threads (fixed → "Fixed in `abc1234`, thanks."; answered and accepted → a short reply accepting the reasoning, plus any optional "Nice to have: …"), resolve each of those threads, then approve the PR. Check afterwards that every finding thread is resolved and the PR shows the user's approval.
