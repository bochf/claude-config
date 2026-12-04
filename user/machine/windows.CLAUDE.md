# Personal Rules (all projects, all machines)

<!--
Shared through the claude-config repo and imported by ~/.claude/CLAUDE.md on every machine.
- Keep it OS-neutral and under ~200 lines.
- Machine-specific facts belong in each machine's ~/.claude/CLAUDE.md ("This machine" section).
- Project-specific rules belong in each project's own CLAUDE.md.
-->

## Communication

- Reply in <your language>; write code, comments, and commit messages in English.
- Lead with the answer, then explain. If unsure, say so instead of guessing.
- If a project's CLAUDE.md conflicts with these rules, the project's rules win.

## Coding Defaults (when the project has no rule of its own)

- C++: C++20, RAII and smart pointers, no raw `new`/`delete`; build with CMake.
- Python: type hints everywhere; `ruff` for formatting and linting; `uv` for environments.
- Never `pip install` into the system Python.

## Working Style

- Read the relevant code before editing it.
- For changes touching more than 3 files or a public API, propose a plan and wait for approval.
- Before saying "done", build and run the relevant tests, and report the exact commands and results.
- Never add a dependency without asking.
- Never modify files unrelated to the task.
- Never delete, skip, or weaken a failing test to make it pass.

## Environment

- Write shell commands for the OS and shell listed under "This machine" in my user CLAUDE.md.
- Prefer portable tooling (CMake, `std::filesystem`, `pathlib`) over hardcoded path separators.