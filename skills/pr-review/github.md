# GitHub

PR URL: `https://github.com/<owner>/<repo>/pull/<n>`. Auth is the `gh` CLI's login.

## Read

```sh
gh pr view "$URL" --json number,title,body,author,state,isDraft,baseRefName,headRefName,baseRefOid,headRefOid,headRepository,closingIssuesReferences
gh api "repos/$O/$R/pulls/$N/comments" --paginate --jq '.[] | {id, user: .user.login, path, line, body}'
gh api "repos/$O/$R/pulls/$N/reviews" --paginate --jq '.[] | {id, user: .user.login, state, body}'
gh api "repos/$O/$R/issues/$N/comments" --paginate --jq '.[] | {user: .user.login, body}'
```

Code: `git fetch origin "<base>" "pull/$N/head"` gets the head even from a fork; the worktree goes at that `FETCH_HEAD`.

## Draft comments: a pending review

A review created without an `event` stays `PENDING`: only its author sees it. GitHub allows one pending review per user per PR; if the user already has one, show it to them and ask whether to replace it or add to it.

```sh
# review.json: {"commit_id": "<headRefOid>", "body": "<summary>", "comments": [
#   {"path": "src/x.ts", "line": 42, "side": "RIGHT", "body": "..."},
#   {"path": "src/y.ts", "start_line": 10, "line": 14, "side": "RIGHT", "body": "..."}]}
gh api -X POST "repos/$O/$R/pulls/$N/reviews" --input review.json --jq '{id, state}'
```

Build `review.json` with `jq` from the comment files so quoting survives. Inline comments must land on lines inside the diff's hunks (`side: "LEFT"` for a removed line), or the whole call fails with 422. A proposed change can go in a ` ```suggestion ` block, which the author applies with one click.

Edit or drop drafts: delete the pending review (`gh api -X DELETE "repos/$O/$R/pulls/$N/reviews/$RID"`) and create it again with the changes.

## Publish

```sh
gh api -X POST "repos/$O/$R/pulls/$N/reviews/$RID/events" -f event=COMMENT -f body="$(cat summary.md)" --jq '{id, state}'
```

`event=COMMENT` by default; `APPROVE` or `REQUEST_CHANGES` only when the user asks (GitHub refuses both on the user's own PR). The published review's state is no longer `PENDING`.

## Re-review

The user is `gh api user --jq .login`. Their findings are the comments of their reviews (`gh api "repos/$O/$R/pulls/$N/reviews"` then `.../reviews/$RID/comments`), and each review's `commit_id` is the reviewed commit; use the latest review's. Thread state (resolved, outdated) is only in GraphQL: `pullRequest.reviewThreads { nodes { id isResolved isOutdated comments { nodes { databaseId author { login } body } } } }`.

Reply in a thread: `gh api -X POST "repos/$O/$R/pulls/$N/comments/$CID/replies" -f body="..."`. Resolve it: `gh api graphql -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}' -f id=$THREAD_ID`.
