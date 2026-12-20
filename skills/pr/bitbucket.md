# Bitbucket Cloud

For repos whose `origin` is `bitbucket.org`. Git itself (fetch, push) works over SSH as usual; PRs go through the REST API.

## Auth

An Atlassian API token with Bitbucket scopes (read repositories; read and write pull requests), created at <https://id.atlassian.com/manage-profile/security/api-tokens>. Bitbucket takes it with the Atlassian account email as the username. Read it from the environment, or on macOS from the Keychain if the user keeps it there:

```sh
BB_USER=${BITBUCKET_EMAIL:?}        # the Atlassian account email
BB_TOKEN=${BITBUCKET_API_TOKEN:?}
# macOS Keychain alternative (service name is the user's choice):
#   BB_USER=$(security find-generic-password -s bitbucket-api-token | awk -F'"' '/"acct"/{print $4}')
#   BB_TOKEN=$(security find-generic-password -s bitbucket-api-token -w)
BB="https://api.bitbucket.org/2.0/repositories/<workspace>/<repo>"   # from the origin URL
bb() { curl -sS -u "$BB_USER:$BB_TOKEN" -H 'Content-Type: application/json' "$@"; }
```

Never print the token or write it to a file. If there's no token, push the branch, then give the user the ready-to-paste title and description plus the link `https://bitbucket.org/<workspace>/<repo>/pull-requests/new?source=<branch>`, and tell them a token would let you open it yourself.

## Open the PR

```sh
jq -n --arg title "$TITLE" --arg body "$BODY" --arg src "$BRANCH" --arg dst "$DEFAULT_BRANCH" \
  '{title:$title, description:$body, source:{branch:{name:$src}}, destination:{branch:{name:$dst}}, close_source_branch:true, draft:true}' \
  | bb -X POST "$BB/pullrequests" -d @- | jq -r '.id, .links.html.href'
```

Mark it ready once the self-review is done:

```sh
bb -X PUT "$BB/pullrequests/$ID" -d '{"draft": false}' | jq -r '.draft'
```

Bitbucket renders Markdown, including images by URL. Jira links the PR from the issue key in the branch, commits and title.

## Checks

```sh
bb "$BB/pullrequests/$ID/statuses" | jq '.values[] | {name, state}'   # Bitbucket Pipelines and other build statuses
```
