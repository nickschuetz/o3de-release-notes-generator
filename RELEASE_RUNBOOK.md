# Release Runbook

Step-by-step procedure for producing O3DE release notes with this tool. Written
for the 26.10.0 cycle; the shape is the same for any release.

## 0. Know your refs, and why the tag alone is not enough

| Repo | 26.10.0 `--from-ref` | Notes |
|------|----------------------|-------|
| `o3de/o3de` | `2605.0` | Use the latest `2605.N` point-release tag if any have shipped |
| `o3de/o3de-extras` | `2605.0` | Tagged on the 2605 line as of 2026-05-27 (`8e7f0f04`). No `--repo-from-ref` needed |

`--to-ref` is `origin/development` until the stabilization branch is cut, then
`origin/stabilization/26100`. Both were cut for 26.10.0 on 2026-08-11.

The examples below write `origin/...`. In a maintainer's clone `origin` is
usually a personal fork and `o3de/o3de` is `upstream`; if so, write
`upstream/...` in every command (step 1 says how to check). The 26.10.0 notes
were generated against `upstream/stabilization/26100`.

`o3de-extras` was untagged on the 2605 line for most of the cycle, and this
runbook told you to pass `--repo-from-ref o3de/o3de-extras=2510.2`. That is no
longer needed and is now slightly wrong: the wider window reaches back past
26.05.0 and relies entirely on `--exclude-json` to remove it, which pulls in any
PR that shipped in 26.05.0 but was never reported there (#1021 was one). Use the
release tag as the boundary and let exclusion handle only genuine overlap.

**You must also pass `--exclude-json` pointing at the previous release's
report.** `2605.0` tags a commit on `origin/main`, which O3DE builds from
periodic "merge stabilization to main" commits, so its merge-base with
`development` is `57680ee42` (2025-07-29), before the 26.05 cycle began. The raw
window therefore spans two cycles:

| Window | PRs | Already in 26.05.0 | New |
|---|---|---|---|
| `o3de/o3de` `2605.0..stabilization/26100` | 388 | 188 | 200 |
| `o3de/o3de-extras` `2605.0..stabilization/26100` | 22 | 1 | 21 |

(Measured 2026-08-20. The `o3de` figure grows as the cycle continues; the
188 already-reported count does not.)

The duplicates are development-side merges of fixes that reached 26.05.0 by
cherry-pick into `stabilization/26050`: distinct commits, unreachable from the
tag. No other `--from-ref` fixes this (`origin/main` gives an identical 369/188),
and a date cutoff cannot either, because the two sets interleave. Changing
`--to-ref` to `origin/stabilization/26100` will not help; the overlap comes from
the `--from-ref` anchor.

Reports are named per release (`reports/26050_release_data.json`,
`reports/26100_release_data.json`), so each cycle's output never overwrites the
exclusion source it depends on.

**Retention:** keep the previous cycle's `*_release_data.json` checked in. It is
the `--exclude-json` source for the next cycle, and deleting it does not fail
loudly: the run succeeds and silently re-publishes the previous release's
content. Keep the rendered `*_release_notes.md` and the audit and review
sidecars of closed cycles as well. They were pruned once, on the reasoning that
docs.o3de.org is their canonical home, and the 26.05.0 notes were missed two
months later while editing the next draft: the previous cycle's rendered notes
are the reference for tone, bullet style and narrative length, and the data
JSON is no substitute. `reports/` only grows. Narrative drafts and hint files
under `reports/hints/` are reused across cycles for continuity; the
hand-written bullets under `reports/overrides/` are each cycle's editing log.

Spring releases (`xx.05.0`) are gaming-themed; fall releases (`xx.10.0`) are
robotics-themed. That shapes the narrative summary, not the tooling.

## 0a. The 26.10.0 schedule

Authoritative source: [o3de/sig-release#372](https://github.com/o3de/sig-release/issues/372).
Release manager: @nickschuetz. Docs PM: @ShaunaGordon.

| Date | Milestone | What it means for the notes |
|---|---|---|
| Aug. 11, 2026 | Stabilization branches created | `--to-ref` switches to `origin/stabilization/26100` |
| Aug. 11 – Sept. 15 | Stabilization Phase I | Features still allowed via exception, so the draft moves a lot. Re-run weekly |
| Sept. 16, 2026 | Code freeze, Major bugs and below | Feature set is effectively final. Good point to start the narrative summary |
| Sept. 16 – Oct. 6 | Stabilization Phase II | Bug fixes only, by exception. Draft should be nearly stable |
| Oct. 7, 2026 | Code freeze, Critical and below | Only Blocker fixes land after this |
| Oct. 7 – Oct. 22 | QA final smoke test | Notes should be final in all but wording |
| Oct. 23, 2026 | Release considered stable | Freeze the notes |
| Oct. 28, 2026 | Release day; repos tagged | Tag `2610.0` becomes the next cycle's `--from-ref` |
| Oct. 29, 2026 | Marketing announcement | |

The Docs milestone "(Docs) Release Notes Finalized (features + known issues)"
was left TBD on the issue until late in the cycle and ended up as Oct. 22,
six days before release day. That date is the real deadline for this tool's
output, so pin it early in the next cycle.

**Repo coverage is narrower than the release.** Release day tags `o3de`,
`o3de-multiplayersample`, `o3de-netsoaktest`, `o3de-extras`, and
`o3de-atom-sampleviewer`. The notes cover only the first and fourth, matching
26.05.0. As of 2026-08-20 the other three have almost nothing to report
(1, 0 and 0 merged PRs since 2026-05-27), so this is a known and currently
harmless gap rather than a silent one. Adding them is a `--repos` change plus
a `--repo-path`/`--repo-from-ref` per repo if that ever changes.

**Bug tracking:** fixes land against the
[Release/2610 milestone](https://github.com/o3de/o3de/milestone/17); stabilization
bugs carry `branch/stabilization` and sit on
[project board 89](https://github.com/orgs/o3de/projects/89). Exceptions are
tracked on [board 90](https://github.com/orgs/o3de/projects/90).

## 1. Refresh the clones

Stale clones are the most common cause of a wrong PR count. `git log` cannot see
commits you have not fetched, and missing tags fail the ref preflight.

```bash
for r in ~/PROJECTS/o3de ~/PROJECTS/o3de-extras; do
  git -C "$r" fetch --all --tags --prune
done
```

**Check two things about each clone before trusting any count.**

*Is it shallow?* A shallow clone answers `git log A..B` from whatever history it
holds, with no error. On 2026-08-20 a routine `fetch --all` on the o3de clone
re-fetched the branch refs under shallow rules and cut them to ~20 commits each,
while the tag kept its full 26,947. The window collapsed from ~200 PRs to 18 and
nothing in the output said why. The tool now warns during preflight, but verify:

```bash
for r in ~/PROJECTS/o3de ~/PROJECTS/o3de-extras; do
  echo "$r shallow=$(git -C "$r" rev-parse --is-shallow-repository)"
done
```

If shallow, deepen past the previous release before generating. A dated fetch is
far cheaper than `--unshallow` on a 2.4 GB repo:

```bash
git -C ~/PROJECTS/o3de fetch --shallow-since=2025-06-01 upstream \
  development stabilization/26100
```

Confirm the repair by checking that the merge-base resolves at all. It returns
nothing on a too-shallow clone:

```bash
git -C ~/PROJECTS/o3de merge-base 2605.0 origin/stabilization/26100
# expect 57680ee42f18d5952e4d4fa5ab52750edefb878e for the 26.10.0 window
```

*Where does `origin` point?* In a maintainer's clone `origin` is often a personal
fork and `o3de/o3de` is `upstream`. `--to-ref origin/development` then reads the
fork, which silently lags whenever you have not synced it. Either sync the fork,
or pass upstream refs explicitly:

```bash
git -C ~/PROJECTS/o3de remote -v   # confirm which remote is which
```

## 2. Dry-run first

No GitHub API calls, no files written. Confirms refs resolve, clone paths are
right, and the PR count is plausible.

```bash
python release_notes.py fetch \
  --from-ref 2605.0 \
  --to-ref origin/stabilization/26100 \
  --repos o3de/o3de o3de/o3de-extras \
  --repo-path o3de/o3de=$HOME/PROJECTS/o3de \
  --repo-path o3de/o3de-extras=$HOME/PROJECTS/o3de-extras \
  --exclude-json reports/26050_release_data.json \
  --output-json /tmp/unused.json \
  --dry-run
```

Check:

- Every repo reports a PR count. A zero count means the range is wrong.
- The `PR(s) found via merge commits` line appears for `o3de/o3de`. O3DE uses
  merge commits for a meaningful share of PRs; a zero there is suspicious.
- No ref-resolution errors. If a ref does not resolve, either fetch tags or give
  that repo its own ref with `--repo-from-ref` / `--repo-to-ref`.
- **The "already reported in a prior release, excluded" count is non-trivial
  for `o3de`.** For 26.10.0 it should be about 188. A count of zero means
  `--exclude-json` is missing or pointing at the wrong file, and the report will
  re-publish the previous release's content. For `o3de-extras` the expected
  count is now ~1, not 30: with `2605.0` as its `--from-ref` the window no
  longer reaches back past 26.05.0, so there is almost nothing to exclude. A
  large exclusion count there means the old `2510.2` boundary crept back in.
- **The total looks like a release, not a handful.** ~200 for `o3de`. A count in
  the low tens means a truncated clone (see step 1), not a quiet cycle.

## 3. Generate

```bash
python release_notes.py generate \
  --from-ref 2605.0 \
  --to-ref origin/stabilization/26100 \
  --repos o3de/o3de o3de/o3de-extras \
  --repo-path o3de/o3de=$HOME/PROJECTS/o3de \
  --repo-path o3de/o3de-extras=$HOME/PROJECTS/o3de-extras \
  --exclude-json reports/26050_release_data.json \
  --output-json reports/26100_release_data.json \
  --output-md reports/26100_release_notes.md \
  --release-version 26.10.0 \
  --log-file reports/generate.log
```

Use `upstream/stabilization/26100` when `origin` is a fork: the fork's copy of
the branch was 18 commits behind on 2026-10-01.

Roughly one GraphQL request per 30 PRs, so a ~420-PR cycle is about 14 requests,
plus one for the commit lists of the cherry-pick containers.
Add `--reuse-existing` on mid-cycle re-runs to serve label-categorised PRs from
the previous report instead of re-fetching them.

## 4. Read the reconciliation line

This is the most important check in the runbook.

```
Reconciliation: 419 PR(s) in JSON, 402 rendered
Excluded 17 PR(s) from the report: cherry-pick=12, release_machinery=1, uncategorized=4
```

- The counts are mutually exclusive and sum to the total. Nothing is dropped
  silently.
- A sudden jump in any excluded bucket means a heuristic has started
  over-matching. Investigate before publishing. A filter over-matching on labels
  is what removed 57 real PRs from the 26.05.0 notes.
- `uncategorized` should be small. Re-run `render` with `--include-uncategorized`
  to see them and assign each one via `manual_override_sig`.
- `duplicate` means two PRs carried the same title and the same changed files, so
  only one bullet was rendered. Each collapsed group is logged by number. Skim
  those lines: the rule is deliberately strict, but a curator is the last check
  on whether the two really were one change. `--include-duplicates` renders all
  of them if you disagree.

## 4b. Read the release-note label line

Two o3de/o3de labels feed the notes directly, and the line after the
reconciliation counts them:

```
Release-note labels: release-note=4, release-note-action-required=1; manual overrides=0; effective: highlight candidates=4, action required=1
```

- `release-note` nominates a change for the Highlights. The narrative prompt
  lists every candidate as a requested call-out; with `--summary-file`, read
  `highlight_candidate: true` entries in the JSON and make sure the narrative
  covers them.
- `release-note-action-required` marks a change that needs an upgrade step. It
  produces the "Breaking changes and upgrade notes" section before the per-SIG
  list. Search the rendered file for `TODO: upgrade steps`: each marker is a PR
  whose body had no `Breaking Changes` / `Upgrade Notes` / `Migration` heading,
  so ask the author for the text or write it from the PR.
- A WARNING naming an action-required PR that is not in the report means its
  upgrade notes are not rendered anywhere; decide whether the exclusion is right.

A label that is missing or wrong is fixed on GitHub (the durable correction) or
with `manual_override_highlight` / `manual_override_action_required` set to
`true` or `false` in the JSON. The counts on this line are the label-use numbers
to report to the SIGs during the cycle. `--reuse-existing` serves SIG-labelled
PRs from the previous report, so a `release-note` label added to one of them
mid-cycle shows up on the next full run.

## 4a. Read the readability line

Directly after the reconciliation line:

```
Readability (Flesch-Kincaid, approximate): narrative grade 9.3, ease 55.0 (928 words); full list grade 11.4, ease 48.9 (4965 words)
```

The narrative figure is the one to watch. The docs chair's starting target
(26.10.0 review) is about grade 9 with reading ease 55 to 70; the 26.10.0
narrative shipped at about 9.3 and 55. The full list scores worse because of
type and function names, and that is expected. The number is approximate and
only comparable between drafts rendered by this tool. The same figures are
recorded in `metadata.readability` of the release data JSON, so `git diff`
on the JSON shows how a draft moved. If the narrative climbs,
shorten sentences and keep one idea in each; do not chase the figure by
dropping facts.

## 5. Triage

Inspect what was excluded:

```bash
python release_notes.py render \
  --input-json reports/26100_release_data.json \
  --output-md /tmp/triage.md \
  --release-version 26.10.0 \
  --include-uncategorized --include-release-machinery
```

Then read `reports/26100_release_notes_sig_review.md`. It lists every entry
whose SIG was guessed, with the evidence, and puts the doubtful ones first.
About one guess in four is wrong, and no tuning fixes that: file paths say who
owns the code, not who owns the change. Work through "Needs a decision" and
"Check these first", and skim the rest. This is a good document to hand to SIG
leads, since each can check their own section in a few minutes.

The durable correction is a `sig/*` label on the pull request: the next run
picks it up, and so does every future report. Otherwise fix categorization in
`reports/26100_release_data.json` by setting, per PR:

- `manual_override_sig` to reassign the SIG
- `manual_override_description` to rewrite the bullet
- `manual_override_exclude` to leave the PR out, with the reason as the value

All three survive re-runs and take effect on the next `render` or `generate`. **Editing
`sig_category` or `description` directly does not survive**: a PR that later disappears from `git log` is dropped unless it
carries a `manual_override_*` field, and the drop is logged as a WARNING.

## 5a. Bullet wording

The automatic description is the PR body's first paragraph, which reads as a
note to reviewers. For 26.10.0 every rendered entry carries a hand-written
sentence saying what changed for the user, kept per SIG under
`reports/overrides/26100_<sig>.txt` and applied with:

```bash
python reports/overrides/apply.py reports/26100_release_data.json reports/overrides/26100_*.txt
python release_notes.py render --input-json reports/26100_release_data.json \
  --output-md reports/26100_release_notes.md --release-version 26.10.0
```

Always pass the override files. The script refuses to run with only the data
file, because exclusions are authoritative and an empty set would clear every
`manual_override_exclude` (that happened once before the guard existed; the
next apply with the files restored them).

The script writes each entry into `manual_override_description`, so the JSON
stays the source of truth and the text survives re-runs; the files are the
editing log and are easy to review as a diff. An entry is `<repo>#<number>` on
one line and the sentence on the next, blocks separated by a blank line. State
only what the pull request supports.

An entry whose first line is `exclude <repo>#<number>` sets
`manual_override_exclude` to the text instead, and the PR leaves the report.
The exclusion files are authoritative: a PR not listed in any `exclude` entry
has the field cleared on the next apply. Use it for pull requests that are not
changes from the previous release, which for 26.10.0 meant fixes for breakage
that another PR in the same window had introduced (`reports/overrides/26100_exclude.txt`).
The test is: did the thing being fixed work in the previous release? If it only
broke on `development` this cycle, a user of the last release sees no change and
the entry says nothing to them. If it was broken in the shipped release too,
the fix stays. Check the breaking PR is in the window before excluding; when in
doubt, keep the entry. The reconciliation line reports `manual_exclude=N`.

## 6. Narrative summary

The approved narrative for 26.10.0 lives in
`reports/hints/26100_summary_draft.md` and goes in with `--summary-file`:

```bash
python release_notes.py render \
  --input-json reports/26100_release_data.json \
  --output-md reports/26100_release_notes.md \
  --release-version 26.10.0 \
  --summary-file reports/hints/26100_summary_draft.md
```

Edit the file, re-render, and the report follows; nothing is lost on the next
regenerate. For a first draft from a model instead:

```bash
python release_notes.py render \
  --input-json reports/26100_release_data.json \
  --output-md reports/26100_release_notes.md \
  --release-version 26.10.0 \
  --generate-summary \
  --summary-hint @reports/hints/prior_release_themes.txt
```

Keep a hint file per cycle under `reports/hints/` so the theme and tone stay
stable across mid-cycle re-runs. 26.10.0 is a robotics-themed fall release.

Always read a generated narrative before publishing. It is model output
derived from untrusted PR titles; tag-like `<` is escaped so it cannot inject
raw HTML, but nothing validates the claims it makes. Once it is edited and
approved, save it as a file and switch to `--summary-file`.

## 7. Cherry-pick audit

The tool writes an audit sidecar in two situations:

| Trigger | Sidecar | Window scanned |
|---|---|---|
| `--to-ref` is a `stabilization/NNNNN` branch | `..._cherrypick_audit.md` | `--from-ref`..`--to-ref` |
| `--from-ref` is a non-zero point-release tag | `..._pointrelease_audit.md` | major tag..`--from-ref` |

**Why the stabilization case matters.** During stabilization, fixes reach the
release branch by cherry-pick. When a cherry-pick PR is *merged*, each picked
commit keeps its original `(#NNNN)` subject, so the fix enters the report under
its own number and filtering the container out is harmless. That is what
happened with #20006 / #19998 on 2026-08-12 and with #20091 on 2026-09-04. When
a container is *squashed*, it carries only its own number and the fixes inside
it have no commit of their own on the branch.

Both outcomes are handled, so the merge button no longer decides what the notes
contain. For a squashed container the tool reads the PR's commit list from
GitHub, fetches each bundled PR that the window lacks, and reports it under its
own number. Every pass after the first was squashed in this cycle (`#20102`,
`#20123`, `#20140`, and `#1093` to `#1095` in extras), and the 2026-10-01 run
recovered 26 PRs from them. Look for the `recovered N PR(s) from squashed
cherry-pick` lines in the log, and for a WARNING saying a container's commit
list could not be read: that one means fixes are missing and the run should be
repeated.

**Regenerate every repository after every pass, not only the one that
prompted the run.** On 2026-10-21 a regeneration prompted by one `o3de` PR
also found a second squashed pass in `o3de-extras` (#1103, five fixes) and a
version-bump PR (#1104) that had landed nine days earlier; seven entries would
otherwise have been missing on the deadline. The `generate` command above
covers both repositories, so the rule is simply to run it, every time.

The sidecar confirms the result. A merge-commit container is listed with a
note, a squashed one with "bundled PRs read from the PR's commit list on
GitHub", and each recovered fix says which container it came from.

Each bundled PR is marked:

- ✓ present in the rendered report
- ⚠ collected but filtered out (reason shown). Verify the filter.
- ○ already reported in a prior release, so correctly absent
- ✗ in neither this report nor any prior one

Check every ⚠ and ✗ before publishing. A ✗ is not automatically a loss: the
window reaches back to the merge-base, so containers from earlier cycles appear
too. For 26.10.0, every run from 2026-09-03 to release showed the same 9, all from the 26.05 and 25.10 cycles, and
#19777 among them turned out to be a genuine gap in the 26.05.0 notes rather
than anything owed to 26.10.0. A container that predates the branch cut
belongs to an earlier cycle by construction.

Suppress the sidecar with `--no-pointrelease-audit`.

## 7a. Track the sync labels

Two labels bracket the release branch, and they answer different questions.

### `need-sync/to-stabilization`: what is still owed to the release

[Open PRs with this label](https://github.com/o3de/o3de/issues?q=state%3Aopen%20label%3Aneed-sync%2Fto-stabilization)
are destined for this release but are not in it yet. This is the forward-looking
queue: the draft grows as each one is merged and cherry-picked.

```bash
# still owed to the release
gh api --paginate 'repos/o3de/o3de/issues?labels=need-sync/to-stabilization&state=all&per_page=100' \
  --jq '.[] | select(.pull_request != null) | "\(.number)\t\(.state)\t\(.title)"'
```

The dangerous state is **merged but not yet cherry-picked**. Such a PR is in
`development`, flagged as release content, and absent from the notes. As of
2026-10-07 that is nothing: the fourth pass `#20180` landed the last ten that
morning, on the day of the Critical-and-below freeze. When a cherry-pick lands, the label is swapped for
`sync/to-stabilization`: 44 closed PRs carry that one, none carry both, so a
merged PR still wearing `need-sync/to-stabilization` after its cherry-pick
merged is a labelling miss, not a missing fix. Compare the two windows by PR
number, not by commit SHA: a cherry-pick has a different SHA, so a SHA-based
diff reports fixes as pending that are already on the branch (`#19998` looks
pending that way and is not).

```bash
prs() { git log --format=%s "$1" | grep -oE '\(#[0-9]+\)$|^Merge pull request #[0-9]+' \
        | grep -oE '[0-9]+' | sort -un; }
comm -23 <(prs 2605.0..upstream/development) <(prs 2605.0..origin/stabilization/26100)
```

On 2026-08-20 that yielded 5: `#20003 #20004 #20005 #20008 #20013`. Only
`#20013` carried the label, so the rest were not claimed for the release. By
release day the list was empty.

**Run this against `upstream/development`, not `origin/development`.** The fork
lags, and it was 2 commits behind on 2026-08-20, enough to hide `#20013`
entirely.

### `need-sync/to-development`: what came in through the back door

PRs merged **directly into the stabilization branch** carry this label so they
get ported back to `development`. They matter to the notes for a different
reason: they never pass through `development`, so a report generated with
`--to-ref origin/development` cannot see them at all.

That class was missed before. `#19777` merged to `stabilization/26050`, shipped
in 26.05.0 (its merge commit is an ancestor of the `2605.0` tag), and appears in
no report. `#20009` is the 26.10.0 equivalent and is in the draft under
SIG-Release, because this cycle generates from stabilization.

### Neither label is an exclusion signal

Both mark real product changes. A substring match on the similarly-named
`sync/to-stabilization` once deleted 57 real changes from a shipped report,
which is why cherry-pick detection uses title evidence and never labels.

## 8. Pre-publication checklist

- [ ] Clones fetched with `--tags` immediately before the run
- [ ] Neither clone is shallow, or it is deep enough that `merge-base` resolves
- [ ] `origin` verified as the intended remote, not an unsynced personal fork
- [ ] Dry-run PR counts plausible for both repos
- [ ] `--exclude-json` supplied, and its exclusion count is non-zero
- [ ] Spot-check that no PR in the report also appears in the previous cycle's report
- [ ] Reconciliation line read; every exclusion bucket understood
- [ ] Readability line read; narrative near grade 9, ease 55 to 70
- [ ] `uncategorized` triaged to zero, or consciously accepted
- [ ] Point-release audit has no unexplained ✗ entries
- [ ] No **merged** PR still carries `need-sync/to-stabilization`. One that does
      was intended for this release and never cherry-picked, so it is missing
      from the notes and from the build
- [ ] Pending-cherry-pick list compared by PR number against `upstream/development`
- [ ] Narrative summary read end to end
- [ ] Spot-check a few bullets against their PRs on GitHub
- [ ] `metadata.tool_version` in the JSON matches the version you intended to run

## 9. Publish

The generator repository is not where the notes are published. Once the
checklist above is clean:

1. Commit the regenerated `reports/` files here (data JSON, rendered notes,
   sidecars, override files, narrative). The JSON is next cycle's exclusion
   source, so it must be on `main`.
2. Copy the rendered file, byte for byte, to
   `o3de/sig-release/releases/<version>/<version>.md` on a branch of your fork
   and open a pull request there (26.05.0: sig-release#370; 26.10.0:
   sig-release#375). That PR is where SIG chairs and the docs team review.
3. Port every review edit back into this repository first (the narrative file,
   an override file, or a `sig/*` label on the pull request), re-render, and
   re-copy. Keep the sig-release file identical to generator output, so that a
   late cherry-pick pass means a regenerate and a copy, never a hand merge.
   Before each copy, fetch the branch and check that no reviewer pushed a
   commit to it.
4. Merge the sig-release PR before release day. The GitHub Release that the
   release engineer publishes on the `MAJOR.MINOR` tag
   (https://github.com/o3de/o3de/releases) links that file in its body, and
   the docs team republishes it on o3de.org from the same source.
5. Tag this repository if the tool changed during the cycle, and note the
   `metadata.tool_version` the shipped notes were rendered with.

For 26.10.0 the notes were due to the docs team six days before release day,
the PR stayed open until that day so other SIGs could push edits, and the file
was re-copied four times as reviews and cherry-picks landed.

## Re-running mid-cycle

Re-run the same command, including `--exclude-json`. `manual_override_*` fields
are re-applied on every run.

By default the full range is re-fetched. Add `--reuse-existing` to serve
label-categorised PRs from the previous report instead: on the 26.10.0 draft that
halved the request count (8 batches to 4) and produced byte-identical output.

PRs categorised heuristically or left uncategorised are always re-fetched, so a
`sig/*` label applied since the last run is picked up. That is deliberate: those
are precisely the PRs whose categorisation is most likely to be wrong and most
likely to improve.

## Maintaining the tool itself

```bash
make check    # pytest + ruff + mypy strict + SBOM freshness
make sbom     # regenerate sbom.cdx.json after touching any .py file
```

CI runs the same gates on Python 3.10 through 3.13.
