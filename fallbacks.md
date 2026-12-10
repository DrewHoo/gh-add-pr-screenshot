# Hosting without `gh pr edit --attach`

Both paths end the same way: put the hosted URL in `body.md` in place of the local path, then
`gh pr edit <n> --repo <owner>/<repo> --body-file body.md` (or the REST write in SKILL.md step 3
when `gh pr edit` fails).

## gh older than 2.99, or a failing `gh pr edit`: the upload endpoint

This is the endpoint `--attach` wraps, and the whole contract; there is nothing else to probe.
Passing `$(gh auth token)` inline keeps the token out of the output.

```bash
repo_id=$(gh api "repos/$OWNER/$REPO" --jq .id)
curl -sS --fail-with-body -X POST \
  "https://uploads.github.com/user-attachments/assets?name=$NAME&content_type=image/png&repository_id=$repo_id" \
  -H "Authorization: Bearer $(gh auth token)" \
  -H "Accept: application/vnd.github+json" \
  -H "Content-Type: application/octet-stream" \
  --data-binary "@$IMAGE_PATH"
```

Set `content_type` to the file's real type. A 201 returns
`{"url": "https://github.com/user-attachments/assets/<uuid>"}`. A 404 means no write access, or a
token the endpoint refuses (Actions' `GITHUB_TOKEN` and most app tokens); a 422 names what it
rejected. When the token can push but the upload refuses it, use the asset branch.

## GitHub Enterprise Server, or a refused token: an asset branch

Use the repo's existing convention for hosted assets if it has one. Otherwise ask before creating
`pr-assets/<PR number>`, a storage-only branch that must outlive the PR and is never opened as a PR
itself. Write it through the Git Data API (blob, tree, commit, then create or fast-forward the
ref), which leaves the local checkout alone. Name the file
`pr-assets/<PR number>-<short-description>.<ext>`. A 422 on the ref update means another writer
moved it; re-read the head and rebuild on it. Embed with a URL pinned to the commit, on the repo's
own host, so a later write to the branch can't change the image:

```text
https://<host>/<owner>/<repo>/blob/<asset-commit-sha>/<asset-path>?raw=true
```
