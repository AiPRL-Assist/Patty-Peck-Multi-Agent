# Credential configuration and history cleanup

Credentials previously stored in this repository have been removed from tracked
source and rewritten history. This does not revoke credentials at their providers.
Old clones, forks, pull-request refs, caches and existing deployments may still
contain the previous values. Coordinate provider revocation separately.

Supply runtime credentials through the deployment platform's service variables.
Never commit live .env files, tokens, log exports or production database dumps.
Source files now reject missing or empty required credentials; no shared default
password is accepted. Do not deploy historical revisions without reviewing their
configuration. Re-clone after the history rewrite; do not merge an old clone back.

## Configuration touched on this branch

- `RAG_AUTH_PASSWORD`
- `WOODSTOCK_API_KEY`

Validation: syntax checks for changed Python/JavaScript and controlled configuration tests; no external credential validation or application side-effect tests were performed by this cleanup.
