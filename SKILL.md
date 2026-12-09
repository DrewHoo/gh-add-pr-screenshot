---
name: gh-add-pr-screenshot
description: >-
  Capture or reuse a UI screenshot, host it on GitHub, and add it to an existing
  pull request description without touching the branch or bot-managed body
  sections. Use when asked to add, attach, or embed a screenshot, before/after
  image, or short recording in a PR description, or when a PR changes a view
  and needs visual proof.
---

# Add a screenshot to a GitHub PR

Host the image on GitHub and edit only the PR description; the implementation branch stays
untouched. Everything runs through `gh` and `curl`, with no local git state.

## Guardrails

- A request to add a screenshot authorizes uploading it and editing the named PR's description.
  A question about how only gets an explanation.
- Pass `$(gh auth token)` straight into an `Authorization` header so the token never prints.
- Keep the full current PR body, HTML comments and bot-managed blocks included. Change only the
  screenshot section.
- Crop out credentials, private customer data, and unrelated personal information before upload.
- For a private repo, host only through the two paths below. GitHub's image proxy can't
  authenticate to other hosts, so a gist or external image service either leaks the image or
  fails to render.

## 1. Resolve the PR and image

Find the PR with `gh pr view` on the current branch, or ask for its URL or number. Take the
owner and repo from the PR metadata, since `origin` may be a fork. Record the body and head SHA.

Reuse the image the user gave or the task already produced. To capture a new one, use whatever
browser-control tool is available and frame the smallest state that proves the change. Look at
the image before publishing.

- **No UI diff, visible effect** (a worker, a background job): capture the surface before,
  trigger the behavior, capture it after, and say in the captions what happened between frames.
- **App won't boot locally** (no database, no backend): mount the real component on a throwaway
  page with fixture data, capture that, and say in the PR body that the capture is
  fixture-backed and where the running app can be checked (a preview deploy, if there is one).
  Delete the throwaway page afterwards.

Run `file <path>` and make the extension match. Prefer PNG for UI text. Stay under 10 MB.

If the screenshot section already holds this image, stop. If it holds older images, read the
provenance comment above each (see step 4). Replace an image when the PR head has moved past its
recorded SHA and the diff since then touches what it shows; leave the rest.

## 2. Upload as a GitHub attachment

If `gh pr edit --help` lists `--attach` (cli/cli#13256, not in gh 2.98), use it to upload, and
still lay out the section as step 4 says.

Otherwise call the attachment endpoint `--attach` wraps. This is the whole contract; there is
nothing else to probe:

```bash
repo_id=$(gh api "repos/$OWNER/$REPO" --jq .id)
curl -sS --fail-with-body -X POST \
  "https://uploads.github.com/user-attachments/assets?name=$NAME&content_type=image/png&repository_id=$repo_id" \
  -H "Authorization: Bearer $(gh auth token)" \
  -H "Accept: application/vnd.github+json" \
  -H "Content-Type: application/octet-stream" \
  --data-binary "@$IMAGE_PATH"
```

A 201 returns `{"url": "https://github.com/user-attachments/assets/<uuid>"}`. The URL inherits
the repo's visibility and needs no branch or cleanup.

It needs a user token (`gho_` from `gh auth login`, `ghp_`, or `github_pat_`) with write access.
Actions' `GITHUB_TOKEN` and app tokens (`ghs_`) are rejected, and missing write access comes back
as 404. Accepts png, jpg, gif, webp, svg, and mp4.

On a token rejection, 404, or 422, go to step 3. Report any other failure.

## 3. Fallback: an asset branch

Use the repo's existing convention for hosted assets if it has one. Otherwise ask before creating
`pr-assets/<PR number>`, a storage-only branch that must outlive the PR and is never opened as a
PR itself. Write it through the Git Data API:

```bash
blob=$(gh api "repos/$OWNER/$REPO/git/blobs" -f encoding=base64 \
  -f content="$(base64 -i "$IMAGE_PATH")" --jq .sha)

# Empty $head means a new branch: a root commit, then create the ref.
head=$(gh api "repos/$OWNER/$REPO/git/ref/heads/pr-assets/$PR" --jq .object.sha 2>/dev/null)

tree=$(gh api "repos/$OWNER/$REPO/git/trees" \
  ${head:+-f base_tree="$head"} \
  -f "tree[][path]=$ASSET_PATH" -f "tree[][mode]=100644" \
  -f "tree[][type]=blob" -f "tree[][sha]=$blob" --jq .sha)

commit=$(gh api "repos/$OWNER/$REPO/git/commits" -f message="Add screenshot for PR #$PR" \
  -f tree="$tree" ${head:+-f "parents[]=$head"} --jq .sha)

if [ -z "$head" ]; then
  gh api "repos/$OWNER/$REPO/git/refs" -f ref="refs/heads/pr-assets/$PR" -f sha="$commit"
else
  gh api -X PATCH "repos/$OWNER/$REPO/git/refs/heads/pr-assets/$PR" -f sha="$commit"
fi
```

Name the file `pr-assets/<PR number>-<short-description>.<ext>`. The PATCH is fast-forward-only,
so a concurrent writer gets a 422; re-read the head and rebuild on it. Embed with a URL pinned to
the commit:

```text
https://github.com/<owner>/<repo>/blob/<asset-commit-sha>/<asset-path>?raw=true
```

## 4. Update the description

`gh pr edit` replaces the whole body and the last write wins, so fetch the body right before
editing. Write the full new body to a temp file and pass it with `--body-file`.

Add or update one section above any bot-managed block. Above each image, an HTML comment records
what it proves and the SHA it was captured at (the PR head, or the base commit for a before
frame), so a later agent can tell when it's stale:

```markdown
## Screenshot

<!-- screenshot: <what this image proves> | captured <YYYY-MM-DD> at <sha> -->

![Descriptive alt text](image-url)
```

Use `## Screenshots` with short labels for before/after or several states. A recording earns a
place only when the proof is motion or sequence; put its attachment URL bare on its own line
under a `<!-- video: ... -->` comment of the same shape.

When replacing a stale image, remove its Markdown and comment together, and report both the old
and new URLs so citations elsewhere can be updated. When a later PR removes behavior a merged
PR's images show, add a note above that PR's section naming the removing PR; the images stay.

## 5. Verify

- `gh pr view` shows the image once, and the body matches the pre-edit body outside the
  screenshot section. Report surprises rather than writing again.
- Every image has a provenance comment.
- The PR head SHA is unchanged.
- If an authenticated browser is available, the rendered PR loads the image; otherwise say
  visual verification wasn't possible.

Report the PR URL and which hosting path was used.
