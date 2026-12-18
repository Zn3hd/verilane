# Verilane 0.1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A `verilane check` command that takes the diff of a repository against a base branch, runs it through narrows, trials and judge, and writes a seal file recording every result.

**Architecture:** Each stage is a module that returns `GateResult` objects. The CLI collects a git diff, runs the stages in order, and writes the results to `.verilane/seal.json`. External tools (pytest, ruff, docker, reviewer) are called as subprocesses configured in `verilane.toml`, so Verilane works with any test runner or model provider.

**Tech Stack:** Python 3.11+ standard library (`argparse`, `subprocess`, `tomllib`, `dataclasses`, `json`, `hashlib`). Dev: pytest, hypothesis, ruff.

**Spec:** `README.md` (Planned pipeline) and the "Scope" section below.

## Scope

In 0.1: narrows, trials, judge, arena (command builder only), seal, CLI.
Not in 0.1: triage, intent, recall, duel, bait, toll, chronicle, calling model APIs directly, mutation testing gate (added in 0.2).

## Global Constraints

- Python `>=3.11`; no runtime dependencies outside the standard library.
- Config file name: `verilane.toml` at the target repo root. Missing file means defaults.
- Default diff budget: `max_lines = 200` (added + removed lines).
- Seal path: `.verilane/seal.json` inside the target repo.
- Every gate returns `GateResult`; no gate raises for a missing tool or a failing command.
- Exit code of `verilane check`: `0` if every gate passed, `1` if any failed, `2` for usage or config errors.
- Reviewer credentials only from environment variables; never written to the seal.

## Review Focus

- Empty diff (nothing changed): narrows passes with 0 lines, judge is skipped with `passed=True` and detail `"no changes"`.
- Diff containing binary files: lines marked `Binary files ... differ` count as 0 lines and do not crash parsing.
- Configured command not installed (e.g. `ruff` missing): gate fails with detail containing `"not found"`.
- Reviewer prints text that is not valid JSON: judge fails with detail containing `"invalid reviewer output"`.
- Command that hangs: trials and judge kill it after `timeout_s` (default 600) and fail with detail containing `"timed out"`.

## File Structure

| File | Responsibility |
|---|---|
| `src/verilane/gates.py` | `GateResult` dataclass and `run_command()` helper |
| `src/verilane/config.py` | Load `verilane.toml` with defaults |
| `src/verilane/gitdiff.py` | Get the diff text from git |
| `src/verilane/narrows.py` | Count changed lines, enforce diff budget |
| `src/verilane/trials.py` | Run configured check commands |
| `src/verilane/judge.py` | Independence check and external reviewer call |
| `src/verilane/arena.py` | Build the sandboxed `docker run` command |
| `src/verilane/seal.py` | Write the evidence file |
| `src/verilane/cli.py` | `verilane check`, `verilane arena`, `--version` |

---

### Task 1: GateResult and command runner

**Files:**
- Create: `src/verilane/gates.py`
- Test: `tests/test_gates.py`

**Interfaces:**
- Produces: `@dataclass GateResult(name: str, passed: bool, detail: str, duration_s: float = 0.0)`; `run_command(name: str, cmd: list[str], cwd: Path, stdin: str | None = None, timeout_s: int = 600) -> tuple[GateResult, str]` returning the result and captured stdout.

- [ ] **Step 1: Write failing tests**
  - `test_run_command_success`: `run_command("echo", ["python", "-c", "print('hi')"], tmp_path)` → `passed is True`, stdout `"hi\n"`.
  - `test_run_command_failure`: command exiting 3 → `passed is False`, `"exit code 3"` in detail.
  - `test_run_command_missing_tool`: `["no-such-tool-xyz"]` → `passed is False`, `"not found"` in detail.
  - `test_run_command_timeout`: `["python", "-c", "import time; time.sleep(5)"]`, `timeout_s=1` → `passed is False`, `"timed out"` in detail.
- [ ] **Step 2:** Run `pytest tests/test_gates.py -v`. Expected: FAIL (module missing).
- [ ] **Step 3:** Implement with `subprocess.run(..., capture_output=True, text=True, timeout=...)`, catching `FileNotFoundError` and `subprocess.TimeoutExpired`. Detail on failure includes the last 20 lines of stderr.
- [ ] **Step 4:** Run `pytest tests/test_gates.py -v`. Expected: PASS.
- [ ] **Step 5:** Commit `gates: add GateResult and command runner`.

### Task 2: Config loading

**Files:**
- Create: `src/verilane/config.py`
- Test: `tests/test_config.py`

**Interfaces:**
- Produces: `@dataclass Config(max_lines: int = 200, trials: dict[str, list[str]] = {"tests": ["pytest", "-q"], "lint": ["ruff", "check", "."]}, writer_provider: str = "", reviewer_provider: str = "", reviewer_command: list[str] = [], timeout_s: int = 600, arena_image: str = "python:3.11-slim")` (use `field(default_factory=...)` for mutables); `load_config(repo: Path) -> Config`; `class ConfigError(Exception)`.

Expected `verilane.toml`:
```toml
[narrows]
max_lines = 200

[trials]
tests = ["pytest", "-q"]
lint = ["ruff", "check", "."]

[judge]
writer_provider = "anthropic"
reviewer_provider = "openai"
reviewer_command = ["python", "scripts/review.py"]

[arena]
image = "python:3.11-slim"
```

- [ ] **Step 1: Write failing tests**
  - `test_defaults_when_no_file`: empty `tmp_path` → `Config()` equal to defaults.
  - `test_reads_values`: write the TOML above → `max_lines == 200`, `reviewer_provider == "openai"`, `trials["lint"] == ["ruff", "check", "."]`.
  - `test_invalid_toml_raises`: file containing `max_lines = ` → raises `ConfigError`.
  - `test_negative_max_lines_raises`: `max_lines = -1` → raises `ConfigError`.
- [ ] **Step 2:** Run `pytest tests/test_config.py -v`. Expected: FAIL.
- [ ] **Step 3:** Implement with `tomllib`; wrap `tomllib.TOMLDecodeError` in `ConfigError`.
- [ ] **Step 4:** Run tests. Expected: PASS.
- [ ] **Step 5:** Commit `config: load verilane.toml with defaults`.

### Task 3: Git diff and narrows

**Files:**
- Create: `src/verilane/gitdiff.py`, `src/verilane/narrows.py`
- Test: `tests/test_narrows.py`, `tests/test_gitdiff.py`

**Interfaces:**
- Consumes: `GateResult`.
- Produces: `get_diff(repo: Path, base: str) -> str` (raises `ConfigError` if git fails); `count_changed_lines(diff: str) -> int`; `check_narrows(diff: str, max_lines: int) -> GateResult` with `name="narrows"`.

- [ ] **Step 1: Write failing tests**
  - `test_count_ignores_headers`: a diff with `+++`/`---` headers, 3 `+` lines and 2 `-` lines → `5`.
  - `test_count_empty_diff`: `""` → `0`.
  - `test_count_binary`: diff containing `Binary files a/x.png and b/x.png differ` and no `+`/`-` lines → `0`.
  - `test_narrows_over_budget`: 201 added lines, `max_lines=200` → `passed is False`, `"201 > 200"` in detail.
  - `test_narrows_property` (hypothesis): for any list of N added lines, `count_changed_lines` returns N.
  - `test_get_diff` (in `test_gitdiff.py`): init a git repo in `tmp_path`, commit a file, modify it → diff against `HEAD` contains the change.
- [ ] **Step 2:** Run `pytest tests/test_narrows.py tests/test_gitdiff.py -v`. Expected: FAIL.
- [ ] **Step 3:** Implement. `get_diff` runs `git diff <base>` via `run_command`.
- [ ] **Step 4:** Run tests. Expected: PASS.
- [ ] **Step 5:** Commit `narrows: enforce diff budget`.

### Task 4: Trials

**Files:**
- Create: `src/verilane/trials.py`
- Test: `tests/test_trials.py`

**Interfaces:**
- Consumes: `run_command`, `Config`.
- Produces: `run_trials(config: Config, repo: Path) -> list[GateResult]`, one result per entry in `config.trials`, named `trials:<key>`, in config order.

- [ ] **Step 1: Write failing tests**
  - `test_all_pass`: trials `{"a": ["python", "-c", "pass"]}` → one result, `name == "trials:a"`, passed.
  - `test_one_fails_others_still_run`: `{"bad": [..exit 1..], "good": [..exit 0..]}` → two results, first failed, second passed.
  - `test_missing_tool`: `{"lint": ["no-such-tool-xyz"]}` → failed, `"not found"` in detail.
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement as a loop over `config.trials`.
- [ ] **Step 4:** Run. Expected: PASS.
- [ ] **Step 5:** Commit `trials: run configured gates`.

### Task 5: Judge

**Files:**
- Create: `src/verilane/judge.py`
- Test: `tests/test_judge.py`

**Interfaces:**
- Consumes: `run_command`, `Config`.
- Produces: `check_independence(writer: str, reviewer: str) -> GateResult` (`name="judge:independence"`); `run_judge(config: Config, repo: Path, diff: str) -> list[GateResult]`.

Reviewer contract: the diff is sent on stdin; the reviewer prints JSON `{"findings": [{"severity": "high"|"medium"|"low", "file": str, "message": str}]}`. The judge gate fails if any finding has severity `"high"`.

- [ ] **Step 1: Write failing tests**
  - `test_same_provider_fails`: `("openai", "openai")` → failed, `"same provider"` in detail.
  - `test_empty_provider_fails`: `("", "openai")` → failed, `"not configured"` in detail.
  - `test_different_providers_pass`: `("anthropic", "openai")` → passed. Comparison is case-insensitive.
  - `test_reviewer_high_finding_fails`: reviewer command is a Python one-liner printing one `"high"` finding → `judge:review` failed, message included in detail.
  - `test_reviewer_low_only_passes`: only `"low"` findings → passed, findings counted in detail.
  - `test_reviewer_invalid_json`: reviewer prints `hello` → failed, `"invalid reviewer output"` in detail.
  - `test_empty_diff_skips_review`: `diff=""` → `judge:review` passed with detail `"no changes"`.
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement. `run_judge` returns `[independence, review]`; if `reviewer_command` is empty, review fails with `"reviewer_command not configured"`.
- [ ] **Step 4:** Run. Expected: PASS.
- [ ] **Step 5:** Commit `judge: independence check and reviewer gate`.

### Task 6: Arena command builder

**Files:**
- Create: `src/verilane/arena.py`
- Test: `tests/test_arena.py`

**Interfaces:**
- Produces: `build_arena_command(repo: Path, image: str, command: list[str], network: bool = False) -> list[str]`.

- [ ] **Step 1: Write failing tests**
  - `test_mounts_only_repo`: result contains exactly one `-v` flag, mounting `repo.resolve()` at `/workspace`.
  - `test_network_off_by_default`: contains `--network` followed by `none`.
  - `test_network_opt_in`: `network=True` → no `--network none`.
  - `test_drops_privileges`: contains `--cap-drop=ALL` and `--security-opt=no-new-privileges`.
  - `test_no_env_passthrough`: no `-e` or `--env` flags.
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement. Order: `docker run --rm`, security flags, network, mount, `-w /workspace`, image, command.
- [ ] **Step 4:** Run. Expected: PASS.
- [ ] **Step 5:** Commit `arena: build sandboxed docker command`.

### Task 7: Seal

**Files:**
- Create: `src/verilane/seal.py`
- Test: `tests/test_seal.py`

**Interfaces:**
- Consumes: `GateResult`.
- Produces: `write_seal(repo: Path, base: str, diff: str, results: list[GateResult]) -> Path`.

Seal JSON keys: `verilane_version`, `created_at` (UTC ISO 8601), `base`, `diff_sha256`, `changed_lines`, `passed` (all results passed), `results` (list of `GateResult` as dicts).

- [ ] **Step 1: Write failing tests**
  - `test_writes_file`: returns `repo / ".verilane" / "seal.json"`, file exists, JSON has every key above.
  - `test_passed_false_if_any_failed`: one failed result → `"passed": false`.
  - `test_diff_hash_stable`: same diff → same `diff_sha256`.
  - `test_no_env_values_leak`: with `os.environ["FAKE_KEY"] = "sk-secret"` set, the file does not contain `sk-secret`.
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement with `dataclasses.asdict`, `hashlib.sha256`, `json.dumps(indent=2)`.
- [ ] **Step 4:** Run. Expected: PASS.
- [ ] **Step 5:** Commit `seal: write evidence file`.

### Task 8: CLI

**Files:**
- Modify: `src/verilane/cli.py`
- Test: `tests/test_cli.py`
- Modify: `README.md` (Quick start), `CHANGELOG.md`

**Interfaces:**
- Consumes: everything above.
- Produces: `main(argv: list[str] | None = None) -> int`. Commands: `verilane --version`; `verilane check [--base BRANCH] [--repo PATH]` (default base `main`, repo `.`); `verilane arena -- CMD...` prints the docker command (does not run it in 0.1).

- [ ] **Step 1: Write failing tests**
  - `test_version`: `main(["--version"])` prints `verilane 0.1.0`.
  - `test_check_all_pass`: git repo in `tmp_path`, small change, `verilane.toml` with trials `{"ok": ["python", "-c", "pass"]}`, providers `a`/`b`, reviewer printing `{"findings": []}` → returns `0`, seal exists.
  - `test_check_fails_on_budget`: change of 300 lines → returns `1`, seal shows narrows failed.
  - `test_check_bad_config`: invalid TOML → returns `2`, message on stderr.
  - `test_arena_prints_command`: `main(["arena", "--", "pytest"])` prints a line starting with `docker run --rm`.
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement with `argparse` subcommands. `check` prints one line per gate (`✓`/`✗`, name, detail) and the seal path. Bump version to `0.1.0` in `pyproject.toml` and `__init__.py`.
- [ ] **Step 4:** Run `pytest -v` and `ruff check .`. Expected: all pass.
- [ ] **Step 5:** Update README Quick start with a real `verilane check` example; move CHANGELOG `Unreleased` items under `## [0.1.0]`.
- [ ] **Step 6:** Commit `cli: verilane check, arena and version`.

---

## After 0.1

- 0.2: mutation testing gate in trials (mutmut on changed files), reviewer adapters for common providers.
- 0.3: recall (comprehension questions), triage (risk labels).
- Later: duel, bait, toll, chronicle.
