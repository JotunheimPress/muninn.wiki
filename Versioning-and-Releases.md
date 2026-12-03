# Versioning and Releases

Muninn is **alpha** (`0.1.0a5`). Versions follow [PEP 440](https://peps.python.org/pep-0440/) and, from 1.0, [semantic versioning](https://semver.org/).

## What alpha means for you

- **Any release may change the API.** Pre-releases (`0.1.0a1`, `0.1.0a2`, then `b`, `rc`) may rename, move or remove anything, and so may a minor bump (`0.2.0`).
- **Behaviour changes are called out.** Anything that changes what a prompt contains or how memory is kept (the pinned golden output, a constant, a stored format) gets its own entry under **Changed behaviour** in the [changelog](https://github.com/JotunheimPress/muninn/blob/main/CHANGELOG.md), even in a patch release.
- **Stored data keeps loading.** A release that changes an on-disk format (`Relationship`, the recall index) still reads the old one, or the changelog says how to migrate.

**Pin a tag** (`@v0.1.0a5`), read the changelog before moving, and rerun your app's memory eval when a release lists behaviour changes.

## Releases

Each release is a git tag, `v<version>`, with a GitHub release: <https://github.com/JotunheimPress/muninn/releases>. Pre-releases are marked as such.

| Version | Date | Highlights |
|---|---|---|
| `0.1.0a5` | 2026-12-03 | `lanes`: memory lanes ([[Memory Lanes]]): walled recall by lane and witness, one-hop bridges, `bridge_block`, bridge suggestions (`related`). `facts.across_lanes` and `facts.about_user` for promotion candidates; `recall.passes_gate`. Tested chat examples in `examples/` ([[Adding Memory to a Basic Chat]]). No behaviour change for existing calls. |
| `0.1.0a4` | 2026-12-02 | `choice`: an optional choice backend. `facts.worth_reading` (skip turns that surely hold nothing), `facts.lifetime` / `expires_from` (does a fact end, and when), `classify_activity(choose=)`. No behaviour change without a backend. |
| `0.1.0a3` | 2026-12-02 | `label=`: a split turn's later pieces name their speaker. A span of several turns is never cut. |
| `0.1.0a2` | 2026-12-02 | `fold.drive`: runs the fold passes and commits only whole turns. |
| `0.1.0a1` | 2026-12-02 | First tagged, public release (MIT). Recall store fixes; an over-long turn is split across passes, not cut. |

The [changelog](https://github.com/JotunheimPress/muninn/blob/main/CHANGELOG.md) has the details.

## Making a release (maintainers)

1. Bump `__version__` in `muninn/__init__.py`, the only place the version is set (`pyproject.toml` reads it).
2. In `CHANGELOG.md`, rename `## Unreleased` to `## <version> - <date>` and start a new empty `## Unreleased` above it. Open a PR and merge it.
3. Tag the merge commit: `git tag -a v<version> -m "Muninn <version>"` and push the tag.
4. Create the GitHub release from the changelog entry, marked as a pre-release while Muninn is alpha.

`tests/test_version.py` fails if the version isn't valid PEP 440, doesn't match the installed metadata, or has no changelog entry.
