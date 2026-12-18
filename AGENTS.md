# AGENTS.md

Working notes for anyone, person or tool, changing this repository: the invariants and the incidents behind them. ARCHITECTURE.md explains the design; this file says what not to break and why.

## Project overview

O3DE Release Notes Generator: a standalone Python tool that generates Open 3D Engine release notes from merged pull requests. Zero external dependencies (Python 3.10+ stdlib only).

## Build & run

```bash
# No build step (single-file Python script)
python release_notes.py --version

# Run tests
python -m pytest tests/ -v

# Regenerate SBOM
python generate_sbom.py
```

## Key commands

```bash
# Generate release notes (most common usage).
# --exclude-json is NOT optional for a major release: without it the window
# reaches back past the previous release and re-publishes its content.
python release_notes.py generate \
  --from-ref <start-tag> --to-ref <end-branch> \
  --default-repo-path /path/to/o3de \
  --exclude-json reports/<previous>_release_data.json \
  --output-json reports/<version>_release_data.json \
  --output-md reports/<version>_release_notes.md \
  --release-version <version>

# Fetch only (JSON output for programmatic use)
python release_notes.py fetch \
  --from-ref <start-tag> --to-ref <end-branch> \
  --default-repo-path /path/to/o3de \
  --exclude-json reports/<previous>_release_data.json \
  --output-json reports/<version>_release_data.json

# Render only (from existing JSON)
python release_notes.py render \
  --input-json reports/<version>_release_data.json \
  --output-md reports/<version>_release_notes.md \
  --release-version <version>
```

## Code conventions

- Zero external dependencies (stdlib only); do not add pip packages
- All subprocess calls use list arguments, never `shell=True`
- All subprocess calls pass `encoding='utf-8', errors='replace'`
- All user inputs validated with regex before use in subprocess or file I/O
- GraphQL queries use server-side variables (`$owner`, `$name`); never string-interpolate owner/repo into the query body
- Atomic file writes via `tempfile.mkstemp()` + `os.replace()`
- Logging via `logging.getLogger('o3de.release_notes')`; never log secrets; subprocess stderr passes through `_safe_stderr()` (scrubs classic and `github_pat_` token shapes, then truncates)
- Return codes: 0 = success, 1 = failure
- PR titles and descriptions sanitized for markdown AND HTML before rendering; escape exactly once (`_strip_title_decorations` then `_escape_markdown`), never re-escape an already-escaped string; PR bodies capped at 64KB before extraction
- Subprocess call sites must convert `subprocess.SubprocessError` and `OSError` into handled errors; never let `TimeoutExpired` escape and discard a run's work
- Atomic writes go through `write_text_atomic()`, which fsyncs and preserves the destination's mode
- Every filter that removes a PR from the report must be reflected in `summarize_render_coverage()`; silent drops are the failure mode this project cares most about
- Tests use `pytest` with `unittest.mock`; no network calls in tests
- `TestDocumentationAccuracy` tests the docs against the code (flags documented, README JSON example coherent, links resolve, diagrams aligned, examples carry `--exclude-json`). If you add a CLI flag, document it or CI fails
- Summary command parsed via `shlex.split()` (not `.split()`) so quoted args are supported
- Summary command runtime bounded by `--summary-timeout` (default 300s, range 10–3600s)
- LLM output cleaned by `_clean_summary()` (strips preamble and dividers)
- SIG categorization is deterministic; do not introduce ordering that depends on dict or label-return order. `SIG_CANONICAL_ORDER` breaks ties between multiple labels and, as a last resort, between evenly split file votes. It must **not** break a title-keyword tie: alphabetical order is not evidence, and it sent every such tie to `sig/build`

## Architecture

Three-stage pipeline: Extract (git log) → Categorize (SIG labels/heuristics) → Render (markdown). See ARCHITECTURE.md for full details including security model (OWASP/NIST).

SIG categorization heuristics are data-driven dicts at the top of `release_notes.py` (`SIG_TITLE_KEYWORDS`, `SIG_FILE_PATH_PATTERNS`); edit these to adjust categorization. Order is label, then file ownership, then title. Do not put the title back in front of the files: against 265 single-label PRs it agreed with the label 71% of the time to the files' 76%, and one stray keyword outvoted every changed file. `SIG_FILE_PATH_PATTERNS` is a curated copy of **o3de/o3de's** CODEOWNERS; every other repo consults its own `.github/CODEOWNERS` first (`Templates/Multiplayer/` is sig/network in o3de-extras, sig/core by the map). No heuristic passes about 76%, so do not chase accuracy by tuning: guesses go to the `_sig_review.md` sheet for a person to settle, by label on GitHub or `manual_override_sig`.

PR discovery requires BOTH `PR_NUMBER_PATTERN` (squash merges, `(#N)`) and `MERGE_COMMIT_PR_PATTERN` (merge commits, `Merge pull request #N`). Do not add `--no-merges` back to the git log call: O3DE uses both merge strategies and merge-commit PRs have no other reference. A merge commit whose subject names neither is looked up on GitHub (`commits/{sha}/pulls`), because the subject is editable: the Qt6 upgrade (#19567) merged as "Upgrade O3DE from Qt5 to Qt6 by merging the Qt6 Branch into `development`" and was missing from the 26.10.0 draft for four months. GitHub links a branch's constituent commits only to the pull request that merged the branch, so sub-PRs merged into a feature branch that was then squashed are not recoverable this way.

## Things to know

- The o3de repo is always read-only; this tool never writes to it
- `--repo-path` takes `owner/repo=/path` mappings for multi-repo support; `--repo-from-ref` / `--repo-to-ref` do the same for git refs, needed because release lines are not always tagged uniformly (extras lacked a `2605.0` tag for most of the 26.10.0 cycle; it has one as of 2026-05-27, so that particular override is no longer required). All three use `action='extend'` so repeated flags accumulate
- Refs are preflighted with `verify_refs_exist()` before any git log or API work
- Clones are checked for shallowness in the same preflight (`warn_on_shallow_clones()`). A shallow clone answers `git log A..B` from whatever history it holds, with no error: during 26.10.0 a routine `git fetch` cut the branch refs to ~20 commits while the tag kept 26,947, collapsing the window from ~200 PRs to 18. It warns rather than aborts, since a shallow clone can still be deep enough. Do not downgrade this to INFO
- In a maintainer's clone `origin` is often a personal **fork** and `o3de/o3de` is `upstream`, so `--to-ref origin/development` silently reads the fork. Check `git remote -v` before trusting a count
- `--reuse-existing` serves label-categorised PRs from the previous report instead of re-fetching. Never widen `CACHEABLE_CATEGORIZATION_SOURCES` to include heuristic or uncategorised PRs: those are the ones whose SIG label may have landed since the last run, and caching them freezes a wrong answer for the cycle
- `--exclude-json` drops PRs already reported in a prior release. This is NOT optional for a major-release window: a `main`-line tag shares only an ancient merge-base with `development`, so `2605.0..development` spans two cycles (188 of 369 PRs had already shipped in 26.05.0). Ancestry and date cutoffs both fail here; the previous report is the only reliable separator
- `--summary-file PATH` puts a hand-written Markdown narrative at the top of the report and takes precedence over `--generate-summary`. It is how the 26.10.0 notes are produced (`reports/hints/26100_summary_draft.md`); the file is read on every render, so it survives regeneration. Capped at 64 KB, tag-like `<` escaped like model output. Do not paste a narrative into the rendered `.md`: the next run overwrites it
- `--generate-summary` pipes a prompt via stdin to an LLM (default: `ollama run --nowordwrap qwen2.5:14b`; use `claude -p` for cloud, or `qwen2.5:32b` if you have ~24GB VRAM)
- `--summary-hint` injects narrative guidance into the LLM prompt; accepts inline text or `@filepath` to read from a file
- `--summary-timeout` bounds the LLM runtime (default 300s, range 10–3600s)
- `--dry-run` previews which PRs would be fetched (from local `git log`) without calling the GitHub API or writing files
- `--log-file PATH` appends logs to a file in addition to stderr
- The cherry-pick audit now runs for **stabilization windows** too, not only point-release `--from-ref`s: `is_stabilization_ref(--to-ref)` triggers it and it writes `..._cherrypick_audit.md` over the `--from-ref..--to-ref` window. A cherry-pick PR that is *merged* keeps each picked commit's original `(#NNNN)`, so the fix enters the report on its own and filtering the container out is harmless; a *squashed* container carries only its own number, so its bundled fixes are recovered separately (next bullet)
- **Squashed containers are recovered from GitHub, not from git.** For a stabilization `--to-ref`, every cherry-pick PR in the window is asked for its base branch and commit list; bundled PRs missing from the window are fetched and marked `recovered_from_container`. Three guards, none optional: use the PR's **commit list**, never the squash body (o3de/o3de#20102's body is free text and nested squash bodies quote unrelated subjects); recover only from containers whose base is the **release branch** (a sync-back container sits in the same window but bundles an earlier release's content, e.g. #19803 carries #19777 from 26.05.0); add only **merged** PRs. Request `message`, not `messageHeadline`: GitHub truncates long headlines and drops the trailing `(#NNNN)`, which lost half the bundled PRs on the first live run. A title ending in another PR's number is only a *candidate* container: `Fix X (#18886)` on a development PR is an issue reference, and excluding it would delete a real change
- Container detection is evidence-based, not wording-based. A squashed container's body carries the picked commits' subjects, so a cherry-pick-titled commit with other PR numbers in its title or body is a container whatever the title says (`Cherrypick fixes to 26100 (first pass)` matched no container pattern). A merge commit whose PR title matches a cherry-pick pattern is listed as a merge-commit container with the bundled PRs read from the commits it merged in, so the safe outcome is confirmed positively. The container's own number is the *last* `(#NNNN)` in the title
- The audit has four states, not three. A bundled PR found in an `--exclude-json` source is `○ already reported`, NOT `✗ missing`. Without that distinction the first live run produced 18 crosses and "action required" when 13 had simply shipped in 26.05.0; a checklist that cries wolf is one nobody reads
- `need-sync/to-stabilization` is the forward-looking queue: PRs destined for this release but not yet in it. The dangerous state is **merged but not yet cherry-picked**, in `development`, flagged as release content, absent from the notes. Compare windows by PR **number**, not commit SHA (a cherry-pick has a different SHA, so a SHA diff reports already-picked fixes as pending), and compare against `upstream/development`, not the fork
- PRs merged **directly into stabilization** carry `need-sync/to-development` and never pass through `development`, so a report generated with `--to-ref origin/development` cannot see them (#19777 shipped in 26.05.0 this way and appears in no report). **Never use this label as an exclusion signal**, it marks real product changes; see the `sync/to-stabilization` disaster below
- `--no-pointrelease-audit` suppresses the audit sidecar that's normally written when `--from-ref` looks like a point-release tag (`MAJOR.PATCH` with a non-zero patch, e.g. `2605.2`); the sidecar cross-checks each cherry-pick container PR's bundled fixes against the rendered report
- `--include-release-machinery` re-includes PRs flagged `release_machinery: true` (version bumps, SBOM auto-updates, cherry-pick-to-pointrelease wrappers, `engine.json`/`sbom.cdx.json`/`version.txt`/`.github/FUNDING.yml`-only diffs) in the rendered output. Default is to filter them; turn on for point-release notes where machinery IS the content
- `--include-duplicates` keeps every PR sharing a title within a repo. By default a pair is collapsed only on positive evidence of being one change: same repo, same normalized title, AND the same changed-file set. Do not relax this to title-only; over a 200-PR window generic subjects recur on unrelated work, and deleting a real change is far worse than a duplicated bullet. A PR with no file list is never collapsed
- `classify_reasons()` is the single source of truth for report membership and is **positional** (a list aligned to `pr_list`), not keyed by `(repo, number)`. `render_markdown`, `_build_summary_prompt`, and `summarize_render_coverage` all read it; `classify_for_report()` is the keyed view for the point-release audit only. Never re-implement the filter chain in a consumer, and never key a membership decision by `(repo, number)`: two entries sharing a key would silently inherit one decision
- `.github/FUNDING.yml` is release machinery because repository governance is owned by the **TSC, not a SIG**, and the notes are organised entirely by SIG, so no heading is correct for it. It is matched as the exact file, never as `.github/`: workflows, issue templates and CODEOWNERS under that directory are real SIG work. Classify deliberate exclusions rather than leaving them uncategorized; a PR that recurs in triage every cycle with the same answer trains curators to skim the list they most need to read
- JSON intermediate format supports `manual_override_sig`, `manual_override_description` and `manual_override_exclude` fields; these must be preserved on incremental re-runs. `manual_override_exclude` holds a reason and leaves the PR out of the report as `manual_exclude` (counted, never silent; `--include-manual-excludes` restores them). It is for pull requests that are not changes from the previous release: a fix for breakage that another PR in the same window introduced describes no change to a user of the last release. Verify the breaking PR is in the window before excluding; if the thing being fixed was broken in the previous release too, the fix stays
- **`sig/release` is not a placement outside `o3de/sig-release`.** In the engine repos it marks release-branch logistics: across two cycles it sat on ten PRs, nine of them sync containers, and the tenth (#20009) became a one-entry SIG-Release section. A PR carrying only that label is placed by its files. Do not reinstate it as a section source; a human can still choose it with `manual_override_sig`
- **Labels are not evidence of a sync container.** `sync/to-stabilization` and friends live on ordinary PRs; a substring match on them once deleted 57 real changes from a shipped report. Only title evidence flags a cherry-pick
- Every run logs a reconciliation line (`N in JSON, M rendered`) plus a WARNING breakdown of exclusions; read it
- **Release-note labels** (`release-note` = highlight nomination, `release-note-action-required` = upgrade step needed) are read into `highlight_candidate` and `action_required` on every fetch. The matching overrides are tri-state: `None` defers to the label, `True` and `False` are both curator decisions, so test `is not None`, never truth, or a `false` that rejects a wrong label is silently dropped on the next merge. Read the flags only through `is_highlight_candidate()` / `is_action_required()`. The "Breaking changes and upgrade notes" section takes membership from the same `classify_reasons()` result as the per-SIG list; do not let it resurrect a filtered PR, the label line's WARNING is the signal for that. o3de-extras has neither label; nothing may assume they exist
- Every render also logs a readability line (Flesch-Kincaid grade and reading ease, narrative and full list scored separately). Target from the docs chair: narrative near grade 9, ease 55 to 70. It is INFO only and approximate (stdlib syllable estimate; other tools differ by a few tenths); do not turn it into a WARNING or add a dependency to make it match another tool. Compare drafts with drafts. `render` writes the same figures back to `metadata.readability` in its input JSON, only when changed; that is the only write `render` makes to its input, keep it that way
- **Watch for the merge drop warning**: PRs in the prior JSON that no longer appear in `git log` are dropped *unless* they carry a `manual_override_*` field. Direct edits to `description` / `sig_category` without setting the override are silently lost; `merge_with_existing` logs a `WARNING` count when this happens.
- Schema version is in the `SCHEMA_VERSION` constant. Bump it when changing JSON structure, and accept the previous version for backward compatibility
- SBOM at `sbom.cdx.json` is auto-regenerated by GitHub Actions on push. Its stdlib inventory is derived by `ast`-parsing the sources, so it cannot drift; do not reintroduce a hand-maintained module list. Substantive content is deterministic (no wall-clock, no running-interpreter version), which is what makes `make sbom-check` a real CI gate
- Tests run on Python 3.10 / 3.11 / 3.12 / 3.13 in CI on every push and PR (`.github/workflows/test.yml`); the lint job also runs ruff, mypy strict, and `generate_sbom.py --check`
- GitHub Actions are pinned to commit SHAs; see CONTRIBUTING.md for the update policy
- Dual licensed: Apache-2.0 OR MIT (contributions must be under both; see CONTRIBUTING.md)