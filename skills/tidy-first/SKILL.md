---
name: tidy-first
description: >-
  Before writing a feature or fix, check the code you're about to touch against the
  craftsmanship catalog (Beck's Tidy First, Fowler's Refactoring smells, Clean Code, Feathers'
  legacy-code method) and tidy it first as its own commit, separate from the behavioral one.
  Use before starting any change to an existing file, class, or function, before writing new
  code (as a design checklist), and when the tidy-ratchet (pre-push hook / CI) blocks a push
  for missing a tidy(<type>): or test(characterize): commit.
---

# Tidy First

This is a thin wrapper. **The actual content — the full catalog, the
procedure, the commit convention, the legacy-code workflow — lives in
`CRAFTSMANSHIP.md` at the repo root** (no relative link here on purpose:
this file's own depth changes when copied — e.g. `bootstrap.sh` deploys it
to `.claude/skills/tidy-first/SKILL.md` in a consuming repo — so "repo root"
stays correct regardless of where this copy lives). It's written to be read
by a human contributor or any other tool too, not just here.

Read `CRAFTSMANSHIP.md` in full before acting on this skill. What follows is
only the Claude-Code-specific part: how to run its procedure in this tool.

## Running the procedure here

`CRAFTSMANSHIP.md`'s procedure has the author of the change decide which
tidying is worth doing and do it, in its own commit, without stopping to ask.
Follow it: name the smell and its source, make the change alone, and put the
reason in the commit body, so a reviewer who disagrees can drop that commit
without touching the feature.

**Detectable subset**: for what craftCov can detect (`scripts/craftcov.py --list-detectors`),
follow `CRAFTSMANSHIP.md`'s "Refactor First" section — scope craftCov to the
touched file, fix one instance of every heuristic it finds present, bundle
all of it into one `tidy(multi):` commit. No judgment call is needed there:
presence (count > 0) *is* the decision, and CI's `refactor-first` gate checks
the outcome mechanically.

**Same for** cyclomatic/cognitive complexity, invariant return, and
duplicated string literal (CG032-CG035) — `scripts/
check_complexity_ratchet.py` (CI's `complexity` gate) checks these
mechanically too, independent of craftCov; see CRAFTSMANSHIP.md's "The
complexity ratchet."

## Before you push

Read `CRAFTSMANSHIP.md`'s **"What to expect before you push"** first. It lists what the gates do that is easy to
miss: new files must start at 0 detectable smells, a touched file must end lower than it began, framework-called
code needs a vulture `noqa` code, the refactor gate prints nothing on uncommitted changes, and a failing test
hides the patch-coverage step. Run the gates on the *committed* range, then push once.

## Where the mechanical parts live

- `scripts/check_tidy_ratchet.sh` — the pre-push/CI ratchet (commit-message
  pattern check, covers the whole catalog).
- `scripts/check_refactor_first.py` — the pre-push/CI count-based gate for
  just the 8 craftCov-detectable heuristics (see "Refactor First" above).
- `scripts/check_complexity_ratchet.py` — the pre-push/CI diff-aware gate
  for complexity/invariant-return/duplicated-literal (see "The complexity
  ratchet" above) — independent of craftCov.
- `scripts/craftcov.py --file <path> [--class <name>]` — what heuristics
  (and how many) are currently present in one file, to work through.
- `scripts/report_tidy_history.sh` — the periodic exemption-ratio and
  cited-sources report (see `CRAFTSMANSHIP.md`'s "Don't let the exemption
  become the rule").
- `catalog.yaml` — machine-readable mirror of the catalog table, for tooling
  that wants to consume it programmatically rather than parse markdown.

## Numbers and exemptions come from the repo's config

The thresholds the gates use, and what a `Tidy-Exempt:` trailer may waive, are in
`craft-gate.toml` (or `[tool.craft-gate]` in `pyproject.toml`) at the repo root. Read it rather
than assuming the defaults, and never loosen a value to make a gate pass: fix the code.
`CRAFTSMANSHIP.md`'s "Configuration" section has the rules.
