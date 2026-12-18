# O3DE Release Notes Generator

A standalone tool that generates [Open 3D Engine (O3DE)](https://o3de.org) release notes by extracting merged pull requests from GitHub, categorizing them by SIG (Special Interest Group), and rendering markdown in the established release notes format.

Designed to be run incrementally throughout the pre-release cycle so the release team can track progress as PRs land.

It produced the official **O3DE 26.10.0** release notes, published in [o3de/sig-release](https://github.com/o3de/sig-release/blob/main/releases/26.10.0/26.10.0.md); that cycle is the worked example throughout these docs. See [RELEASE_RUNBOOK.md](RELEASE_RUNBOOK.md) for the step-by-step procedure.

## Prerequisites

- Python 3.10+
- [GitHub CLI (`gh`)](https://cli.github.com/) installed and authenticated (`gh auth login`)
- Local clone(s) of O3DE repositories (read-only reference)
- (Optional) An LLM for automated narrative summary generation: [Ollama](https://ollama.com/) (local, open-source) or [Claude CLI](https://claude.ai/claude-code) (cloud)

## Quick Start

```bash
# Generate release notes for 26.10.0 (everything since the 26.05.0 report)
python release_notes.py generate \
  --from-ref 2605.0 \
  --to-ref origin/stabilization/26100 \
  --default-repo-path /path/to/o3de \
  --exclude-json reports/26050_release_data.json \
  --output-json 26100_release_data.json \
  --output-md 26100_release_notes.md \
  --release-version 26.10.0
```

`--exclude-json` is not optional for a major release. A release tag sits on the
`main` line and shares only an ancient merge-base with `development`, so without
it this window reaches back to 2025-07-29 and re-publishes 188 PRs that already
shipped in 26.05.0. The previous report is committed at
`reports/26050_release_data.json`, so the command above works in a fresh clone.
See [Excluding the Previous Release](#excluding-the-previous-release).

**Starting a new cycle.** `--from-ref` is the last tag of the previous line
(`2610.0`, or the latest point release such as `2610.1` if any shipped).
`--to-ref` is `origin/development` until the stabilization branch is cut, then
`origin/stabilization/NNNNN`. `--exclude-json` names the previous cycle's
`reports/<prev>_release_data.json`, and the new outputs take the new
release's prefix so they never overwrite their exclusion source.

Two things about the clone matter as much as the refs. A **shallow** clone
answers `git log A..B` from whatever history it holds and silently truncates the
window (the tool warns during preflight; see
[RELEASE_RUNBOOK.md](RELEASE_RUNBOOK.md) step 1). And in a maintainer's clone
`origin` is often a personal fork, so `origin/development` reads the fork rather
than `o3de/o3de`.

## Project Structure

```
o3de-release-notes-generator/
├── README.md                       # This file
├── ARCHITECTURE.md                 # Architecture, security model, data flow
├── CHANGELOG.md                    # Version history (Keep a Changelog format)
├── CONTRIBUTING.md                 # Dev workflow, dual-license, SHA-pin policy
├── SECURITY.md                     # Vulnerability disclosure
├── AGENTS.md                       # AI agent instructions for this repo
├── RELEASE_RUNBOOK.md              # Step-by-step procedure for a release cycle
├── release_notes.py                # Main script (zero external dependencies)
├── generate_sbom.py                # CycloneDX 1.5 SBOM generator
├── sbom.cdx.json                   # Generated SBOM (auto-updated via CI)
├── pyproject.toml                  # pytest / ruff / mypy config
├── Makefile                        # test / sbom / lint / typecheck targets
├── tests/
│   └── test_release_notes.py       # Unit tests
├── reports/                        # Per-release reports (committed)
│   ├── 26050_release_data.json     # 26.05.0 report; exclusion source for 26.10.0
│   ├── 26050_release_notes.md      # 26.05.0 rendered notes
│   ├── 26050_release_notes_pointrelease_audit.md
│   ├── 26100_release_data.json     # 26.10.0 report; exclusion source for the next cycle
│   ├── 26100_release_notes.md      # 26.10.0 notes as shipped
│   ├── 26100_release_notes_cherrypick_audit.md
│   ├── 26100_release_notes_sig_review.md
│   ├── overrides/                  # Hand-written bullets and exclusions per SIG, applied by apply.py
│   └── hints/                      # Narrative drafts (--summary-file) and LLM hints (--summary-hint)
├── .github/
│   └── workflows/
│       ├── sbom.yml                # Auto-regenerates SBOM on push
│       └── test.yml                # Runs pytest on push & PR
├── LICENSE.txt                     # Dual-license overview
├── LICENSE_APACHE2.TXT             # Apache License 2.0
├── LICENSE_MIT.TXT                 # MIT License
└── .gitignore
```

## CLI Reference

The tool has three subcommands: `fetch`, `render`, and `generate`.

`python release_notes.py --version` prints the tool version and exits. It is
worth quoting in bug reports, since `metadata.tool_version` in the JSON records
which build produced a given report.

### `fetch` - Extract PR data from GitHub into JSON

```bash
python release_notes.py fetch \
  --from-ref <start-tag> \
  --to-ref <end-branch> \
  --default-repo-path <path-to-local-clone> \
  --output-json <output.json> \
  [--repos owner/repo ...] \
  [--repo-path owner/repo=/path ...] \
  [--repo-from-ref owner/repo=REF ...] \
  [--repo-to-ref owner/repo=REF ...] \
  [--reuse-existing] \
  [--exclude-json prior_release.json ...] \
  [--dry-run] \
  [--no-merge-lookup] \
  [--no-container-recovery] \
  [--no-sig-review] \
  [--no-pointrelease-audit] \
  [--log-file PATH] \
  [-v]
```

| Flag | Required | Default | Description |
|------|----------|---------|-------------|
| `--from-ref` | Yes | - | Starting git reference (tag or commit) |
| `--to-ref` | Yes | - | Ending git reference (branch or tag) |
| `--default-repo-path` | No | `.` | Default local clone path for repos without explicit mapping |
| `--repo-path` | No | - | Per-repo clone paths as `owner/repo=/path/to/clone` (repeatable) |
| `--repo-from-ref` | No | - | Per-repo override for `--from-ref` as `owner/repo=REF` (repeatable). Needed when a release tag exists in some repos but not others |
| `--repo-to-ref` | No | - | Per-repo override for `--to-ref` as `owner/repo=REF` (repeatable) |
| `--reuse-existing` | No | off | Reuse PR data already in `--output-json` instead of re-fetching. Only label-categorised PRs are reused; heuristic and uncategorised PRs are always re-fetched so a SIG label applied since the last run is picked up |
| `--exclude-json` | No | - | Prior release report JSON(s). PRs already reported there are dropped from the window and never fetched (repeatable). **Required for a correct major-release window;** see below |
| `--output-json` | Yes | - | Output JSON file path |
| `--repos` | No | `o3de/o3de` | GitHub repos in `owner/repo` format (where PRs live) |
| `--dry-run` | No | off | Print which PRs would be fetched (from git log) without calling the GitHub API or writing files |
| `--no-merge-lookup` | No | off | Do not ask GitHub which pull request a merge commit belongs to when its subject names none. By default each such commit costs one API call and the pull request it merged, if any, joins the report. See [Merge commits that name no pull request](#merge-commits-that-name-no-pull-request) |
| `--no-container-recovery` | No | off | Do not recover PRs bundled in squashed cherry-pick containers. By default, when `--to-ref` names a `stabilization/NNNNN` branch, each cherry-pick PR merged into that branch is asked for its commit list, and any bundled PR missing from the window is fetched and reported under its own number. See [Squashed cherry-picks](#squashed-cherry-picks) |
| `--no-sig-review` | No | off | Skip the [SIG review sheet](#sig-review-sheet), a sidecar listing every entry whose SIG was guessed rather than taken from a single `sig/*` label |
| `--no-pointrelease-audit` | No | off | Skip the point-release audit sidecar even when `--from-ref` looks like a point-release tag (`MAJOR.PATCH` with a non-zero patch) |
| `--log-file` | No | - | Append logs to this file in addition to stderr. The path is validated like any other output path; if it is unwritable the run continues with stderr-only logging rather than aborting |
| `-v`, `--verbose` | No | - | Verbose logging |

### `render` - Generate markdown from JSON

```bash
python release_notes.py render \
  --input-json <input.json> \
  --output-md <output.md> \
  --release-version <version-string> \
  [--include-uncategorized] \
  [--include-release-machinery] \
  [--include-duplicates] \
  [--include-manual-excludes] \
  [--summary-file <path>] \
  [--generate-summary] \
  [--summary-cmd <command>] \
  [--summary-hint <text>] \
  [--summary-timeout <seconds>] \
  [--log-file PATH] \
  [-v]
```

| Flag | Required | Default | Description |
|------|----------|---------|-------------|
| `--input-json` | Yes | - | Path to JSON from `fetch` |
| `--output-md` | Yes | - | Output markdown file path |
| `--release-version` | Yes | - | Release version string (e.g., `26.05.0`) |
| `--include-uncategorized` | No | off | Show PRs that couldn't be categorized |
| `--include-release-machinery` | No | off | Include release-engineering PRs (version bumps, SBOM auto-updates, cherry-pick-to-pointrelease wrappers, etc.) in the rendered output. Off by default for major releases; turn on for point-release notes where machinery IS the content |
| `--include-duplicates` | No | off | Keep every PR sharing a title within a repo. Off by default: when two PRs in the same repo have the same title **and** the same changed-file list, one bullet is rendered and the collapsed PR numbers are logged at WARNING |
| `--include-manual-excludes` | No | off | Render PRs a curator left out by setting `manual_override_exclude` in the JSON. Off by default; the reconciliation line reports `manual_exclude=N`. |
| `--summary-file` | No | - | Markdown file whose text becomes the narrative summary at the top of the report. Takes precedence over `--generate-summary`, so an approved narrative survives every regenerate. Tag-like `<` is escaped as for model output |
| `--generate-summary` | No | off | Generate a narrative summary using an LLM |
| `--summary-cmd` | No | `ollama run --nowordwrap qwen2.5:14b` | Command to generate the summary |
| `--summary-hint` | No | - | Narrative guidance: inline text or `@filepath` to read from a file |
| `--summary-timeout` | No | `300` | Timeout (seconds) for the summary command (range: 10–3600) |
| `--log-file` | No | - | Append logs to this file in addition to stderr. The path is validated like any other output path; if it is unwritable the run continues with stderr-only logging rather than aborting |
| `-v`, `--verbose` | No | - | Verbose logging |

### `generate` - Fetch and render in one step

Combines `fetch` and `render`. Accepts all flags from both subcommands.

## Examples

### Generate notes for a specific release

```bash
python release_notes.py generate \
  --from-ref 2605.0 \
  --to-ref origin/stabilization/26100 \
  --default-repo-path ~/PROJECTS/o3de \
  --exclude-json reports/26050_release_data.json \
  --output-json 26100_release_data.json \
  --output-md 26100_release_notes.md \
  --release-version 26.10.0
```

### Incremental update during pre-release

Re-run the same command. By default every PR in the range is re-fetched from
GitHub on each run; add `--reuse-existing` to serve label-categorised PRs from
the previous report instead (see below). Either way, manual edits in the JSON are
preserved: `manual_override_sig`, `manual_override_description` and
`manual_override_exclude` survive re-runs.

```bash
# Week 1
python release_notes.py generate --from-ref 2605.0 --to-ref origin/stabilization/26100 \
  --default-repo-path ~/PROJECTS/o3de \
  --exclude-json reports/26050_release_data.json \
  --output-json 26100_release_data.json \
  --output-md notes.md --release-version 26.10.0

# Week 2 (same command; re-fetches the full range, re-applies your overrides)
python release_notes.py generate --from-ref 2605.0 --to-ref origin/stabilization/26100 \
  --default-repo-path ~/PROJECTS/o3de \
  --exclude-json reports/26050_release_data.json \
  --output-json 26100_release_data.json \
  --output-md notes.md --release-version 26.10.0
```

A full range costs roughly one GraphQL request per 30 PRs, so a ~420-PR cycle is
about 14 requests. Weekly re-runs are comfortably inside GitHub's rate limits.

`--reuse-existing` cuts that further by serving PRs from the previous report
instead of re-fetching them, but **only PRs categorised by GitHub label**.
A PR that fell to a heuristic, or failed to categorise, is exactly the one whose
`sig/*` label may have been applied since the last run, so those are always
re-fetched; caching them would freeze a wrong SIG for the rest of the cycle. In
the 26.10.0 draft that is 120 of 200 reusable. Derived fields (SIG, description,
flags, machinery) are recomputed for reused PRs, so a heuristic change still
reaches cached entries without a re-fetch.

Two batch failures are handled specifically rather than by splitting the batch
into one request per PR. A PR number GitHub cannot resolve is permanent (usually
an issue reference picked up from a commit subject, e.g. `Fix thing (#18886)
(#19254)`): the batch drops it and retries once. A transient failure, such as a
secondary rate limit, backs off exponentially up to 3 attempts. Only an
unrecognised failure falls back to per-PR requests.

### Multi-repo with separate local clones

```bash
python release_notes.py generate \
  --from-ref 2605.0 --to-ref origin/stabilization/26100 \
  --repos o3de/o3de o3de/o3de-extras \
  --default-repo-path ~/PROJECTS/o3de \
  --repo-path o3de/o3de-extras=$HOME/PROJECTS/o3de-extras \
  --exclude-json reports/26050_release_data.json \
  --output-json release_data.json \
  --output-md notes.md \
  --release-version 26.10.0
```

Each repo runs `git log` against its own local clone. The `--default-repo-path` is used for any repo without an explicit `--repo-path` mapping.

**Not every repo is tagged on every release line.** `o3de/o3de` carries `2605.0`, but `o3de/o3de-extras` does not, so a single global `--from-ref 2605.0` cannot resolve there. Use `--repo-from-ref owner/repo=REF` to give that repo its own starting point (`--repo-to-ref` does the same for the end of the range). A preflight check resolves every `(repo, ref)` pair before any work starts and fails with an actionable message rather than aborting part-way through a run.

### Render with a hand-written narrative

The narrative at the top of the report is best written by a person. Keep it in a Markdown file and name it with `--summary-file`:

```bash
python release_notes.py render \
  --input-json reports/26100_release_data.json \
  --output-md reports/26100_release_notes.md \
  --release-version 26.10.0 \
  --summary-file reports/hints/26100_summary_draft.md
```

The file's text replaces the `<!-- TODO -->` placeholder, and because it is read on every run, editing the file and re-rendering is all it takes to change the narrative; nothing is lost when the data is regenerated. `--summary-file` works on `generate` too and takes precedence over `--generate-summary`. The file is capped at 64 KB and gets the same tag escaping as model output, so a `<` in prose cannot become HTML on the published page.

### Generate with automated narrative summary

```bash
python release_notes.py generate \
  --from-ref 2605.0 --to-ref origin/stabilization/26100 \
  --default-repo-path ~/PROJECTS/o3de \
  --exclude-json reports/26050_release_data.json \
  --output-json 26100_release_data.json \
  --output-md notes.md \
  --release-version 26.10.0 \
  --generate-summary
```

This builds a structured prompt from the categorized PR data and pipes it via stdin to the summary command (default: `ollama run --nowordwrap qwen2.5:14b`). The generated narrative replaces the placeholder intro in the markdown output.

To use a different model or tool:

```bash
# Claude CLI (cloud, highest quality)
--generate-summary --summary-cmd "claude -p"

# Larger local model for machines with more VRAM
--generate-summary --summary-cmd "ollama run --nowordwrap qwen2.5:32b"

# Or any tool that reads a prompt from stdin and writes to stdout
--generate-summary --summary-cmd "my-llm-tool --flag"

# Bump the timeout for slower models / hardware
--generate-summary --summary-timeout 900
```

The command must read the prompt from **stdin** and write its response to **stdout**.

### Steer the narrative with a hint

Use `--summary-hint` to guide the LLM toward specific themes or tone:

```bash
python release_notes.py generate \
  --from-ref 2605.0 --to-ref origin/stabilization/26100 \
  --default-repo-path ~/PROJECTS/o3de \
  --exclude-json reports/26050_release_data.json \
  --output-json 26100_release_data.json \
  --output-md notes.md \
  --release-version 26.10.0 \
  --generate-summary \
  --summary-hint "This is a major platform expansion release. Emphasize Wayland support, Mac ARM64, and Emscripten. Note that PhysX4 deprecation is a breaking change."
```

The hint is injected into the LLM prompt as "additional guidance from the release manager" and shapes the narrative without overriding the structured PR data.

To load the hint from a file, prefix the path with `@`:

```bash
  --summary-hint @release_briefing.txt
```

This is useful for longer guidance or when reusing the same narrative direction across incremental runs.

### Fetch only (for programmatic use)

```bash
python release_notes.py fetch \
  --from-ref 2605.0 --to-ref origin/stabilization/26100 \
  --default-repo-path ~/PROJECTS/o3de \
  --exclude-json reports/26050_release_data.json \
  --output-json 26100_release_data.json
```

### Include uncategorized PRs for triage

```bash
python release_notes.py generate \
  --from-ref 2605.0 --to-ref origin/stabilization/26100 \
  --default-repo-path ~/PROJECTS/o3de \
  --exclude-json reports/26050_release_data.json \
  --output-json 26100_release_data.json \
  --output-md notes.md \
  --release-version 26.10.0 \
  --include-uncategorized
```

### Dry-run (preview which PRs would be fetched)

```bash
python release_notes.py fetch \
  --from-ref 2605.0 --to-ref origin/stabilization/26100 \
  --default-repo-path ~/PROJECTS/o3de \
  --exclude-json reports/26050_release_data.json \
  --output-json /tmp/unused.json \
  --dry-run
```

Reads `git log` locally and prints the PR numbers that would be fetched, with the
exclusion applied so the preview matches what a real run would fetch. No GitHub API calls; no files written. Always do this first: it verifies refs and clone paths, and it is the cheapest way to confirm the PR count looks right before a long run.

### Generating notes when point releases have shipped on the previous line

When point releases have shipped between the previous major and the current cycle (e.g. `2605.0` → `2605.1` → `2605.2`), pass the **latest point-release tag** as `--from-ref`:

```bash
python release_notes.py generate \
  --from-ref 2605.2 \
  --to-ref origin/stabilization/26100 \
  --repos o3de/o3de o3de/o3de-extras \
  --repo-path o3de/o3de=$HOME/PROJECTS/o3de \
  --repo-path o3de/o3de-extras=$HOME/PROJECTS/o3de-extras \
  --exclude-json reports/26050_release_data.json \
  --output-json reports/26100_release_data.json \
  --output-md reports/26100_release_notes.md \
  --release-version 26.10.0
```

Point-release tags are two-component (`MAJOR.PATCH`, e.g. `2605.2`), where the
major token encodes year and month.

The tool auto-detects the point-release pattern and:

1. Emits a one-line `INFO` log noting that the merge-base of `2605.0` and `2605.2` against `--to-ref` is identical (point-release cherry-picks are correctly excluded; their bundled fixes are counted via the development-side merges instead).
2. Writes a **point-release audit sidecar** at `reports/26100_release_notes_pointrelease_audit.md` listing every cherry-pick container PR found on the previous stabilization branch, with each bundled PR shown as ✓ (present in the rendered report) or ✗ (missing; investigate). Containers are recognised by the PR numbers they carry, not only by how their title is worded, and a cherry-pick PR merged with a merge commit is listed with its bundled fixes confirmed. Where the fetch stage read a container's commit list from GitHub, the audit uses that list instead of parsing the squash message. Turns the manual "did we lose any fixes?" check into a one-glance checklist. Suppress with `--no-pointrelease-audit`.
3. Flags release-machinery PRs (version bumps, SBOM auto-updates, cherry-pick wrappers, "merging pointrelease into main" merges, etc.) with `release_machinery: true` in the JSON and excludes them from the rendered output. Opt back in with `--include-release-machinery`; useful for *point-release* notes where the machinery PRs are the headline content.

## Sample Output

The 26.10.0 notes as shipped are checked in at
[`reports/26100_release_notes.md`](reports/26100_release_notes.md), rendered
from the data in `reports/26100_release_data.json` with the narrative in
`reports/hints/26100_summary_draft.md`. The shape is:

```markdown
# 26.10.0 Release Notes

The O3DE 26.10 release moves the Editor onto Qt 6, adds experimental support
for Apple Silicon, and brings a season of work on robotics simulation to the
ROS 2 and SimulationInterfaces gems. ...

Visit the [Get Started](https://docs.o3de.org/docs/welcome-guide/setup/) page to start using O3DE 26.10.

# Highlights

## Editor

- **The Editor runs on Qt 6**. ...

# Known issues

- ...

# Breaking changes and upgrade notes

- (only when a rendered PR carries `release-note-action-required`) ...

# Full list of changes

## SIG-Build
- A workflow builds and tests the simulation Gems on every pull request that touches them, against the engine at the matching branch. [o3de-extras#1089](https://github.com/o3de/o3de-extras/pull/1089)
- ...

## SIG-Content
- ...
```

Without `--summary-file` or `--generate-summary`, the narrative slot holds a
one-line placeholder intro and a `<!-- TODO -->` comment, and each bullet is
the PR body's first paragraph (or the title) unless
`manual_override_description` is set. The 26.05.0 report under
[`reports/`](reports/) shows raw bullets under a model-drafted narrative.

## Excluding the Previous Release

**A release tag is not a usable window boundary on its own.** O3DE's `main` line
is built from periodic "merge stabilization to main" commits, so a tag like
`2605.0` shares only an ancient merge-base with `development`:

```
merge-base(2605.0, origin/development) = 57680ee42  (2025-07-29)
```

That is before the 26.05 cycle began, so `2605.0..origin/development` spans *two*
release cycles. Measured against real clones:

| Window | PRs found | Already in the 26.05.0 notes | Genuinely new |
|---|---|---|---|
| `o3de/o3de` `2605.0..development` | 369 | 188 | 181 |
| `o3de/o3de-extras` `2510.2..development` | 50 | 30 | 20 |

The duplicates are the development-side merges of fixes that reached the
previous release by cherry-pick into its stabilization branch. They are distinct
commits with distinct SHAs, unreachable from the tag, so **neither a different
ref nor a date cutoff can separate them** (the two sets interleave in time: the
new PRs start 2025-09-05 while the already-shipped ones run to 2026-04-12).

Pass the previous release's report as an exclusion source:

```bash
--exclude-json reports/26050_release_data.json
```

PRs already reported there are dropped before any GitHub call, which also cuts
the fetch cost. The sources used, and the per-repo counts excluded, are recorded
in `metadata.excluded_prior_releases`. Pointing `--exclude-json` at this run's
own `--output-json` is refused, since it would empty the report on the next run.

## Reconciliation Output

Every `render` (and the render half of `generate`) prints an explicit account of
what reached the report and what did not:

```
[INFO] o3de.release_notes: Reconciliation: 201 PR(s) in JSON, 190 rendered
[WARNING] o3de.release_notes: Excluded 11 PR(s) from the report: cherry-pick=7,
          release_machinery=1, uncategorized=3. Re-run render with
          --include-uncategorized / --include-release-machinery to inspect them.
```

The counts are mutually exclusive and sum to the total, so nothing can be
dropped silently. **Read this line on every run.** A sudden jump in any excluded
category means a heuristic has started over-matching; that is exactly how 57 real
PRs went missing from the 26.05.0 notes undetected.

A second line counts the release-note labels, so the label-use numbers reported
during the cycle come from the tool rather than a hand search:

```
[INFO] o3de.release_notes: Release-note labels: release-note=4, release-note-action-required=1;
       manual overrides=0; effective: highlight candidates=4, action required=1
```

It is followed by a WARNING naming any action-required PR that the filter chain
left out of the report (a cherry-pick container, a duplicate, a manual exclude),
because its upgrade notes are then not rendered anywhere.

## Release-note labels

o3de/o3de has two labels for release notes, and the generator honours both:

| Label | Meaning | Effect in the output |
|-------|---------|----------------------|
| `release-note` | A SIG nominates the change for the Highlights. | `highlight_candidate: true`; the narrative prompt lists it as a requested call-out next to the model's own picks. |
| `release-note-action-required` | The change needs an upgrade step from the reader. | `action_required: true`; a "Breaking changes and upgrade notes" section is emitted before the per-SIG list, one entry per PR with the body text found under a `Breaking Changes`, `Upgrade Notes` or `Migration` heading (markdown heading or bold line, case-insensitive), or a `<!-- TODO: upgrade steps -->` marker when the body has none. The PR also keeps its bullet in its SIG section. |

Deciding which PRs deserve the labels stays with the SIGs. When a label is
missing or wrong, set `manual_override_highlight` or
`manual_override_action_required` to `true` or `false` in the JSON; `null`
defers to the label. Repositories without the labels (o3de-extras has neither)
produce the same report as before apart from the zero counts.

Body text is taken as markdown, with HTML comments and image lines removed and
tag-like `<` neutralised, and is capped at 4,000 characters with a visible
marker. `--reuse-existing` serves label-categorised PRs from the previous
report, labels included, so a `release-note` label added to an already
SIG-labelled PR mid-cycle is seen on the next full run, not on a reuse run.

## Readability Line

After the reconciliation line, `render` logs a Flesch-Kincaid reading of the
report, scored in two parts:

```
[INFO] o3de.release_notes: Readability (Flesch-Kincaid, approximate): narrative grade 9.3,
       ease 55.0 (928 words); full list grade 11.4, ease 48.9 (4965 words)
```

The two parts are scored separately because the full list carries type and
function names that no rewording can simplify, and averaging them would hide
the narrative, which is the part a person can improve. The target proposed by
the docs chair during 26.10.0 review is a narrative near grade 9 with reading
ease between 55 and 70. The line is informational; nothing fails or warns on
it.

The same figures are written to `metadata.readability` in the input JSON, so
the score stays with the data it was measured on and shows up in the diff when
a draft is committed. The file is rewritten only when the score changed.

The score comes from a stdlib syllable estimate (`count_syllables()`), and
every readability tool uses its own, so expect a few tenths of a grade of
disagreement with any other tool on the same text. Compare one draft with the
next, not one tool with another. Markdown is reduced to prose first by
`markdown_prose()`: link text stays, link targets, code spans, fenced blocks,
headings and bullet markers do not. The narrative part is skipped when no
`--summary-file` or generated summary is present, since the placeholder is not
prose anyone wrote.

## Duplicate Collapsing

The same change can merge twice under two PR numbers, usually a resubmission or
the same fix proposed against two branches. Both then land in the window and the
notes print the change twice. The 26.10.0 draft had four such pairs.

A pair is collapsed only with positive evidence that it is one change: same
repo, same title (whitespace- and case-insensitive), **and** the same set of
changed files. Title alone is too weak over a couple hundred PRs, where a
subject like "Fix build error" recurs on unrelated work, and deleting a real
change is far worse than printing a bullet twice. A PR with no recorded file
list is never collapsed, since absent evidence is not evidence of sameness.

Every collapse is named, not merely counted, so the call can be checked:

```
[WARNING] o3de.release_notes: Duplicate title in o3de/o3de: kept #19949,
          collapsed #19957 ('fix(maestro): Fix operator precedence in
          CCompoundSplineTrack::RemoveKey'). Re-run render with
          --include-duplicates to keep all of them.
```

The survivor is the PR with a real SIG where the pair straddles categorized and
uncategorized, and otherwise the lower number. Collapsed PRs appear in the
reconciliation line as `duplicate=N`. Pass `--include-duplicates` to keep every
copy.

The point-release audit deliberately counts a collapsed duplicate as present:
the fix did reach the reader, through its twin's bullet.

## JSON Schema

The intermediate JSON is the primary data format. It can be edited by hand or consumed by other tools.

```json
{
  "metadata": {
    "generated_at": "2026-08-20T14:33:26+00:00",
    "from_ref": "2605.0",
    "to_ref": "origin/stabilization/26100",
    "repos": ["o3de/o3de", "o3de/o3de-extras"],
    "repo_paths": {
      "o3de/o3de": "/home/user/PROJECTS/o3de",
      "o3de/o3de-extras": "/home/user/PROJECTS/o3de-extras"
    },
    "schema_version": 10,
    "tool_version": "0.17.0-beta",
    "pr_count": 220,
    "categorization_summary": {
      "label": 131,
      "heuristic_title": 54,
      "heuristic_files": 32,
      "manual_override": 2,
      "uncategorized": 1
    },
    "release_machinery_count": 2,
    "readability": {
      "narrative": {"grade": 9.3, "ease": 55.0, "words": 928, "sentences": 63},
      "full_list": {"grade": 11.4, "ease": 48.9, "words": 4965, "sentences": 248},
      "tool_version": "0.17.0-beta"
    },
    "merge_bases": {
      "o3de/o3de": {
        "sha": "57680ee42f18d5952e4d4fa5ab52750edefb878e",
        "committer_date": "2025-07-29T11:12:47-07:00"
      },
      "o3de/o3de-extras": {
        "sha": "faacbbe0ff4d14517fcbbb70e3b3cd5fe2f0c6e9",
        "committer_date": "2026-03-18T14:49:38+01:00"
      }
    },
    "effective_window": {
      "start": "2025-07-29T11:12:47-07:00",
      "end": "2026-08-20T14:33:26+00:00"
    },
    "reused_from_cache": {
      "per_repo": {"o3de/o3de": 120},
      "total": 120,
      "policy": "label-categorised PRs only; all others re-fetched"
    },
    "file_list_truncated": {
      "page_size": 100,
      "count": 9,
      "prs": ["o3de/o3de#19109", "o3de/o3de#19906"],
      "categorized_from_partial_files": ["o3de/o3de#19906"]
    },
    "excluded_prior_releases": {
      "sources": ["/home/user/.../reports/26050_release_data.json"],
      "per_repo": {"o3de/o3de": 188, "o3de/o3de-extras": 1},
      "total": 189
    },
    "repo_refs": {
      "o3de/o3de": {"from_ref": "2605.0", "to_ref": "origin/stabilization/26100"},
      "o3de/o3de-extras": {"from_ref": "2605.0", "to_ref": "origin/stabilization/26100"}
    }
  },
  "pull_requests": [
    {
      "number": 19709,
      "repo": "o3de/o3de",
      "title": "Fix for choppy mouse movement in FlyCameraInputComponent",
      "url": "https://github.com/o3de/o3de/pull/19709",
      "author": "contributor",
      "merged_at": "2026-04-20T17:14:14Z",
      "labels": ["sig/content"],
      "files": ["Gems/AtomLyIntegration/.../FlyCameraInputComponent.cpp"],
      "files_truncated": false,
      "sig_category": "sig/content",
      "categorization_source": "label",
      "description": "Fix for choppy mouse movement in FlyCameraInputComponent.",
      "flags": [],
      "release_machinery": false,
      "highlight_candidate": false,
      "action_required": false,
      "manual_override_sig": null,
      "manual_override_description": null,
      "manual_override_exclude": null,
      "manual_override_highlight": null,
      "manual_override_action_required": null
    }
  ]
}
```

### Key Fields

| Field | Description |
|-------|-------------|
| `sig_category` | Assigned SIG. Set automatically, or via `manual_override_sig`. |
| `categorization_source` | How the SIG was assigned: `label`, `heuristic_files` (built-in ownership map), `heuristic_codeowners` (the repo's own CODEOWNERS), `heuristic_title`, `uncategorized`, `manual_override` |
| `flags` | Auto-detected flags. Currently only `cherry-pick` (title evidence), which excludes the PR from rendered markdown. A legacy `stabilization-sync` value may appear in JSON written by ≤0.5.0-beta; it is ignored on render. |
| `release_machinery` | Auto-detected boolean for release-engineering PRs (version bumps, SBOM auto-updates, cherry-pick-to-pointrelease wrappers, `engine.json`/`sbom.cdx.json`/`version.txt`/`.github/FUNDING.yml`-only diffs). Excluded from rendered markdown and summary prompts by default; opt back in with `--include-release-machinery`. |
| `manual_override_sig` | Set this to reassign a PR to a different SIG. Preserved on re-runs. |
| `manual_override_description` | Set this to override the auto-generated description. Preserved on re-runs. |
| `manual_override_exclude` | Set this to a short reason to leave the PR out of the report. For pull requests that are not changes from the previous release, such as a fix for breakage another PR in the same window introduced. Counted in the reconciliation line as `manual_exclude=N`; `--include-manual-excludes` renders them. Preserved on re-runs. |
| `highlight_candidate` | True when the PR carries the `release-note` label: a SIG nominated it for the Highlights. Offered to the narrative prompt as a requested call-out. Recomputed from the labels on every fetch. |
| `action_required` | True when the PR carries the `release-note-action-required` label: the change needs an upgrade step. Rendered in the "Breaking changes and upgrade notes" section with the body text under its Breaking Changes / Upgrade Notes / Migration heading, or a `<!-- TODO: upgrade steps -->` marker. |
| `manual_override_highlight` / `manual_override_action_required` | `true` or `false` to flag or unflag a PR by hand when the label is missing or wrong; `null` defers to the label. Both values are decisions, so `false` is preserved on re-runs just as `true` is. |
| `metadata.release_note_labels` | How many PRs carry each label (`labelled`), what the report acts on after overrides (`effective`), and how many overrides moved a PR away from its label (`manual_overrides`). Present from schema 10. |
| `metadata.merge_bases` | Per-repo `{sha, committer_date}` for the merge-base of `from_ref` and `to_ref`. Anchors the actual fork point. |
| `metadata.effective_window` | `{start, end}` window the diff covers. `start` is the earliest merge-base committer-date across repos; `end` is `generated_at`. |
| `metadata.release_machinery_count` | Number of PRs flagged `release_machinery: true` in this run. |
| `metadata.tool_version` | Version of `release_notes.py` that produced the file. Present from schema 4. |
| `files_truncated` | True when the PR hit GitHub's 100-file page cap, so `files` is partial. Matters only when `categorization_source` is `heuristic_files`. |
| `metadata.reused_from_cache` | Per-repo count of PRs served from the previous report rather than re-fetched, and the policy used. |
| `metadata.file_list_truncated` | Roll-up of the above: how many PRs were capped, which ones, and the subset whose SIG was decided by the file heuristic from a partial list. Verify those before publishing. |
| `metadata.excluded_prior_releases` | Which prior reports were used as exclusion sources and how many PRs each repo dropped because of them. |
| `metadata.readability` | Flesch-Kincaid grade and reading ease of the last render, narrative and full list scored separately, with the tool version that scored them. Written back by `render` from 0.16.2-beta, only when the score changed, so it is diffable from draft to draft. Optional; absent until the first render. |
| `linked_from_commit` | SHA of the merge commit this PR was resolved from, present only when the commit's subject named no pull request and GitHub was asked. |
| `metadata.linked_from_commits` | Per-repo map of PR number to merge commit SHA for those resolutions, plus the total. Absent when there were none. |
| `recovered_from_container` | Number of the squashed cherry-pick PR this PR was recovered from. Present only on PRs that reached the release branch inside such a container and so have no commit of their own in the window. |
| `bundled_prs` | On a cherry-pick container merged into the release branch: the PR numbers it carries, read from the container PR's commit list on GitHub. |
| `base_ref` | On the same containers: the branch GitHub reports the container was merged into. |
| `metadata.recovered_from_containers` | Per-repo map of container number to the PRs recovered from it, plus the total. Absent when nothing was recovered. |
| `metadata.repo_refs` | Per-repo `{from_ref, to_ref}`. Emitted only when `--repo-from-ref` / `--repo-to-ref` made a repo's range differ from the global one. |

## PR Discovery

PR numbers come from the local `git log` over `<from-ref>..<to-ref>`, matched two ways:

| Merge strategy | Commit subject | Pattern |
|---|---|---|
| Squash merge | `Fix choppy mouse movement (#19709)` | `\(#(\d+)\)` |
| Merge commit | `Merge pull request #19882 from o3de/branch` | `^Merge pull request #(\d+)` |

Both are required. O3DE `development` uses merge commits for a large minority of
PRs, whose constituent commits carry no PR reference at all; matching only the
squash form (and passing `--no-merges`) missed 19 PRs in the 26.05.0 → 26.10.0
window. The count found via merge commits is logged on each run.

### Merge commits that name no pull request

GitHub writes `Merge pull request #N` by default, but the message is editable. The Qt6 upgrade, `o3de/o3de#19567`, landed as "Upgrade O3DE from Qt5 to Qt6 by merging the Qt6 Branch into `development`": the headline change of 26.10.0, invisible to a git log scan and absent from the draft for four months.

Every merge commit in the window whose subject carries neither `(#N)` nor `Merge pull request #N` is looked up on GitHub, which records the pull request each commit belongs to. A merged pull request found that way joins the window like any other and is marked `linked_from_commit`. A merge that was never a pull request is logged and skipped. Such commits are rare (two in the whole 26.10.0 window), so this costs one API call each; lookups stop at 50 with a warning. `--dry-run` names the commits it would ask about. Disable with `--no-merge-lookup`.

### Squashed cherry-picks

During stabilization, fixes reach the release branch in cherry-pick PRs that
bundle several changes. When such a PR is merged with a merge commit, each
picked commit keeps its `(#NNNN)` subject and `git log` finds it. When it is
**squashed**, one commit lands carrying only the container's number, and the
fixes inside it have no commit of their own in the window.

When `--to-ref` names a `stabilization/NNNNN` branch, the tool asks GitHub for
the commit list of every cherry-pick PR in the window. For those merged into
that release branch, each commit subject ending in `(#NNNN)` names a bundled
PR. Any that is in neither the window nor a prior release report is fetched,
categorised and rendered like any other PR, and recorded with
`recovered_from_container`:

```
[INFO] o3de/o3de: recovered 5 PR(s) from squashed cherry-pick #20102: #20004, #20071, #20075, #20093, #20099
```

Three guards keep this from inventing content:

- **The commit list, not the squash message.** The squash message is free text
  and nested squash bodies quote unrelated subjects. The PR's commits are what
  was actually merged.
- **Release branch only.** A sync-back PR (stabilization to development) is also
  in the window, but what it bundles was merged into an earlier release branch
  and belongs to that release. It is never a recovery source.
- **Merged PRs only.** A subject can end in an issue number; a reference that
  does not resolve to a merged PR is logged and left out.

A cherry-pick of a single PR whose title is just the original subject, such as
`Support automatic inertia calculation (#20053)`, is recognised the same way:
its title ends in another PR's number and its commit list carries that number.
A title alone is never enough, since `Fix X (#18886)` on an ordinary PR is an
issue reference.

The first 26.10.0 run with this enabled recovered 26 PRs from six containers.
`--dry-run` makes no API calls, so its count excludes them. Disable with
`--no-container-recovery`.

## SIG Categorization

PRs are categorized by the first of these that gives an answer:

1. **GitHub labels** - PRs with `sig/*` labels (e.g., `sig/build`, `sig/graphics-audio`) are categorized directly. Highest confidence. One exception: `sig/release` places a PR only when it comes from the `o3de/sig-release` repository. In the engine repos that label marks release-branch logistics, such as sync and cherry-pick PRs, not ownership, so a PR carrying only `sig/release` is placed by its files like an unlabelled one. `manual_override_sig` can still put a PR under SIG-Release by hand.
2. **File ownership** - Each changed file votes for the SIG that owns its path, and the SIG with the most votes wins. Two sources of ownership are consulted:
   - the built-in map (`SIG_FILE_PATH_PATTERNS`), a curated copy of `o3de/o3de`'s CODEOWNERS;
   - the repo's own `.github/CODEOWNERS`, read from `--to-ref` in the local clone.

   For `o3de/o3de` the map goes first and CODEOWNERS fills in where the map is silent. For every other repo its own CODEOWNERS goes first, because the map describes a different repository: `Templates/` is SIG-Core in `o3de/o3de`, while `o3de-extras` assigns `Templates/Multiplayer/` to SIG-Network.
3. **Title keywords** - Only when no changed file is owned by any SIG. The SIG with the most keyword hits wins; a tie is no answer.

If none answers, the PR is marked `uncategorized` for manual triage.

Files come before the title because they are the better witness. Scored against 265 pull requests carrying exactly one SIG label, file ownership agreed with the label 76% of the time and title keywords 71%. With the title first, a single keyword outvoted every changed file: "Add imgui.ini to .gitignore" was filed under Graphics-Audio.

**No ordering gets past about three in four.** Paths say who owns the code; a label says who owns the change, and a build fix inside editor code belongs to SIG-Build. Guesses therefore need a reviewer, which is what the review sheet is for.

### SIG review sheet

Every `fetch` or `generate` run writes `<output-md stem>_sig_review.md` next to the report (next to the JSON when there is no `--output-md`). It lists every entry whose SIG was not settled by a single label, with the evidence for each:

| Section | What is in it |
|---|---|
| Needs a decision | Uncategorized PRs. These are left out of the report until placed. |
| Check these first | Thin evidence: a tie, a title keyword with no file behind it, a winner owning under 60% of the matched files, or a title that points to a different SIG than the files. |
| Placed by file ownership | One SIG clearly owns most of the changed files. |
| More than one SIG label | PRs carrying several `sig/*` labels. They appear once, under the first alphabetically. |

Correct a placement by adding the right `sig/*` label on GitHub, which the next run picks up, or by setting `manual_override_sig` in the JSON. Suppress the sheet with `--no-sig-review`.

### Updating Heuristics

The categorization data lives as four data-driven structures at the top of `release_notes.py`:

| Constant | Purpose |
|----------|---------|
| `SIG_CANONICAL_ORDER` | Canonical SIG list. Defines section order in markdown output **and** acts as the deterministic tiebreaker when a PR has multiple SIG labels, or when its changed files split evenly between SIGs and the title cannot settle it. A tie between title keywords is not broken this way; it is no answer. |
| `SIG_DISPLAY_NAMES` | Map from `sig/foo` → `SIG-Foo` (the heading that appears in the rendered markdown). |
| `SIG_TITLE_KEYWORDS` | Per-SIG keyword list for the title-heuristic categorizer. |
| `SIG_FILE_PATH_PATTERNS` | Per-SIG file-path prefix list for the file-heuristic categorizer (longest-match-wins). |

To **adjust** an existing SIG's heuristics, edit `SIG_TITLE_KEYWORDS` and/or `SIG_FILE_PATH_PATTERNS`. To **add a new SIG**, you must update *all four*; otherwise the new SIG either won't render (missing display name) or won't be picked up at all (missing from canonical order).

> **Determinism note:** When a PR has multiple SIG labels, or its title hits keywords in multiple SIGs, the SIG that comes earliest in `SIG_CANONICAL_ORDER` wins. This guarantees the same PR is categorized the same way on every run, regardless of label order from the GitHub API or dict iteration order.

## Narrative Summary Generation

There are two ways to fill the narrative slot. `--summary-file` takes a Markdown file written by a person, which is how the 26.10.0 notes are produced. `--generate-summary` asks an LLM for a draft, which is useful as a starting point. When both are given, the file wins.

When `--generate-summary` is enabled, the tool builds a structured prompt from the categorized PR data and sends it to a configurable LLM command.

**How it works:**
1. PRs are grouped by SIG with up to 15 titles per group (truncated for large sections)
2. Cherry-picks, release-machinery PRs, and uncategorized PRs are excluded from the prompt
3. If `--summary-hint` is provided (inline text or `@filepath`), it's injected as "additional guidance from the release manager"
4. The prompt asks for a 2-3 paragraph narrative in the style of previous O3DE release notes
5. The LLM's output is cleaned (preamble/dividers stripped, HTML tag openers escaped) and replaces the `<!-- TODO -->` placeholder

**Default command:** `ollama run --nowordwrap qwen2.5:14b` ([Ollama](https://ollama.com/) with Qwen 2.5 14B). Override with `--summary-cmd`. The default targets a ~12GB VRAM budget so it works on a typical workstation; bump up to `qwen2.5:32b` if you have the headroom, or use `claude -p` for the highest quality.

**Supported LLM options:**

| Command | Type | Quality | Requirements |
|---------|------|---------|--------------|
| `claude -p` | Cloud | Highest | [Claude CLI](https://claude.ai/claude-code) authenticated |
| `ollama run --nowordwrap qwen2.5:32b` | Local | Highest local | [Ollama](https://ollama.com/), ~24GB VRAM |
| `ollama run --nowordwrap qwen2.5:14b` | Local | High | [Ollama](https://ollama.com/), ~12GB VRAM (default) |
| `ollama run --nowordwrap mistral` | Local | Good | [Ollama](https://ollama.com/), ~6GB VRAM |

**Requirements for custom commands:** Must read the prompt from stdin and write the response to stdout. LLM preamble text (e.g., "Here's the summary:") and `---` dividers are automatically stripped from the output.

**When disabled (default):** A placeholder intro and `<!-- TODO -->` comment are inserted for manual writing.

## SBOM (Software Bill of Materials)

A CycloneDX 1.5 SBOM is maintained at `sbom.cdx.json`. It is automatically regenerated by a GitHub Action on every push to `main` that changes Python source files.

To regenerate locally:

```bash
make sbom          # rewrite sbom.cdx.json (no-op if already current)
make sbom-check    # exit non-zero if it is stale; run in CI
```

The SBOM captures:
- Project metadata (name, version, license, repository URL)
- Python stdlib modules used as dependencies, **discovered by parsing the source
  with `ast`** rather than from a hand-maintained list that can drift
- SHA-256 hashes of all source files for integrity verification
- `bom-ref` identifiers on every component so the dependency graph actually resolves
- Explicit declaration of zero external dependencies

**Determinism:** the substantive document is a pure function of repository
content. It carries no wall-clock value and no running-interpreter version, so
two checkouts of the same commit produce identical output on any machine. Only
`metadata.timestamp` and the content-derived `serialNumber` vary, and both are
excluded from the comparison. That is what makes `--check` meaningful and stops
CI from committing a timestamp-only SBOM change on every push.

## Running Tests

```bash
python -m pytest tests/ -v
```

490+ unit tests covering input validation (including path-traversal edge cases), multi-repo path parsing, SIG categorization (labels, file ownership from the built-in map and from each repo's CODEOWNERS, title keywords, and how ties are settled), the SIG review sheet, GraphQL variable shape, summary prompt building, summary generation (with timeout-bounds validation), LLM output cleaning, markdown rendering (including release-machinery filtering), incremental merging (with drop-warning behavior), dry-run, atomic I/O, stderr token redaction, PR body size capping, point-release tag parsing, sibling-tag discovery, merge-base extraction, cherry-pick container parsing, point-release audit sidecar generation, release-machinery classification, point-release awareness logging, merge-commit PR discovery, per-repo ref overrides and preflight ref
resolution, render reconciliation accounting, markdown/HTML escaping (including
the double-escape and raw-HTML regressions), subprocess timeout handling, atomic
write permissions and durability, SBOM determinism and dependency-graph
integrity, and security controls.

A `Makefile` is provided for the common targets:

```bash
make test         # run pytest
make sbom         # regenerate sbom.cdx.json
make sbom-check   # verify sbom.cdx.json is current (CI gate)
make lint         # ruff (if installed)
make typecheck    # mypy (if installed)
make check        # all of the above
```

## Security

This tool is designed with OWASP and NIST SP 800-53 security controls. See [ARCHITECTURE.md](ARCHITECTURE.md) for the full security model, threat analysis, trust boundaries, and input validation specifications. To report a vulnerability, see [SECURITY.md](SECURITY.md).

Key highlights:
- Zero external dependencies (Python stdlib only)
- All subprocess calls use list arguments (no `shell=True`)
- All subprocess output decoded with `encoding='utf-8', errors='replace'`
- All user inputs validated with regex before use
- GraphQL queries use server-side variables (`$owner`, `$name`); no string interpolation
- GitHub auth delegated to `gh` CLI; stderr scrubbed for classic (`ghp_`/`gho_`/`ghu_`/`ghs_`/`ghr_`) and fine-grained (`github_pat_`) token shapes before logging
- Atomic file writes prevent data corruption
- PR titles and descriptions sanitized for markdown **and raw HTML** (tag-like `<` is escaped, so an `<img onerror=...>` in a PR title cannot become live HTML on a published page); PR bodies capped at 64KB before extraction
- LLM summary output passes through the same HTML neutralization
- Every `git` / `gh` invocation converts timeouts and missing binaries into handled errors instead of aborting a run mid-flight
- Atomic writes preserve the destination file's permissions and `fsync` before rename
- Summary command runtime bounded (`--summary-timeout`, default 300s, range 10–3600s)
- CycloneDX SBOM with source file hashes for supply chain transparency
- GitHub Actions pinned to commit SHAs (not floating tags)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the dev workflow, dual-license policy, and the GitHub Actions SHA-pinning policy.

## License

Apache-2.0 OR MIT (see [LICENSE.txt](LICENSE.txt))
