# CLAUDE.md

Guidance for Claude (and other coding agents) working in this repository.

## What this project is

Verilane (working name) verifies code written by AI coding agents. Every change passes through a pipeline of checks, and the evidence of what was checked is attached to the change, so a person can trust it without reading every line.

Read before working: `README.md` (what and why), `PLAN.md` (current milestone and tasks), `CHANGELOG.md` (what has shipped).

## Pipeline vocabulary

Use these stage names consistently in code, docs and commit messages:

| Stage | Module | Purpose |
|---|---|---|
| triage | `triage.py` | Label a task low or high risk |
| intent | `intent.py` | Tests and properties agreed before coding |
| arena | `arena.py` | Run the agent in an isolated sandbox |
| narrows | `narrows.py` | Diff budget: reject changes over the line limit |
| trials | `trials.py` | Automatic gates: tests, static analysis, mutation testing |
| judge | `judge.py` | Review by a model from a different provider than the writer |
| recall | `recall.py` | Comprehension check for the developer |
| seal | `seal.py` | Evidence record attached to a change |

Experimental, not in scope yet: duel, bait, toll, chronicle.

## Commands

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
pytest                    # run tests
ruff check .              # lint
ruff format .             # format
verilane --version        # smoke test the CLI
```

## Layout

```
src/verilane/     package code, one module per pipeline stage
tests/            pytest tests, one test file per module (test_<module>.py)
PLAN.md           current milestone plan with task checkboxes
CHANGELOG.md      Keep a Changelog format
```

## Rules

- **Python 3.11+**, standard library first. Add a runtime dependency only when the plan calls for it.
- **Test-driven.** Write the failing test before the code. Every module has a test file.
- **Practice what we build.** Keep each change under 200 changed lines, the same diff budget Verilane enforces. Split larger work into smaller commits.
- **External tools fail softly.** If `pytest`, `ruff`, `mutmut`, `docker` or a reviewer command is missing, the gate reports a failed result with a clear message. It never crashes the CLI.
- **Never commit secrets.** No API keys, tokens or `.env` files. Reviewer credentials come from environment variables only.
- **Update `CHANGELOG.md`** under `## [Unreleased]` in the same commit as any user-visible change.
- **Tick `PLAN.md` checkboxes** as tasks finish.
- **Commit messages:** short imperative summary, prefixed with the stage when relevant, e.g. `narrows: count renamed files once`.
- **License:** none chosen yet. Do not add one without the owner's decision.

## Skills to use

Invoke these skills at the matching moment:

| When | Skill |
|---|---|
| Before designing a new feature or stage | `superpowers:brainstorming` |
| Turning a design into tasks | `superpowers:writing-plans` |
| Executing `PLAN.md` | `superpowers:executing-plans` or `superpowers:subagent-driven-development` |
| Writing any code | `superpowers:test-driven-development` |
| A test fails or behavior is unexpected | `superpowers:systematic-debugging` |
| Before saying work is done | `superpowers:verification-before-completion` |
| After finishing a task or feature | `superpowers:requesting-code-review` |
| Handling review feedback | `superpowers:receiving-code-review` |
| Recording a design decision | `engineering:architecture` (write an ADR in `docs/adr/`) |
| Planning tests for a stage | `engineering:testing-strategy` |
| Writing or updating docs | `engineering:documentation` |
| Wrapping up a branch | `superpowers:finishing-a-development-branch` |
