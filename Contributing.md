# Contributing

Issues and pull requests are welcome at <https://github.com/JotunheimPress/muninn>.

## Setup

```bash
git clone https://github.com/JotunheimPress/muninn && cd muninn
python -m venv .venv && .venv/bin/pip install -e '.[test]'      # '.[test,embed]' for real embeddings
.venv/bin/python -m pytest -q
```

## Ground rules

- **No imports from any app.** Muninn is the shared layer. Anything an app does is passed in as a callable or a value.
- **Best effort.** Code on the chat path never raises into a turn. Degrade to "no memory this turn" instead.
- **Behaviour changes are deliberate.** `tests/data/golden.json` pins prompt-visible behaviour. If your change alters it, update the golden file in the same commit, say why in the PR, and add a **Changed behaviour** entry to the changelog. Never regenerate it just to make the test pass.
- **Measure prompt changes.** Anything that reaches a prompt should come with before/after rates from a memory eval, not just examples.
- **Explain constants.** A new threshold or budget gets a comment saying what it was measured on.
- **Add to the changelog.** Every change adds a line under `## Unreleased` in `CHANGELOG.md`.

## Pull requests

Use a `feat/`, `fix/`, `docs/` or `chore/` branch, and title the PR `prefix: what is different now, in plain words`. The PR is squash-merged, so its title becomes the commit on `main`. Include the test command you ran and its result.
