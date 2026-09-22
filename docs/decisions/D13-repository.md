# D13: Same repository, rewrite from scratch

Status: accepted (2026-09-23)

## Decision
The rewrite lives in this repository. The final legacy state is tagged by the maintainer. The rewrite starts from an empty tree on a long-lived branch (see D17) and is merged into `master` when it's ready.

## Alternatives considered
- **A new repository:** loses the history, issues and the URL users know.
- **A subfolder next to the legacy code:** mixes two unrelated codebases on `master`.

## Consequences
- The legacy code remains available in history and via the legacy tag.
