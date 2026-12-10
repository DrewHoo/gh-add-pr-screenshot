# gh-add-pr-screenshot

A skill for AI coding agents (Claude Code, Codex, OpenCode) that adds a screenshot to a GitHub
pull request's description.

## The problem

A pull request's description is the text at the top of the PR, where the author explains the
change. When a change affects what people see, a screenshot there lets reviewers check it without
running the code.

In a browser, you drag the image into the description and GitHub stores it for you. An agent works
from the command line, so it has to find its own place to store the image and its own way to edit
the description. In a trial, agents working without this skill did two things:

- With an older GitHub CLI (`gh` before version 2.99), they created a new branch in the repository
  just to hold the image, and linked to it there. That branch has to stay forever, because
  deleting it breaks the image. One of the link styles they used doesn't display at all in a
  private repository.
- With a current `gh`, the agent found the upload option on its own. It still dropped a bare image
  at the very bottom of the description, under the footer, with no heading and no record of what
  the image shows. It didn't check that GitHub displays the image.

## What the skill does

A skill is a short instruction file that an agent loads when a request matches it. This one loads
when you ask an agent to add a screenshot to a PR, or when a PR changes something visible. It has
the agent:

1. **Capture an image that shows the change**, and look at it before posting. The agent crops out
   passwords and private data. For a change with nothing new on screen, it captures before and
   after. For an app that won't start locally, it renders the changed component with sample data
   and says so in the PR.
2. **Leave the rest of the description alone.** Everything outside one `## Screenshot` section
   stays exactly as it was, including notes that bots add.
3. **Store the image as a GitHub attachment.** That's the same storage GitHub uses when you drag an
   image in. Nothing is written to your repository, and the image has the same visibility as the
   repository.
4. **Record what each image proves.** A hidden note above each image (an HTML comment, which
   GitHub doesn't display) says what the image shows and which commit it was taken from. When the
   code changes later, an agent can tell which screenshots are out of date and replace only those.
5. **Check its work.** The agent confirms that the image appears once, that the rest of the
   description is unchanged, and that GitHub actually displays the image.

`fallbacks.md` covers the cases where the normal route isn't available. Those are an older `gh`,
GitHub Enterprise Server, the automatic token a GitHub Actions job gets, and GitHub's usual edit
request failing.

## Trial results

Six agents got the same task: add a screenshot of a public web page to the description of an open
PR. Three had the skill and three didn't. All six used the same model on the same PR, and the PR
was reset between runs.

| | With the skill (3 runs) | Without, older `gh` (2 runs) | Without, current `gh` (1 run) |
| --- | --- | --- | --- |
| Where the image was stored | GitHub attachment | A new branch in the repo | GitHub attachment |
| Wrote to the repository | No | Yes | No |
| `## Screenshot` heading | Yes | Yes | No |
| Note on what the image shows and when | Yes | No | No |

That's one PR and one run per setup, so it's a small sample. [TRIAL.md](TRIAL.md) has the setup,
the measurements and the findings.

## Install

The agent needs the GitHub CLI (`gh`), logged in with write access to the repository. Version 2.99
or newer gives it the simplest route, and older versions work through the fallbacks. To capture
new screenshots, it also needs a browser it can control. Headless Chrome works.

Clone this repo into your agent's skills folder:

```bash
# Claude Code
git clone https://github.com/DrewHoo/gh-add-pr-screenshot.git ~/.claude/skills/gh-add-pr-screenshot

# Codex and OpenCode
git clone https://github.com/DrewHoo/gh-add-pr-screenshot.git ~/.agents/skills/gh-add-pr-screenshot
```

Then ask the agent something like "add a screenshot of the new settings page to this PR."

## Files

- `SKILL.md` has the instructions the agent follows.
- `fallbacks.md` covers storing the image when `gh pr edit --attach` isn't available.
- `TRIAL.md` has the trial's setup, measurements and findings.
- `agents/openai.yaml` sets the skill's name and default prompt in Codex's interface.
