# AGENTS.md — callmem Development Norms

You are working on **callmem**, a persistent memory system for coding agents.
Read this file completely before starting any task.

## Quick Commands

When the user says one of these phrases, execute the corresponding action:

| Phrase | Action |
|---|---|
| **catch up** | Run `callmem briefing` (or call `mem_get_briefing` via MCP). Summarize the current project state and ask what to work on. |
| **wrap up** | Run tests, commit, and push. |
| **status** | Call `mem_get_tasks` and report open items. |
| **dfn** (done for now) | Run tests, commit, and push. |
| **dfd** (done for day) | Run tests, commit, and push. Assume the next reader is a fresh agent tomorrow — spell out specific next steps in the commit message body. |
| **do <task>** | Read the relevant task document, implement everything specified. Run tests after each change. Commit after each file. |

## Memory is automatic

callmem captures every Claude Code / OpenCode event and extracts entities (decisions, todos, facts, features, bugfixes, discoveries, failures) into `.callmem/memory.db`. The briefing is generated live by `callmem briefing` (CLI) or `mem_get_briefing` (MCP), both reading the same DB — there is no flat `SESSION_SUMMARY.md` to keep in sync.

**No flat memory files.** Don't write to `.callmem/SESSION.md`, `TODO.md`, or `DECISIONS.md` — those were removed. The DB is the source of truth; the briefing reads from it.

**Still ingest explicitly when:**
- You make a design decision the extractor might miss — `mem_ingest` type `"decision"`
- You want to record a TODO immediately — `mem_ingest` type `"todo"` with `priority`
- Something surprising happens — `mem_ingest` type `"discovery"` or `"failure"`
- You need to recall past work — `mem_search query=...` or `mem_get_entities ids=[...]` (short IDs from the briefing work, e.g. `#F5AVDQ25`)
- **Before re-reading a file you've worked on before** — call `mem_file_context path=<file>` first. If the returned timeline covers what you need, skip the raw read (typical saving: ~95% of tokens).
- **Long sessions (50+ messages)** — every ~30 messages, call `mem_check_context message_count=<n>` (pass `estimated_tokens` too if you can). If it returns `compress_recommended`, summarize the oldest ~30 messages (preserve decisions, TODOs, and failures verbatim) and call `mem_compress_context summary=<text> message_range="messages 1-30"`. Replace the compressed span in your context with the marker it returns, and use `mem_search` to recall specifics later.

Raw events are captured automatically — focus ingest calls on decisions/todos, not transcripts.

## Consult memory before disk

If callmem is registered for this project (an `.mcp.json` referencing `callmem` is present), it is **cheaper to ask memory than to re-read files or re-ask the user**:

1. **At the start of every non-trivial task**, call `mem_get_briefing` once. The briefing surfaces recent decisions, open TODOs, unresolved failures, and recent session hooks. It costs ~2k tokens once and routinely saves you re-reading 5–20 files.
2. **Before reading a file you suspect was touched before**, call `mem_file_context path=<file>`. If the timeline covers what you need, skip the raw read.
3. **Before asking the user a clarifying question**, call `mem_search query=<topic>`. There's a good chance an earlier session already decided it.

This is a real cost discipline. The `callmem usage` command reports per-session "memory used" rate. The goal is to get that rate well above the current ~10% baseline.

## Cite entity IDs when memory informs your work

When a memory entity, briefing item, or `mem_search` result shapes what you do or say, **cite the 8-character short ID in your response** the same way you'd cite a line number. The format is `#XXXXXXXX` — the last 8 characters of the entity's ULID, exactly as the briefing prints them.

Examples:
- *"Per `#R7BAFG3Y`, this was the uv shim issue — the fix is to reinstall the global tool."*
- *"There's an unresolved failure on this (`#FPCHSXRM`), so I'll start by reproducing it before changing anything."*
- *"`#NBPRHE0Y` already tracks the version-string sync TODO — I'll close that one out as part of this commit."*

Why this matters:
- The `callmem usage` analytics counts citation matches against real entity IDs in the DB. **A citation is the only countable proof that memory informed a response** — without citations, memory looks unused even when it's read.
- A reader (you in two weeks, the user, the next agent) can pull up any cited entity in a second to see the full context.
- It keeps you honest: if you cite, you read; if you didn't read it, don't cite it.

Cite freely but only when accurate. Do not invent IDs. Do not cite IDs you have not actually seen in a briefing, search result, or `mem_get_entities` call.

## Git Discipline

### Every meaningful change gets a commit
- Commit after completing a logical unit of work (a function, a test passing, a bug fix)
- Do not accumulate hours of work in uncommitted changes
- Prefer many small commits over one giant commit

### Commit messages
- Use conventional commit format: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`
- Be specific: `feat: implement FTS5 search in retrieval engine` not `feat: add search`
- Be specific: `feat: implement event ingest pipeline` not `feat: add things`
- Never exceed 72 characters in the subject line
- Use the body for detail when needed

### Push frequently
- Push after every commit, or at minimum after every completed task
- Never leave a session with unpushed commits
- If you're about to end a session, push first

### Branching
- Work on `main` for now (single developer, iterative build)
- If a task is large, use a branch: `feat/core-engine`
- Always push branches

## Code Quality Norms

### Never include AI attribution
- No "Generated by", "Created by AI", "Co-authored-by: AI", "Written with assistance from" or similar
- No tool names in comments (no "Claude", "GPT", "GLM", "Copilot", "OpenCode")
- No "As an AI" or "I" in code comments
- Write code as if a human wrote it — because you are the developer

### Comments and docstrings
- Write docstrings for all public functions and classes
- Comments explain **why**, not **what** — the code shows what
- Do not write comments that restate the code: `# increment counter` above `counter += 1`
- Do not write TODO comments that are vague: `# TODO: fix this later` — say what and why

### Type hints
- All function signatures must have type hints (parameters and return)
- Use `from __future__ import annotations` at the top of every module
- Use modern syntax: `str | None` not `Optional[str]`, `list[str]` not `List[str]`

### Error handling
- Catch specific exceptions, never bare `except:`
- Log errors with enough context to debug (include the input that caused the error)
- Fail loudly in development, degrade gracefully in production

### Testing
- Write tests alongside implementation, not as an afterthought
- Run the full test suite before committing: `pytest tests/ -v`
- If a test fails, fix it before moving on — do not commit failing tests
- Test the happy path, at least one edge case, and at least one error case per function

### Imports
- Use absolute imports: `from callmem.core.database import Database`
- Sort imports with `ruff` (isort-compatible)
- No wildcard imports: never `from module import *`

## Code Style

### Follow existing patterns
- Read existing code before writing new code
- Match the style and structure of adjacent modules
- If `database.py` uses context managers, your module should too
- If `models/events.py` uses `to_row()`/`from_row()`, yours should too

### Keep functions short
- If a function exceeds 30 lines, consider splitting it
- If a function does two distinct things, make it two functions
- Prefer composition over inheritance

### SQL
- All queries use parameterized placeholders (`?`), never string formatting
- SQL lives in `repository.py`, not in engine or handler code
- Use the `Database.connect()` context manager for all database access

## Session Workflow

### Starting a task
1. Run `callmem briefing` or call `mem_get_briefing` via MCP
2. Read the relevant task specification (if applicable)
3. Read the files you'll modify to understand current state
4. Plan before coding — understand the interfaces you need to match

### During a task
- Commit after each meaningful step
- `mem_ingest` decisions, TODOs, discoveries, and failures as they arise
- If you're stuck, describe the problem clearly before trying fixes

### Ending a task
1. Run `pytest tests/ -v` — all tests must pass
2. Run `ruff check src/ tests/` — no lint errors
3. Commit and push all changes

## Sensitive Data Protection

All ingested content passes through a two-layer detection pipeline **inline at ingest** (not async):

1. **Pattern matching** — Regex patterns catch API keys, passwords, tokens, credit card numbers, etc. Fast, zero-cost, runs first.
2. **Local LLM classification** — If pattern matching flags nothing, a local Ollama model (same one used for maintenance) does a quick sensitivity check. Since this is your own machine, there is zero privacy concern feeding raw content to it.

When sensitive content is detected:
- The raw value is encrypted (Fernet symmetric encryption) and stored in the vault
- The memory stores a redacted placeholder: `[REDACTED:vault:abc123]`
- The vault key is derived from a user passphrase + salt — never stored in the repo

Rules:
- Never log, print, or include raw sensitive values in error messages
- Never skip detection — all ingest paths must go through `redaction.py`
- Vault key files (`vault.key`, `vault.salt`) are in `.gitignore` — never commit them
- See [docs/sensitive-data.md](docs/sensitive-data.md) for implementation details

## Architecture Rules

- The core engine (`src/callmem/core/`) is adapter-agnostic — no MCP or HTTP imports
- The MCP server (`src/callmem/mcp/`) calls the engine, never the database directly
- The UI (`src/callmem/ui/`) calls the engine, never the database directly
- Data models (`src/callmem/models/`) are pure Pydantic — no business logic
- Background workers use the job queue — never process inline during a request
- The interactive LLM and the memory-maintenance LLM are always separate concerns

## Project Layout Reference

```
src/callmem/
├── core/           # Engine, DB, retrieval, workers — the brain
│   ├── database.py
│   ├── engine.py
│   ├── repository.py
│   ├── retrieval.py
│   ├── briefing.py
│   ├── redaction.py    # Two-layer sensitive data detection
│   ├── crypto.py       # Fernet vault encryption
│   ├── ollama.py
│   ├── extraction.py
│   ├── summarization.py
│   ├── compaction.py
│   ├── workers.py
│   ├── queue.py
│   ├── prompts.py
│   └── migrations/
├── mcp/            # MCP server — the external interface
├── ui/             # Web UI — the inspection layer
├── adapters/       # Agent-specific adapters
└── models/         # Data models — the shared contracts
```

## Task Execution

Each task specifies:
- Files to create/modify
- Constraints
- Acceptance criteria
- Suggested tests

Do not skip ahead. Complete all acceptance criteria before moving on.

<!-- dependency-security:start -->
## Dependency Security (Dependabot)

GitHub Dependabot tracks known vulnerabilities in this repo's dependencies. Check it at the start of every session and before any release.

### Check at session start

```bash
# Open alerts: number, severity, ecosystem, package, manifest, fixed version, scope
gh api --paginate "repos/{owner}/{repo}/dependabot/alerts?state=open&per_page=100" \
  --jq '.[] | [.number, .security_advisory.severity, .dependency.package.ecosystem, .dependency.package.name, .dependency.manifest_path, (.security_vulnerability.first_patched_version.identifier // "no fix"), .dependency.scope] | @tsv'

# Open Dependabot pull requests
gh pr list --author app/dependabot
```

Report the open count by severity to the user in one line (e.g. "Dependabot: 2 critical, 5 high, 11 other"). If the API says alerts are disabled, say so and continue.

### What to do

1. **Critical or high, runtime scope:** propose fixing these before feature work. Fix them in their own commit(s), separate from feature changes: `fix(deps): bump <pkg> to <version> (Dependabot #<n>, <CVE/GHSA>)`.
2. **Development scope (build tools, test libs, dev servers):** lower priority. Batch them into one `chore(deps):` commit when convenient. Exception: a dev server that is started with `--host` or reachable over the network counts as runtime.
3. **Medium/low:** batch with routine maintenance. Don't interrupt the user's task for these.
4. **If a Dependabot PR already exists:** check it out, run the build and tests, and report the result. Don't merge it without the user's OK. If it's broken, fix forward on that branch or make the bump yourself on a feature branch.

### How to bump

- **Python (uv):** `uv lock --upgrade-package <pkg>` then `uv sync`. If a constraint in `pyproject.toml` blocks the fixed version, widen it to the smallest range that allows it. For a transitive dependency, upgrade the parent package that pulls it in; check with `uv tree --invert --package <pkg>`.
- **npm:** `npm install <pkg>@<fixed-version>` for direct deps. For transitive ones, try `npm update <parent>` first, then an `overrides` entry in `package.json` as a last resort. `npm audit fix` is fine; never use `npm audit fix --force` without asking.
- **Cargo:** `cargo update -p <crate> --precise <version>`.
- **GitHub Actions:** bump the action's version tag in `.github/workflows/*.yml`.

After every bump: run the build and the test suite, and check the lockfile changed as expected. Push to the default branch only through the user's normal flow. Dependabot rescans and closes the alert automatically when the fixed version reaches the default branch.

### Rules

- Never cross a major version silently. If the fix needs a major bump, say so, summarise the breaking changes, and ask first.
- Never dismiss alerts, edit `dependabot.yml` to hide them, or turn Dependabot off. If an alert doesn't apply (e.g. code path unused), write that down in `.memory/DECISIONS.md` and tell the user; the user decides whether to dismiss it.
- If there's no fixed version yet, record the alert in `.memory/TODO.md` with the advisory link, and note any mitigation (e.g. keep a dev server on localhost).
- Never paste tokens, keys or `.env` contents into commits, PRs or alerts output.
- At session end, add a line to `.memory/SESSION.md`: alerts fixed, alerts remaining, anything blocked.
<!-- dependency-security:end -->
