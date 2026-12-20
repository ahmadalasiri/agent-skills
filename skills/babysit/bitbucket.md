# Bitbucket Cloud

Auth and the `bb` helper: as in the `pr` skill's [bitbucket.md](../pr/bitbucket.md) (an Atlassian API token in `BITBUCKET_EMAIL` and `BITBUCKET_API_TOKEN`). If that skill isn't installed:

```sh
BB_USER=${BITBUCKET_EMAIL:?}; BB_TOKEN=${BITBUCKET_API_TOKEN:?}
BB="https://api.bitbucket.org/2.0/repositories/<workspace>/<repo>"
bb() { curl -sS -u "$BB_USER:$BB_TOKEN" -H 'Content-Type: application/json' "$@"; }
```

## One pass

```sh
bb "$BB/pullrequests/$ID" | jq '{state, src: .source.branch.name, dest: .destination.branch.name, head: .source.commit.hash}'
bb "$BB/pullrequests/$ID/statuses?pagelen=50" | jq '.values[] | {name, state, url}'          # SUCCESSFUL, FAILED, INPROGRESS, STOPPED
bb "$BB/pullrequests/$ID/comments?pagelen=100" | jq '.values[] | select(.deleted|not)
  | {id, parent: .parent.id, user: .user.display_name, path: .inline.path, line: (.inline.to // .inline.from),
     resolved: (.resolution != null), raw: .content.raw}'                                      # follow .next
```

Bitbucket has no conflict flag in the API: try `git merge --no-commit --no-ff origin/<dest>` in the worktree, then `git merge --abort` if you're only checking.

Failed Pipelines step: open the status `url`, or read the log via `GET /pipelines/{uuid}/steps/{step_uuid}/log` on the repo.

## Reply and resolve

```sh
jq -n --rawfile body reply.md --argjson parent "$CID" '{content:{raw:$body}, parent:{id:$parent}}' | bb -X POST "$BB/pullrequests/$ID/comments" -d @- | jq '{id}'
curl -sS -o /dev/null -w '%{http_code}\n' -u "$BB_USER:$BB_TOKEN" -X POST "$BB/pullrequests/$ID/comments/$CID/resolve"   # 200
```

Bodiless POSTs (`resolve`, `merge` without options) go through plain `curl`, not `bb`: with `Content-Type: application/json` and no body, Bitbucket answers with an error and does nothing. Bitbucket has no reactions; the reply carries the 👍 or 👎.

## Waiting

No `--watch`: in the foreground, re-read the statuses every minute or so while checks run, within the limits in SKILL.md.

## Merge

Only under the repo's auto-merge policy: `jq -n '{merge_strategy:"squash", close_source_branch:true}' | bb -X POST "$BB/pullrequests/$ID/merge" -d @-` (use the repo's strategy).
