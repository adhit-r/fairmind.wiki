# Contributing

The full guide is [CONTRIBUTING.md](https://github.com/adhit-r/fairmind/blob/main/CONTRIBUTING.md). In short:

1. Set up locally with [[Development-Setup]].
2. Pick an issue. [Good first issues](https://github.com/adhit-r/fairmind/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) are small and point to the files involved. Issues carry a priority label (`p0`, `p1`, `p2`) and a milestone; see [[Roadmap]].
3. Comment on the issue before you start, and again if you stop.
4. Branch from `main` with a `feature/`, `fix/`, `docs/` or `task/` prefix.
5. Open a pull request against `main` and fill in the template.

## Rules that apply to every change

- No mock data, hardcoded IDs or placeholder content. Everything the UI shows comes from a real API, or is labelled Coming soon.
- New frontend pages use the lifecycle-shell design tokens and the primitives in `components/ui/`.
- No emoji in code, docs, commit messages or templates.
- Add or update tests for behaviour you change.
- If you change what works, update [[Feature-Status]] and `ROADMAP.md` in the same pull request.

For a new idea, open a [Discussion](https://github.com/adhit-r/fairmind/discussions) first.
