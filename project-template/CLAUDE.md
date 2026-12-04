# Project Guide

<!--
Maintainer notes (HTML comments are stripped before Claude reads this file, so they cost no context):
- Replace every <PLACEHOLDER>. Delete any section or command that doesn't apply to your project.
- Keep this file under ~200 lines. Language-specific rules live in .claude/rules/cpp.md and
  .claude/rules/python.md and load only when Claude works on matching files.
- If a rule MUST always run (e.g. format after every edit), enforce it with a hook, not just text here.
-->

## Project

- <PROJECT_NAME>: <one-line description of what it does>
- C++ core library in `src/` + `include/`; Python package (tooling/bindings) in `python/`
- Platforms: Linux (primary), Windows (MSVC), WSL. Code must build on all of them.

## Commands

Use these exact commands. Do not invent alternatives or call compilers directly.

C++:
- Configure: `cmake --preset dev`
- Build: `cmake --build --preset dev`
- Test all: `ctest --preset dev --output-on-failure`
- Test one: `ctest --preset dev -R <TestName> --output-on-failure`
- Sanitizers: `cmake --preset asan && cmake --build --preset asan && ctest --preset asan`
- Format: `clang-format -i <files>`; Lint: `clang-tidy -p build/dev <files>`

Python:
- Environment: `uv sync`
- Test all: `uv run pytest`
- Test one: `uv run pytest python/tests/test_x.py::test_name -x`
- Format + lint: `uv run ruff format . && uv run ruff check --fix .`
- Type check: `uv run mypy python/src`

Pre-PR gate (must pass before opening a PR): `uv run pre-commit run --all-files`, then the C++ and Python test commands above.

## Project Layout

```
include/<project>/     Public C++ headers (installed API)
src/                   C++ sources and private headers
tests/cpp/             C++ tests (GoogleTest), mirroring src/
python/src/<pkg>/      Python package (src layout)
python/tests/          pytest tests, mirroring python/src/<pkg>/
scripts/               Dev and CI helper scripts
docs/                  Design docs; decisions recorded in docs/adr/
third_party/           Vendored dependencies: never edit
build/                 Generated: never edit or commit
```

- A new C++ module = public header in `include/<project>/`, implementation in `src/`, test in `tests/cpp/`, and an entry in the owning CMake target.
- A new Python module goes in `python/src/<pkg>/` with a matching `python/tests/test_<module>.py`.
- Do not create new top-level directories without asking.

## How to Work

- Read the relevant code and its existing tests before changing anything.
- For changes touching more than 3 files, a public API, or the build system: propose a plan first and wait for approval.
- Keep diffs minimal. Do not refactor, rename, or reformat code unrelated to the task.
- Match the style of surrounding code when it differs from these rules, and point out the inconsistency.
- Do not add a dependency without asking. If approved: C++ via `find_package` or `FetchContent` pinned to a tag or commit; Python via `uv add` (or `uv add --dev`).
- If requirements are ambiguous, ask instead of guessing.

## Definition of Done

A task is complete only when all of these hold:

1. It builds with zero new compiler warnings.
2. Formatter and linter report no issues on changed files.
3. All tests pass, and new or changed behavior has tests.
4. Public API changes have updated doc comments, plus README/CHANGELOG if user-visible.
5. Your final message lists the exact commands you ran and their results.

Never claim tests pass without running them. If you could not run something, say so.

## Testing Rules

- Bug fix: first write a regression test that reproduces the bug, run it to confirm it fails, then fix the code and confirm it passes.
- New feature: cover the normal path, edge cases (empty input, boundaries, maximum sizes), and error paths.
- Tests must be deterministic: no network, no real sleeps or wall-clock dependence, fixed random seeds, temporary directories for files.
- Mock only at system boundaries (filesystem, network, clock, hardware). Prefer real objects for code we own.
- Test names describe behavior: `ParsesEmptyInputAsError` (C++), `test_parse_empty_input_raises` (Python).
- One behavior per test; use parametrized or typed tests for variations.
- NEVER delete, skip, or weaken a failing test, and never change expected values to match the current output. If you believe a test is wrong, explain why and ask.

## Git and Pull Requests

- Never commit directly to `main`. Branch names: `<type>/<short-description>`, e.g. `feat/udp-retry`.
- Commit messages follow Conventional Commits: `<type>(<scope>): <summary>`
  - Types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `build`, `ci`, `chore`
  - Summary in imperative mood, at most 72 characters; the body explains *why*, not *what*.
  - Example: `fix(parser): reject headers longer than 8 KiB`
- One logical change per commit; one concern per PR. Aim for under ~400 changed lines; split larger work.
- Never commit build outputs, generated files, secrets, `.env` files, or large binaries.
- Never force-push to shared branches or rewrite pushed history. On your own branch use `--force-with-lease`, and only when asked.
- Run the pre-PR gate before opening a PR.
- PR description must contain:
  - **Summary**: what changed, in 1-3 sentences
  - **Why**: the problem or linked issue (`Closes #123`)
  - **Testing**: commands run and results; manual steps if any
  - **Risks**: compatibility, performance, or migration concerns, and how to roll back
- Do not merge PRs. Merging is a human decision.

## Safety

- Never hardcode secrets, tokens, or credentials. Read them from environment variables.
- Validate all external input (files, network, CLI arguments) at the boundary where it enters.
- Ask before destructive commands: `rm -rf`, `git reset --hard`, `git clean`, deleting branches, dropping data.

## Language Rules

C++ and Python specifics are in `.claude/rules/cpp.md` and `.claude/rules/python.md`.
