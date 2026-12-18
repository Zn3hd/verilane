# Verilane

> Every AI change takes the Verilane.

**Status:** early concept, working name. Nothing is usable yet.

Verilane is a planned tool for verifying code written by AI coding agents. Instead of asking a person to read every line of a large AI-generated diff, Verilane runs each change through a series of checks and attaches the evidence to it, so you can see what was verified before you merge.

## Why

AI agents now write code faster than people can check it. Bigger diffs get reviewed less carefully, AI models tend to miss the same kinds of bugs they introduce, agents can be tricked by instructions hidden in files, and developers who only delegate to AI understand less of their own code. The bottleneck has moved from writing code to verifying it.

## Planned pipeline

| Stage | Purpose |
|---|---|
| `triage` | Label a task low or high risk and pick which stages apply |
| `intent` | Agree on tests and properties before any code is written |
| `arena` | Run the agent in an isolated sandbox |
| `trials` | Automatic gates: tests, property tests, static analysis, mutation testing |
| `judge` | Review by a model from a different provider than the writer |
| `recall` | Short comprehension check for the developer before merging |
| `seal` | Attach the evidence of what was checked to the change |

Experimental stages: `duel` (two implementations compared by differential testing), `bait` (honeytokens to test the sandbox), `toll` (token cost per module as a code-health signal), `chronicle` (decision log for each agent run).

## First version

The first milestone covers `arena`, `trials` and `judge`.

## License

Not chosen yet.
