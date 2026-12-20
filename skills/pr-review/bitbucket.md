# Bitbucket Cloud

PR URL: `https://bitbucket.org/<workspace>/<repo>/pull-requests/<id>`.

## Auth

An Atlassian API token with Bitbucket scopes (read repositories; read and write pull requests), created at <https://id.atlassian.com/manage-profile/security/api-tokens>. Bitbucket takes it with the Atlassian account email as the username. Read it from the environment, or on macOS from the Keychain if the user keeps it there:

```sh
BB_USER=${BITBUCKET_EMAIL:?}        # the Atlassian account email
BB_TOKEN=${BITBUCKET_API_TOKEN:?}
# macOS Keychain alternative (service name is the user's choice):
#   BB_USER=$(security find-generic-password -s bitbucket-api-token | awk -F'"' '/"acct"/{print $4}')
#   BB_TOKEN=$(security find-generic-password -s bitbucket-api-token -w)
BB="https://api.bitbucket.org/2.0/repositories/<workspace>/<repo>"
bb() { curl -sS -u "$BB_USER:$BB_TOKEN" -H 'Content-Type: application/json' "$@"; }
```

Never print the token or write it to a file.

## Read

```sh
bb "$BB/pullrequests/$ID" | jq '{title, description, state, draft, author: .author.display_name,
  src: .source.branch.name, src_repo: .source.repository.full_name, src_commit: .source.commit.hash,
  dest: .destination.branch.name, dest_commit: .destination.commit.hash}'
bb "$BB/pullrequests/$ID/comments?pagelen=100" | jq '.values[] | select(.deleted|not)
  | {id, pending, user: .user.display_name, path: .inline.path, line: (.inline.to // .inline.from), raw: .content.raw}'
```

Comments paginate: follow `.next` until it's absent. The user's own drafts come back with `pending: true`.

Code: `git fetch origin <dest> <src>`. When `src_repo` differs from the PR's repo (a fork), fetch the source from `git@bitbucket.org:<src_repo>.git` instead. The commit hashes in the API are 12-character prefixes; check `git rev-parse` of the fetched head starts with `src_commit`.

## Draft comments

`pending: true` makes a comment a draft: only its author sees it until it's published. Write the body to a file first so quoting and newlines survive.

```sh
# inline on a new-side line (use "from" instead of "to" for a removed line)
jq -n --rawfile body c1.md --arg path "src/x.php" --argjson to 42 \
  '{content:{raw:$body}, inline:{path:$path, to:$to}, pending:true}' \
  | bb -X POST "$BB/pullrequests/$ID/comments" -d @- | jq '{id, pending}'
# a range: add start_to (first line); "to" is the last line
# the summary: same call without "inline"
```

Edit or delete a draft:

```sh
jq -n --rawfile body c1.md '{content:{raw:$body}}' | bb -X PUT "$BB/pullrequests/$ID/comments/$CID" -d @-
bb -X DELETE -o /dev/null -w '%{http_code}\n' "$BB/pullrequests/$ID/comments/$CID"   # 204
```

Bitbucket renders Markdown; it has no suggestion blocks, so put a proposed change in a fenced code block.

## Publish

The API can't publish a draft: a PUT with `pending` is refused ("extra keys not allowed"), and there is no publish endpoint. Publish each draft by posting it again as a normal comment with the same body and anchor, then delete the draft, one at a time and in the order shown to the user (summary first):

```sh
inline=$(bb "$BB/pullrequests/$ID/comments/$CID" | jq -c '.inline | {path, to, from, start_to, start_from} | with_entries(select(.value != null))')
bb -X POST "$BB/pullrequests/$ID/comments" -d "$(jq -n --rawfile body c1.md --argjson inline "$inline" '{content:{raw:$body}, inline:$inline}')" > new.json
jq '{id, pending}' new.json        # pending false → delete the draft; otherwise stop and report
bb -X DELETE -o /dev/null -w '%{http_code}\n' "$BB/pullrequests/$ID/comments/$CID"
```

Read API responses from a file or a pipe, never through `echo "$var"`: the shell's `echo` expands the `\n` escapes in the JSON and `jq` fails to parse it. For the summary, drop `inline`. Each comment then sends its own notification; if the user prefers one combined email, they can instead click **Finish review** on the PR in Bitbucket's UI, which also lets them approve or request changes.

Only when the user asks: `curl -sS -u "$BB_USER:$BB_TOKEN" -X POST "$BB/pullrequests/$ID/approve"` (or `/request-changes`); the response has `approved: true`.

## Re-review

The user's comments: those whose `user.account_id` is theirs. `/2.0/user` needs an account scope this token may lack; then take the `account_id` from the author of their earlier comments (match their name from `git config user.name`), and confirm with the user if two people share it.

```sh
bb "$BB/pullrequests/$ID/comments?pagelen=100" > comments.json   # follow .next
jq '[.values[] | select(.deleted|not) | select(.user.account_id == $me and .parent == null)
     | {id, created_on, path: .inline.path, line: (.inline.to // .inline.from), outdated: .inline.outdated, resolved: (.resolution != null), raw: .content.raw}]' \
   --arg me "$ME" comments.json                                    # the findings
jq '[.values[] | select(.parent) | {parent: .parent.id, user: .user.display_name, raw: .content.raw}]' comments.json   # the replies
```

The reviewed commit: the PR's head when the user's first finding was posted. Bitbucket's activity lists every push (newest first); take the latest `update` dated at or before that comment:

```sh
bb "$BB/pullrequests/$ID/activity?pagelen=50" | jq -r --arg t "$FIRST_COMMENT_AT" \
  '[.values[] | select(.update and .update.date <= $t)][0].update.source.commit.hash'   # follow .next if none matched
```

Reply on a thread, then resolve it:

```sh
jq -n --rawfile body r1.md --argjson parent "$CID" '{content:{raw:$body}, parent:{id:$parent}}' | bb -X POST "$BB/pullrequests/$ID/comments" -d @- | jq '{id}'
curl -sS -o /dev/null -w '%{http_code}\n' -u "$BB_USER:$BB_TOKEN" -X POST "$BB/pullrequests/$ID/comments/$CID/resolve"   # 200
```

Bodiless POSTs (`resolve`, `approve`, `request-changes`) go through plain `curl`, not `bb`: with `Content-Type: application/json` and no body, Bitbucket answers with a non-JSON error and does nothing.
