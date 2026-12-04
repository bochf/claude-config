# claude-config

My personal, user-level Claude Code guide, shared across every machine I use.

Claude Code reads a user-level `~/.claude/CLAUDE.md` at the start of every session, but that file lives only on the local machine. Claude Code has no built-in way to sync it, so without this repo each laptop, PC, Windows install, and WSL distro slowly drifts into its own set of rules.

This repo is the single source of truth. Every machine imports the same shared rules from it, while keeping a short local section for facts that really are machine-specific (OS, shell, toolchain, paths).

## What's in this repo

```
claude-config/
├── README.md
├── .gitattributes                 # LF line endings on every OS
├── user/
│   ├── CLAUDE.shared.md           # Shared personal rules, imported on every machine
│   └── machine/
│       ├── windows.CLAUDE.md      # Starting point for ~/.claude/CLAUDE.md on native Windows
│       └── linux.CLAUDE.md        # Starting point for ~/.claude/CLAUDE.md on Linux and WSL
└── project-template/              # Copy into new C++/Python repos (see "Starting a new project")
    ├── CLAUDE.md
    ├── .claude/rules/cpp.md
    ├── .claude/rules/python.md
    ├── CMakeLists.txt, CMakePresets.json, pyproject.toml
    └── .clang-format, .clang-tidy, .pre-commit-config.yaml, .gitattributes
```

## How it works

Each machine has its own small `~/.claude/CLAUDE.md`, the **entry file**. It contains two things:

```markdown
@~/claude-config/user/CLAUDE.shared.md

## This machine
- OS: WSL 2 Ubuntu on a Windows host
- Shell: bash
- ...
```

The `@` line imports the shared rules from this repo's clone. The "This machine" section is local and is never committed.

| Layer | File | Synced? | Holds |
| --- | --- | --- | --- |
| Shared personal rules | `user/CLAUDE.shared.md` | Yes, via git | Rules true on every machine and every project |
| Machine entry file | `~/.claude/CLAUDE.md` | No | The import line + OS, shell, toolchain, paths |
| Project rules | `<project>/CLAUDE.md` | Yes, in that project's repo | Build commands, layout, PR rules for that project |

**Why import instead of symlink?** Creating symlinks on Windows needs Administrator rights or Developer Mode, and Claude Cowork sessions skip a `~/.claude/CLAUDE.md` that is a symlink. A plain file with an `@` import behaves the same everywhere.

**Windows and WSL are separate environments.** Native Windows reads `C:\Users\<you>\.claude\`; WSL reads `/home/<you>/.claude/`. One physical PC with both is set up twice.

## Setup on native Windows

Run in PowerShell. Administrator rights are not needed.

1. **Install Git for Windows** (recommended, so Claude Code can use Git Bash for its Bash tool):

   ```powershell
   winget install --id Git.Git -e
   ```

2. **Install Claude Code:**

   ```powershell
   irm https://claude.ai/install.ps1 | iex
   ```

3. **Clone this repo into your home folder:**

   ```powershell
   git clone <repo-url> "$HOME\claude-config"
   ```

4. **Create the entry file** (backs up any existing one first):

   ```powershell
   New-Item -ItemType Directory -Force "$HOME\.claude" | Out-Null
   $entry = "$HOME\.claude\CLAUDE.md"
   if (Test-Path $entry) { Copy-Item $entry "$entry.bak" }
   Copy-Item "$HOME\claude-config\user\machine\windows.CLAUDE.md" $entry
   notepad $entry   # fill in the "This machine" section
   ```

   If you had an old `CLAUDE.md`, move anything worth keeping from `CLAUDE.md.bak` into either `user/CLAUDE.shared.md` (if it applies everywhere) or the "This machine" section.

5. **Sign in and verify** (see [Verify the setup](#verify-the-setup)).

## Setup on Linux and WSL

For WSL, run everything **inside the WSL terminal**, not in PowerShell or CMD.

1. **Install Claude Code:**

   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```

2. **Clone this repo into your home directory.** On WSL, keep it in the Linux filesystem (`~/`), not under `/mnt/c/`, which is much slower:

   ```bash
   git clone <repo-url> ~/claude-config
   ```

3. **Create the entry file** (backs up any existing one first):

   ```bash
   mkdir -p ~/.claude
   [ -f ~/.claude/CLAUDE.md ] && cp ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak
   cp ~/claude-config/user/machine/linux.CLAUDE.md ~/.claude/CLAUDE.md
   ${EDITOR:-nano} ~/.claude/CLAUDE.md   # fill in the "This machine" section
   ```

4. **Sign in and verify** (see below).

**Same PC with both Windows and WSL:** the simplest approach is a separate clone in each environment, each with its own entry file. If you prefer one clone, WSL can import the Windows clone directly with `@/mnt/c/Users/<you>/claude-config/user/CLAUDE.shared.md`; in that case, edit and commit only from the Windows side.

## Verify the setup

1. Run `claude` in any folder and sign in when prompted. Credentials are per machine and are never stored in this repo.
2. In a new session, run `/context all` and confirm that both `~/.claude/CLAUDE.md` and `claude-config/user/CLAUDE.shared.md` appear under Memory files.
3. Ask Claude: *"What OS and shell am I on, and what are my rules for running tests?"* The answer should match your "This machine" section and the shared rules.

If the shared file is missing, see [Troubleshooting](#troubleshooting).

## Starting a new project

`project-template/` holds a project-level `CLAUDE.md`, path-scoped C++ and Python rules, and matching tool configs. Copy it into a new repo and fill in the placeholders:

```bash
# Linux / WSL
cp -r ~/claude-config/project-template/. ~/code/my-new-project/
```

```powershell
# Windows
Copy-Item -Recurse -Force "$HOME\claude-config\project-template\*" "$HOME\code\my-new-project\"
```

Then follow the checklist in the template's `CLAUDE.md` header comment: rename `myproject` and `mypkg`, replace the example source files in `CMakeLists.txt`, run `uv sync` and `uv run pre-commit install`.

## Rules for updating this repo

**Where a rule goes**

- **True on every machine and in every project?** Put it in `user/CLAUDE.shared.md`.
- **Only true on one machine** (OS, shell, paths, installed versions)? Put it in that machine's "This machine" section. Never commit it.
- **Only true for one project?** Put it in that project's own `CLAUDE.md`, not here.
- **A reusable workflow** (several steps, used on demand)? Make it a skill instead of a rule. Upload personal skills at claude.ai under Customize > Skills; Claude Code loads them automatically on every machine signed in to the same account.

**What makes a good rule**

- Add a rule when you catch yourself giving Claude the same correction a second time.
- Keep rules specific and checkable: "run the tests before saying done", not "be careful".
- Keep `CLAUDE.shared.md` under ~200 lines. Longer files are followed less reliably. Delete rules that no longer earn their place.
- Keep the shared file OS-neutral. No Windows-only or Linux-only commands, no absolute paths.
- Never commit secrets, tokens, internal hostnames, or anything copied from `~/.claude/` other than rules.

**Workflow for a change**

1. `git pull` first, so you're editing the latest version.
2. Edit the file **in the repo clone**, never by pasting shared rules into `~/.claude/CLAUDE.md`.
3. Start a **new** Claude session (rules are loaded at session start) and check with `/context all` that the change is picked up.
4. Commit with a Conventional Commits message, scoped by area:
   - `docs(shared): require plan before multi-file changes`
   - `feat(template): add asan preset`
   - `docs(readme): clarify WSL setup`
5. `git push`, then `git pull` on your other machines.

**Template changes don't propagate.** Updating `project-template/` affects only projects created afterwards. Update existing projects deliberately, one at a time.

**Promote useful auto memory.** Claude Code's auto memory is stored per machine and is not synced. When you notice a remembered preference that should apply everywhere (run `/memory` to browse it), copy it into `CLAUDE.shared.md` as a proper rule.

### Optional: pull before every session

Add a wrapper so each launch picks up the latest shared rules. It only pulls; push your changes manually, so two machines never auto-commit over each other.

```bash
# ~/.bashrc (Linux / WSL)
claude() { git -C ~/claude-config pull --ff-only --quiet 2>/dev/null; command claude "$@"; }
```

```powershell
# PowerShell profile (notepad $PROFILE)
function claude { git -C "$HOME\claude-config" pull --ff-only --quiet 2>$null; & (Get-Command claude -CommandType Application | Select-Object -First 1) @args }
```

## What is deliberately not synced

| Item | Why not |
| --- | --- |
| Login credentials | Per machine; sign in on each one. |
| Session history, caches | Large and tied to the local machine. |
| Auto memory | Stored per machine and per project path, which differs between machines. Promote useful items to `CLAUDE.shared.md` instead. |
| `~/.claude/settings.json` | Often contains OS-specific paths and hook commands. Sync only if you keep it OS-neutral. |
| Skills | Already synced through your Claude account (claude.ai > Customize > Skills). |

## Troubleshooting

**The shared rules don't show up in `/context all`.**
Check that the clone is at `~/claude-config` (`$HOME\claude-config` on Windows) and the `@` path in `~/.claude/CLAUDE.md` matches. On Windows, if `~` doesn't resolve, use an absolute path with forward slashes: `@C:/Users/<you>/claude-config/user/CLAUDE.shared.md`. Then start a new session.

**On Windows, Claude Code can't find Git Bash.**
Set the path in `~/.claude/settings.json`:

```json
{ "env": { "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe" } }
```

**`git status` shows every file changed after cloning on Windows.**
That's a line-ending mismatch. The `.gitattributes` in this repo normalizes to LF; run `git add --renormalize .` once and commit.

**Claude ignores a rule.**
`CLAUDE.md` is guidance, not enforcement. Make the rule more specific, move it higher in the file, or, if it must always happen (such as formatting after every edit), enforce it with a hook in the project's `.claude/settings.json`.

## References

- Claude Code memory and CLAUDE.md: https://code.claude.com/docs/en/memory
- Claude Code installation: https://code.claude.com/docs/en/setup
- Using skills across Claude apps: https://support.claude.com/en/articles/12512180