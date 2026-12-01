# GitHub Action demo

Performance gate for pull requests using [`MaxoPerf/github-action@v1`](https://github.com/MaxoPerf/github-action).

- [`.maxoperf/tests/smoke.yml`](.maxoperf/tests/smoke.yml) — k6 smoke test kept in git
- [`.github/workflows/perf.yml`](.github/workflows/perf.yml) — runs it on every PR that touches the test,
  posts/updates one sticky PR comment, and fails the check when failure criteria are breached.

Try it: open a PR that raises `virtualUsers` (stays green) or points the script at a missing page (turns red).
