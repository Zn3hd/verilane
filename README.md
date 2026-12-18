# Verilane

> Every AI change takes the Verilane.

**Status:** early development, working name. The command exists but does nothing useful yet. Milestone 0.1 is planned in [PLAN.md](PLAN.md).

Verilane verifies code written by AI coding agents. Instead of asking a person to read every line of a large AI-generated diff, Verilane runs each change through a series of checks and records the evidence, so you can see what was verified before you merge.

## Why

AI agents now write code faster than people can check it:

- Bigger diffs get reviewed less carefully.
- AI models tend to miss the same kinds of bugs they introduce, so self-review is weak.
- Agents can be tricked by instructions hidden in files, and they run with your permissions.
- Developers who only delegate to AI understand less of their own code.

The bottleneck has moved from writing code to verifying it. Verilane aims to make verification automatic, evidence-based and quick.

## How it works

| Stage | Purpose |
|---|---|
| `triage` | Label a task low or high risk and pick which stages apply |
| `intent` | Agree on tests and properties before any code is written |
| `arena` | Run the agent in an isolated sandbox |
| `narrows` | Reject changes larger than the diff budget |
| `trials` | Automatic gates: tests, property tests, static analysis, mutation testing |
| `judge` | Review by a model from a different provider than the writer |
| `recall` | Short comprehension check for the developer before merging |
| `seal` | Record the evidence of what was checked |

Experimental ideas for later: `duel` (two implementations compared by differential testing), `bait` (honeytokens to test the sandbox), `toll` (token cost per module as a code-health signal), `chronicle` (decision log for each agent run).

Milestone 0.1 covers `narrows`, `trials`, `judge`, `arena` and `seal`.

## Quick start (from source)

Requires Python 3.11 or newer.

```bash
git clone https://github.com/Zn3hd/verilane.git
cd verilane
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
verilane
```

## Project docs

- [PLAN.md](PLAN.md): current milestone and task list
- [CHANGELOG.md](CHANGELOG.md): what has changed in each version
- [CLAUDE.md](CLAUDE.md): rules for AI coding agents working in this repo

## Contributing

The project is not open for outside contributions yet. Issues with ideas or feedback are welcome.

## License

Not chosen yet.
