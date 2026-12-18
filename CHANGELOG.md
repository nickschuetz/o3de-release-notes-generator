# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.17.0-beta] - 2026-12-18

### Added
- **The `release-note` and `release-note-action-required` labels are honoured** (issue #29). Each PR entry gains `highlight_candidate` and `action_required`, read from the labels on every fetch, with tri-state `manual_override_highlight` and `manual_override_action_required` (`null` defers to the label; `true` and `false` are both preserved on re-runs). Highlight candidates are offered to the narrative prompt as requested call-outs alongside the model's own picks. A "Breaking changes and upgrade notes" section is rendered before the per-SIG list when any rendered PR requires action, with the body text under a Breaking Changes / Upgrade Notes / Migration heading (markdown or bold-line, case-insensitive; HTML comments and images dropped, tag openers neutralised, capped at 4,000 characters) or a `<!-- TODO: upgrade steps -->` marker. Every run logs the per-label counts, the override count and the effective counts, and warns about action-required PRs the filter chain left out; `metadata.release_note_labels` records the same. Repositories without the labels (o3de-extras) produce the same report as before. Schema 9 -> 10; schema 9 files still load.
- 32 new tests (570 -> 602).

## [0.16.3-beta] - 2026-10-23

### Changed
- `reports/overrides/apply.py` refuses to run without at least one override file. Exclusions are authoritative, so a run with only the data file cleared every `manual_override_exclude`; it now prints usage and exits 2.
- Documentation brought in line with the code and extended for the next release manager. ARCHITECTURE gives the categorization order the code uses (label, file ownership, title) in its diagram as well as its prose, lists the complete release-machinery file set, and shows the summary and override inputs and all three sidecars. The runbook gains a Publish step (the sig-release copy and review PR, the GitHub Release body, keeping the file identical to generator output), the rule to regenerate every repository after every cherry-pick pass, and the apply.py note; dated readings from 26.10.0 are marked as such. CONTRIBUTING states the DCO sign-off requirement and that the SBOM is regenerated after the last edit. The README describes 26.10.0 as a completed cycle, says how to start the next one, and shows the shipped shape of the notes as its sample.
- 3 new tests (567 -> 570).

## [0.16.2-beta] - 2026-10-20

### Added
- **`metadata.readability` in the release data JSON.** The readability line scrolled away with the terminal; `render` now writes the same figures (narrative, full list, scoring tool version) into its input JSON, atomically and only when they changed, so the score sits next to the data it was measured on and `git diff` shows how a draft moved. Optional field, no schema bump. A write failure is a warning. `readability_report()`, `record_readability()`.
- 3 new tests (564 -> 567).

## [0.16.1-beta] - 2026-10-20

### Added
- **A readability line after the reconciliation line.** `render` logs the Flesch-Kincaid grade level and Flesch reading ease of the report, with the narrative and the full list scored separately, because the full list's type and function names set a floor that an average would hide. The docs chair proposed the metric during 26.10.0 review, with a starting target of about grade 9 and ease 55 to 70 for the narrative; the 26.10.0 narrative measures about 9.3 and 55. Stdlib only, informational only, output unchanged. `markdown_prose()`, `count_syllables()`, `readability_scores()`, `log_readability()`.
- 15 new tests (549 -> 564).

## [0.16.0-beta] - 2026-10-20

### Added
- **`manual_override_exclude`** on each PR record: a reason string that leaves the PR out of the report as `manual_exclude`, counted in the reconciliation line and restorable with **`--include-manual-excludes`**. The sig-simulation chair pointed out that entries such as "the ROS 2 Gems build again against the engine's AZStd changes" describe no change to anyone coming from 26.05.0: the breakage and its fix both happened inside the window. The tool had no way to leave such a PR out except deleting it from the JSON, which the next `generate` would undo. The field survives re-runs like the other overrides, and `reports/overrides/apply.py` sets it from `exclude <repo>#<number>` entries. Schema 8 -> 9; schema 8 files still load.
- 10 new tests (539 -> 549).

## [0.15.1-beta] - 2026-10-07

### Changed
- The 26.05.0 rendered notes and point-release audit are restored from history, and the runbook's retention rule now says to keep every cycle's reports. They were pruned in 0.7.1 as outputs with a canonical home elsewhere; the rendered notes turned out to be the reference for tone and style when editing the next draft.
- Documentation for `--summary-file` across the README (usage, project tree, narrative section, sample-output note), ARCHITECTURE (render stage, security table), AGENTS and the runbook. No behaviour change.

## [0.15.0-beta] - 2026-10-07

### Added
- **`--summary-file`** on `render` and `generate`: a Markdown file whose text becomes the narrative at the top of the report. Until now the only route into that slot was the LLM command, so an approved narrative had to be pasted into the rendered file and was lost on the next regenerate. The file takes precedence over `--generate-summary`, is capped at 64 KB, and gets the same tag escaping as model output. The 26.10.0 narrative is rendered from `reports/hints/26100_summary_draft.md`.
- 5 new tests (534 -> 539).

## [0.14.0-beta] - 2026-10-07

### Added
- **A merge commit whose subject names no pull request is looked up on GitHub.** The Qt6 upgrade, `o3de/o3de#19567`, was merged with the hand-written subject "Upgrade O3DE from Qt5 to Qt6 by merging the Qt6 Branch into `development`". It carries neither `(#N)` nor `Merge pull request #N`, so the git scan never linked the commit to a pull request, and the headline change of 26.10.0 was absent from every draft since August. GitHub records which pull request a commit belongs to; every such merge commit in the window now costs one API call, and a merged pull request found that way joins the report marked `linked_from_commit`. Two such commits exist in the whole window. Capped at 50 with a warning; a failed lookup is logged naming the commit. `--dry-run` lists the commits it would ask about. `--no-merge-lookup` disables it.
- A title's trailing `(#N)` is ignored when looking for duplicates. `o3de-extras#1057` is `#1055` carried from `main` to `development`, same title plus the original's number, same files, and rendered as a second bullet beside it.
- 18 new tests (516 -> 534).

### Fixed
- **`render` now applies `manual_override_sig` and `manual_override_description`.** They took effect only when `generate` merged the previous JSON, so editing the file and re-rendering, which is what the runbook's triage step says to do, showed the old SIG and bullet until the next fetch. Overrides are applied on every load, in both paths.

### Changed
- **Every rendered entry in the 26.10.0 draft has a hand-written one-sentence bullet** (254 entries), kept under `reports/overrides/` and applied with `reports/overrides/apply.py`. Runbook §5a describes the workflow. A first narrative draft is under `reports/hints/26100_summary_draft.md`.
- Schema 7 -> 8: per-PR `linked_from_commit`, `metadata.linked_from_commits`. Schema 7 files still load.

## [0.13.1-beta] - 2026-10-05

### Changed
- **`sig/release` places a pull request only when it comes from the `o3de/sig-release` repository.** In the engine repos the label marks release-branch logistics rather than ownership: across the 26.05 and 26.10 windows it sat on ten pull requests, nine of them sync or cherry-pick containers. The tenth, `o3de/o3de#20009`, is an SDK install fix merged straight into stabilization, and it had become a SIG-Release section with one entry. A PR carrying only `sig/release` is now placed by its files like an unlabelled one, and so appears in the SIG review sheet. `manual_override_sig` can still choose SIG-Release by hand.
- In the 26.10.0 draft the SIG-Release section is gone. #20009 touches three files owned by three different SIGs, so it lands under SIG-Content on an alphabetical tie and is listed under "Check these first" in the review sheet. It wants a `sig/build` label on GitHub.
- 7 new tests (509 -> 516).

## [0.13.0-beta] - 2026-10-02

### Changed
- **File ownership is consulted before the title.** Scored against 265 pull requests carrying exactly one SIG label, title keywords agreed with the label 71% of the time and file ownership 76%. With the title first, one keyword outvoted every changed file: "Add imgui.ini to .gitignore" was under Graphics-Audio, and three MotionMatching fixes were under Content for the word "motion".
- **A title-keyword tie is no answer.** It was broken by `SIG_CANONICAL_ORDER`, which is alphabetical, so `sig/build` won every tie it was in. `o3de-extras#1055`, "Update multiplayer template to fix compile issue with floats", has one Build keyword and one Network keyword and was filed under Build.
- A file-vote tie is settled by the title when it names exactly one of the tied SIGs, and by canonical order only after that.
- 18 entries in the 26.10.0 draft change SIG. The Platform, Security and Testing sections empty out: each held only title-keyword guesses whose files point elsewhere, and all of those are flagged in the review sheet.

### Added
- **Each repo's own CODEOWNERS is read** from `--to-ref` in the local clone. The built-in map is a curated copy of `o3de/o3de`'s and was being applied to every repo: `Templates/` is SIG-Core there, while `o3de-extras` assigns `Templates/Multiplayer/` to SIG-Network, which is where #1055 now lands. For `o3de/o3de` the curated map still goes first (it beat the raw file 11 to 8 where they disagreed, since CODEOWNERS gives `/cmake/` to Core) and CODEOWNERS fills the gaps. New source value `heuristic_codeowners`.
- **A SIG review sheet**, `<stem>_sig_review.md`, written on every `fetch` and `generate`. No ordering of heuristics exceeds about 76%: paths say who owns the code, a label says who owns the change. The sheet lists every entry not settled by a single label with its evidence, in four sections: needs a decision, check these first, placed by file ownership, and more than one SIG label. `--no-sig-review` suppresses it.
- 48 new tests (461 -> 509).

## [0.12.0-beta] - 2026-10-01

### Added
- **PRs bundled in a squashed cherry-pick container are recovered and reported under their own numbers.** After the first pass, every cherry-pick PR into `stabilization/26100` was squash-merged: `#20102`, `#20123` and `#20140` in `o3de/o3de`, `#1093`, `#1094` and `#1095` in `o3de/o3de-extras`. A squash lands one commit carrying only the container's number, so the 26 fixes inside them had no commit of their own in the window and were absent from the notes. The audit could say so; nothing could put them back. For a stabilization `--to-ref`, the tool now asks GitHub for the base branch and commit list of each cherry-pick PR in the window, fetches every bundled PR the window lacks, and renders it like any other, marked `recovered_from_container`. Disable with `--no-container-recovery`.
- **Three guards on what counts.** The PR's commit list is used, not the squash message, which is editable free text. Only containers merged into the release branch are sources: a sync-back container (stabilization to development) sits in the same window but bundles an earlier release's content, and `#19803` would otherwise have pulled `#19777` from 26.05.0 into these notes. Only merged PRs are added.
- **A single-PR cherry-pick with an ordinary title is recognised.** `#20140` is titled `Support automatic inertia calculation in ArticulationLink (#20053)` and matched no cherry-pick pattern, so it rendered under the wrong number and `#20053` appeared nowhere. A PR is treated as a container when its title ends in another PR's number **and** its own commit list carries that number. Title alone is not enough: `Fix X (#18886)` on a development PR is an issue reference. The container is excluded only once the original is confirmed in the report; if it cannot be fetched, the container's bullet stays.
- `Development -> Stabilization cherries` (the o3de-extras wording) is a cherry-pick title.
- 37 new tests (424 -> 461).

### Fixed
- **The audit no longer invents bundled PRs.** It parsed the squash body, and nested squash bodies quote other subjects. Where the fetch stage recorded a container's commit list, the audit uses that instead and lists containers the git scan cannot recognise.
- A long commit headline is truncated by GitHub, which cuts off the `(#NNNN)` at its end. The first live run of this feature lost 9 of 26 bundled PRs that way, including `#20099`. The full `message` is requested and its first line used.

### Changed
- Schema 6 -> 7: per-PR `recovered_from_container`, `bundled_prs`, `base_ref`; `metadata.recovered_from_containers`. Schema 6 files still load.
- Runbook §7: the merge strategy of a cherry-pick PR no longer decides what the notes contain. §3 says to generate against `upstream` when `origin` is a fork.

## [0.11.0-beta] - 2026-09-03

### Fixed
- **A squashed cherry-pick container is now recognised by the PR numbers it carries, not by how its title is worded.** [o3de/o3de#20091](https://github.com/o3de/o3de/pull/20091) (11 fixes, open against `stabilization/26100`) is titled `Cherrypick fixes to 26100 (first pass)`: it names its destination rather than its source and matched none of the container patterns. Had it been squash-merged, the tool would have excluded it as a cherry-pick and the audit would have stayed silent while 11 fixes vanished from the notes. GitHub's squash keeps the picked commits' subjects in the body, so that evidence now suffices. On the live window this also surfaces four sync containers the patterns missed (`#19672`, `#19609`, `#19277`, `#19229`); their bundled fixes are all prior-cycle content.
- **The container's own number is the last `(#NNNN)` in the title.** GitHub appends the squash number after any the title already carried, so `(cherrypick) Fix X (#19998) (#20006)` is container 20006 bundling 19998, not the other way round.

### Added
- **Merge-commit containers are listed and confirmed.** A `Merge pull request #N` whose PR title matches a cherry-pick pattern is reported with a note and its bundled fixes read from the commits it merged in, so the safe outcome shows as ✓ rather than being inferred from silence. `#20006` / `#19998` now reads that way on the 26.10.0 window, and `#20091` will once it lands.
- 9 new tests (415 -> 424).

### Changed
- The stabilization audit's ✓ line says "present in the rendered report"; "via dev-side merge" was point-release wording and stays there.
- Runbook §7 spells out that the merge button decides everything for a cherry-pick PR against the release branch, and §7a records that `need-sync/to-stabilization` is swapped for `sync/to-stabilization` once the cherry-pick lands (44 closed PRs carry the latter, none carry both).

## [0.10.1-beta] - 2026-08-20

### Fixed
- **The stabilization branch cut date was wrong in three docs.** They said 2026-08-13, which is the branch tip's commit date, not when it was cut. `merge-base(development, stabilization/26100)` is `9bc3b9d6` dated 2026-08-11, matching the schedule in [sig-release#372](https://github.com/o3de/sig-release/issues/372).

### Added
- Runbook section 0a records the 26.10.0 schedule: branches cut Aug 11, Phase I to Sept 15, code freeze on Major and below Sept 16, Phase II to Oct 6, code freeze on Critical and below Oct 7, QA smoke test to Oct 22, stable Oct 23, tagged Oct 28. Each row says what the milestone means for the notes, so re-run cadence follows the freeze dates rather than habit.
- Noted that release day tags five repos (`o3de`, `o3de-multiplayersample`, `o3de-netsoaktest`, `o3de-extras`, `o3de-atom-sampleviewer`) while the notes cover two, matching 26.05.0. The other three had 1, 0 and 0 merged PRs since 2026-05-27, so the gap is documented and currently harmless rather than silent.
- Recorded that "(Docs) Release Notes Finalized" is still TBD on the schedule, and that this date, not release day, is the real deadline for this tool's output.

## [0.10.0-beta] - 2026-08-20

### Added
- **The cherry-pick audit now runs for stabilization windows,** not only for point-release `--from-ref`s. It was gated on a condition that excluded the window carrying the most cherry-picks: the one being actively stabilized. `is_stabilization_ref(--to-ref)` triggers it, and it writes `<stem>_cherrypick_audit.md` over `--from-ref..--to-ref`. The risk it covers is specific: a cherry-pick PR that is **merged** keeps each picked commit's original `(#NNNN)` subject, so the fix enters the report under its own number and filtering the container out is harmless (#20006/#19998 on 2026-08-12 behaved exactly this way). A **squashed** container carries only its own number, is then filtered out as a cherry-pick, and takes every fix it bundles with it. Verified that the container patterns match plausible squashed titles and ignore ordinary merge commits.
- **A fourth audit state: `○ already reported in a prior release`.** Bundled PRs found in an `--exclude-json` source are correctly absent, not missing. Without this the first live run reported 18 ✗ and "Action required before publishing" when 13 had simply shipped in 26.05.0. A checklist that cries wolf is one nobody reads. The remaining 5 are genuine: they belong to the 26.05 and 25.10 cycles, and #19777 among them shipped in 26.05.0 (its merge commit is an ancestor of `2605.0`) yet appears in no report.
- 14 new tests (401 -> 415).

### Changed
- Audit wording is parameterised by kind, so the stabilization sidecar describes the merge-vs-squash risk it actually checks instead of point-release phrasing. The point-release output is unchanged by default.
- Documented both sync labels. **`need-sync/to-stabilization`** is the forward-looking queue: PRs owed to this release but not yet in it. The dangerous state is merged-but-not-yet-cherry-picked (as of 2026-08-20, `#20013`), because such a PR is flagged as release content and absent from the notes. The runbook records that the pending list must be compared by PR **number** rather than commit SHA, since a cherry-pick changes the SHA and makes already-picked fixes look pending (`#19998` does exactly that), and against `upstream/development` rather than the fork, which was 2 commits behind and hid `#20013` entirely. A pre-publication checklist item now covers it.
- Documented `need-sync/to-development`: PRs merged directly into the stabilization branch carry it and never pass through `development`, so a report generated with `--to-ref origin/development` cannot see them at all. That is how #19777 went unreported; #20009 is this cycle's equivalent and is in the draft under SIG-Release. The runbook records that the label must never be used as an exclusion signal, the mistake that once deleted 57 real changes.

## [0.9.0-beta] - 2026-08-20

### Added
- **Preflight now warns when a clone is shallow.** A shallow clone does not fail: `git log A..B` answers from whatever history it holds. On 2026-08-20 a routine `git fetch --all --tags --prune` on the o3de clone re-fetched the branch refs under shallow rules and cut them to roughly 20 commits each, while the `2605.0` tag kept its full 26,947. The `2605.0..stabilization/26100` window collapsed from ~200 PRs to 18, `git merge-base` began reporting no common ancestor, and nothing in the output distinguished that from a quiet release cycle. `warn_on_shallow_clones()` names the repo and the remedy. It warns rather than aborting, because a shallow clone can still be deep enough to cover the window. 8 new tests.

### Changed
- 26.10.0 now generates against `origin/stabilization/26100` (cut 2026-08-11) instead of `origin/development`. 220 PRs collected, 203 rendered, up from 200/184.
- **`o3de/o3de-extras` uses `2605.0` as its `--from-ref`,** dropping `--repo-from-ref` entirely. Extras was tagged on the 2605 line on 2026-05-27 (`8e7f0f04`), after the runbook was written. The old `2510.2` boundary reached back past 26.05.0 and leaned on `--exclude-json` for the whole overlap, which also pulls forward any PR that shipped in 26.05.0 but was never reported there: #1021 was exactly that case, and it is now correctly excluded as already-shipped rather than presented as new in 26.10.0.
- Docs corrected throughout: the runbook's ref table, both window tables, the dry-run expectations (extras excludes ~1 now, not ~30), the README quick start and JSON example, and the ARCHITECTURE/AGENTS claims that extras is untagged. Step 1 of the runbook gains shallow-clone and fork-remote checks, and the pre-publication checklist gains two entries.
- Documented that in a maintainer's clone `origin` is often a personal fork while `o3de/o3de` is `upstream`, so `--to-ref origin/development` silently reads the fork. The fork was 2 commits behind during this cycle, so prior runs were essentially correct, but by luck rather than design.

## [0.8.1-beta] - 2026-08-04

### Changed
- **`.github/FUNDING.yml` is classified as non-product rather than left uncategorized.** Repository governance is owned by the TSC, not by a SIG, and the notes are organised entirely by SIG, so no heading is correct for it; filing it under `sig/release` or `sig/docs-community` would credit a SIG with work it did not do. Excluding it deliberately also keeps it out of the uncategorized triage list, where it would otherwise reappear every cycle with the same answer and train curators to skim the one list they most need to read. Matched as the exact file, never as `.github/`: workflows, issue templates and CODEOWNERS there are real SIG work, and tests pin that.
- 5 new tests (388 -> 393).

### Fixed
- 26.10.0 draft: the Maestro cinematics fix (#19949, with its duplicate #19957) is assigned to sig/graphics-audio via `manual_override_sig`. It has no `sig/*` label, no matching title keyword, no entry in the tool's path map, and no CODEOWNERS entry in `o3de/o3de`, so no automatic source could resolve it. With that set, the pair collapses to one bullet and the draft's uncategorized count reaches zero.

## [0.8.0-beta] - 2026-08-03

### Fixed
- **The same change was rendered twice.** Four PR pairs in the 26.10.0 window are one change merged under two numbers; two of them rendered as duplicate bullets, including an adjacent identical pair. PRs sharing a repo, a normalized title, **and** an identical changed-file set now render once. All three signals are required: over a 200-PR window a subject like "Fix build error" recurs on unrelated work, and deleting a real change is far worse than printing a bullet twice. A PR with no recorded file list is never collapsed, because absent evidence is not evidence of sameness. Every collapse is logged by number so a curator can check the call, and `--include-duplicates` keeps all copies.
- **Files sitting directly in `cmake/` and `scripts/` matched no SIG.** `SIG_FILE_PATH_PATTERNS` listed only subdirectories (`cmake/Platform/`, `scripts/build/`), so `o3deConfigVersion.cmake`, `LYPython.cmake`, `3rdPartyPackages.cmake` and `o3de.sh` fell through to uncategorized. Catch-alls for both trees are safe because matching is longest-wins: `cmake/LYTestWrappers.cmake` and `scripts/ctest/` still resolve to sig/testing, `scripts/o3de/` still to sig/core. Uncategorized in the live draft drops 8 -> 3.

### Changed
- **`classify_reasons()` replaces three private copies of the filter chain.** `render_markdown()`, `_build_summary_prompt()`, and `summarize_render_coverage()` each re-implemented it; that divergence is how the renderer and the point-release audit came to disagree in 0.6.2-beta. It is **positional** (a list aligned to `pr_list`) rather than keyed by `(repo, number)`, because two entries sharing a key would otherwise silently inherit one decision. `classify_for_report()` remains as the keyed view the audit needs.
- Duplicates are excluded from the summary prompt too. The same title listed twice reads to the model as two independent changes and inflates that area's weight in the narrative.
- The point-release audit counts a collapsed duplicate as present: the fix reached the reader through its twin's bullet, and a checklist that flags present content as missing stops being read.
- 26 new tests (362 -> 388). No schema change; collapsing is a render-time decision.

## [0.7.1-beta] - 2026-08-03

### Fixed
- **ARCHITECTURE.md stated three different schema versions at once,** none of them current: "schema v5" in the overview, `JSON v4` in the pipeline diagram, and `schema_version: 5` in the Stage 2 description, against a constant of 6. The existing guard passed all three because it matched only the JSON form (`schema_version": N`, quote required) and compared only against `SCHEMA_VERSION - 1`.
- **"There is no per-PR cache" survived in README.md and ARCHITECTURE.md** after `--reuse-existing` made it false. The `RELEASE_RUNBOOK.md` copy of the same sentence and the ARCHITECTURE incremental-flow diagram were corrected when the flag landed; the surrounding prose in the other two files was not.
- ARCHITECTURE.md Stage 3 still described filtering "stabilization sync PRs", a heuristic removed in 0.6.0-beta for deleting 57 real changes from a shipped report.
- The threat-model table credited `_safe_stderr()` with scrubbing only the five classic `gh?_` token shapes; `github_pat_` coverage was added in 0.6.4-beta and is the default shape for new tokens.
- README's project tree omitted four committed files under `reports/`, and `--version` was documented only in AGENTS.md and SECURITY.md, not in the CLI reference a reader actually consults.
- ARCHITECTURE.md's test-suite summary predated eight test classes.

### Changed
- **`test_no_doc_claims_a_superseded_schema_version` now recognises every form** the docs use to state a schema version (JSON, prose, and the `schema v6` / `JSON v6` shorthand used in narrative text and diagrams) and rejects *any* version that is not current, not merely the previous one. Mutation-tested against all three forms that had drifted.
- Two new tests guard the guard: one asserts the pattern still matches each form, one asserts the doc set mentions the schema version at all, so the check cannot degrade to passing vacuously. That vacuous-pass mode is exactly how the original missed three live errors.
- **`test_metadata_records_tool_version` no longer hardcodes the version literal.** It forced an edit on every bump while checking nothing that could actually break. The version lives in four places (`release_notes.__version__`, `generate_sbom.PROJECT_VERSION`, `pyproject.toml`, and the README's JSON example); the replacement asserts all four agree, which is the failure mode that exists. Mutation-tested by desyncing each.
- 3 new tests (359 -> 362).

## [0.7.0-beta] - 2026-08-03

### Added
- **`--reuse-existing`:** serves PRs from the previous report instead of re-fetching them. Only PRs categorised by GitHub **label** are reused. A PR that fell to a heuristic, or failed to categorise, is exactly the one whose `sig/*` label may have been applied since the last run, so caching it would freeze a wrong SIG for the rest of the cycle; those are always re-fetched. Verified on the 26.10.0 draft: 120 of 200 reused, 8 batch requests down to 4, and byte-identical rendered output.
- `rederive_pr_fields()` recomputes SIG, description, flags, release-machinery and truncation for reused PRs from the cached raw GitHub fields. Reusing a cached PR must not also reuse conclusions drawn by an older version of the tool, so a heuristic change reaches cached entries without a re-fetch. A test feeds it a PR carrying the retired `stabilization-sync` flag and a wrong SIG and asserts both are corrected.
- `metadata.reused_from_cache` records the per-repo counts and the policy used.

### Fixed
- **`--log-file` was the only output path that skipped validation.** A typo in a directory name failed late with a bare `OSError` instead of the same "parent directory does not exist" message every other path produces. It now goes through `validate_output_path()`, and a bad path degrades to stderr-only rather than aborting the run: losing the log must not cost the release notes.

### Changed
- **Schema 5 -> 6.** Adds `metadata.reused_from_cache`. Schema 5 files still load.
- 10 new tests (349 -> 359).

## [0.6.4-beta] - 2026-08-03

### Fixed
- **A single unresolvable PR number cost 30 API requests.** Any batch failure fell back to one request per PR. In the live 26.10.0 window, `#18886` (an issue reference picked up from the commit subject `Fix Prefabs with a long Path force expands Inspector window (#18886) (#19254)`) failed batch 1 and triggered 30 individual queries. Unresolvable numbers are now parsed out of stderr, dropped, and the batch retried once: verified against the same window, 1 retry and 0 fallbacks.
- **A rate limit was answered with 30 more requests.** Transient failures (secondary rate limits, 5xx, connection resets, timeouts) now back off exponentially (`BACKOFF_BASE_SECONDS`, capped at `MAX_BACKOFF_SECONDS`) for up to `MAX_BATCH_ATTEMPTS` tries. Per-PR fallback is reserved for unrecognised failures.

### Added
- `GhCommandError` carries the scrubbed stderr so callers can classify a failure instead of guessing from an exit code.
- 16 new tests (333 -> 349), including that a permanent error never sleeps, that retries are bounded, and that one bad number costs one extra call rather than one per PR.

### Changed
- An existing test that exercised the timeout path began genuinely sleeping through the new backoff, taking the suite from 0.65s to 6.5s. It now patches `time.sleep`.

## [0.6.3-beta] - 2026-08-03

### Added
- **Truncated file lists are recorded, not just warned about.** GitHub caps the files connection at 100 nodes, so a large PR's `files` array may be partial. Each PR now carries `files_truncated`, and metadata gains `file_list_truncated` with the page size, count, capped PRs, and `categorized_from_partial_files`: the subset whose SIG was decided by the *file* heuristic and is therefore actually at risk. A truncated list is harmless when a label or the title decided the SIG, so only that subset raises a WARNING. Verified against the live 26.10.0 window: 9 PRs capped, none categorised by the file heuristic.
- `FILES_PAGE_SIZE` / `LABELS_PAGE_SIZE` replace two hardcoded page sizes, so the GraphQL query and the truncation check read the same constant and cannot drift. A test asserts they agree.

### Changed
- **Schema 4 -> 5.** Adds per-PR `files_truncated` and `metadata.file_list_truncated`. Schema 4 files still load and are backfilled on merge, since `files_possibly_truncated()` derives the answer from the stored list; no re-fetch required.
- **CI runs on every pull request regardless of base branch.** `pull_request: branches: [main]` meant a stacked PR (base = another feature branch) reported "no checks reported" and could have been merged unverified. `sbom.yml` is deliberately unchanged, since it pushes commits and should stay scoped to `main`.
- 5 new tests (328 -> 333).

## [0.6.2-beta] - 2026-08-03

### Fixed
- **The point-release audit reported a false green.** `_maybe_write_pointrelease_audit()` built its "present in report" set from the collected JSON, while the renderer applied flag, release-machinery, and uncategorized filters the audit knew nothing about. A bundled fix that was collected but filtered out therefore showed a ✓. The control designed to prove no point-release fix was lost could certify a loss as fine.

### Changed
- **`classify_for_report()` is now the single source of truth for report membership.** It maps each PR to the reason it is kept out, or `None` if it renders. `summarize_render_coverage()` and the point-release audit both read it, so the reconciliation counts and the audit cannot disagree about what is in the report.
- **The audit sidecar distinguishes three states instead of two:** ✓ rendered, ⚠ collected but filtered out (with the reason), ✗ not found at all. The ⚠ state is the one that matters: the fix shipped in a point release, so a reader expects it in the next major's notes. The summary line counts all three and says "Action required before publishing" when either non-green state is non-empty.
- 5 new tests (323 -> 328).

## [0.6.1-beta] - 2026-08-03

### Security
- `_safe_stderr()` now also scrubs fine-grained personal access tokens (`github_pat_…`). The pattern previously covered only the classic `ghp_/gho_/ghu_/ghs_/ghr_` shapes, so a fine-grained token appearing in subprocess stderr would have been logged verbatim. Documented as covered in SECURITY.md; it was not.

### Fixed
- **README examples were wrong by default.** Nine of eleven `fetch` / `generate` examples, including the Quick Start, omitted `--exclude-json`. Copy-pasting the Quick Start produced a 369-PR window of which 188 had already shipped in 26.05.0, which is the exact failure 0.6.0-beta was written to prevent. Every example now carries the flag and writes to a per-release output path.
- Quick Start comment claimed "everything since 26.05.0", which is what the command did *not* do without the exclusion flag.
- Example figures were internally inconsistent: the JSON schema block claimed `pr_count: 419` with a categorization summary summing to 419, and the reconciliation sample showed 419/402. Both now use the real post-exclusion numbers (201 = 181 `o3de` + 20 `o3de-extras`) and add up.
- Sample Output described a 369-PR run; that is the pre-exclusion figure.
- Narrative-summary docs omitted that release-machinery PRs are excluded from the prompt, and that summary output has HTML tag openers escaped.
- `-v` was documented without its `--verbose` long form.
- AGENTS.md still described point-release tags with the three-component `X.Y.N` notation; they are two-component.

### Changed
- **Architecture diagrams redrawn.** The pipeline diagram predated the ref preflight, the prior-release exclusion stage, and render reconciliation; the incremental-flow diagram did not show exclusion being re-applied after the merge. The trust-boundary diagram gains the `--exclude-json` source as a trusted local input, notes that atomic writes fsync and preserve mode, and has its box borders realigned.
- SECURITY.md, AGENTS.md, and CONTRIBUTING.md updated for the widened token scrub, single-pass markdown/HTML escaping, subprocess timeout handling, and permission-preserving atomic writes.
- 7 new tests (305 -> 312) covering every token shape the scrubber claims to handle.
- **`TestDocumentationAccuracy` (11 checks, 312 -> 323 tests).** The doc drift this release fixed was all mechanically detectable, so it is now detected mechanically: every CLI flag must appear in the docs, the README's JSON example must parse and its `categorization_summary` must sum to its `pr_count`, the documented `schema_version` must match the constant, relative links must resolve, diagram box runs must be equal width, and every `fetch`/`generate` example must carry `--exclude-json` (opt out per block with `# doc-check: exclusion-not-applicable`). Each check was mutation-tested to confirm it fails when the corresponding claim is broken. Deliberately excluded as too brittle to last: the exact test count (asserted as a `300+` floor instead) and anything that parses prose. CHANGELOG.md is exempt, being an append-only record of past states.

## [0.6.0-beta] - 2026-08-03

Accuracy-focused release ahead of the O3DE 26.10.0 cycle. Three defects in this
group caused real content loss in the shipped 26.05.0 notes; re-running against
the same window recovers 55 PRs (188 rendered -> 243).

### Fixed
- **Workflow `sync/*` labels no longer delete PRs from the report.** `detect_pr_flags()` flagged any PR whose label merely *contained* the substring `sync`, which matched O3DE's workflow-tracking labels (`sync/to-stabilization`, `sync/to-development`, `need-sync/to-development`). Those labels sit on the original substantive PR, not on a sync container, so 57 of the 256 PRs in the 26.05.0 corpus (22%) were silently excluded, among them "Fixes blendshapes not working", "Fix Clang20 compile errors", and "Fix call to single-device function in multi-device RayTracingTlas". No O3DE label distinguishes a container from an ordinary PR, so labels are no longer consulted at all; only title evidence flags a cherry-pick. Rendering ignores the legacy flag, so JSON written by older versions renders correctly with no re-fetch.
- **Merge-commit PRs are no longer invisible.** `git log` ran with `--no-merges` and only matched the squash-merge form `(#NNNN)`, but O3DE `development` uses merge commits for a large minority of PRs (`Merge pull request #NNNN from ...`, no parentheses) whose constituent commits carry no PR reference at all. 19 PRs in the `2605.0..development` window were unreachable. Merges are now included and matched by `MERGE_COMMIT_PR_PATTERN`; the count discovered this way is logged.
- **Descriptions are escaped exactly once.** The combined title-plus-body path escaped an already-escaped title, turning `\[` into `\\[`, which markdown renders as a literal backslash followed by an *unescaped* bracket. Three bullets in the shipped 26.05.0 notes carried the artifact.
- **Over-long first paragraphs fall back to the title.** `_extract_first_paragraph()` pre-truncated to exactly 300 characters, so the `>300 -> use the title` guard in `_build_pr_description()` was dead code. 37 of 256 descriptions ended mid-sentence, several on a severed URL. Length policy now lives solely in `_build_pr_description()` (`MIN_DESCRIPTION_CHARS` / `MAX_DESCRIPTION_CHARS`).
- **Repeated mapping flags accumulate.** `--repo-path` (and the new ref flags) used bare `nargs='*'`, so the repeated-flag form documented in the README kept only the last occurrence and every other repo silently fell back to `--default-repo-path`. All mapping flags now use `action='extend'`, supporting both `--flag a=1 b=2` and `--flag a=1 --flag b=2`.
- **Subprocess timeouts no longer abort a run.** `subprocess.TimeoutExpired` escaped `extract_pr_numbers_from_git_log()`, `fetch_pr_metadata_batch()`, and `_check_gh_available()`, killing a run with a traceback and discarding every batch already fetched. All call sites now convert `SubprocessError` / `OSError` into handled errors.
- **Atomic writes preserve permissions and durability.** `tempfile.mkstemp()` creates 0600 and `os.replace()` preserved it, so every output was silently downgraded to owner-only (the committed `sbom.cdx.json` was 0600 on disk). The destination's mode is now mirrored, and content is `fsync`ed before the rename so a crash cannot leave a zero-length file.

### Added
- **Render reconciliation accounting.** `summarize_render_coverage()` partitions every input PR into `rendered` plus mutually exclusive `excluded_*` buckets; `log_render_coverage()` prints the totals and warns whenever anything is dropped. The 26.05.0 regression went unnoticed precisely because nothing reported this.
- **Raw HTML escaping.** Markdown renderers used to publish O3DE notes pass raw HTML through, so `<img src=x onerror=...>` in an untrusted PR title would become live HTML on a published page. Tag-like `<` is now escaped in titles, body-derived descriptions, and LLM narrative output; ordinary arrows (`64->32`) stay readable.
- **`--exclude-json`:** drops PRs already reported in a prior release from the window, before any GitHub call, and again after the incremental merge. Required for a correct major-release window: a tag on the `main` line shares only an ancient merge-base with `development` (2025-07-29 for `2605.0`, before the 26.05 cycle began), so `2605.0..origin/development` spans two cycles. 188 of 369 `o3de/o3de` PRs and 30 of 50 `o3de/o3de-extras` PRs in the 26.10.0 window had already shipped in 26.05.0. The duplicates are development-side merges of fixes that reached the prior release by cherry-pick into its stabilization branch, so they are unreachable from the tag; neither a different ref (`origin/main` gives an identical 369/188) nor a date cutoff separates them, because the two sets interleave in time. Sources and per-repo counts are recorded in `metadata.excluded_prior_releases`. Pointing the flag at the run's own `--output-json` is refused.
- **Per-repo git refs:** `--repo-from-ref` / `--repo-to-ref` accept `owner/repo=REF`. Release lines are not tagged uniformly (`o3de/o3de` carries `2605.0`, `o3de/o3de-extras` does not), and a single global ref aborts the whole multi-repo run on the untagged repo.
- **Ref preflight.** `verify_refs_exist()` resolves every `(repo, ref)` pair with `git rev-parse --verify` before any git log or API work and reports each failure with its remedy.
- **`metadata.tool_version`** records the generating version, and `metadata.repo_refs` records per-repo ranges when they differ from the global ones.
- `generate_sbom.py --check` and `make sbom-check`: exit non-zero when the committed SBOM is stale. Wired into CI.
- `RELEASE_RUNBOOK.md`: step-by-step procedure for running a release cycle.
- 81 new tests (224 -> 305).

### Changed
- **Schema version bumped 3 -> 4.** Adds `metadata.tool_version`; `flags` no longer carries `stabilization-sync` and descriptions are no longer truncated mid-sentence, so data written by <=0.5.0-beta is structurally readable but semantically stale. Schema 3 files still load; re-fetch for accuracy.
- **SBOM is deterministic and self-describing.** The stdlib inventory is discovered by `ast`-parsing the sources instead of a hand-maintained list that had drifted (it omitted `contextlib`, `shlex`, and `typing`). Components carry `bom-ref` so `dependsOn` resolves instead of dangling. Purls moved from `pkg:pypi/cpython-stdlib/...` (a package that does not exist on PyPI) to `pkg:generic/`. The substantive document carries no wall-clock value and no running-interpreter version, so regeneration is a no-op when nothing changed, and CI stops committing a timestamp-only SBOM on every push.
- Documentation corrected throughout: the incremental flow re-fetches the full range (it never fetched "new PRs only"), title and body are joined with a colon (not an em dash), point-release tags are two-component, and examples target 26.10.0.

## [0.5.0-beta] - 2026-05-20

### Added
- **Point-release audit sidecar.** When `--from-ref` is a non-zero point-release tag (e.g. `2510.2`), detects cherry-pick container PRs on the previous stabilization branch (titles matching `cherry-pick … from dev`, `merging point-release …`, etc.), parses the bundled PR numbers from each container's commit body, and writes `<output-md-stem>_pointrelease_audit.md` next to the rendered report: a ✓/✗ checklist showing whether each bundled fix is also present in the rendered report via its development-side merge. Turns the manual "did we lose anything?" check into an auditable artifact. Suppress with `--no-pointrelease-audit`.
- **Merge-base metadata** in `release_data.json`: per-repo `merge_bases` (sha + committer_date) and aggregate `effective_window` (start = earliest merge-base date across repos, end = generated_at). Anchors the diff's time window to the actual fork point, matching the date PR-curators typically reference in their release-notes PR descriptions.
- **Point-release awareness log line.** When `--from-ref` is a point-release tag with earlier siblings (e.g. `2510.1`, `2510.2`), one `INFO` line explains the merge-base equivalence between the major tag (`2510.0`) and the point-release tag against `--to-ref`, so re-runs don't relearn the lesson.
- **Release-machinery classifier.** Tags PRs whose title clearly indicates release engineering (version bumps, SBOM auto-updates, cherry-pick-to-pointrelease containers, "merging pointrelease into main", etc.) or whose entire file diff is unambiguous machinery (`engine.json` / `sbom.cdx.json` / `version.txt`) with `release_machinery: True`. Default-excluded from rendered markdown and summary prompts so the report stays focused on product changes; opt back in with `--include-release-machinery` (use this for point-release notes where machinery IS the content). The file-only heuristic deliberately excludes `.github/workflows/`-only PRs to avoid filtering real CI improvements.
- New helpers: `parse_point_release_tag`, `find_sibling_point_release_tags`, `extract_merge_base`, `extract_pointrelease_containers`, `write_pointrelease_audit`, `is_release_machinery`, `_emit_point_release_awareness_log`, `_maybe_write_pointrelease_audit`.
- New CLI flags: `--no-pointrelease-audit` (fetch / generate), `--include-release-machinery` (render / generate).
- 61 new tests (163 → 224) across `TestSchemaVersion`, `TestParsePointReleaseTag`, `TestFindSiblingPointReleaseTags`, `TestExtractMergeBase`, `TestExtractPointreleaseContainers`, `TestWritePointreleaseAudit`, `TestIsReleaseMachinery`, `TestRenderMarkdownExcludesMachinery`, `TestBuildSummaryPromptExcludesMachinery`, `TestEmitPointReleaseAwarenessLog`.

### Changed
- **Schema version bumped 2 → 3.** New `release_machinery` field on each PR; new metadata fields `merge_bases`, `effective_window`, `release_machinery_count`. `load_existing_json` continues to accept schema 2; no migration step required for existing JSON files.
- `render_markdown()` and `_build_summary_prompt()` now accept `include_release_machinery: bool = False` and filter PRs flagged `release_machinery` by default.
- `.gitignore` cleaned up: the dead `reports/release_data.json` rule was inert (the file is tracked despite the rule) and has been removed; `reports/*.log` is now ignored to keep `--log-file` outputs out of commits.
- Version bumped to 0.5.0-beta.

## [0.4.0-beta] - 2026-04-27

### Added
- `--dry-run` flag (fetch / generate): prints which PRs would be fetched from local `git log` without calling the GitHub API or writing files
- `--summary-timeout` flag: configurable LLM timeout (default 300s, range 10–3600s); supersedes the previous hardcoded 120s
- `--log-file PATH` flag: append logs to a file in addition to stderr (useful for CI runs)
- `_safe_stderr()` now scrubs `ghp_/gho_/ghu_/ghs_/ghr_` token shapes from any subprocess stderr before logging (defense-in-depth)
- 64KB cap on PR body size before regex/string extraction
- Trust-boundary diagram and expanded threat model in ARCHITECTURE.md (LLM prompt-injection row, symlink/`@filepath` row, GraphQL injection row, subprocess-stderr row)
- New top-level docs: `SECURITY.md` (vulnerability disclosure) and `CONTRIBUTING.md` (dual-license policy + SHA-pin policy + dev workflow)
- `pyproject.toml` (pytest / ruff / mypy config; replaces `sys.path.insert` hack in tests) and `Makefile` (test / sbom / lint / typecheck)
- `reports/hints/prior_release_themes.txt`: extracted intro paragraphs from the prior 26.05.0 render, used as `--summary-hint @reports/hints/prior_release_themes.txt` to keep theme/sentiment stable across mid-cycle re-runs
- New CI workflow `.github/workflows/test.yml` runs pytest on Python 3.10/3.11/3.12 for every push and PR
- Concurrency control on `sbom.yml` to prevent racing `git push`es
- 14 new tests (163 total): label-sort determinism, title-tiebreak determinism, GraphQL variable shape, stderr token redaction, body size cap, summary-timeout bounds, merge drop warning, dry-run

### Changed
- **Categorization is now deterministic.** `_categorize_by_labels` and `_categorize_by_title` previously depended on GitHub's label-return order or Python dict iteration order to break ties; both now break ties via `SIG_CANONICAL_ORDER` for stable, run-to-run consistent output.
- GraphQL queries to the GitHub API now use server-side variables (`$owner`, `$name`) instead of string interpolation: `gh api graphql -f query=… -f owner=… -f name=…`. Owner/name validation remains in place; this removes the interpolation surface entirely.
- All subprocess calls (`git`, `gh`, summary command) now pass `encoding='utf-8', errors='replace'` so non-UTF-8 locales cannot corrupt decoded output.
- `merge_with_existing()` now logs a warning when prior-JSON PRs are dropped without a `manual_override_*` flag. Direct edits to `description` / `sig_category` are still silently lost (documented behavior), but the user is no longer surprised by it.
- Default `--summary-cmd` lowered from `qwen2.5:32b` (~24GB VRAM) to `qwen2.5:14b` (~12GB VRAM) for a more reasonable out-of-box experience. The README LLM-options table now lists `qwen2.5:32b` first for users with the headroom.
- GitHub Actions in `.github/workflows/sbom.yml` are now pinned to commit SHAs instead of floating `@v4` / `@v5` tags.
- Version bumped to 0.4.0-beta

### Security
- Eliminated GraphQL string-interpolation surface (owner/name are now query variables)
- Added stderr token-shape scrubbing as defense-in-depth against accidental token leak in CI logs
- Bounded PR body size and summary-command runtime
- Pinned GitHub Actions to commit SHAs

## [0.3.0-beta] - 2026-04-21

### Added
- `--summary-hint` flag to steer the LLM narrative; accepts inline text or `@filepath` to read from a file
- Clickable GitHub PR links in rendered markdown output
- LLM output cleaner (`_clean_summary()`) that strips preamble text and `---` dividers
- ANSI escape code stripping for terminal-based LLM tools (e.g., ollama)
- `--nowordwrap` in default ollama command to prevent word wrapping artifacts
- PR number bounds validation (1-999999) and batch_size validation (1-100)
- Consistent error message truncation via `_safe_stderr()` (200 char max)
- `shlex.split()` for safe summary command parsing (supports quoted arguments)
- `reports/` directory with example output from a full multi-repo run
- PR descriptions now built from PR body's first meaningful paragraph (filters bullet lists, images, template noise; combines with title when body lacks context)
- SIG file path patterns rebuilt from `.github/CODEOWNERS` with longest-match-wins logic
- ROS2/SimulationInterfaces file paths and keywords mapped to sig/simulation
- LLM postamble stripping (self-explanatory paragraphs from chatty LLMs)
- 62 new tests (149 total) for PR validation, description building, body extraction, hint resolution, ANSI stripping, ROS2 categorization, and edge cases

### Changed
- PR references now render as clickable markdown links (e.g., `[o3de#19709](https://github.com/o3de/o3de/pull/19709)`)
- Summary prompt passed via stdin instead of `-p` flag for universal LLM compatibility
- Default summary command updated to `ollama run --nowordwrap qwen2.5:32b`
- `generate` subcommand no longer requires `--input-json` (set automatically from `--output-json`)
- Version bumped to 0.3.0-beta

## [0.2.0-beta] - 2026-04-21

### Added
- Multi-repo support: each repo can have its own local clone via `--repo-path owner/repo=/path/to/clone`
- `--default-repo-path` flag for setting the fallback clone path when no explicit mapping is given
- Automated narrative summary generation via `--generate-summary` flag (default: off)
- `--summary-cmd` flag to configure the LLM command (default: `ollama run --nowordwrap qwen2.5:32b`)
- Summary prompt builder that groups PRs by SIG with truncation for large sections
- 18 new unit tests for multi-repo parsing, summary prompt building, and summary generation

### Changed
- `--repo-path` now accepts per-repo mappings in `owner/repo=/path` format
- Schema version bumped to 2 (v1 JSON files are still accepted for backward compatibility)
- JSON metadata now includes `repo_paths` mapping for traceability
- Version bumped to 0.2.0-beta

### Removed
- Single-path `--repo-path` positional behavior replaced by `--default-repo-path`

## [0.1.0-beta] - 2026-04-21

### Added
- Three-stage release notes pipeline: Extract (git log), Categorize (SIG labels/heuristics), Render (markdown)
- Three CLI subcommands: `fetch`, `render`, `generate`
- GraphQL batched PR fetching via `gh` CLI (zero external Python dependencies)
- SIG categorization by GitHub labels, title keyword heuristics, and file path heuristics
- Incremental update support with manual override preservation (`manual_override_sig`, `manual_override_description`)
- Cherry-pick and stabilization-sync PR detection and filtering
- AI-agent friendly JSON intermediate format with schema versioning
- CycloneDX 1.5 SBOM generation (`generate_sbom.py`) with source file SHA-256 hashes
- GitHub Action for automatic SBOM regeneration on push (`.github/workflows/sbom.yml`)
- 87 unit tests covering validation, categorization, rendering, merging, and I/O
- OWASP Top 10 and NIST SP 800-53 aligned security controls
- Atomic file writes for crash-safe output
- Input validation on all user-supplied values (git refs, repo slugs, file paths)
- PR title sanitization to prevent markdown injection
- Dual licensing (Apache-2.0 OR MIT) matching the O3DE project

### Known Limitations
- `--force-recategorize` flag is documented in the plan but not yet implemented
