---
name: gh-add-pr-screenshot
description: >-
  Capture or reuse a screenshot and add it to an existing GitHub PR's
  description as a GitHub attachment, editing only the screenshot section. Use
  when asked to add or attach a screenshot, before/after images, or a short
  recording to a PR, or when a PR changes a view and needs visual proof.
---

# Add a screenshot to a GitHub PR

## Guardrails

- A request to add a screenshot authorizes uploading it and editing that PR's description. A
  question about how gets an explanation only.
- Edit only the description. The PR's branch and the local checkout stay untouched.
- Keep the whole current body, HTML comments and bot-managed blocks included; change only the
  screenshot section.
- Crop out credentials, private customer data, and unrelated personal information before upload.
- Host only as a GitHub attachment or on an asset branch ([fallbacks.md](fallbacks.md)). GitHub's
  image proxy can't authenticate to other hosts, so for a private repo a gist, a
  `raw.githubusercontent.com` URL, or an image service either leaks the image or renders broken.

## 1. Resolve the PR and image

Find the PR (`gh pr view` on the current branch, or ask). Take owner and repo from the PR, since
`origin` may be a fork. Record the PR head SHA before capture. Record the revision each image
actually shows; keep the original capture date and SHA for reused images. If the source revision
is unknown, say so in the provenance comment instead of assigning the current PR head.

Reuse the image the user gave or the task already produced. To capture one, use whatever browser
tool is available, frame the smallest state that proves the change, and look at the image before
publishing. Run `file` on it and make the extension match the real format.

- **No UI diff, visible effect** (a worker, a background job): capture before, trigger the
  behavior, capture after, and say in the captions what happened between frames.
- **App won't boot locally**: mount the real component on a throwaway page with fixture data,
  capture that, and say in the PR body that the capture is fixture-backed and where the running
  app can be checked (a preview deploy, if there is one). Delete the throwaway page afterwards.

If the screenshot section already holds this image, stop. For older images, read each one's
provenance comment (step 2): replace an image when the PR head has moved past its recorded SHA and
the diff since then touches what it shows; leave the rest.

## 2. Write the new body

`gh pr edit` replaces the whole body and the last write wins, so fetch it
(`gh pr view <n> --json body,headRefOid`) right before editing. If the head moved since capture,
check whether the intervening changes affect what the image proves and recapture if needed. Keep
the actual captured revision in the comment. Write the full new body to `body.md` in a temp dir
and put the image beside it.

Add or update one section at the end of the body, above any bot-managed block or "Generated with"
footer. Reference the image by its local path; step 3 swaps in the uploaded URL. Above each image,
a provenance comment records what it proves
and the SHA it was captured at (or an explicit unknown revision), so a later
agent can tell when it's stale:

```markdown
## Screenshot

<!-- screenshot: <what this image proves> | captured <YYYY-MM-DD> at <sha> -->

![Descriptive alt text](./shot.png)
```

Use `## Screenshots` with short labels for before/after or several states. A recording earns a
place only when the proof is motion or sequence; give it a line of its own under a
`<!-- video: ... -->` comment of the same shape, and it renders as a player.

When replacing a stale image, remove its Markdown and comment together, and report both the old
and new URLs so citations elsewhere can be updated. Annotate an earlier PR about behavior removed
by a later PR only when the user requests that earlier PR edit; keep its historical images.

## 3. Upload and edit

From the temp dir, so both paths resolve to the same file:

```bash
gh pr edit <n> --repo <owner>/<repo> --body-file body.md --attach ./shot.png
```

`--attach` (gh 2.99+, repeatable) uploads each file as a GitHub attachment, which inherits the
repo's visibility, and rewrites the local reference in place. A file the body doesn't reference
gets appended to the end of the body instead, outside the section. A 404 means the token can't
write to the repo. If gh exits non-zero, re-read the body before retrying. An upload can succeed
while the description update fails, so its URL may be absent from the body. Preserve existing
entries, reuse any returned attachment URLs, and retry only missing work. If you cannot determine
what persisted, stop and report the failure instead of repeating uploads.

Go to [fallbacks.md](fallbacks.md) when `gh pr edit --help` lists no `--attach` (gh older than
2.99), or for GitHub Enterprise Server or a token the upload refuses but that can push.

`gh pr edit` writes through GraphQL, whose `updatePullRequest` mutation can fail ("Something went
wrong while executing your query") while REST works. Reuse any returned attachment URLs and
upload only missing files through the endpoint in fallbacks.md. Replace the local paths in
`body.md` with the hosted URLs, then write it with
`gh api -X PATCH repos/<owner>/<repo>/pulls/<n> -F body=@body.md`.

## 4. Verify

- `gh pr view` shows each image once, and the body matches the pre-edit body outside the
  screenshot section. Report surprises rather than writing again.
- Every image has a provenance comment.
- The PR head matches the pre-edit head SHA. Report a moved head and check affected captures;
  never relabel an image with a revision it does not show.
- Each image renders. `gh api repos/<owner>/<repo>/pulls/<n> -H 'Accept: application/vnd.github.html+json' --jq .body_html`
  gives each `<img>` a signed `src` (unescape `&amp;`), and a `curl` of it returns `200 image/*`
  while the signature lasts, about five minutes. A plain `curl` of the attachment URL itself
  doesn't tell you whether it renders.

Report the PR URL and which hosting path was used.
