# Development Process

The rule for keeping the repository in sync (see
[CONTRIBUTING.md](https://github.com/TrissTheBoss/Sunset/blob/main/CONTRIBUTING.md)):

1. Complete a milestone's player-visible result and its acceptance checks.
2. Update `PROGRESS.md`, `PARITY_MATRIX.md`, and `CHANGELOG.md` in the same commit.
3. Commit with a `M<n>:` prefix (e.g. `M0: first useful pixels`).
4. Push to `main`.
5. Update this wiki alongside each milestone.

Do not push broken or half-finished states; each pushed commit stays buildable.
