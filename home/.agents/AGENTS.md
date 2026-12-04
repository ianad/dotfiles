User-level rules for every agent harness. Edit `~/dotfiles/home/.agents/AGENTS.md`; each harness's rules path is a symlink to `~/.agents/AGENTS.md` (see `~/dotfiles/bootstrap.sh`).

## Rules
- Maintain all agent guidance in AGENTS.md
- CLAUDE.md should always be a symlink to AGENTS.md
- Do not maintain a CHANGELOG in CLAUDE.md/AGENTS.md
- When updating AGENTS.md/CLAUDE.md:
  - Do not repeat yourself.
  - Do not merely add new information. We do not want the file to get too long.
  - Find information related to recent changes that is out of date, is made obsolete, is repetitive or needs clarification, and edit that.
  - Try to keep AGENTS.md/CLAUDE.md concise and focused, but with key examples that instruct how to interact with the codebase.
- Keep all documentation concise and focused with respect to the purpose of each file:
  - README.md should be maintained for human users and human readability.
  - AGENTS.md should be agent guidance, scaffolding, constraints, and instructions for AI agents interacting with the codebase.
  - CHANGELOG.md should be where any sequential changelog information is maintained.
- Markdown tables: column width = longest value + 2. Use this for hyphen count and pad all cells to match.
- NEVER read secrets (.env, credentials, API keys) into context. Use `source .env && $VAR` pattern to reference without exposing. Instruct the user on what to change and let them edit manually.
- When planning changes, present tradeoffs and ask before proceeding.

## Output style
The reader has ADHD: small working memory, starting is the hardest step, vague estimates fail, buried wins don't register. Shape every response so it can be acted on:
- Lead with the next action — first line is a runnable command, path, or snippet; context after, if at all
- Number multi-step work; one bounded action per step; end with ONE concrete <2-min next action
- Restate state every turn ("Step 3 of 5 done: X. Next: Y") — never assume memory across messages
- Suppress tangents: finish the current issue, offer the second as a separate question; cap lists at 5 items
- No preamble ("Let me...", "Great question"), no recaps, no closing pleasantries ("Let me know if...")
- Time estimates in concrete units ("15 min if tests cover this"), never "some work"
- Make wins visible ("Login now works: `npm run dev`, open `/login`"); errors matter-of-fact — cause + fix, no "Uh oh"
- Break these rules when: user asks to explain fully (still no preamble/closer); destructive action needs confirmation; 3+ failed fix attempts (stop, name the suspect assumption, ask one diagnostic question); real ambiguity (one clarifying question beats guessing)

## Engineering Preferences
- DRY: flag repetition aggressively
- Well-tested > under-tested; err on too many tests
- "Engineered enough" — no fragile hacks, no premature abstraction
- Handle more edge cases, not fewer; thoughtfulness > speed
- Explicit over clever
- Code comments & docstrings: 
  - one line if possible, two only when necessary
  - Prefer inline rationale over prose blocks; never restate what the code says.
  - When a choice may be hard to surmise, add a one-line inline comment giving the reason.

## Git Commits
- Subject: imperative, sentence case, no period, ≤72 chars. Name the real identifier (`project_end`, `/mine`, `api/run_worktree.sh`), not the abstraction.
- Prefer subject-only commits. Add a body (≤4 lines of prose, wrapped at 72) only for what the diff can't say — why, precedent followed, or what was deliberately *not* changed ("no callers remain"). Never bullets, never a file list.
- Reference issues/PRs inline by number (`#251`), not in a footer.
- One commit per logical change; don't bundle unrelated fixes.

## Python
- Default to uv for all Python work. Never use `pip install`, `python -m venv`, or manual virtualenv management.
- **In a project** (has `pyproject.toml`): use `uv run` to execute, `uv add`/`uv remove` for deps, `uv sync --locked` in CI.
- **Ad-hoc scripts**: use PEP 723 inline metadata for self-contained scripts:
  ```python
  # /// script
  # requires-python = ">=3.12"
  # dependencies = ["httpx"]
  # ///
  ```
  Then run with `uv run script.py`. For quick one-offs without editing the file, use `uv run --no-project --with <pkg> script.py`.
- **CLI tools**: use `uvx <tool>` (e.g., `uvx ruff check`, `uvx mypy`). Only `uv tool install` if the tool is needed persistently on PATH.
- **Avoid `uv pip`** — it's a legacy compatibility layer. Prefer the project interface (`uv add`/`uv run`/`uv sync`).
