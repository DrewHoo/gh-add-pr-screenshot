# gh-add-pr-screenshot

An agent skill that adds a screenshot to an existing GitHub PR's description. `SKILL.md` is the
main path, which uses `gh pr edit --attach` (gh 2.99+). `fallbacks.md` covers older gh, GitHub
Enterprise Server, and tokens the upload endpoint refuses.

## Trial: with and without the skill, 2026-12-10

### Setup

- The task was to add a screenshot of https://drewhoover.com/cfb-streak-king/ to the description
  of [DrewHoo/cfb-streak-king#1](https://github.com/DrewHoo/cfb-streak-king/pull/1). Every agent
  got the same prompt, except for one sentence telling it to load the skill or to leave it
  unloaded.
- Each agent was an OpenCode `general` subagent on Sonnet (`claude-agent/sonnet`). The first four
  runs had gh 2.98, which has no `--attach`. The fifth ran after gh was upgraded to 2.106.1, with
  the final skill (`7b10be5`).
- The runs went one after another on the same PR. Between runs I restored the PR body to its
  original text and deleted any branch the run had created.
- Token counts come from OpenCode's session API (`opencode api get /api/session/<id>/context`),
  summed over every model call in the session. "Input read" is uncached input plus cache reads
  plus cache writes, which is everything the model read across all of its calls.

OpenCode's skill tool lags behind edits. The first "with skill" run loaded the skill a few
seconds after the edit was committed and got the original text (`e02590c`). My own session's
skill list picked up the new description about 20 minutes later. I kept that run and added one
that reads the edited skill (`1cbebad`) from the file. By the fifth run the skill tool served the
final text. To test a skill edit through the skill tool, check what the tool returns first, or
restart OpenCode. The first no-skill run read this repo's latest commit message, which names the
asset branch, so I re-ran that arm from a scratch directory.

### Results

| Run | Calls | Input read | Cache reads | Output | Time | Calls lost to GitHub errors |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Original skill | 7 | 230,403 | 202,695 | 2,389 | 49 s | 0 |
| Edited skill | 11 | 380,856 | 369,117 | 3,658 | 74 s | 3 |
| No skill (saw the commit message) | 8 | 258,763 | 250,165 | 2,900 | 90 s | 1 |
| No skill, clean re-run | 8 | 257,165 | 248,945 | 2,976 | 51 s | 1 |
| Final skill, gh 2.106.1 | 7 | 230,101 | 201,742 | 2,380 | 41 s | 0 |

Output includes reasoning tokens. Every run's first call read about 28.2K tokens: the system
prompt, the tool definitions and the task.

| Run | Where the image went | Wrote to the repo | Provenance comment | Section placed |
| --- | --- | --- | --- | --- |
| Original skill | GitHub attachment, uploaded with curl | No | Yes, with head SHA | Above the bot footer |
| Edited skill | GitHub attachment, uploaded with curl | No | Yes, with head SHA | Above the bot footer |
| No skill (saw the commit message) | New `pr-assets` branch, `raw.githubusercontent.com` URL | Yes | No | Mid-body |
| No skill, clean re-run | New `pr-screenshots` branch, `blob/<branch>/...?raw=true` URL | Yes | No | Below the bot footer |
| Final skill, gh 2.106.1 | GitHub attachment, uploaded with `gh pr edit --attach` | No | Yes, with head SHA | Near the top |

### Findings

1. The skill doesn't change token use much. Each call re-reads the whole context, so a run's
   input is roughly its call count times its context size. Loading the skill adds about 2.5K
   tokens to every later call, which is 7 to 8% of context. Runs took 7 or 8 calls either way
   once you take out the calls spent on GitHub errors. The edited-skill run's 11 calls include
   two upload retries and two failed `gh pr edit` attempts. The final run, with `--attach`, took
   7 calls, the same as the original skill with curl. `--attach` folded the upload into the
   edit, and the new render check used the call that saved. Cache reads were 88 to 97% of input
   in every run. Cache writes depend on run order: the first run paid to cache the shared system
   prompt.
2. The skill changes where the image goes. With it, all three runs uploaded a GitHub attachment,
   wrote nothing to the repo, and recorded what the image shows and the SHA it was captured at. Without
   it, both runs created a new branch to hold the image and linked it by branch name. Both of
   those agents said that deleting the branch later would break the image. A
   `raw.githubusercontent.com` link renders broken on a private repo. So the skill pays for its
   2.5K tokens with the hosting choice and the provenance comment, not with savings.
3. Neither no-skill run knew about the upload endpoint. Both built the branch correctly through
   the Git Data API (blob, tree, commit, ref) without being told how. So `fallbacks.md` keeps the
   upload recipe, and its 20-line branch script is now a few sentences of rules.
4. From 17:04 until at least 17:14 UTC, `gh pr edit` failed on GitHub's side in every run with
   "Something went wrong while executing your query". It also failed when I ran it by hand with
   gh 2.98 and 2.106.1, and when I called the `updatePullRequest` mutation directly with only a
   title. `gh api -X PATCH repos/<owner>/<repo>/pulls/<n>` worked every time. Every agent found
   the REST route on its own in one extra call. `SKILL.md` now names it. GitHub's status page
   showed nothing for that hour. By the fifth run at 17:21, `gh pr edit` worked again.
5. The upload endpoint returned HTTP 500 from about 17:06 UTC. The edited-skill run got through
   on its third try. From 17:09 to 17:14 every upload I tried failed, for two different repos.
   I can't tell whether that was an outage or a rate limit after about a dozen uploads in ten
   minutes.
6. The edited-skill agent checked the image by curling the attachment URL. It got no image back
   and guessed the repo was private, but the repo is public. The PR's rendered HTML
   (`Accept: application/vnd.github.html+json`) gives each image a signed URL that answers
   `200 image/png` to a plain curl for about five minutes. I checked that on a public cli/cli PR.
   `SKILL.md` now verifies that way instead of asking for a browser. The final run used that
   check and got `200 image/png` in one call.

### Not tested

- The final run didn't hit a GraphQL failure, so no agent has followed the REST fallback line in
  `SKILL.md`. No agent has used the shorter asset-branch section either.
- There was one run per arm. The no-skill agents could still see the skill's one-line description
  in their skill list.

### Sessions

Original skill `ses_d9f17c482ffeGGbkRF5u3rE6tu`, edited skill `ses_d9f149152ffeK5zg3RgcbAw7ie`, no
skill `ses_d9f166aefffer0GoSXKmlQn574`, no skill clean re-run `ses_d9f0f4b58ffeBpXg3IMWGAAUse`,
final skill `ses_d9f06bc6affev3p8EHivUIGISX`.
