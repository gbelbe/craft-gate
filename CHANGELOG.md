# Changelog

Releases are tagged automatically from Conventional Commits (see
[Staying current](README.md#staying-current)); this file is the human summary.
Versions below v0.22.1 are reconstructed from the git history, so a line
describes the change as it shipped, not every commit. `git log vX..vY` has the
rest.

While the major version is 0, a breaking change bumps the minor version.

## Unreleased

- **Changed:** the tidy procedure no longer asks the developer to confirm each tidying. The author of the change
  decides which one is worth doing, does it in its own commit with the reason in the commit body, and a reviewer can
  drop that commit. This is what `AGENTS.md` already told agents to do; `CRAFTSMANSHIP.md`, the `tidy-first` skill and
  craftCov's closing line now say the same.
- **Fixed:** `templates/test-impact.yml` recorded the map on every event but a pull request, so a scheduled or
  manual run could replace a good map. Only the merge queue and a push to the default branch record it.
  `scripts/mutation_run.py` marks its `tomllib` import `# isort: skip`, so a project whose ruff targets
  Python 3.10 and one that targets 3.11+ both accept the file as bootstrapped.
- **Changed:** the test-impact map is keyed on the **tree** (the tested content) instead of the commit, and
  the merge queue records it, so the whole suite runs once per change. A push to the main branch finds the
  map of its own tree (`test-impact-map-<tree>`) and runs nothing more; without one (a push past the queue,
  no queue) it runs the whole suite and records it. Maps of the earlier format (version 1) are refused: a
  pull request runs everything until a new one exists. Breaking for projects that adopted the template.
- **Fixed:** `templates/test-impact.yml` uploaded no map: `.test-impact.json` starts with a dot and
  `actions/upload-artifact` skips such files. The upload sets `include-hidden-files: true`.
- **Added:** `scripts/test_impact.py`, and `templates/test-impact.yml` to wire it. A full run
  records, per test file, the source lines it executed (`record`, from `--cov-context=test`); a pull request
  runs only the test files its diff can affect (`select`), and everything for a change it cannot place or
  when the map is missing or stale. The template runs the whole suite in the merge queue, so a change the
  selection missed cannot land. Opt-in: nothing runs unless the workflow adds the job.
- **Replaced (breaking):** the mutation planner. `scripts/mutation_run.py` empties `mutants/`, generates
  every mutant, keeps those whose mutated line is a line the diff changed and has `mutmut run` test only them;
  `check_mutation_ratchet.py` judges exactly those (it reads `mutants/mutation-selection.json`). Nothing is
  cached between runs, so there is no stale verdict to trust; the cost is mutmut's fixed start-up plus the few
  mutants chosen. `scripts/mutation_plan.py` is deleted, with the `dependency-change` and `unmutated-change`
  settings (an unknown-key error names a repo that still sets one), the mutation cache step of the CI template
  and the scheduled full campaign it needed. The local runner and the CI template call `mutation_run.py`.
  A pull request that edits only tests, or touches no line that a mutation changes, starts no mutmut.
- **Removed (breaking):** the mutation baseline, and with it the improvement rule and the regression
  floor. A touched function must score at least `[mutation] threshold` (80 by default), whether it is
  new or old, and nothing is compared with an earlier score or stored: `.mutation-baseline.json` is no
  longer written, and `check_mutation_ratchet.py` drops `--improvement`, `--baseline`,
  `--regression-floor` and `--regression-tolerance`. A function re-tested only because its tests changed is
  not judged. The keys `improvement` and `regression-floor` are gone from `craft-gate.toml` and
  `pyproject.toml`: a repo that still sets one gets the "unknown key" error naming it, so delete the line
  (and the `.mutation-baseline.json` file, and any step that commits it). A chosen mutant with no verdict
  refuses its function.
- **Changed:** the complexity ratchet follows a file git sees as moved (`git diff -M`). Its functions,
  its invariant returns and its repeated literals are compared with what they were at the old path, and
  a move that changes nothing is not a touch, so moving a module into a folder no longer reads as
  writing it from scratch. A copy that keeps the original, and anything added while moving, are still
  new code. Before, a change that only moved files could fail with a violation for every repeated
  literal and every over-threshold function they carried.
- **Fixed:** the mutation selection check treated any `.py` file mentioning `pytest.mark.mutation` as an
  orphaned test, including craft-gate's own `scripts/gate_config.py` once vendored, so every repo with
  craft-gate installed failed it (v0.30.0). It now reads only `test_*.py` and `*_test.py` files.
- **Added:** `scripts/ci_history.py`, which reads a workflow's recent runs from GitHub (`gh`) and
  reports, per job and per step, the median and p90 duration and its share of the job time, plus
  wall clock and job minutes. `scripts/gate_timing.py` times a gate's own stages (the mutation planner
  now times its plan, cache preparation and each `mutmut run` pass), and ranks the slowest tests and
  costliest functions from mutmut's recorded durations. The mutation job in `templates/ci-job.yml`
  writes both into the job's step summary. Re-copy the job and re-run `bootstrap.sh`.
- **Changed:** the mutation gate now checks that mutmut's test selection and the `mutation` marker agree,
  and stops with the reason when they do not: `-m mutation` selected but the marker not registered
  (pyproject, an ini file or a conftest), a file named in `pytest_add_cli_args_test_selection` that does
  not exist, or a test file carrying `@pytest.mark.mutation` that the selection leaves out (it would never
  be run against a mutant). A repo with such an orphan fails until it lists the file, drops the marker, or
  sets `[mutation] enabled = false` with a reason.
- **Fixed:** `mutation_plan.py` still failed Refactor First in a repo that vendors it without craft-gate's
  tests: `Plan.selection_added` was read only by them, so the dead-code scan flagged it. `plan` and
  `apply` now print the new test files, which is also what a reader of the summary was missing.
- **Changed:** a repo no longer needs `craftcov`, `complexity` or `mutation` extras in its own
  `pyproject.toml` to run the gate jobs. The tools are pinned to exact versions in
  `scripts/gate-requirements.txt` (installed by `bootstrap.sh`) and every job passes that file to
  `uv run --with-requirements`, so a ruff or pylint release cannot change a verdict between a PR's
  base and head, and `gate_config.py` runs on any Python. The three test gates install your own test
  dependencies with `uv sync --all-extras`. Re-copy the jobs from `templates/ci-job.yml` and re-run
  `bootstrap.sh`; extras you already have keep working. A test keeps the pins equal to this repo's
  lock file and inside the ranges its `pyproject.toml` declares.
- **Fixed:** the tidy ratchet passed with a warning when its base ref was missing, even in CI, so a
  checkout without history (`fetch-depth: 0`) or a wrong base branch left the gate green forever.
  In CI (`CI` or `GITHUB_ACTIONS` set) it now fails and says why; on a developer machine it still warns.
- **Changed:** `templates/CODEOWNERS.snippet` owns the whole `scripts/` directory and `.claude/`
  (`gate_config.py` holds the defaults and `gitdiff.py` decides what a change touched, and neither was
  listed), plus `craft-gate.toml` and `pyproject.toml`. A test fails if a shipped file has no owner.
- **Fixed:** the local runner's mutation-skip check named `ster/**/*.py`, a directory from another
  project; it now looks at any changed `*.py`.
- **Fixed:** a gate could pass silently on a file with a non-ASCII name. Git quotes such names
  (`"caf\303\251.py"`) unless told not to, so the complexity ratchet skipped them and Refactor First
  crashed. Every git call that lists paths now turns that off.
- **Fixed:** a newline in a `craft-gate.toml` string (for example `source = "x\nstatus=skip"`) added a
  line to the workflow's `$GITHUB_OUTPUT`, switching a gate off with no `reason` and no warning.
  Strings must now be one printable line, and `source` a plain package or directory name.
- **Fixed:** the weekly update workflow (`templates/update-check.yml`) staged six files, so a release
  that changed any gate script left the consumer's scripts behind while `.craft-gate-version` said it
  was current, and the drift was never caught again. It now stages everything bootstrap wrote and
  treats a new untracked file as a change. Re-copy the workflow to get it. The header also notes that
  a PR opened with `GITHUB_TOKEN` gets no CI until someone pushes to it.
- **Added:** a "Thresholds loosened" section in the PR comment (`scripts/config_loosening.py`). It
  compares `craft-gate.toml` (or `[tool.craft-gate]`) at the base of the PR with the head and lists
  each value that makes the gates weaker: a limit raised, a floor lowered, a gate switched off, an
  exemption widened, a pattern added to what is not counted. Tightening and reformatting are silent.
  Advisory; pair it with CODEOWNERS on the config. Every value in the schema has a row in a Gherkin
  table and a ruling on which direction is looser, and a test fails if one does not.
  Re-run `bootstrap.sh` to get the script.
- **Added:** `craft-gate.toml`, one readable file for every number and rule the gates use: the
  complexity limits, Refactor First's per-file rule, the design-review limits, the test gates'
  thresholds, and what a `Tidy-Exempt:` trailer may waive. Copy `templates/craft-gate.toml`; every
  value in it is the default, so adding it changes nothing. `[tool.craft-gate]` in `pyproject.toml`
  still works and the standalone file wins. Unknown keys and out-of-range values are errors.
  Each value has a Gherkin scenario showing it changes a verdict, and a test fails if one does not.
- **Changed:** the agent guidance (`AGENTS.md`, the paste-in snippet, the `tidy-first` skill) now
  covers the config file, the default-on test gates, behaviour coverage and "never loosen a value
  to pass"; a test keeps every gate named in all three.

- **Added:** an independent reviewer for Claude Code users. The `craft-reviewer` subagent
  reviews a branch as a lead developer with no knowledge of how it was written, against the
  catalog's new-code principles; every finding must quote the code and cite a catalog code. The
  `craft-review` skill runs it. Advisory and read-only; `bootstrap.sh` installs both, and the
  local runner now prints the design-review prompts. Also: `tidy-first`'s frontmatter was invalid
  YAML (an unquoted `: ` in its description); it is now a folded block, and a test parses every
  shipped skill and agent.

- **Added:** an advisory "Design review" section in the PR comment
  (`scripts/design_review.py`). For the Python functions a change touched it flags
  flag arguments, more than two parameters, "and" in a name, a query that changes
  state, and long functions, as prompts for the reviewer. Nothing blocks. Also a
  PR checklist template (`templates/PULL_REQUEST_TEMPLATE.md`) for the judgement calls
  with no smell to flag.

## v0.24.1 — 2026-10-14

- **Fixed:** patch coverage and behaviour coverage counted test files' own changed lines, which
  always run, so they padded the percentage (a trial repo passed at 90% with 71% of the production
  lines covered by scenarios). Both now exclude test files by default (`exclude`, settable in
  `[tool.craft-gate.<gate>]`). Re-copy the jobs from `templates/ci-job.yml` and
  `scripts/local-craft-gate.sh` to get it.

## v0.24.0 — 2026-10-13

- **Breaking:** a `Tidy-Exempt:` trailer no longer skips Refactor First and the
  complexity ratchet outright. It waives only what is about legacy debt (a touched
  file's total must go down; a touched over-threshold function must come out lower).
  New code is always checked: Refactor First fails any finding on a line the change
  added or rewrote (a new file must scan clean), and the complexity ratchet fails a new
  function over the threshold, a new invariant return and a new duplicated literal.
  Before, an exempt PR could add all of those and pass.

## v0.23.0 — 2026-10-13

- **Breaking:** the three test gates, patch coverage, the mutation ratchet and a new
  behaviour-coverage gate, are **on unless the repo declares otherwise**. Before,
  they ran only if you pasted the job in, and the mutation job quietly passed
  without `[tool.mutmut]`. Now each job first asks `scripts/gate_config.py`: it
  runs, is skipped because `pyproject.toml`'s `[tool.craft-gate.<gate>]` says
  `enabled = false` with a required `reason` (shown in the PR comment), or fails
  saying what the repo lacks. To upgrade, re-run `bootstrap.sh`, copy the new jobs
  from `templates/ci-job.yml`, and for each gate you don't want yet add the opt-out.
- **Added:** behaviour coverage. It runs only the Gherkin scenarios
  (`tests/features` by default) under coverage and requires the lines a diff
  changed to be covered by them. Thresholds are settings now (`threshold`,
  `improvement`), not edits to the workflow.
- **Added:** the PR comment lists the test gates a repo has switched off, and why.

## v0.22.2 — 2026-10-13

Internal restructuring and tests; nothing a consumer has to change.

- `bootstrap.sh` is driven by one file list and prints a pointer instead of 60
  lines of instructions; the manual steps now live in `INSTALL.md`.
- `scripts/` holds exactly what `bootstrap.sh` installs. This repo's own tooling
  (`render_catalog.py`, `next_version.py`) moved to `tools/`. The gate scripts no
  longer insert their own directory into `sys.path`; Python already does when a
  script is run by path.
- The catalog counts in `CRAFTSMANSHIP.md`, the README badge and `AGENTS.md`
  are generated from `catalog.yaml` by `tools/render_catalog.py`, and checked
  in CI. A test fails when a catalog code is missing from `CRAFTSMANSHIP.md`.
- craftCov's summary is a `Summary` dataclass and a finding a `Finding`
  `TypedDict`; the JSON report is unchanged.
- The test suite runs under pytest, with tests for the complexity, Refactor
  First, PR-comment and bootstrap scripts.
- The documentation is split: `DESIGN.md` is an index of per-gate notes under
  `docs/design/`, with an architecture page and an operating guide.

## v0.22.1 — 2026-10-13

- **Fixed:** a file the tokenizer can't read no longer crashes the craftCov
  scan (the duplicate-code pass caught a nonexistent `tokenize.TokenizeError`).
- **Fixed:** nested class and method names no longer get a doubled dot
  (`Outer..Inner`), so `--class Outer.Inner` now matches. The scan cache
  version was bumped, so cached names are rescanned once.
- **Changed:** `craftcov.py` is now a thin entry point over the
  `scripts/craftcov_core/` package (catalog, discovery, scopes, dupes, adapters,
  scan, cache, summary, models, render, pipeline, cli). The command line, report
  text, JSON and SARIF output are unchanged. `bootstrap.sh` ships the package
  and removes modules a release no longer has.

## v0.22.0 — 2026-10-13

- **Added:** diff-scoped mutation runs. A change re-tests only the mutants it
  can have affected (`scripts/mutation_plan.py`), instead of the whole set.
- **Changed:** the gate scripts share their git and AST helpers
  (`scripts/gitdiff.py`, `scripts/astfuncs.py`); `bootstrap.sh` installs them
  with the scripts that import them.
- **CI:** fails when this repo's installed gate copies drift from their sources.

## v0.21.0 — 2026-10-10

- **Breaking:** the mutation ratchet no longer gives a function with no
  recorded baseline a second chance. A new (or never-measured) function must
  reach the 80% threshold on its first push; the 20% improvement path applies
  only to functions with a recorded baseline.
- **Docs:** "what to expect before you push": the gate behaviours that surprise
  a first-time PR.

## v0.20.0 — 2026-10-05

- **Added:** a workflow that labels PRs carrying `tidy(...)` commits or a
  `Tidy-Exempt:` trailer, and a `CODEOWNERS` template for the gate files.

## v0.19.x — 2026-10-03 to 2026-10-05

- **v0.19.2 fixed:** a duplicate import and function in the mutation ratchet.
- **v0.19.1 fixed:** the mutation baseline fingerprint is preserved.
- **v0.19.0 added:** the mutation improvement ratchet. A function passes at 80%,
  or by improving 20% on its recorded baseline.

## v0.17.0 – v0.18.0 — 2026-09-30 to 2026-10-03

- **v0.18.0:** the mutation ratchet runs against a focused test selection.
- **v0.17.1:** guidance and tests for focused mutation test selection.
- **v0.17.0:** the mutation ratchet becomes a default gate, opted out of by
  leaving its config absent rather than opted into.

## v0.16.0 — 2026-09-29

- **Added:** an optional mutation-testing ratchet on top of mutmut.

## v0.15.x — 2026-09-29

- **v0.15.0 added:** the patch-coverage gate (diff-cover). The lines a change
  adds must be covered, not just structured.
- **v0.15.1 fixed:** an E501 in `check_complexity_ratchet.py`.

## v0.14.0 — 2026-09-29

- **Changed:** the complexity ratchet requires a touched, over-threshold
  function to come out lower than it went in; unchanged no longer passes.

## v0.11.0 – v0.13.0 — 2026-09-29

- **v0.13.0:** the agent guidance file is agent-agnostic (`AGENTS.md`), and
  the reporting jobs are default.
- **v0.12.0:** the gates skip bot-authored PRs (dependabot, renovate, ...).
- **v0.11.0 added:** craftCov reporting, a sticky PR comment and a GitHub
  code-scanning SARIF upload.

## v0.9.0 – v0.10.1 — 2026-09-28 to 2026-09-29

- **v0.10.1 fixed:** the complexity ratchet scans untracked-but-not-ignored
  files too.
- **v0.10.0 added:** the complexity ratchet, ported from kai-ster. It covers
  cyclomatic and cognitive complexity, invariant return and duplicated string
  literals, and is the third default CI gate.
- **v0.9.1 – v0.9.3:** `scripts/` is held to `line-length = 100` and the ruff
  rule set every consumer repo enables.
- **v0.9.0 added:** Refactor First. A touched file's craftCov total must go down
  or stay at zero.

## v0.3.0 – v0.8.1 — 2026-09-28

- **v0.8.1 fixed:** import statements are excluded from duplicate-code scanning.
- **v0.8.0:** craftCov reports what changed since the last run.
- **v0.7.0:** a ground-truth fixture corpus tests each detector.
- **v0.6.0:** duplicate-code detection, validated and recalibrated against PMD
  CPD.
- **v0.5.0:** craftCov gains pylint and vulture backends; `catalog.yaml` gets
  multi-tool detectors.
- **v0.4.0 added:** craftCov, a coverage-style scan of the 8 mechanically
  detectable heuristics.
- **v0.3.0:** `CRAFTSMANSHIP.md`'s tables are generated from `catalog.yaml`;
  contributing guide.

## v0.2.0

- **Added:** a weekly update-check workflow that opens a PR in a consuming repo
  when a new release is out.

## v0.1.0 — initial release

- `CRAFTSMANSHIP.md` / `catalog.yaml`: 15 Tidy First tidyings (Beck), 9
  Fowler smell-and-fix pairs, 6 new-code principles (Martin, Beck-XP), the
  legacy-code characterization-test workflow (Feathers), and Sandi Metz's
  rules as an optional stricter reference.
- `scripts/check_tidy_ratchet.sh`: commit-message ratchet, recognizes
  `tidy(<type>):`, `test(characterize):`, and `Tidy-Exempt:`.
- `scripts/report_tidy_history.sh`: exemption-ratio and cited-sources report.
- `skills/tidy-first/SKILL.md`: thin Claude Code wrapper.
- `templates/`: agent-guidance section, pre-commit hook entry, CI job fragment.
- `bootstrap.sh`: install/update script for consuming repos.
- Self-applied to this repo, with automatic semantic-version releases.
