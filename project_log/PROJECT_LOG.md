# Project Log

## Current Status

Current Phase: Phase 1
Current Batch: Batch 9 (Completed)
Next Batch: Batch 10 (content generation with a local LLM)
Architecture: Frozen (Frozen_SDS.md)

---

## Completed Batches

### Batch 1
Infrastructure

Summary

- Source HTTP client abstraction
- Source registry infrastructure
- Plugin discovery
- Shared retry / timeout utilities

Validation

- Tests passed
- Ruff passed

---

### Batch 2
ArXiv Source

Summary

- ArXivSource implemented
- Atom parser
- Retry logic
- Health check
- Registry integration

Validation

- Pytest: 157 passed
- Ruff: PASS

---

## Architecture Decisions

- Synchronous pipeline
- Explicit plugin imports
- SQLite
- Telegram review stage
- Twitter publisher
- Shared build_client()
- Shared retry policy

---

## Technical Debt

Tracked separately in `project_log/TECHNICAL_DEBT.MD`.

---

## Current State

Completed

- Batch 1
- Batch 2
- Batch 3
- Batch 4
- Batch 5

Deferred

- Batch 6 (Papers With Code — no public API available)

Next

- Batch 10
- Content generation with a local LLM (SDS Phase 4)

---

## Notes

Always verify:

- Ruff
- Pytest
- SDS Compliance Table
- Architecture Review
- Test Review

---

# Batch 3 – HuggingFace Papers Source

## Summary

Implemented the HuggingFace Papers source plugin according to the Frozen SDS.

## Implemented

* Added `HuggingFacePapersSource`
* Implemented Daily Papers API integration
* Reused shared HTTP client (`build_client()`)
* Reused shared retry policy (`FETCH_RETRY`)
* Added payload normalization
* Added `health_check()`
* Registered plugin via `arip/sources/__init__.py`
* Added comprehensive unit tests

## Validation

* SDS compliance reviewed
* Architecture review completed
* Pytest: **218 / 218 passed**
* No architecture violations detected

## Git

Commit:

`a39562c`

Message:

`feat(batch3): add HuggingFace Papers source plugin`

## Next



# Batch 4 – HuggingFace Models & Spaces Sources

## Summary

Implemented the HuggingFace Models and HuggingFace Spaces source plugins
according to the Frozen SDS. Both are independent, direct `BaseSource`
subclasses reusing the Batch 1 infrastructure without modification.

## Implemented

* Added `HuggingFaceModelsSource` (`SourceType.MODEL`, authority 0.55)
* Added `HuggingFaceSpacesSource` (`SourceType.SPACE`, authority 0.45)
* Models API: `GET /api/models?sort=downloads&direction=-1&limit=50`
* Spaces API: `GET /api/spaces?sort=likes&direction=-1&limit=50`
* Reused shared HTTP client (`build_client()`)
* Reused shared retry policy (`FETCH_RETRY`)
* Reused shared hash helper (`compute_content_hash()`)
* Added payload normalization + tag→topic filtering
* Added `health_check()` to both
* Registered both plugins via `arip/sources/__init__.py`
* Added comprehensive unit tests (fixtures captured from live API responses)

## Decisions

* D-004 — Source plugins must inherit `BaseSource` directly (no intermediate
  base class), because `__subclasses__()` does not recurse.
* D-005 — Per-source fetch limit / sort key are module constants when the SDS
  types the source as plain `SourceConfig`.

## SDS References

* §1.2  — explicit plugin registration
* §4.2  — `source_type` MODEL / SPACE, `content_hash` formula
* §5.3  — `BaseSource` interface, retry / 401 / 429 failure modes
* §5.4  — `normalize()` as a source method
* §5.5  — engagement signal, source authority 0.55 / 0.45
* §5.15 — both sources typed as plain `SourceConfig`
* §6    — mandated file paths

## Files Changed

| File | Reason |
|------|--------|
| `arip/sources/huggingface_models.py` | NEW — Models plugin |
| `arip/sources/huggingface_spaces.py` | NEW — Spaces plugin |
| `tests/unit/sources/test_huggingface_models.py` | NEW — Models tests |
| `tests/unit/sources/test_huggingface_spaces.py` | NEW — Spaces tests |
| `arip/sources/__init__.py` | MODIFIED — 2 registration imports (SDS §1.2) |

No config change required: `SourcesSettings`, `settings.yaml` and
`ranking.source_authority` already declared both sources in Batch 1.

## Technical Debt

See TECHNICAL_DEBT.md — items TD-003, TD-004, TD-005 added by this batch.

## Validation

* SDS compliance reviewed
* Architecture review completed
* Pytest: **363 / 363 passed** (218 pre-existing unchanged + 145 new)
* Ruff: no new errors introduced
* No architecture violations detected

## Git

Commit:

`e7f1c7c`

Message:

`feat(batch4): add HuggingFace Models and Spaces source plugins`

## Next

---

# Batch 5 – GitHub Trending Source

## Summary

Implemented the GitHub Trending source plugin according to the Frozen SDS and the approved Batch 5 scope.

## Implemented

* Added `GitHubTrendingSource`
* Added `arip/sources/github_trending.py`
* Added comprehensive unit tests in `tests/unit/sources/test_github_trending.py`
* Registered `GitHubTrendingSource` via `arip/sources/__init__.py`
* Reused shared HTTP client (`build_client()`)
* Reused shared retry policy (`FETCH_RETRY`)
* Reused shared hash helper (`compute_content_hash()`)
* Reused existing `BaseSource`, `RawSourcePayload`, `NormalizedItem`, `SourceHealth`, `SourceConfig`, and `SourceError` infrastructure
* Implemented `SourceType.REPO`
* Implemented GitHub repository payload normalization
* Implemented `health_check()`
* Preserved the existing explicit plugin discovery architecture
* No new dependency introduced
* No configuration schema changes introduced

## Decisions

* D-006 — Source plugins may read their own optional secret directly from `os.environ` when the existing plugin construction contract cannot provide an application-level secret.
* GitHub Trending uses the GitHub REST Search API as the data source.
* Trending is approximated using repository creation recency and descending star count.
* Per-source implementation constants remain module-level constants under the existing D-005 rule.

## SDS References

* §1.2 — explicit plugin registration
* §4.2 — `REPO` source type, GitHub slug identity, stars signal, content hash
* §5.3 — `BaseSource` interface and HTTP/retry/error handling
* §5.4 — source-level normalization
* §5.5 — GitHub source authority
* §5.15 — `github_trending: SourceConfig` and optional GitHub token
* §6 — mandated source file path
* §8 — Phase 1 source implementation scope

## Files Changed

| File | Reason |
|------|--------|
| `arip/sources/github_trending.py` | NEW — GitHub Trending source plugin |
| `tests/unit/sources/test_github_trending.py` | NEW — GitHub Trending unit tests |
| `arip/sources/__init__.py` | MODIFIED — explicit plugin registration |

## Validation

* Pytest: **450 / 450 passed**
* Batch 5 Ruff check: **PASS**
* Configuration validation: **PASS**
* SDS compliance reviewed
* Architecture review completed
* Test review completed
* No new dependency introduced
* No unrelated files included in the Batch 5 commit

## Git

Commit:

`d2eb48c`

Message:

`feat(batch5): add GitHub Trending source`

## Next

Batch 6

* PapersWithCode Source

Prerequisites:

* Batch 5 committed and pushed
* Working tree clean

---

# Batch 6 – Papers With Code (DEFERRED)

## Decision
Deferred. Old service (paperswithcode.com) closed on 2025-07-24; Successor service
(paperswithcode.co, Hugging Face) does not publish a documented open programmatic interface.
Only machine-readable surfaces: sitemap containing only URLs and
static archive with no interaction metrics (huggingface.co/pwc-archive).

## Result
- `papers_with_code` DEFINED but NOT APPLIED, `enabled: false`
- Number of active resources: 5
- Number of tests unchanged: 450
- Next: Batch 7 (Integration), with 5 resources

## SDS References

* §1.2 — `papers_with_code` remains declared but unregistered
* §5.5 — PwC source authority 0.75 retained in config
* §5.15 — `papers_with_code: SourceConfig` retained, `enabled: false`
* §8 L1494 / L1509 — Phase 2 gates unmeetable until this source returns

## Technical Debt

See TECHNICAL_DEBT.MD — TD-009 added by this decision.

## Git

Commit:

`30f4e20`

Message:

`docs(batch6): defer Papers With Code source; no public API available`

## Next

Batch 7

* Integration
---

# Batch 7 – Integration (Collection Path)

## Summary

Implemented the collection path required to evaluate the Phase 2 quality gate, per the scope
defined by SDS §8.2. Batches 1–6 delivered the source plugins; Batch 7 delivers the pipeline that
drives them and persists their output. This is the first batch in which any source's `normalize()`
output reaches the database.

Phase 1 analysis established that SDS Phase 1 (the walking skeleton) had been skipped entirely —
`PipelineOrchestrator` was a stub and no stage existed — and that "Integration" had never been
defined anywhere. Scope option A2 was approved: orchestrator, collection stage, `pipeline_runs`
concurrency guard, and per-run `SourceHealth` logging. The remaining Phase 1 stages are later
batches.

## Implemented

* Added `RawPayloadRepository` (`arip/db/repositories/raw_payloads.py`) — owner of
  `raw_source_payloads` per SDS §5.14.1
* Added `PipelineRunRepository` (`arip/db/repositories/pipeline_runs.py`) — owner of
  `pipeline_runs`, including the §4.6 startup reconciliation
* Added `CollectStage` (`arip/pipeline/stages/collect.py`) — fetch → normalize → exact
  deduplicate → persist
* Replaced the `PipelineOrchestrator` Phase 0 stub with a working `run_once()`
* Wired `SourceRegistry` and `PipelineOrchestrator` into `container.py`
* Replaced the `__main__.py` Phase 0 stub so `python -m arip run` executes a real run
* Implemented `content_hash` exact deduplication against the database (Phase 2 deliverable —
  the hash existed since Batch 1 but was never checked)
* Implemented per-run `SourceHealth` logging (Phase 2 deliverable — `health_check()` existed on
  all five sources but nothing called it)
* Fixed the stale `ItemRepository.create()` docstring that listed `raw_payload` as a required key
* Forced UTF-8 on stdout and stderr in `__main__.py` — piping `arip run` on Windows raised
  `UnicodeEncodeError` after a successful run, turning a completed pipeline into a non-zero exit
* Added 82 unit tests

## Decisions

Three judgement calls were required that the SDS does not settle. None has a home in the SDS or
the debt register, so they are recorded here.

* **Three session scopes in `run_once()`, not one.** SDS §5.14 wraps each stage in a single
  `session_scope()`, which rolls back on exception. Sharing that scope with the run bookkeeping
  would roll back the row recording that the run failed. `run_once()` therefore uses three scopes:
  open the run, run the stage, close the run. The run row is bookkeeping, not a stage, so §5.14 is
  upheld rather than bent. A side effect is correct: a hard process kill mid-stage leaves the row
  in RUNNING, which is exactly the state the §4.6 guard reconciles.

* **Source health logging lives in the orchestrator, not the registry.** SDS §5.2 lists "Report
  source health for logging" as a `SourceRegistry` responsibility, but §5.2's declared public
  interface contains only `get_active_sources()` and `get_source()` — there is no method for it.
  Adding one would extend a published interface; the orchestrator also holds the `run_id` that
  §5.16 requires on every log line, which the registry does not. Implemented as
  `PipelineOrchestrator._log_source_health`.

* **The §5.2 responsibility-versus-interface contradiction is left unresolved in the SDS.** §5.2
  assigns a responsibility for which it declares no method. Batch 7 works around it rather than
  amending the SDS, because the workaround costs nothing and the amendment would touch a Batch 1
  interface for no functional gain. Recorded here so a future reader does not mistake the
  placement for an oversight.

Additional derived decisions, smaller in scope:

* `CollectStage._is_already_collected()` checks `(source_id, external_id)` in addition to
  `content_hash`, because a source revising an item's title changes the hash and would otherwise
  hit the `UNIQUE(source_id, external_id)` constraint declared in §4.2.
* The normalization-failure path computes `content_hash` with an empty title, since the §4.2
  formula requires one and normalization never produced it. The value stays deterministic and
  unique per `(source_id, external_id)`.
* `CollectStage` does not apply `pipeline.max_items_per_run`; its enforcement point is a §9.2
  deferred decision.
* The §3.3 normalization retry policy is not implemented. Without the §4.7 replay capability an
  item left in COLLECTED is re-fetched and then dedup-skipped, so the literal SDS text produces an
  item that silently never progresses. Deferred in §9.2.

## SDS References

* §3.3 — `COLLECTED → FAILED`, `failed_at_stage='NORMALIZATION'`
* §3.4 / AD-03 — `StateMachine.transition()` as sole status mutator
* §4.2 — `content_hash` formula; UNIQUE constraints; column types
* §4.6 — `pipeline_runs` concurrency guard
* §4.7 — `raw_source_payloads` written once per item
* §5.2 — registry failure policy; source health responsibility
* §5.3 — source failure modes
* §5.14 / §5.14.1 — repositories; session per unit of work
* §5.16 — structured logging with bound context
* §6 — mandated file paths for stages and repositories
* §8.1 — Phase 2 completion with a deferred source
* §8.2 — batch/phase mapping and Batch 7 scope
* §8.3 — corrected Phase 2 gate items
* §9.2 — deferred decisions: `max_items_per_run`, normalization retry

## Files Changed

| File | Reason |
|------|--------|
| `arip/db/repositories/raw_payloads.py` | NEW — `RawPayloadRepository` (§5.14.1) |
| `arip/db/repositories/pipeline_runs.py` | NEW — `PipelineRunRepository` (§5.14.1, §4.6) |
| `arip/pipeline/stages/__init__.py` | NEW — stages package marker (§6) |
| `arip/pipeline/stages/collect.py` | NEW — `CollectStage` (§6, §8.2) |
| `arip/pipeline/orchestrator.py` | MODIFIED — Phase 0 stub replaced with `run_once()` |
| `arip/container.py` | MODIFIED — `SourceRegistry` and `PipelineOrchestrator` wired in |
| `arip/__main__.py` | MODIFIED — Phase 0 stub replaced with a real run; stdout/stderr forced to UTF-8 |
| `arip/db/repositories/items.py` | MODIFIED — stale `create()` docstring corrected (TD-011) |
| `tests/unit/test_new_repositories.py` | NEW — 30 repository tests |
| `tests/unit/pipeline/__init__.py` | NEW — test package marker |
| `tests/unit/pipeline/test_collect.py` | NEW — 31 `CollectStage` tests |
| `tests/unit/pipeline/test_orchestrator.py` | NEW — 21 orchestrator tests |

No configuration schema change. No new dependency. No source plugin modified.

## Technical Debt

No new technical debt introduced.

Newly exposed and recorded separately: TD-013 (`NormalizedItem` types do not mirror column types;
`_item_columns()` is the only translation point), TD-014 (fresh-checkout bootstrap: missing
`data/` directory and unmigrated database), and TD-015 (concurrent runs corrupt run bookkeeping).

## Validation

* Pytest: **532 / 532 passed** (450 pre-existing unchanged + 82 new)
* Ruff: 13 pre-existing W292/W293 errors (TD-002), no new errors
* Configuration validation: PASS
* Live verification: 250 items collected from all five active sources, run COMPLETED; second run
  collected 0 new items with the count held at 250, confirming exact deduplication against a real
  database
* §4.6 guard verified against a real SQLite file by injecting a RUNNING row and confirming
  reconciliation to FAILED on the next run
* G4 verified end to end against a real database: setting `github_trending.enabled: false`
  produced a run with four sources and zero rows carrying that `source_id`
* Piped CLI output verified: `arip run` exits 0 when stdout is redirected
* SDS compliance reviewed; architecture review completed; test review completed

## Phase 2 Quality Gate

All five gate items are met, as governed by §8.1 and §8.3:

* **G1** — five registered sources fetch and normalize real data (250 items, live)
* **G2** — `SourceRegistry` loads only enabled sources
* **G3** — exact duplicates discarded before insertion; second run added 0
* **G4** — verified end to end: `github_trending` set to `enabled: false`, fresh database, run
  produced four sources and no rows for that source
* **G5** — a source failure yields an empty list and the run continues; a normalization failure
  marks that item FAILED and collection continues

**Phase 2 is complete.**

## Git

Commits:

`8b2a24a` — `docs(sds): add 5.14.1, 8.1-8.3, 9.2 deferred decision; add TD-010-012`
`5fd843d` — `feat(batch7): add RawPayloadRepository and PipelineRunRepository`
`7d16ba9` — `feat(batch7): add CollectStage`
`ee8fabc` — `docs: defer SDS 3.3 normalization retry; add TD-013`
`8c0a80b` — `feat(batch7): implement PipelineOrchestrator.run_once and wire the CLI`

## Next

Batch 8

* RankStage — the next SDS Phase 1 stage per §8.2

Prerequisites:

* Batch 7 committed and pushed
* Working tree clean
* Batch 8 scope defined before implementation — "the next stage" is not a specification, and the
  same Phase 1 analysis that Batch 7 required applies again

---

# Batch 8 – Ranking (Scorer and RankStage)

## Summary

Implemented the ranking half of SDS Phase 3: the four-signal composite `Scorer` and the `RankStage`
that applies `ranking.min_score`. This is the first batch in which items are evaluated rather than
merely collected, and the first in which the frozen ranking weights produce a visible outcome.

Phase 1 analysis found that the SDS did not determine Batch 8's scope. §8 Phase 1 lists
`RankStage (stub: score = 1.0 for all items)`; §8 Phase 3 lists a real `Scorer`. A stub would have
satisfied no quality gate in any phase — Phase 1's needs every stage through to ARCHIVED, Phase 3's
needs real signals — and Phase 1's stated purpose, proving the orchestration skeleton, was already
met by Batch 7 against live data. Scope option B was approved: build the real thing once, and close
Phase 1 by amendment rather than build stubs whose only future is deletion.

## Implemented

* Added `Scorer` (`arip/ranking/scorer.py`) — recency, source authority, engagement and topic
  relevance, weighted per `config.ranking.weights`
* Added `RankStage` (`arip/pipeline/stages/rank.py`) — `COLLECTED → RANKED` / `FILTERED`
* Added `recency_k: float = 0.15` to `RankingSettings` and surfaced it in `config/settings.yaml`
* Wired `Scorer` into `container.py` and `RankStage` into `PipelineOrchestrator.run_once()`
* `CollectStage` now stamps `normalized_at`, a column previously written by no code in the project
* Added 92 unit tests

## Decisions

Three judgement calls the SDS does not settle. None has a home in the SDS or the debt register, so
they are recorded here.

* **`Scorer` returns; `RankStage` decides.** §5.5 lists "Filter items below threshold" among the
  ranking responsibilities, which could have put `min_score` inside the scorer. It is in the stage
  instead. The scorer computes and returns `(score, breakdown)` with no knowledge of the threshold;
  the stage compares and transitions. This is why `tests/unit/test_scorer.py` needs no database at
  all — 63 tests of pure arithmetic — and why the threshold can be changed without touching scoring
  logic.
* **Scoring is batch-scoped, with no single-item public method.** The engagement signal is a
  percentile within the current run (§5.5), which is undefined for one item in isolation. Rather
  than offer a `score(item)` that silently means something different from `score_batch([item])`,
  `score_batch` is the only public entry point. §5.5's `(score, breakdown)` return shape is
  preserved per item.
* **The orchestrator receives collaborators, never a settings object.** `RankStage` needs a
  `Scorer`, which needs the whole `RankingSettings`. Rather than thread `AppSettings` into
  `PipelineOrchestrator` — which would let every future stage reach for whatever config it liked —
  `container.py` builds the `Scorer` and passes it in already constructed, alongside a bare
  `min_score: float`. This is the pattern Batch 7 established for `SourceRegistry`, applied a
  second time rather than a new one invented. The cost is a mixed-granularity constructor: a
  constructed object beside a bare float.

Additional derived decisions, smaller in scope:

* Items whose source exposes no engagement metric (`arxiv`) score 0.0 **and are excluded from
  cohort statistics**. Counting them as zeros would let a metric-less source inflate the
  percentiles of every other source sharing its `source_type`.
* A cohort of one scores engagement 1.0 (§5.5.1); a cohort tied at one value scores 0.0 for all
  members. The asymmetry is deliberate — see TD-017.
* `_filter()` persists `importance_score` only, per §3.5. The breakdown is logged at INFO on
  `item_filtered` so the reason an item fell short stays recoverable from the run log.

## Guidance for the embedding stage

**`signal_breakdown` must be read, merged and re-written — never overwritten.**

`RankStage` is now the first writer of `items.signal_breakdown`, storing the four ranking signals as
JSON. SDS §5.5 states that the ANN distance to the nearest neighbour is *also* stored in that
column ("stored in `items.signal_breakdown` but is not used in the ranking score"). The stage that
computes it must load the existing JSON, add its key, and write the merged object back. A plain
`json.dumps({"novelty": d})` would silently discard the four ranking signals for every item, with
no error and no failing test.

`ItemRepository.get_all_with_embeddings()` also already exists and is currently dead code — it was
written for the §5.7 startup reconciliation query and is waiting for its caller. Verified in Batch
8: the only references to it in the tree are its definition and one unit test.

## SDS References

* §3.3 — `COLLECTED → RANKED` / `FILTERED` actions and guards
* §3.4 / AD-03 — `StateMachine.transition()` as sole status mutator
* §3.5 — `COLLECTED → FILTERED` sets `importance_score` only
* §4.2 — `importance_score` [0.0–1.0]; `signal_breakdown` TEXT (JSON)
* §5.5 — the four signals, weights, and failure modes
* §5.5.1 — engagement metric per source, single-item cohort, topic match text
* §5.14 — repositories; session per unit of work
* §5.15.1 — `recency_k` configuration field
* §5.16 — structured logging with bound context
* §6 — mandated file paths for the scorer and the stage
* §8.2 — batch/phase mapping
* §8.4 — Phase 1 stub stages superseded; Phase 1 closed
* §8.5 — `COLLECTED` fan-out across two stages; `normalized_at` ownership
* §9.1 AD-19 — novelty is not a ranking signal
* §9.2 — deferred: `max_items_per_run` enforcement point, normalization retry

## Files Changed

| File | Reason |
|------|--------|
| `arip/ranking/__init__.py` | NEW — package marker (§6) |
| `arip/ranking/scorer.py` | NEW — `Scorer` (§5.5, §5.5.1) |
| `arip/pipeline/stages/rank.py` | NEW — `RankStage` (§6, §8.5) |
| `arip/config.py` | MODIFIED — `recency_k` field (§5.15.1) |
| `config/settings.yaml` | MODIFIED — `recency_k` surfaced |
| `arip/pipeline/stages/collect.py` | MODIFIED — stamps `normalized_at` (§8.5) |
| `arip/pipeline/orchestrator.py` | MODIFIED — `_rank()` and the constructor's scorer/min_score |
| `arip/container.py` | MODIFIED — builds `Scorer`, wires it into the orchestrator |
| `tests/unit/test_scorer.py` | NEW — 63 scorer tests |
| `tests/unit/pipeline/test_rank.py` | NEW — 21 stage tests |
| `tests/unit/pipeline/test_orchestrator.py` | MODIFIED — constructor sites; 6 ranking tests |
| `tests/unit/pipeline/test_collect.py` | MODIFIED — 2 `normalized_at` tests |

No new dependency. No configuration schema change beyond the amended `recency_k`. No source plugin
modified.

## Technical Debt

No new technical debt introduced.

Recorded separately: TD-016 (ArXiv ages out without an engagement metric), TD-017 (all-equal
cohorts score 0.0), and TD-018 (recency measures creation age, not activity — confirmed on live
data as the driver behind `huggingface_spaces` filtering).

## Validation

* Pytest: **624 / 624 passed** (532 pre-existing unchanged + 92 new)
* Ruff: 13 pre-existing W292/W293 errors (TD-002), no new errors
* Configuration validation: PASS
* Coverage: `scorer.py`, `rank.py` and `orchestrator.py` all at 100%
* Live verification: 250 items collected from five sources, **183 RANKED / 67 FILTERED**, zero left
  in `COLLECTED`; all 67 filtered rows carry a NULL `signal_breakdown`, confirming the §3.5
  narrowing on real data
* Per-source mean scores: `huggingface_papers` 0.608, `github_trending` 0.495, `arxiv` 0.482,
  `huggingface_models` 0.356, `huggingface_spaces` 0.294

## Next

Batch 9

* Embeddings and semantic deduplication — the remaining half of SDS Phase 3

Prerequisites:

* Batch 8 committed and pushed
* Working tree clean
* Batch 9 scope defined before implementation, per the §8.2 precedent
* Two new dependencies to be reviewed before adoption: `sentence-transformers`, `usearch`
* The `signal_breakdown` merge requirement above must be honoured by `EmbedStage`

---

# Batch 9 – Embeddings and Semantic Deduplication

## Summary

Phase 3 complete. Embedding backends, the ANN deduplicator, and the EmbedStage
that drives them. The Phase 3 quality gate is fully closed: Batch 8 closed gate
items 1, 2, 5 and 6; this batch closes 3 and 4 with production evidence.

Delivered in four stages: dependencies, embedding backends, SemanticDeduplicator,
EmbedStage and wiring.

## Implemented

- arip/backends/__init__.py, arip/backends/embeddings/{__init__,registry,
  stub_backend,sentence_transformers_backend}.py
- arip/dedup/{__init__,semantic}.py
- arip/pipeline/stages/embed.py
- pyproject.toml: [project.optional-dependencies] embedding
- Modified: arip/interfaces.py (two additive Phase 0 changes),
  arip/pipeline/orchestrator.py, arip/container.py
- Tests: tests/unit/backends/test_embeddings.py (41),
  tests/unit/dedup/test_semantic.py (37),
  tests/unit/pipeline/test_embed.py (30),
  tests/unit/pipeline/test_orchestrator.py (+7)

## Decisions

Recorded in full in project_log/batches/BATCH-09-DECISIONS.md. In brief:

- A1  embed() returns np.ndarray. The Phase 0 ABC changed because nothing
      implemented BaseEmbedder yet — the only moment at which that was free.
- A2  Check first, add after. SDS 5.7 governs over 3.3. The other reading makes
      every item its own duplicate at similarity 1.0 and destroys the run.
- A7  usearch is NOT pure Python (measured: compiled extension modules). The
      SDS's stated rationale is wrong; its conclusion stands. Not amended.
- A9  Novelty is merged into signal_breakdown, never overwritten, and is not a
      ranking signal (AD-19).
- Write order: the database commits before save_index(). An index entry for a
      row the database never recorded is the one divergence reconciliation
      cannot repair.
- Dependencies: sentence-transformers 6.0.1 and usearch 2.26.2, chosen together.
      The recorded 3.0.1 pin was kept only for transformers 4.43 compatibility,
      and that was measured false — 3.0.1 resolves against transformers 4.57.

## Defects found and fixed within the batch

- Stage 2: StubEmbedder recorded itself as the real model. The registry passes
  config.model_name to every backend, so the stub's default never applied and a
  stub run wrote embedding_model_name = "all-MiniLM-L6-v2". SDS 5.7's
  reconciliation selects on embedding_computed_at alone and cannot detect that.
  Fixed by prefixing: model_name returns "stub:<model>". The test that should
  have caught it asserted on a directly-constructed StubEmbedder — the one path
  production never takes.
- Stage 3: the threshold-boundary test passed under both >= and >, because
  float32 puts the constructed 0.92 vector at 0.9200000017881393. Replaced with
  a threshold of 1.0 against an identical vector, the only exact equality
  available. Found by mutation, not by reading.
- Stage 4: the write-order test passed with save_index() moved inside the
  session scope, because in-memory SQLite shares one connection across sessions.
  Rebuilt on a file-backed database.

## SDS References

5.6, 5.7, 3.3 (RANKED->EMBEDDED, RANKED->FAILED, EMBEDDED->ENRICHED,
EMBEDDED->DUPLICATE), 5.5 (novelty), 5.14, 5.15, 5.16, 1.2, 11, AD-02, AD-03,
AD-06, AD-11, AD-19, D-004, D-005.

## Technical Debt

TD-019 (Stage 1, stale llm pin line), TD-020 (HF Models semantic false
positives), TD-021 (usearch accepts NaN vectors silently). TD-018 confirmed in
production data.

## Validation

739 passed with the embedding extra; 661 passed, 2 skipped without it — the two
skips each stand for a whole module.
13 ruff errors, all pre-existing W292/W293 (TD-002), unchanged.
100% statement coverage on every module this batch added.
Eight mutations run; each failed only the tests that claim to protect it.

## Live run

399 items: 306 ENRICHED, 76 FILTERED, 17 DUPLICATE, zero left in RANKED.
323 embedded = 306 + 17; the index holds 306 — duplicates are never indexed.
ANN index 515,484 bytes, 306 vectors, written after the commit.
13 of 17 duplicates cross-source, every one huggingface_papers matched to arxiv.
200 of 200 sampled rows carry all five signal_breakdown keys — the read-merge-
write defect warned about since Batch 8 is absent in production.
Four false positives, all huggingface_models — see TD-020.

## Phase 3 Quality Gate

CLOSED. Six actionable items met; the "NOT YET" constraint holds.

## Next

Batch 10

* Content generation with a local LLM (SDS Phase 4)

Prerequisites:

* Batch 9 committed and pushed
* Working tree clean
* TD-020 decided before generation begins — Phase 4 feeds this pool to the LLM
* TD-019: the commented llm pin line re-pinned before it is uncommented


---

# Batch 10 – Ranking Calibration

## Scope decision (2026-10-25)

Option (b), reduced scope, chosen over the full calibration.

In scope:

* Cheap cleanup: TD-002, TD-006 (decide), TD-008, TD-014
* TD-016: what a source with no engagement metric receives (SDS §5.5.1 amendment)
* TD-017: assessed in the same amendment if the analysis shows it belongs there
* Re-scoring path for the existing pool
* GitHub AI-topic filter: analysis question only; included if it needs no SDS
  amendment and fits in about half a working day

Deferred to after Phase 4: TD-003, TD-004, TD-005, TD-018.

Rationale, measured on the 306-item ENRICHED pool:

* Re-scored with arxiv engagement = 0.5, the top 50 changes from
  35 hf_papers + 15 github (10 with zero topic match) + 0 arxiv
  to 21 hf_papers + 26 arxiv + 3 github (1 with zero topic match).
* huggingface_models and huggingface_spaces rank 104th at best and reach the
  top 50 in no scenario, so TD-003/004/005/018 do not change the near-term digest.
* Measured pace, Batches 7-9: about one working day per stage.
  Option (b) is 4-5 working days, option (a) 7-9.

Findings recorded during scoping:

* `github_trending._build_query()` returns only `created:>DATE`; there is no
  AI-topic filter. 70 of 83 github items in the pool have a topic score of 0.
* The module docstring of `arip/sources/github_trending.py` quotes an
  "SDS §5.3.1" rule on acquisition semantics that does not appear in
  `docs/frozen_sds.md/frozen_sds.md`. §5.3.1 in the frozen SDS is the
  secret-management exception.

Next: Batch 10 PRE-CODE ANALYSIS, then Batch 11 = SDS Phase 4.

## Rulings (2026-10-25, on the PRE-CODE analysis)

- A1/A3: TD-016 option (c), fixed engagement value 0.35 for declared metric-less
  sources, via a new SDS amendment §5.5.2 (text approved verbatim before it is applied).
  Floor 0.335 < min_score 0.35: age-out survives (~day 19 without topic match).
  Simulated top 50 (ENRICHED, 306): 30 HF papers + 13 arxiv + 7 GitHub.
- A2: explicit named set, module constant; only arxiv. Unknown sources stay 0.0.
- A4: TD-017 no behaviour change; amendment records it as considered and not changed.
- A6: re-score via a fresh DB and one live run. arip.db, -wal, -shm and
  ann_index.usearch archived together. Before/after computed read-only from the archive.
- A7: GitHub AI filter deferred (TD-022). Live check 2026-10-25: OR between topic:
  qualifiers -> HTTP 422; OR between bare keywords works (llm 13,699 + diffusion 475
  -> 14,146). Wrong "§5.3.1" citations corrected in Stage 1, comments only.
- A8: ruff format adopted as standalone Stage 1b, before any logic stage.
- A8b: "Decision 001-005" kept as the historical register; new decisions continue at D-007.
- A9: TD-014 documentation only (mkdir data logs before alembic upgrade head).

## Ruling change (2026-10-25, Stage 3 PRE-CODE)

- R1: the TD-016 declared value is 0.24, superseding 0.35 above. At 0.35 an
  arxiv item with one topic match has floor 0.385 and never ages out (59% of
  the pool). At 0.24 the floors are 0.2965 / 0.3465 / 0.3965 for 0 / 1 / 2
  matches; items with at most one match (67%) still age out (day 11 / day 29).
  Same simulated top 50 as 0.35: 13 arxiv + 30 HF papers + 7 GitHub.
- Stage 2 "before" measurement (production snapshot, ENRICHED 306) matches the
  reviewer's figures. arxiv FILTERED = 0, so in this pool the change affects
  ordering only. Ties at the top-50 cutoff (same-day arxiv items score
  identically). GitHub items with topics: 29 of 83 (34.9%).

## Delivery

Five stages and one decision commit, 5026ead → 22a4b9d.

| Stage | Content | Commit |
|---|---|---|
| 1 | Cleanup: TD-002 (`ruff check --fix`, whitespace only), TD-008 (`.env.example` Search API limits), TD-014 (README Setup section), and the non-existent "SDS §5.3.1" quotations in `github_trending.py` and its tests replaced with real citations (docstrings and comments only; syntax trees otherwise identical) | ac2de6d |
| 1b | `ruff format` adopted: 27 files; 7 adjacent-literal pairs merged by hand first; syntax-tree proof with docstrings normalised (one file differs in docstring whitespace only) | 93ed3cf |
| — | D-007: `ruff format --check` added to the gate | 99100cc |
| 2 | `tools/measure_ranking_pool.py` (new): read-only snapshot + measurement | 92c0d2f |
| 3 | Commit 1: split `test_metricless_source_is_excluded_from_cohort_statistics`, no behaviour change. Commit 2: SDS §5.5.2 (85 lines, additions only; block SHA-256 e9f5db39…), `METRICLESS_SOURCES = {"arxiv"}`, `METRICLESS_ENGAGEMENT = 0.24`, changed and new tests | 01c5ef3, 3ddc6fd |
| 4 | Tool reads the declared value from `arip.ranking.scorer`; declared-value check; corrected FILTERED projection; stored-baseline comparison; fresh DB and one live run | 22a4b9d |

Rulings for every stage are recorded in `project_log/batches/BATCH-10-DECISIONS.md`.

## SDS

One amendment: §5.5.2 "Engagement for a Source Without an Engagement Metric", inserted after
§5.5.1. It amends the §5.5 Engagement row and the §5.5.1 "absent, NULL, or missing its key"
sentence; both original texts are left in place. No §9.1 decision is altered. No other SDS text
changed.

## Validation

* pytest 739 → 740 (Stage 3 commit 1) → **750** (Stage 3 commit 2)
* `ruff check`: 13 → **0**; `ruff format --check`: 28 files → **0** (69 formatted)
* `check-config` valid at every stage
* Stage 3:
  * The 75-test must-not-change set passes on both the old and the new scorer.
  * The 15 changed or new tests fail individually on the old scorer.
  * Mutations M1–M9 each failed exactly the predicted tests. M4 (0.24 → 0.25) also flips the
    one-match floor across min_score, which confirms the boundary.
  * `scorer.py` coverage 100%.
* Tool check script (outside the repository): 36 checks, including breakages B1–B7

## Live run and measurement

Fresh database (archive in `%USERPROFILE%\arip-archive\batch10-before-2026-10-28`: arip.db,
an empty arip.db-wal, arip.db-shm, ann_index.usearch; hashes matched; an archive snapshot
reproduced the Stage 2 snapshot SHA-256 exactly). Pre-flight checks clean three times. One run:
"✓ Pipeline run 1 complete.", exit 0. The embedding model was not cached and was re-downloaded
during the run. Criteria S1–S9 all pass.

| | Before: archived pool, previous rule | After: fresh DB, one run, §5.5.2 |
|---|---|---|
| Snapshot SHA-256 | 0024eb7f… | 7a7d6541…5103 |
| Runs that built it | ≥ 2 (arxiv 100 = 2 × 50) | 1 |
| Rows | 399 | 250 (50 per source) |
| ENRICHED | 306: arxiv 100, github 83, hf_models 24, hf_papers 83, hf_spaces 16 | 179: arxiv 50, github 46, hf_models 24, hf_papers 43, hf_spaces 16 |
| FILTERED | 76: spaces 34, models 25, github 13, hf_papers 4 | 63: spaces 34, models 23, github 4, hf_papers 2 |
| DUPLICATE | 17 | 8: hf_papers 5, hf_models 3 |
| arxiv FILTERED | 0 | 0 |
| arxiv stored engagement | 0.0 | 0.24 × 50 (rule detected: §5.5.2) |
| Integrity (stored score = breakdown × weights) | OK | OK, max diff 0.0 |
| Stored top 50, arxiv / github / hf_papers | 0 / 15 / 35 | 15 / 12 / 23 |
| Same items under the other rule | 13 / 7 / 30 (at 0.24) | 5 / 17 / 28 (at 0.00) |
| Ties at the top-50 cutoff | ranks 50/51 tie at 0.6509 (v = 0.35); 20 rows tie (v = 0.40, 0.50) | ranks 50/51 tie at 0.5906 |
| GitHub ENRICHED items with topics | 29 / 83 (34.9%); top: ai-agents 6 | 20 / 46 (43.5%); top: claude-code 7, codex 5, agent-skills 4, cursor 3 |

Comparisons of the same items are made only within one database, under two rules. Across the
two databases only statistics are compared: different items, a different week, one run against
at least two.

## Findings

* **TD-016 changes ordering, not admission.** No arxiv item was FILTERED in either pool. On the
  fresh pool the declared value puts 15 arxiv items in the top 50, against 5 under the previous
  rule on the same items.
* **Ties at the top-50 cutoff** occur in both pools; same-day arxiv items with identical
  breakdowns score identically. → TD-023.
* **`pipeline.max_items_per_run` is enforced nowhere.** One run produced 179 ENRICHED items. → TD-023.
* **GitHub composition.** The 7-day window is dominated by coding-agent tooling, plus items
  tagged "uncensored-ai"; 65.2% of GitHub items have topic score 0. Whether these are in scope
  for an AI-research digest is a product decision, not taken here. → TD-022.
* **TD-020 likely recurs.** 3 hf_models DUPLICATE rows appeared in the fresh run. The pairs were
  not inspected.
* **Snapshot hazard, confirmed by test.** A database-only copy taken while the WAL holds
  committed data silently omits that data. The tool's snapshot subcommand avoids it, and the
  fallback is documented in the tool.
* **Windows App Control** blocks pip-generated launcher .exe files. pytest and alembic are run as
  `python -m pytest` and `python -m alembic`; ruff.exe is unaffected. The README Setup section
  still says `alembic upgrade head`, which will likely fail on the target machine (alembic.exe
  is the same kind of pip launcher as the blocked pytest.exe; not tested).
* **Cosmetic:** under Windows PowerShell, `Tee-Object` shows "§" as "┬ğ". The tool writes UTF-8;
  PowerShell 5.1 decodes native output with the console code page. Setting
  `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8` first is the likely fix (NOT
  VERIFIED on the target machine). No debt recorded.
* **Reported in the pre-code analysis, not acted on.** The `alembic/env.py` docstring says the
  fallback is in-memory, but the code falls back to `data/arip.db`. `_ensure_runtime_dirs`
  hard-codes `data/`. README.md status is stale. Not registered as debt; the reviewer decides.

## Technical Debt

Removed: TD-002, TD-006, TD-008, TD-014, TD-016. Updated: TD-017 (the §5.5.2 reference) and
TD-022 (topic measurements). New: TD-023 (top-N tie-break; `max_items_per_run` enforced nowhere).

## Next

Batch 11 — SDS Phase 4, local LLM generation. Prerequisites:

* Batch 10 closure blocks applied; working tree clean.
* Phase 4 pre-code analysis, with scope defined per the §8.2 precedent.
* **TD-019**, Stage 1 alone: re-pin the commented `llm` extra as a whole, including a CUDA build
  of torch for Windows. Dependency change only, no code.
* **LLM model.** `config/settings.yaml` names `Qwen/Qwen2.5-7B-Instruct`; the 8 GB-VRAM plan is
  `Qwen2.5-3B-Instruct` (4-bit), per §7.1's 8 GB guidance. `model_name` is a config field, so no
  amendment is needed for the value. Decide the model, and whether §7.1 itself needs amending.
* **TD-020** decided before generation consumes the pool.
* **TD-023** decided before Phase 4 selects items: the cap's enforcement point (closing §9.2's
  deferral) and a deterministic tie-break.
* **TD-022**, recommended: decide whether GitHub items outside AI research (coding-agent tooling,
  "uncensored-ai") should reach generation.
* **Windows App Control:** every command written as `python -m …`. Correct the README Setup line
  to `python -m alembic upgrade head` in Stage 1.
* The LLM weights (several GB) are downloaded on first use; that run needs network access and
  disk space.

  
# Batch 11 – Local LLM Generation, SDS Phase 4 (in progress)

## Decisions before PRE-CODE (2026-10-29)

- LLM model: Qwen2.5-3B-Instruct, 4-bit (SDS §7.1, 8 GB guidance). Closed; not to be
  re-discussed. config/settings.yaml currently names Qwen2.5-7B-Instruct; changed in a
  Batch 11 stage. To be recorded as D-008.
- TD-020 (HF Models semantic false positives) is resolved in Batch 11.
- TD-023 tie-break, in principle: importance_score desc, then engagement desc, then
  topic desc, then published_date desc, then id asc. Exact ties exist between same-day
  arxiv items with identical breakdowns, so the last two keys are required.
- Vize demo (after ~2026-11-15) presents the Batch 10 state, tagged `batch10`.
  Every Batch 11 stage must keep `python -m arip run`, `tools/review_pool.py` and
  `tools/measure_ranking_pool.py` working.

## Rulings (2026-10-29, on the PRE-CODE analysis)

The analysis was accepted. Direction-setting rulings only:

* **A1** – direction (ii): a config switch, default off, so `python -m arip run` behaves exactly
  as today unless enabled. Name, location and the §5.15 amendment are ruled in Stage 8's PRE-CODE.
* **A22** – a separate venv for Batch 11, outside the repository, at
  `C:\Users\ASUS\venvs\arip-llm`. The demo venv `.venv` is never modified.
* **TD-020** – direction (b): exclude `huggingface_models` and `huggingface_spaces` from the
  semantic duplicate decision and from the index. Final after the Stage 2 measurement.
* **TD-023 (b)** – direction: enforce `pipeline.max_items_per_run` at generation selection. Final,
  with amendment text, after Stage 2.
* **A21** – project_log files: the user sends the current files; the implementer edits them and
  returns them in a zip with a manifest and a list of every removed line.
* **A23** – the model licence (`qwen-research`) is recorded in D-008's scope; ruled before Phase 6.
* **D-008** – draft approved as written; delivered for DECISIONS.md in Stage 5 together with the
  `settings.yaml` change.
* **Stage split 1–9** – approved as proposed.
* **A2–A20** – deferred to the PRE-CODE of the stage that needs each. Input only, not rulings:
  `batch11-ambiguities-dossier.md` (outside the repository, SHA-256 433cee64…e5d8, 2026-11-14).

## Stage 1 – Dependencies, TD-019 (2026-10-29 to 2026-11-16)

Commit 12bf3e5. Dependency and documentation change only; no code, no test change.

* `pyproject.toml`: the stale commented `llm` line replaced by a live extra, `torch==2.14.1`,
  `transformers==5.20.2`, `bitsandbytes==0.50.2`, `accelerate==1.15.0`, with the Windows install
  order in a comment. The leftover heading for the later extras now reads "Phase 5+".
* `README.md`: Setup line is `python -m alembic upgrade head`.
* `CURRENT_STATE.md`: the stale "306 ENRICHED" thermal note corrected (179; cap direction).
* Outside the repository: `check_llm_env.py` (SHA-256 fb70f842…00c7) and a PowerShell command
  sheet.

### Install (new venv `C:\Users\ASUS\venvs\arip-llm`, Python 3.11.9)

The demo venv `.venv` was not modified (ruling A22). torch 2.14.1+cu126, CUDA 12.6,
`torch.cuda.is_available()` True. The CUDA wheel was 2.6 GB from the PyTorch index at about
2.4 MB/s; PyPI downloads ran at only 20–60 kB/s. `pip check` clean. Gate in the new venv:
`ruff check` 0, `ruff format --check` 69 files formatted, `check-config` valid, pytest **750**.
`Qwen/Qwen2.5-3B-Instruct` downloaded to the Hugging Face cache.

### Environment finding: Windows Smart App Control

Smart App Control was on and blocked unsigned native libraries. usearch's compiled `.pyd`
(identical SHA-256 in both venvs) failed to load in **both** venvs, including the demo `.venv`,
where it had still loaded on 2026-11-14; `libbitsandbytes_cuda126.dll` failed in the new venv
(WinError 4551). The pip launcher .exe blocks recorded in Batch 10 as "Windows App Control" came
from the same feature. Why usearch stopped loading between 2026-11-14 and 2026-11-16 was not
determined. The user turned Smart App Control off on 2026-11-16; afterwards
`python -m pytest -q --no-cov` gives 750 passed in both venvs. The `python -m …` rule stays.
Tested fact for the demo: while Smart App Control was on, usearch's compiled module failed to
import in both venvs, and `libbitsandbytes_cuda126.dll` failed to load.

### Check results (as reported by the user, 2026-11-16)

Part 1 (no model): bitsandbytes CUDA backend, `libbitsandbytes_cuda126.dll`, NF4 packing, quant
type and forward-pass checks all pass.

Part 2 (`Qwen/Qwen2.5-3B-Instruct`, 4-bit NF4, Hub offline):

| Measurement (compute dtype bfloat16) | Value |
|---|---|
| Load time | 6.2 s |
| Linear4bit layers, quant type | 252, nf4 |
| `get_memory_footprint()` | 1917 MiB |
| VRAM allocated after load | 2095.9 MiB |
| Greedy generation | 30.8 tok/s, stop = eos, sensible text |
| `max_new_tokens=8` | stops as max_tokens |
| Same seed / different seed | reproducible / differs |
| Peak VRAM allocated by torch | 2134.8 MiB of 8188 MiB |
| nvidia-smi before / after load / after unload | 732 / 2989 / 895 MiB |

The same run with compute dtype float16 gave the same results at 29.4 tok/s.

One check failed in every run: "allocated 8.1 MiB, reserved 22.0 MiB after empty_cache" (part 1,
a 256×256 test layer) and "allocated 8.1 MiB, reserved 44.0 MiB" (part 2, the full model). The
check's limit is 16 MiB on each figure, so it failed on *reserved*, not on the 8.1 MiB. The
8.1 MiB is the same for a tiny layer and a 2 GB model, so it is not model memory. It is the
cuBLAS workspace that PyTorch keeps per process after the first matrix product
(2 × 4096 KiB + 8 × 16 KiB = 8.125 MiB); the reserved figure is the allocator segments that hold
it. Confirmed by a diagnostic on 2026-11-16 in the `arip-llm` venv: after one 64×64 matrix
product and `empty_cache()`, allocated / reserved = 8.125 / 20.0 MiB; after
`torch._C._cuda_clearCublasWorkspaces()` and `empty_cache()`, 0.0 / 0.0 MiB. The check script's
limit on reserved memory was too strict; the script was not changed. Consequence for
ruling A20 and Stage 5: a "VRAM released" assertion compares allocated memory against the value
before the model was loaded, with a small tolerance, and does not require reserved memory to be
zero.

Data for ruling A15 (Stage 5 PRE-CODE): bfloat16 30.8 tok/s against float16 29.4 tok/s; peak
2134.8 MiB of 8188 MiB. Double quantization was not measured.

TD-019 → Removed Debt. An ambiguity dossier for A2–A20 was prepared outside the repository
(`batch11-ambiguities-dossier.md`, SHA-256 433cee64…e5d8); its recommendations are input for the
stage PRE-CODEs, not rulings. Correction to it: the rule cited for A12 is in SDS §5.4, not §5.2.

## Stage 2 – Read-only measurements for TD-020 and TD-023

### Rulings (2026-11-16, on the Stage 2 PRE-CODE)

* **Q1** – one tool: `tools/measure_generation_pool.py`, with subcommands `dedup`, `selection`
  and `compare`.
* **Q2** – approved: a read-only snapshot of `data/arip.db` through the existing
  `tools/measure_ranking_pool.py snapshot` (SQLite backup API), as in Batch 10.
* **Q3** – the read-only helpers are copied into the new tool; `measure_ranking_pool.py` is not
  modified (the demo depends on it).
* **Q4** – NULL `published_date` in the tie-break: show both placements (first and last) and
  report whether it matters.
* **Q5** – the one-line embedding-text formula is repeated in the tool; the check script asserts
  that it equals the embed stage's output on fixtures.
* **Q6** – the TD-020 measurement runs in both venvs (`.venv`, then `arip-llm`), followed by
  `compare`.

### Delivered

* `tools/measure_generation_pool.py`, read-only, with `selection`, `dedup` and `compare`. First
  version SHA-256 d27cbeb2…c8dd; fixed version (stage 2b, below) SHA-256 db22a2d6…ec32.
  `tools/measure_ranking_pool.py` and `tools/review_pool.py` unchanged.
* Outside the repository: `check_measure_generation_pool.py` (stage 2b version SHA-256
  53a9f18f…f483) and a PowerShell command sheet. No application code and no test changed; pytest
  stays at 750.

### Windows finding: tied timestamps, and the fix (stage 2b)

On Windows the first version of the check script failed its dedup hand-value comparison and the
control check. Cause: the replay was ordered by `embedding_computed_at`, and on Windows those
values tied for items processed in quick succession (the made-up pool embeds ten items in a few
milliseconds). Among equal values the replay fell back to id order, which is not the order the
stage processed them in. Reproduced on Linux by setting every timestamp equal: the old tool then
mismatched 8 of 10 rows. The real pool was not affected: each real embedding takes longer than a
clock tick, so its timestamps were distinct and the first run reproduced 187/187.

Fix: the replay now uses the embedding stage's own query order, `collected_at` then `id`
(`EmbedStage.run` processes `ItemRepository.get_by_status(RANKED)`, which orders by
`collected_at` only). `embedding_computed_at` is used only to check that order; any pair embedded
in the opposite order is reported as a contradiction. The check script repeats its dedup hand
values on a copy with every timestamp equal and on one with a reversed pair, and two new
deliberate breakages are caught (B14 timestamp ordering, B15 contradiction check disabled).

Finding about the stage: SQL leaves the order among RANKED items with equal `collected_at`
undefined. That order decides which item of a near-duplicate pair survives. SQLite returned ties
in id order in a test (index on status, then a sort), which is not a guarantee. Fix ruled in R2.

### Results (2026-11-17)

* Check script on Windows (demo venv, Python 3.11.9): 59/59 PASS.
* Snapshot SHA-256 7a7d6541…5103, identical to the Batch 10 Stage 4 state, unchanged by every run.
* `selection`: 179 ENRICHED (arxiv 50, github_trending 46, huggingface_models 24,
  huggingface_papers 43, huggingface_spaces 16). No NULL in any field generation needs, so NULL
  date placement changes nothing. 60 rows in 9 `importance_score` tie groups; engagement
  separates 10; topic and published_date separate none; id decides the remaining 50 rows (4 groups
  of exact ties). Cutoff at 50: a 2-row tie, separated by engagement. Cutoff at 100: a 16-row tie,
  separated only by id. Pass 1 is arxiv 15, github_trending 12, huggingface_papers 23, identical
  to the id-only order and to the Batch 10 stored top 50. Draining the pool with no new items
  takes 4 passes; passes 2–4 hold items published as far back as 2022-03-02.
* `dedup`, both venvs: 187 embedded rows; replay reproduces 187/187; `embedding_computed_at` ties
  0; `collected_at` ties 98 rows in 29 groups; no order contradictions.
  * The 3 stored `huggingface_models` duplicates are size or version variants: Qwen/Qwen3-8B →
    Qwen/Qwen3-0.6B 0.9282; Qwen/Qwen3.5-4B → Qwen/Qwen3-0.6B 0.9463;
    google/gemma-4-26B-A4B-it → google/gemma-4-31B-it 0.9693. All 6 model–model pairs ≥ 0.92 are
    variants.
  * The 5 stored `huggingface_papers` → `arxiv` duplicates are all at 1.0000; the nearest
    non-duplicate between those two sources is 0.8030.
  * 0 cross-source pairs ≥ 0.92 involve `huggingface_models` or `huggingface_spaces`; their
    highest similarity to any other source is 0.5243 (github_trending × huggingface_models). No
    pair involving a Space reaches 0.85.
  * With both sources excluded: 8 stored duplicates → 5; the 3 model duplicates are the only
    changes.
* `compare`: 17,391 pairs; largest difference 0.000000; 0 pairs on different sides of 0.92. The
  two venvs embed identically.

### Rulings (2026-11-17, on the Stage 2 results)

* **R1** – TD-020: direction (b) is final. Exclude `huggingface_models` and
  `huggingface_spaces` from the semantic duplicate decision and from the ANN index. Basis: the 3
  stored model duplicates are variants; 0 cross-source pairs ≥ 0.92 involve an excluded source;
  real duplicates are at 1.0000 with the nearest non-duplicate at 0.803. Delivered in Stage 3 with
  SDS amendment §5.7.1, whose text the user approves verbatim before it is applied.
* **R2** – embed-stage order: a deterministic secondary order (id ascending) among RANKED items
  with equal `collected_at`, in Stage 3. Where it sits, and whether it needs a D-record or an
  amendment, is proposed in the Stage 3 PRE-CODE.
* **R3** – TD-023 (b): the cap at generation selection is final; the amendment closing §9.2's
  deferral is delivered in Stage 4. The tie-break order stays as ruled.
* **R4** – the backlog consequence of the cap is recorded as TD-024 (Phase 7); no action.

## Stage 3 – TD-020 and the embedding order (2026-11-17)

### Rulings (2026-11-17, on the Stage 3 PRE-CODE)

* **P1** (a) – an excluded item's novelty is computed with `nearest()`, as for any item.
* **P2** (i) – reconciliation removes excluded vectors from an existing index;
  `SemanticDeduplicator.remove(item_id) -> bool` added.
* **P3** – the secondary order goes into `ItemRepository.get_by_status()`: `collected_at`, then
  `id`. Recorded as D-009.
* **P4** – D-008 (as approved on 2026-10-29) and D-009 delivered together at this closure, in that
  order; the `settings.yaml` model change stays in Stage 5.
* **P5** – the 2026-10-29 decision stands: the vize demo on 2026-11-27 shows the Batch 10 state
  exactly. Stage 3 is committed on `main` as normal; every rehearsal and the demo run from the tag
  (`git switch --detach batch10`, then `git switch main`). No live demo-check run in this stage;
  its verification is the test suite and the mutations.
* **P6** – the 3 DUPLICATE rows in `data/arip.db` are not changed.
* SDS §5.7.1 text approved verbatim, with points 4 and 5 as above.

### Delivered

* `arip/dedup/semantic.py` – `SEMANTIC_DEDUP_EXCLUDED_SOURCES` (`huggingface_models`,
  `huggingface_spaces`, keyed by `source_id`) and `remove()`.
* `arip/pipeline/stages/embed.py` – an excluded item is embedded and gets its novelty from
  `nearest()`, then goes `EMBEDDED → ENRICHED` without `is_duplicate()` or `add()`; it logs
  `semantic_dedup_skipped_excluded_source` (INFO, item id and source id), and
  `embed_stage_completed` carries `dedup_skipped_excluded_source`. Reconciliation leaves
  excluded items out and removes any an older index still holds (`removed_excluded_source`).
* `arip/db/repositories/items.py` – `get_by_status()` orders by `collected_at, id` (D-009).
* `docs/frozen_sds.md/frozen_sds.md` – §5.7.1 inserted after §5.7's Testing Strategy;
  `git diff --numstat` 29 added, 0 deleted.
* Tests: `tests/unit/pipeline/test_embed_excluded_sources.py` (T1–T8, T9 with doubles, T10),
  `tests/unit/dedup/test_semantic_excluded.py` (T9 against a real usearch index file through save
  and reload, T11–T13), and T14 in `tests/unit/test_repositories.py`. T14 also checks the
  generated SQL, because SQLite returns tied rows in id order even without the key.

### Verification

* Outside the repository, `stage3_verify.py` (SHA-256 fd08c87c…82fc): 18/18 PASS.
  `test_embed.py` (30 tests) and `test_semantic.py` (33 tests) byte-identical; in
  `test_repositories.py` all 21 existing functions identical by syntax tree, change an insertion
  only. Full suite 765 passed; 683 passed and 3 skipped without the `embedding` extra.
* Mutations M1–M11, full suite each; the failing set equalled the predicted set every time:
  guard removed; excluded items indexed; guard keyed on `source_type`; `huggingface_papers` added
  to the set; `huggingface_spaces` dropped; reconciliation re-adds; reconciliation does not
  remove; `remove()` a no-op; excluded novelty fixed at 1.0; `id` dropped from the order; `id`
  descending.
* On the user's machine: all 7 file hashes matched; `git diff --numstat` as stated
  (`frozen_sds.md` 29/0); 765 passed; `ruff check` clean; 71 files formatted; `check-config`
  valid. The reviewer compared the inserted §5.7.1 text line by line with the approved text:
  identical, plus the separating blank line. Committed and pushed.
* Line-ending finding: the user's working-tree `arip/dedup/semantic.py` was LF
  (`git ls-files --eol`: `i/lf w/lf`), content identical to HEAD, so its pre-change hash
  differed from the one delivered; the zip replaced it with the CRLF version.

TD-020 → Removed Debt. D-008 and D-009 added to DECISIONS.md. TD-025 recorded: the
human-relevance evaluation is not yet done and is needed before calibration decisions and before
Phase 6. The project log and `batches/BATCH-10-DECISIONS.md` were searched for a planned human
evaluation (a 26-item scoring, a blind expert ranking, a `yayinlanmali_mi` column): none is
recorded as planned, deferred or dropped. `tools/review_pool.py` writes no such column.

Note: `tools/review_pool.py` prints that it wrote `enriched_pool.csv`, but it writes only
`enriched_pool.html`; no code change before the vize.

## Stage 3b – Human-relevance evaluation (2026-11-17 to 2026-11-18)

### Rulings (2026-11-17, on the evaluation PRE-CODE)

* **E1** – a local HTML form that saves `ratings.csv`.
* **E2** – ENRICHED ranks 51–179 split into two equal halves (middle, bottom).
* **E3** – FILTERED breakdowns recomputed with the application's Scorer, accepted only if every
  stored score is reproduced; otherwise an ENRICHED-only comparison, stated in the report.
* **E4** – questions, buttons and progress text in Turkish, in the ruled wording; item texts
  unchanged.
* **E5** – the Stage 2 snapshot (7a7d6541…5103) reused.
* **E6** – Stage 3b, tools only, before Stage 4.

### Delivered

* `tools/evaluate_relevance.py` (SHA-256 b69cf04f…9f4d), read-only, with `sheet` and `analyze`.
  The form shows only row number, type, title and text (URLs replaced by "[link]"); K1–K4
  appear only after G; a content-security policy blocks network access. The key holds row →
  item id, seed, snapshot hash and sheet id.
* Outside the repository: `check_evaluate_relevance.py` (63/63 PASS, B1–B13 caught),
  `check_evaluate_form.py` (headless Chromium, PASS, B14–B16 caught) and a command sheet.
  On the user's machine: check script PASS; 765 passed, ruff clean, 71 files formatted.

### Evaluation (2026-11-17)

One rater scored all 40 items blind (seed 20261117; strata 50 / 64 / 65 / 63). The analysis is
kept byte-for-byte as `project_log/evaluations/2026-11-17-relevance-b11.txt`. The snapshot was
unchanged, and the recomputation reproduced all 250 stored scores, so K1–K4 were compared on all
40 items.

* G against `importance_score`: rho +0.752 [+0.59 … +0.85] (all 40); +0.677 [+0.45 … +0.83]
  (ENRICHED 30).
* Mean G by stratum: top 4.60, middle 3.40, bottom 1.70, filtered 1.10. Top 50: 9 of 10 with
  G ≥ 4 (Wilson 60%–98%). FILTERED: 0 of 10 with G ≥ 4.
* Mean G by source: huggingface_papers 4.86 (n 7), arxiv 4.50 (n 8), github_trending 2.22
  (n 9), huggingface_spaces 1.18 (n 11), huggingface_models 1.00 (n 5).
* Criteria against signals (n 40): engagement +0.064 with G, +0.068 with K2; authority +0.816
  with G; recency +0.680 with G; topic +0.563 with G, +0.588 with K1.
* Text: 16 items were shown without any text, all rated K3 = 1; K3 against text length +0.823.

### Reading (reviewer, 2026-11-18; indications, one rater, n = 40)

* The evaluation measures agreement with one informed rater's judgement on the shown text, not
  ground truth. The rater's K2 (novelty) reflects his own knowledge of the field.
* Overall agreement is strong: rho(G, score) +0.75 [+0.59 … +0.85]; mean G by stratum 4.6 / 3.4 /
  1.7 / 1.1; top 50: 9/10 with G ≥ 4; FILTERED: 0/10 with G ≥ 4 (no interesting item dropped).
* The agreement is driven mostly by source type: mean G hf_papers 4.86, arxiv 4.50, github 2.22,
  hf_models 1.00, hf_spaces 1.18 (the authority column's +0.82 is a source proxy; recency is
  confounded with source through TD-018).
* Engagement (weight 0.35, the largest) shows almost no relation to human interest:
  G–engagement +0.06, K2–engagement +0.07. Recorded as TD-026.
* Text availability: 16 items had no text; K3 = 1.00 for all of them; K3–text length +0.82.
  Generation from a repository id alone is unlikely to be useful.
* Novelty against K2, split by text availability (`k2_novelty_by_text.py`, outside the
  repository, SHA-256 c978416d33337c6883bdabe8c35bcaa3c34eca7d0b1b1a2ec79b48774cbd9317; run on
  the same snapshot, unchanged):
  * all ENRICHED: n = 30, rho −0.347 [−0.63 … −0.02];
  * shown with text: n = 24, rho −0.575 [−0.72 … −0.27];
  * title only: n = 6, rho +0.655, too small to conclude anything.

  The objection that title-only items distorted the result was tested and is not supported:
  among items shown with text the negative relation is stronger and its interval excludes 0. The
  other caveat stands: K2 reflects the rater's own knowledge of the field, not ground truth.
  Recorded as an observation only; no TD and no calibration action. Novelty is written by the
  embedding stage and read by no ranking, filtering or selection step (AD-19).
* For a future evaluation round: add a "cannot judge" option, so that missing information is not
  recorded as a low score.

TD-025 → Removed Debt. TD-026 recorded. TD-022 gains the github_trending figure.

## Stage 4 – TD-023: selection order and the cap's enforcement point (2026-11-18 to 2026-11-19)

### Rulings (2026-11-18 and 2026-11-19, on the Stage 4 PRE-CODE)

* **D-010** – accepted as drafted: a Python sort after the query; `json_extract` rejected; no
  amendment. Approved log wording: `ItemRepository.get_by_status_and_language()` orders by
  `importance_score`, then the `engagement` and `topic` values of `signal_breakdown`, then
  `published_date`, all descending with missing values last, then `id` ascending. The sort runs in
  Python after the query; `json_extract` was rejected (SQLite-only, and malformed JSON fails the
  whole query). No amendment: §5.14 states no order. Basis: on the Batch 10 pool, 60 of 179
  ENRICHED items tie on score in 9 groups; engagement separates 10, topic and date none, and id the
  remaining 50, including a 16-row tie at the second cutoff (Stage 2 measurement). The reviewer
  checked these figures against the Stage 2 Results section.
* **S1** – the cap is per language.
* **S2** – the §9.2.1 amendment is written in Stage 4; the enforcement code comes in Stage 8 with
  GenerateStage.
* **S3** – option (i): `pipeline.max_items_per_run` < 1 is rejected at configuration load, in the
  Stage 6 §5.15 amendment. §9.2.1 defines no behaviour for 0.
* **S4** – the comments in `collect.py`, `rank.py` and `embed.py` cite §9.2.1.
* **Text availability** – option (ii), eligibility at selection: an ENRICHED item whose `abstract`
  is NULL or empty after whitespace stripping is not eligible; no length threshold; it is skipped,
  does not count toward the cap and stays ENRICHED; no new state, no FAILED, no change at
  collection, ranking, filtering or embedding. Such items remain ENRICHED until TD-003 (model
  cards) is resolved and fall under TD-024.
* **Measured basis** – `count_eligible.py` (outside the repository, SHA-256 a409d597…f2dd) on the
  Stage 2 snapshot (7a7d6541…5103, unchanged): 135 of 179 ENRICHED items eligible; ineligible: 24
  `huggingface_models`, 16 `huggingface_spaces`, 4 `github_trending` with an empty description;
  3 runs to drain at cap 50; 1 ineligible item among the first 50 in D-010 order; the first run
  selects arxiv 15, github_trending 12, huggingface_papers 23.
* **§9.2.1** – approved verbatim on 2026-11-19. Ruled changes from the draft: the measured values
  (135, 3, and "4 `github_trending` items with an empty description"); "in D-010 order on their
  stored score" (D-010 orders on more than the score); and K3 described as "whether a good
  explanatory piece can be written from the information given", because "explainability" would be
  read as XAI.
* **Ambiguities raised in the PRE-CODE:**
  1. A10: eligibility stays fixed on `abstract`, as §9.2.1 says. If Stage 6 gives the template
     other fields, they are supplementary input only and do not change eligibility; any change to
     eligibility needs its own amendment. The Stage 6 PRE-CODE starts from this.
  2. Whitespace: Python `str.strip()`, the same in the code and in the count.
  3. Logging skipped items: settled in the Stage 8 PRE-CODE; the default is one count in the
     stage's completion log.
  4. TD-024 is updated at the Stage 4 closure: ineligible items also stay ENRICHED until TD-003,
     and the eligibility-based figure replaces "four passes", which is kept as history.

### Delivered

* `arip/db/repositories/items.py` – `get_by_status_and_language()` returns the query result sorted
  in Python by D-010's key (module helpers `_breakdown_value`, `_descending_missing_last`,
  `_selection_order_key`). A breakdown that is missing, unparsable, not an object, or holds a
  boolean, a non-numeric value, NaN or an infinity counts as missing.
* `docs/frozen_sds.md/frozen_sds.md` – §9.2.1 inserted after the last §9.2 row, before
  `## 9.3 Known Technical Debt`; additions only.
* `arip/pipeline/stages/collect.py`, `rank.py`, `embed.py` – comments cite §9.2.1 (S4).
* `tests/unit/test_repositories.py` – 22 new test cases (13 functions, one parametrised over 9
  unusable breakdowns). No existing test depended on the old order:
  `test_get_by_status_and_language_filters_correctly` checks filtering only, with one item per
  language.
* `project_log/DECISIONS.md` – D-010.

Not in Stage 4: cap and eligibility code (Stage 8); the `max_items_per_run` ≥ 1 validation
(Stage 6); `settings.yaml` (Stage 5).

### Verification (before delivery)

* `stage4_verify.py` (outside the repository): 27/27 PASS. All 27 existing test files unchanged
  except `test_repositories.py`, whose 22 existing functions are identical by syntax tree. The new
  SDS equals the old one with exactly the approved text and one blank line inserted.
* Full suite 787 passed; 705 passed and 3 skipped without the `embedding` extra. `ruff check`
  clean; 71 files formatted; `check-config` valid.
* Mutations M1–M21, full suite each; the failing set equalled the predicted set every time: each of
  the five keys dropped, reversed, or moved before its predecessor; missing values first; a missing
  score or signal read as 0.0; JSON errors not caught; non-object JSON, booleans, non-numeric
  values, NaN and infinities accepted.

The Stage 4 closure (TD-023 to Removed Debt, TD-024 wording) follows after review.

### Verification (user's machine, 2026-11-19)

* Pre-hashes and manifest hashes matched; 8 files modified, none added.
* `git diff --numstat`: `docs/frozen_sds.md/frozen_sds.md` 16/0; `arip/db/repositories/items.py`
  71/9; `collect.py`, `embed.py`, `rank.py` 2/2 each; `project_log/DECISIONS.md` 35/1;
  `project_log/PROJECT_LOG.md` 77/1; `tests/unit/test_repositories.py` 189/2.
* In both venvs (`sys.prefix` confirmed): 787 passed; `ruff check .` "All checks passed!";
  `ruff format --check .` 71 files already formatted; `check-config` valid (it still shows
  `Qwen/Qwen2.5-7B-Instruct` until Stage 5).
* Committed as 5d8a7d5 and pushed.
* The reviewer verified that the inserted SDS block equals `approved_9_2_1.txt` byte for byte,
  with CRLF line endings, inserted once at the agreed point, and read the sort code, the 22 tests
  and the M1–M21 output.
* New SDS SHA-256: 35271503b6f56f009ace64772e06d7853fb52f99c1339165093606c30cca24c1.

### Closure (ruled 2026-11-19)

* TD-023 is not moved to Removed Debt. Its row records (a) resolved by D-010 and (b) decided by
  §9.2.1, with the enforcement code pending in Stage 8 (GenerateStage); the row is removed at the
  Stage 8 closure. The measured history is kept.
* TD-024: ineligible items also stay ENRICHED until TD-003 is resolved; the eligibility-based
  figure (135 eligible, 3 runs at cap 50, 44 ineligible) replaces "four passes", which is kept as
  history ("four passes (all 179, before eligibility)").
* Ruled on the first closure draft (not applied): the 4 `github_trending` items with an empty
  description are not covered by TD-003; they stay ENRICHED under TD-024 only. TD-024 says so.
* TD-003: under §9.2.1, `huggingface_models` and `huggingface_spaces` items are ineligible while
  their abstract is NULL, so resolving TD-003 is their only path into generation (24 + 16 ENRICHED
  on the Stage 2 snapshot, 0 eligible).

## Stage 5 – LLM backend (2026-11-19)

### Rulings (2026-11-19, on the Stage 5 PRE-CODE)

All recommendations accepted.

* Backend: `device_map={"": 0}`, no CPU fallback and no offload (AD-06); NF4, compute dtype
  bfloat16, no double quantization, `dtype` bfloat16; OOM in `__enter__` converted to §5.9's
  `LLMError` message after cleanup; other load failures converted to `LLMError`, chained;
  `__exit__` unloads in `finally`, never swallows the body's exception, and logs memory before
  load and after unload.
* A8 option (i); A15 as proposed; A16 needs no ruling; A17 option (iii); A20 as proposed.
* Q1 (a) – one sentence in D-008. Q2 (a) – keep Qwen's default system message. Q3 (b) – a fully
  specified generation config from `GenerationParams` only, top-k disabled. Q4 (a) –
  `temperature <= 0` is greedy. Q5 – order eos, stop_sequence, max_tokens; the stop string is
  kept in `text`. Q6 (a) – `transformers.set_seed()`. Q7 (a) – a first load may download.
  Q8 (a) – `--run-gpu`. Q9 – the extended `get_model_info()` keys. Q10 (a) – a residue is logged,
  not raised. Q11 – `.env.example`'s comment and the `config.py` docstring change; the temporary
  YAML in `test_config.py` stays; `.env` is never read or touched. Q12 – A15 and Q1 in D-008,
  D-011, D-012. Q13 (a) – no revision pin; the snapshot hash is recorded. Q14 (a) – per-call
  logging belongs to the generator. Q15 – all of it. Q16 (a) – wiring in Stage 8. Q17 –
  `check_llm_backend.py`.
* Notes for D-011: the fully specified config also drops the model's `repetition_penalty`; if
  Stage 9 output shows repetition, that is a calibration question for later. `set_seed()` also
  seeds Python's `random` and numpy globally.

### Delivered

* `arip/backends/llm/__init__.py`, `registry.py` (`LLMRegistry`, mirroring `EmbeddingRegistry`),
  `stub_backend.py` (`StubLLM`), `transformers_backend.py` (`TransformersBackend`). torch and
  transformers are imported only inside `_load_runtime()`.
* `config/settings.yaml` – `llm.model_name: "Qwen/Qwen2.5-3B-Instruct"` (D-008), comment updated.
  `arip/config.py` – the `LLMSettings` docstring names D-008's model. `.env.example` – the
  commented example names the 3B model.
* `tests/conftest.py` – the `gpu` marker and `--run-gpu`. `tests/unit/backends/test_llm.py` –
  42 tests against a fake torch/transformers runtime. `tests/integration/test_llm_gpu.py` – the
  opt-in GPU test (D-012).
* `project_log/DECISIONS.md` – A15 and Q1 lines in D-008; D-011; D-012.

Not in Stage 5: prompts, the validator and the §5.15 amendment (Stage 6); the generator and the
caller's `LLMError` policy (Stage 7); wiring into the container and `check-config` (Stage 8). No
SDS text changed.

Two implementation details, raised for review: a stop string is detected anywhere in the
decoded text rather than only at its end (transformers' stop-string match may run past the
string's end); and a generation that ends with neither eos, a stop string nor `max_new_tokens`
raises `LLMError`.

### Verification (before delivery)

* `stage5_verify.py` (outside the repository): existing test files unchanged; SDS, `data/`,
  `.env` untouched; full suite 829 passed, 1 skipped (CUDA torch, transformers 5.20.2,
  bitsandbytes present, no GPU), also with bitsandbytes blocked; 747 passed, 4 skipped without
  the `embedding` and `llm` extras. `ruff check` clean; 78 files formatted.
* Mutations M1–M38, full suite each; the failing set equalled the predicted set every time.
  The first run caught M31 (a model reference kept) only through the empty_cache-order tests:
  `test_exit_releases_every_model_reference` used an unnamed backend, which was freed together
  with the kept reference. The test now holds the backend in a variable, and the whole
  verification was run again.
* A smoke run outside the repository against real transformers 5.20.2 and bitsandbytes 0.50.2
  on CPU (a tiny random Qwen2 model, the device map patched to the CPU): the model loaded with
  NF4 Linear4bit layers, bfloat16 compute and no double quantization; the checkpoint's sampling
  defaults were dropped at load; transformers' effective config was do_sample True, temperature
  0.7, top_p 0.95, top_k 0, repetition_penalty 1.1 (sampling) and do_sample False, 1.0, 1.0
  (greedy); the same seed reproduced; eos, stop_sequence and max_tokens were each reported;
  the model was released on exit.

The GPU run (`check_llm_backend.py`) and the Stage 5 closure follow after review.

### First GPU run (user's machine, 2026-11-19, before commit)

* `check_llm_backend.py` sections 1–2 passed; section 3 failed at the release check:
  `tests/integration/test_llm_gpu.py:93`, "1510.2 MiB still allocated after unloading".
* Reviewer diagnostic (arip-llm, offline): the backend alone, with no module references held by
  the caller, left 8.1 MiB after unloading (`allocated_delta`, the cuBLAS workspace); with the
  test's `layers` list kept alive past the `with` block, 1500.3 MiB; after deleting that list,
  `gc.collect()` and `empty_cache()`, 0.0 MiB above the start. First load 7.2 s; a second (warm)
  load 3.8 s.
* Cause: the test held references to the Linear4bit modules, and so their 4-bit weights, past
  `__exit__`. The backend was correct.
* Fix (stage5b): the helper `four_bit_layers()` returns plain values only (the layer count and
  the set of quant_type strings), with a comment saying why it must not return modules. Every
  assertion and the 16 MiB tolerance unchanged; `test_llm_gpu.py` 4e88b09a…f55c. Backend code
  unchanged.
* `arip\backends\llm` already existed on the user's machine as an empty directory, untracked by
  git. Harmless.

### Verification (user's machine, 2026-11-19)

* Pre-hashes and manifest hashes matched for Stage 5 and stage5b. Committed as 2fca71d (Stage 5
  with the stage5b test fix) and pushed.
* `.venv`: 829 passed, 1 skipped; `ruff check .` clean; 78 files already formatted;
  `check-config` shows "LLM model : Qwen/Qwen2.5-3B-Instruct".
* arip-llm: 829 passed, 1 skipped; earlier in the same session, before stage5b, `ruff check .`
  clean, 78 files formatted, `check-config` showing the 3B model.
* `check_llm_backend.py` after stage5b: RESULT: PASS.
  * Environment: RTX 4070 Laptop, 8188 MiB; torch 2.14.1+cu126, transformers 5.20.2,
    bitsandbytes 0.50.2.
  * Snapshot aa8e72537993ba99e69dfaafa59ed015b17504d1 (recorded per Q13). The chat template
    inserts Qwen's default system message. eos `<|im_end|>` 151645, pad `<|endoftext|>` 151643;
    `max_position_embeddings` 32768.
  * `llm_loaded`: allocated 2095.9 MiB, reserved 2154.0 MiB, footprint 1917.0 MiB, load 7.0 s;
    `eos_token_ids` [151643, 151645]; `dropped_generation_defaults` {do_sample True,
    temperature 0.7, top_p 0.8, top_k 20, repetition_penalty 1.05}.
  * `llm_unloaded`: `allocated_delta` 8.1 MiB, reserved 44.0 MiB.
  * GPU integration test: 1 passed in 12.17 s.

### Closure (ruled 2026-11-19)

* (1) A stop string matched anywhere in the decoded text: accepted.
* (2) A generation that ends with no eos, no stop string and no `max_new_tokens` raises
  `LLMError`: accepted.
* (3) The one-time greedy-mode notice that `top_k` is ignored: harmless, accepted.
* All three are already stated in D-011 as delivered; no DECISIONS or TECHNICAL_DEBT change.

## Stage 6 – Prompts, validator, configuration (2026-11-21)

### Rulings (2026-11-21, on the Stage 6 PRE-CODE)

All recommendations accepted: A2, A3, A4 (ii), A5 (i), A9, A10 (ii), A12 (ii), A13 (i), A14 (i),
S3, the D-011 value ranges, and the A11 storage format fixed now. Q1 (a) – the system text reaches
the model through `generate(..., system=None)` (§5.9.1); Q2 (ii) – `full_prompt` holds both
messages; Q3 and Q4 – the system text and the template wording approved; Q5 (a); Q6 (b); Q7 (a);
Q8 – first five authors; Q9 – the header schema; Q10 (a); Q11 – fixed now in D-014; Q12 – collect
every error; Q13 – the two patterns; Q14 – the ranges as drafted; Q15 – `max_full_text_chars` ≥ 1;
Q16 – no upper bound on `max_retries`; Q17 – unknown keys ignored; Q18 – three check-config lines;
Q19 – two D-records; Q20 – keep both names; Q21 – the additions to the Stage 5 files confirmed.
Noted for the Stage 7 PRE-CODE: with A7's `base + attempt − 1` and continued attempt numbering, a
seed can pass 2³² − 1.

Approved verbatim: `config/prompts/thread_en.j2` (the draft, SHA-256 4e721acf…94fa with LF line
endings) and the texts of §5.9.1, §5.11.1 and §5.15.2. Checked before the template went in: its
`kinds` keys (PAPER, MODEL, SPACE, REPO) are exactly the stored `source_type` values (the
`SourceType` enum, stored as `.value` by every source).

### Measurement (user's machine, 2026-11-21, before implementation)

`measure_prompt_budget.py` (outside the repository, SHA-256 e5adc3f7…bdb0) with the draft
`thread_en.j2` (4e721acf…94fa) on the Stage 2 snapshot (7a7d6541…5103, unchanged: True):

* Declared and used variables match: True. ENRICHED 179, eligible 135.
* `abstract_has_percent_or_Nx` 34; `authors_over_5` 51; authors and signals JSON unusable 0; no
  Jinja2 syntax in values; no missing required variable.
* System text: 64 tokens, 327 characters.
* Prompt tokens: arxiv (n=50) median 697, max 822; github_trending (n=42) median 418, max 462;
  huggingface_papers (n=43) median 716, max 827; all: median 658, p90 770, max 827. With the
  tokenizer's default system message: max 779.
* Abstract characters: arxiv max 1918; github_trending min 15, median 98, max 339;
  huggingface_papers max 1915.
* Worst case: 827 + 1024 = 1851 of 32768 tokens (5.6%). Longest prompts: items 192 (827), 12
  (822), 8 (813).
* Observation only, no action: github_trending descriptions are short (median 98, min 15
  characters), so the model has little to work from. Watch GitHub outputs in the Stage 9 live run.

### Delivered

* `docs/frozen_sds.md/frozen_sds.md` – §5.9.1 (after §5.9's Testing Strategy), §5.11.1 (after
  §5.11's Testing Strategy) and §5.15.2 (after §5.15.1, before §5.16); additions only.
* `config/prompts/thread_en.j2` – the approved template, CRLF.
* `arip/generation/__init__.py`, `prompt_manager.py` (`PromptManager`, `is_missing`,
  `stored_prompt`), `validator.py` (`ContentValidator`, `stored_messages`).
* `arip/entities.py` – `PromptTemplate` (frozen; `prompt_template_id` property).
* `arip/config.py` – `GenerationSettings` and `ValidationConfig` in a new top-level `generation`
  section; the value ranges of §5.15.2 (`SEED_MAX = 2**32 - 1`); three check-config lines
  ("Max retries", "Max text chars", "Blocked phrases"). `config/settings.yaml` – the `generation`
  section with the defaults.
* `arip/interfaces.py`, `arip/backends/llm/transformers_backend.py`, `stub_backend.py` – the
  optional `system` argument (§5.9.1); `StubLLM.systems` records it, and `StubLLM.calls` keeps its
  Stage 5 shape.
* Tests, all in new files so that every existing test file stays byte-identical (section 1 of the
  PRE-CODE named `test_config.py` and `test_llm.py` for additions; new files were used instead):
  `tests/unit/test_config_generation.py` (17), `tests/unit/generation/test_prompt_manager.py` (23)
  with `thread_en_golden.txt`, `tests/unit/generation/test_validator.py` (28),
  `tests/unit/backends/test_llm_system.py` (3).
* `project_log/DECISIONS.md` – D-013 (prompts), D-014 (validator).

Not in Stage 6: the context builder, parser, generator, retries and seeds (Stage 7); GenerateStage,
the cap and eligibility code, the startup template lookup and the A1 switch (Stage 8).

Raised for review: the citation check is an exact substring test (A12, approved), so a SOURCE that
contains a longer URL beginning with `primary_url` (for example `…/abs/1234` inside `…/abs/12345`)
passes. Changing that needs a ruling.

### Verification (before delivery)

* `stage6_verify.py` (outside the repository): the template's LF-normalised bytes equal the
  approved draft; the new SDS equals the old SDS plus exactly the three approved texts at their
  points; existing test files byte-identical; `data/`, `.env` untouched.
* Full suite 900 passed, 1 skipped (CUDA torch, transformers 5.20.2, bitsandbytes, no GPU), also
  with bitsandbytes blocked; 818 passed, 4 skipped without the `embedding` and `llm` extras.
  `ruff check` clean; 86 files formatted.
* Mutations C1–C15, P1–P13, B1–B3, V1–V21, full suite each; the failing set equalled the predicted
  set every time.

The Stage 6 closure follows after review.

### Verification (user's machine, 2026-11-21)

Stage 6 applied, not committed.

* Pre-hashes: True for 7 files. `arip/entities.py` and `arip/interfaces.py` were LF in the working
  tree (`git ls-files --eol`: i/lf w/lf, status clean); their CRLF-normalised hashes equal the
  pre-hashes (d64c3f7a…, 86e5484e…), so it was the line-ending case only. The input archive gave
  both files as CRLF, so the Stage 6 versions were CRLF; Stage 6b returns them to LF, content
  unchanged.
* Post-hashes True for all 19 files. SDS numstat 70/0.
* Reviewer verification: the three `approved_*.txt` equal the PRE-CODE texts character for
  character; the new SDS, rebuilt independently from 35271503… plus the three texts, is identical,
  insertions only; the template is LF-equal to 4e721acf…94fa.
* Gate failed in `.venv`: 1 failed, 899 passed, 1 skipped.
  `test_prompt_manager.py::test_crlf_template_renders_like_lf`:
  `assert '\nTitle: T\n\nAbout: A\n' == 'Title: T\nAbout: A'`. Cause (reviewer, from the code):
  `write_template()` used `Path.write_text()`, which on Windows translates "\n" to "\r\n", so the
  "lf" fixture was CRLF and the test's `replace(b"\n", b"\r\n")` turned the "crlf" fixture into
  "\r\r\n". The product code was fine: the shipped CRLF template passed the golden test on
  Windows.

## Stage 6b – Windows test fix, citation boundary (2026-11-21)

### Ruling (2026-11-21)

* **A12 citation boundary.** The prefix case must fail. `primary_url` must appear in a SOURCE
  segment, and the character right after it is the end of the text, whitespace, or closing
  punctuation that cannot continue the URL. A "." or "," counts as closing only if followed by the
  end of the text or whitespace. Any other following character fails: a letter, a digit, "/", "-",
  "_", "~", "?", "#", "&", "=", "%", "+", or "." followed by a non-space. Everything else in A12
  stays: exact, no normalisation, SOURCE only. D-014 updated; no SDS change.

### Delivered

* `arip/generation/validator.py` – `_url_boundary()` and `_url_cited()`; the closing characters
  are `URL_CLOSERS` = `)` `]` `}` `>` `"` `'`, and `SENTENCE_STOPS` = `.` `,` (closing only before the
  end of the text or whitespace). Every occurrence of the URL is tried.
* `tests/unit/generation/test_validator.py` – four tests: the prefix case; a URL followed by the
  end of the text, ".", ". ", ")", a newline, ", " and a closing quote, all passing; a URL followed
  by "/", "5", ".5", "-", "_", "~", "?", "#", "&", "=", "%", "+", a letter and ",x", all failing; a
  later, correctly bounded occurrence counts.
* `tests/unit/generation/test_prompt_manager.py` – the Windows fix. Audit of every Stage 6 test
  for file I/O where line endings matter:
  * `write_template()`: `Path.write_text()` replaced by `write_bytes()` of the UTF-8 text (exact LF
    bytes). Changed.
  * `test_crlf_template_renders_like_lf`: now also asserts that the "lf" fixture holds no "\r", that
    the "crlf" fixture is exactly the LF bytes with "\r\n", and that the render is
    `"Title: T\nAbout: A"`. Changed.
  * `test_no_separator_or_bad_syntax_is_config_error`: `write_text("template_id: demo\n")` replaced
    by `write_bytes(b"template_id: demo\n")`. Line endings do not matter there; changed alike.
  * `GOLDEN.read_text()`: kept. Universal newlines on purpose, so the golden comparison holds
    whatever line endings the checkout gives that file; the module docstring now says so.
  * `tests/unit/test_config_generation.py` (`write_yaml()` with `write_text()`, and `read_text()` of
    `settings.yaml`): not changed, because YAML parsing does not depend on line endings.
  * `test_validator.py` and `test_llm_system.py`: no file I/O.
* `arip/entities.py`, `arip/interfaces.py` – back to LF, as in the working tree at 254212c;
  content identical to Stage 6.
* `project_log/DECISIONS.md` – D-014: the citation boundary.

### Verification (before delivery)

* `stage6b_verify.py` (outside the repository): only the seven 6b files differ from Stage 6; the
  two LF files equal their Stage 6 content; the SDS is unchanged (e5680130…) and still the old SDS
  plus exactly the three approved texts; the template is still LF-equal to the draft; existing test
  files byte-identical to 254212c.
* Full suite 904 passed, 1 skipped (CUDA torch, transformers 5.20.2, bitsandbytes, no GPU), also
  with bitsandbytes blocked; 822 passed, 4 skipped without the `embedding` and `llm` extras.
  `ruff check` clean; 86 files formatted.
* Windows approximation: every file under `tests/` CRLF, and a `sitecustomize` that makes every
  text-mode write translate "\n" to "\r\n" as Windows does. On the Stage 6 tree it reproduces the
  user's result exactly (1 failed, 899 passed, 1 skipped; the same test). On the 6b tree: 904
  passed, 1 skipped.
* Mutations: all of Stage 6 (C1–C15, P1–P13, B1–B3, V1–V21) rerun, V5 and V6 with new anchors on
  the new citation code, plus P14 (PromptManager stops normalising newlines), V22 (no boundary),
  V23 ("." and "," closing whatever follows), V24 (only the first occurrence tried) and V25 (")" not
  a closing character); full suite each; the failing set equalled the predicted set every time.

### Closure (ruled 2026-11-21)

* The A12 citation boundary is ruled and implemented; D-014 records it. No SDS change: the boundary
  reads §5.11's "appears in the SOURCE segment", and §5.11.1 is unaffected.
* The Windows failure was in the test fixture, not the product; fixed and pinned (P14).
* Line endings of `arip/entities.py` and `arip/interfaces.py` restored to LF.
* Stage 6 and 6b are committed together, after the user's gate.
* No TECHNICAL_DEBT change: nothing is deferred.
* Raised for review: characters that the ruling lists neither as closing nor as continuing (for
  example ";", ":", "!", "(", "*", and typographic quotes such as "”") fail, under "any other
  following character fails".

## Stage 7 – Content generator and repository (2026-11-23)

### Rulings recorded first (2026-11-23)

* **A12, the open question from 6b.** Characters named neither as closing nor as continuing (";",
  ":", "!", "(", "*" and typographic quotes such as "”") stay "continuing", so they fail the
  citation check. Conservative on purpose: most are legal inside a URL, and the cost is one retry.
  Revisit only if Stage 9 shows outputs failing for this reason.
* **Line endings.** `arip/entities.py` and `arip/interfaces.py` are LF in the working tree at
  5639622 (git warned "LF will be replaced by CRLF the next time Git touches it"). From now on, the
  pre-hash checks for modified files are content-based (CRLF-normalised), or give both the LF and
  the CRLF hash, so a checkout-side conversion never blocks a stage.

### Rulings (2026-11-23, on the Stage 7 PRE-CODE)

All recommendations accepted: A2, A4, A5, A6 (i), A7, the seed overflow modulo 2³², A10, A11 (ii),
the A12 path, A18 (i), A19 (ii). Q1 (i); Q2 `GENERATION`; Q3 the reason texts as given; Q4 the two
constructor arguments; Q5 the `last_failure_reason` attribute; Q6 modulo, with `secrets`; Q7
continued attempt numbers; Q8 a transient row is validated before the insert; Q9 `"[]"`; Q10 the
parser rules as proposed; Q11 separate modules; Q12 `ensure_ascii=False`; Q13 the constant
`thread`; Q14 the last attempt's errors; Q15 one log event per attempt.

Approved verbatim: §5.10.1, at its stated insertion point (after §5.10's Testing Strategy, before
§5.11).

Reviewer additions, recorded in D-015 for Stage 8 (no code change in Stage 7): (1) after an
`LLMError` the stage must mark the item FAILED and commit without discarding the rows of earlier
attempts, shown and tested in the Stage 8 PRE-CODE; (2) open: a regeneration pass that fails every
attempt leaves the previous active row active while the item becomes FAILED.

### Delivered

* `docs/frozen_sds.md/frozen_sds.md` – §5.10.1; additions only.
* `arip/generation/context.py` (`build_context`, `CONTEXT_KEYS`), `parser.py` (`parse_output`,
  `parsed_segments_json`, `full_text`), `generator.py` (`ContentGenerator`, `attempt_seed`,
  `TEMPLATE_ID`, `SEED_MODULUS`).
* `arip/db/repositories/content.py` – `ContentRepository`: `create`, `get_active_for_item`,
  `deactivate_all_for_item`, `get_by_item_and_attempt` (§5.14), and the addition
  `max_attempt_for_item`.
* Tests (new files): `tests/unit/generation/test_context.py` (7), `test_parser.py` (14),
  `test_generator.py` (22), `tests/unit/test_content_repository.py` (5).
* `project_log/DECISIONS.md` – D-015 (generator), D-016 (context builder and parser).

Not in Stage 7: GenerateStage and the item transitions, `generated_at` and `failure_reason`
writes, the cap and eligibility code, the A1 switch, the startup template lookup and the A18 stop
rule (Stage 8). No TECHNICAL_DEBT change.

### Verification (before delivery)

* `stage7_verify.py` (outside the repository): `approved_5_10_1.txt` is LF; the new SDS equals the
  old SDS (e5680130…) plus exactly that text at its point; SDS numstat 23/0; only the expected
  files added or changed; existing test files byte-identical; `data/`, `.env` untouched.
* Full suite 952 passed, 1 skipped (CUDA torch, transformers 5.20.2, bitsandbytes, no GPU), also
  with bitsandbytes blocked; 870 passed, 4 skipped without the `embedding` and `llm` extras.
  `ruff check` clean; 94 files formatted.
* Windows approximation (every test file CRLF, every text-mode write translating "\n" to "\r\n"):
  952 passed, 1 skipped.
* Mutations X1–X5, K1–K10, G1–G20, R1–R5, full suite each; the failing set equalled the predicted
  set every time.

The Stage 7 closure follows after review.

### Verification (user's machine, 2026-11-23)

* Content-based pre-hashes and post-hashes True; SDS numstat 23/0.
* `.venv` and arip-llm: 952 passed, 1 skipped; `ruff check .` clean; 94 files already formatted;
  `check-config` shows LLM model Qwen/Qwen2.5-3B-Instruct, Max retries 2, Max text chars 3000,
  Blocked phrases 0.
* 11 files staged (3 modified, 8 added); committed as bd0e5e1 and pushed; working tree clean.
* Reviewer verification: `approved_5_10_1.txt` equals the PRE-CODE section 5 character for
  character; the new SDS, rebuilt independently from e5680130… plus that text, is identical,
  insertion only; all 11 zip files match their content and raw hashes; D-015 carries both
  Stage 8 requirements.
* Correction: the reference table of raw CRLF hashes abbreviated the hash of
  `tests/unit/generation/test_generator.py` as "f1e706786345…fa6f2". The real value is
  f1e7067863a458e7fe902b00134188c76b7a3b2f05e9296cca4bb85ff33fa6f2. The block-5 content hash was
  correct, so nothing was affected.

### Closure (2026-11-23)

* Stage 7 is complete as delivered; no TECHNICAL_DEBT change.
* Carried to the Stage 8 PRE-CODE (D-015): (1) after an `LLMError`, the item is marked FAILED and
  committed without discarding the rows of earlier attempts, shown and pinned by a test; (2) open:
  a regeneration pass that fails every attempt leaves the previous active row active while the
  item becomes FAILED.

## Stage 8 – Generation stage and wiring (2026-11-23)

### Rulings recorded first (2026-11-23)

* **Attribution rule, permanent.** No attribution or trailer line of any kind (co-author lines,
  session links, tool credits) anywhere: not in commit messages or the commands that make them,
  not in repository files, not in PROJECT_LOG, DECISIONS or TECHNICAL_DEBT, not in scripts or
  outputs delivered. Commit messages are a single line. The reviewer scans every delivery for such
  strings and rejects it if one is found. The Stage 7 closure commands had contained two such
  lines.
* The Stage 7 closure was applied and pushed as 2fa2d8c; all checks True; numstat 25/1.

### Rulings (2026-11-23, on the Stage 8 PRE-CODE)

All recommendations accepted. A1: `generation.enabled`, default false. A18, stage part: threshold
1. A20: by structure, pinned by O1–O4. TD-023 (b) implemented as §9.2.1 states; eligibility with
`str.strip()`; skipped items as counts; startup template lookup; registry wiring; D-015
requirement 1 as shown in the PRE-CODE (§3d); D-015 point 2 option (b); the `LLMError` docstring
corrected. Q1 (a), Q2 (a), Q3 (a), Q4 (a), Q5 (i), Q6 (a), Q7 (a), Q8 (b), Q9 (a), Q10 (a),
Q11 (a), Q12 (a), Q13 (a), Q14 (a), Q15 (a), Q16 corrected, Q17 (a), Q18 D-017 and TD-027.

Approved verbatim: §5.10.2 (after the §5.10.1 closing line, before the `---` preceding
"## 5.11 Content Validator") and §5.15.3 (after the §5.15.2 closing line, before
"## 5.16 Logging"); additions only.

For the Stage 8 closure: TD-023 moves to Removed Debt; TD-024 stays; TD-027 is added: no re-queue
tool exists for FAILED items; re-queueing needs manual SQL today; candidate for Phase 5/7.

### Delivered

* `docs/frozen_sds.md/frozen_sds.md` – §5.10.2 and §5.15.3; additions only.
* `arip/pipeline/stages/generate.py` – `GenerateStage`, `is_eligible()`,
  `select_for_generation()`, `Selection`.
* `arip/pipeline/orchestrator.py` – the optional `generate_stage_factory` argument and the
  `_generate()` step after `_embed()`; the module docstring states the AD-06 guarantee.
* `arip/container.py` – step 11, `_build_generation()`, `_languages()`, `PROMPTS_DIR`,
  `AppComponents.llm_registry`.
* `arip/config.py` – `GenerationSettings.enabled: bool = False` and the check-config line
  `Generation        : <value>` before "Max retries". `config/settings.yaml` – `enabled: false`.
* `arip/exceptions.py` – the `LLMError` docstring now follows §5.10.1 and §5.10.2;
  `arip/__main__.py` – the `run` description.
* Tests (new files): `tests/unit/pipeline/test_generate.py` (27),
  `tests/unit/pipeline/test_orchestrator_generation.py` (5),
  `tests/unit/test_container_generation.py` (7); appended to
  `tests/unit/test_config_generation.py` (4).
* `project_log/DECISIONS.md` – D-017.
* Outside the repository: `stage8_verify.py`, `check_generation_selection.py` (ruling Q17) and
  the two `approved_*.txt` files.

One change beyond the PRE-CODE's section 1: `test_shipped_settings_generation_section` compares
the whole shipped `generation` section, so it gains one line (`"enabled": False,`). The PRE-CODE
had said the 17 existing tests of that file stay unchanged; the other 16 do.

Not in Stage 8: the live run and the Phase 4 gate evidence (Stage 9); the TECHNICAL_DEBT changes
(closure).

### Verification (before delivery)

* `stage8_verify.py` (outside the repository): both approved texts are LF; the new SDS equals the
  old SDS (5632f495…2786) plus exactly those texts at their points; SDS numstat 49/0; only the
  expected files added or changed; the other existing test files byte-identical; no attribution
  string in any changed file or deliverable; `data/`, `.env` untouched.
* Full suite 995 passed, 1 skipped (CUDA torch, transformers 5.20.2, bitsandbytes, no GPU), also
  with bitsandbytes blocked; 913 passed, 4 skipped without the `embedding` and `llm` extras.
  `ruff check` clean; 98 files formatted; `check-config` valid with `Generation        : False`.
* Windows approximation (every test file CRLF, every text-mode write translating "\n" to "\r\n"):
  995 passed, 1 skipped.
* Mutations S1–S10, T1–T11, P1–P6, O1–O4, W1–W5, C1–C3, full suite each; the failing set equalled
  the predicted set every time.
* `check_generation_selection.py` was exercised on another local pool (not the Stage 2 snapshot):
  its counts equal those of `count_eligible.py` on the same file, and it refuses a file named
  `arip.db`.

The Stage 8 closure follows after review.

### Verification (user's machine, 2026-12-01)

* HEAD 5e2dfd4 on main, equal to origin/main; `git status --short` empty.
* Venv `C:\Users\ASUS\venvs\arip-llm`: `python -m pytest -q --no-cov` → 995 passed, 1 skipped
  (86.28 s); `python -m ruff check .` → All checks passed!; `python -m ruff format --check .` → 98
  files already formatted; `python -m arip check-config` → valid, LLM model
  Qwen/Qwen2.5-3B-Instruct, Generation False.
* Venv `.venv`: `python -m pytest -q --no-cov` → 995 passed, 1 skipped (69.65 s);
  `python -m arip check-config` → valid, same values.
* The one skip in both venvs is `test_transformers_backend_loads_generates_and_releases_vram`, the
  only test in `tests/integration/test_llm_gpu.py`. The module is marked `gpu`
  (`pytestmark = pytest.mark.gpu`), and `tests/conftest.py` skips every `gpu` test unless
  `--run-gpu` is given ("GPU test: pass --run-gpu to run it").
* No GPU run was part of this verification; the live run is Stage 9.

### Closure (ruled 2026-11-23, applied 2026-12-01)

TD-023 moved to Removed Debt (Batch 11, Stage 8, 5e2dfd4); TD-027 added (no re-queue tool for
FAILED items; candidate for Phase 5/7); TD-024 unchanged. CURRENT_STATE and ROADMAP brought up to
date. No code, test, config or SDS change.

## Stage 9 – Live generation run and Phase 4 gate evidence (2026-12-03)

### Rulings recorded first

* Stage 8 triage: external static review (tag batch10) verified on main by the implementer,
  2026-12-01. Ruled 2026-12-03 (Q12 below): six new TECHNICAL_DEBT rows and two additions, texts
  approved verbatim, written in this delivery:
  * TD-028 – source parsers do not handle JSON null ("None" strings; a whole source dropped).
  * TD-029 – vectors of items that become FAILED after indexing stay in the ANN index; later
    similar items are marked DUPLICATE of them (linked to TD-027).
  * TD-030 – `arip/db/migrations/env.py` falls back silently to `sqlite:///data/arip.db`;
    `sys.path` uses `parents[4]`.
  * TD-031 – the ANN index records no model identity.
  * TD-032 – arXiv Atom line breaks defeat multi-word topic keywords (a fix changes scores).
  * TD-033 – repository updates of a missing row log and return; unreachable today.
  * TD-015 and TD-007 – one sentence each appended to the Issue column.

### Rulings (2026-12-03, on the Stage 9 PRE-CODE)

PRE-CODE: `arip-batch11-stage9-precode.txt` (SHA-256 8b9c57b6…09da), outside the repository.

* Q1 (a): fresh read-only snapshot of data\arip.db with `tools/measure_ranking_pool.py snapshot`,
   plus data\ann_index.usearch copied in the same quiet window. The user confirms this one
   read-only read of arip.db for Stage 9.
* Q2 (a): main pass M generation-only (all sources disabled by environment), cap 50.
* Q3 (a): smoke pass S complete pipeline, cap 3.
* Q4 (a): forced copy F always run, generation-only, cap 2, max_new_tokens 64, labelled forced.
* Q5 (a): seed null as configured.
* Q6: thresholds as proposed (A4 16 MiB / 256 MiB; A6 50% FAILED after 10 items or 30% parse
   failures; A7 90 degC for 60 s; P8 3.5 GB free).
* Q7 (a)+(b): llm_unloaded plus nvidia-smi around exit, limitation stated; plus the GPU integration
   test with --run-gpu in arip-llm. No code change.
* Q8 (a): full suite re-run in .venv with torch.cuda.is_available() printed.
* Q9 (a): monitor script delivered.
* Q10 (b): blind rating of 12 threads (4 arxiv / 4 huggingface_papers / 4 github_trending, fewer if a
   source has fewer) by the user and, separately, by an external model; rubric R1–R4 as in the
   PRE-CODE section 8; compared.
* Q11 (b): evaluation record plus the full export of M under project_log/evaluations/ (at closure).
* Q12: Part 0 texts approved verbatim (TD-028..TD-033; TD-015 and TD-007 additions).
* Q13 (a): Batch 11 closes at the Stage 9 closure if all seven gate lines are evidenced, forced ones
   labelled.
* Q14 (a): run directories %USERPROFILE%\arip-stage9\{base,S,M,F}, kept as the evidence archive.

Two additional conditions (ruled):
* C1. S is the AD-06 evidence run only if its log shows embedder_loaded, then embedder_unloaded, then
    llm_loading, in that order, in the same run. The evidence script checks this order and prints
    True/False. If False (for example no new RANKED items, or no network), G3 is not evidenced and
    the reviewer decides the next step; M does not start automatically.
* C2. The TD-028 check runs again after S: the evidence script lists any item that entered generation
    in S whose title or abstract, stripped, is the literal "None". Expected 0.

### Delivered

* `project_log/TECHNICAL_DEBT.MD` – TD-028..TD-033 after TD-027; the TD-015 and TD-007
  additions appended to the existing Issue text, which stays verbatim.
* Scripts outside the repository (stored in `C:\Users\ASUS\arip-checks`, run with
  `python -I` in `C:\Users\ASUS\venvs\arip-llm`), SHA-256 of the files as delivered:
  * `stage9_preflight.py` 55cbba74f3b01ca9b22583ef94507ce334e2cfb859e6983a090903bccfb57ffd
  * `stage9_evidence.py` 1755f4d0c60ca5576ad3416f016f5cf3870b30da8c71507af429787e14ce2aa8
  * `stage9_export.py` f1352c673050ccda0214e897ad5457c497609463d6838f367e56e5e03ca2ad3e
  * `stage9_monitor.py` 2806715312e469305f6de5267d1b0ec28471cac5dc8660250be38cbe468b7e4d
  * `stage9_check.py` 3301ec4e1ae8ad8c66141c36c5cc52178e79f08daa5834e3e73d7e0ab34995a2
* Every script refuses `data\arip.db` and anything under the repository's `data\` and `logs\`,
  opens databases with `mode=ro` and `PRAGMA query_only = ON`, hashes its input before and after,
  writes only outside the repository (the run directory or a given path) and prints the SHA-256
  of every file it writes.
* A6 in `stage9_monitor.py`: both conditions (FAILED over 50% of processed items, parse failures
  over 30% of attempts) are evaluated once at least 10 items have been processed.

No code, test or config change. No run against the user's data.

### Verification (before delivery)

* `stage9_check.py` on synthetic data (Linux, Python 3.11, SQLAlchemy 2.0.31, usearch 2.26.2,
  the repository at 857f096 imported read-only): 87/87 checks PASS (`stage9_check-output.txt`,
  d945e22470cbbfe3a83fc66eaf1be74918d7d8c979a2740708d2042ab035615c). Covered: the refusals of every script (live database,
  paths under `data\` and `logs\`, outputs inside the repository, missing, empty or table-less
  databases), read-only access, each gate line G1–G6 and C1, C2 true on a good case and false on a
  broken one, the evidence verdicts per mode, P1 (including the nested environment merge: arxiv
  `max_results` and `categories` survive `ARIP_SOURCES__ARXIV__ENABLED=false`), P3 `--after`, P4–P7,
  the export, the blind sheet and the comparison, and the A6 monitor.
* Not testable here and left to the user's machine: P2 (Windows process and scheduled-task
  queries), P8 (nvidia-smi), P9 (HF cache), P11 (torch, CUDA, versions). `stage9_preflight.py` run
  end to end on the synthetic setup gave the expected True lines for P1, P3–P7 and P10, and False
  for P8, P9 and P11 (no GPU in that environment).
* Attribution scan of every delivered file: nothing found.

Runs, results and the Stage 9 closure follow.

### Results (2026-12-03)

The evaluation record is `project_log/evaluations/2026-12-03-generation-b11.txt` (gate table,
metrics, the five open questions of the PRE-CODE, the brevity and marker measurements); the M
export is kept byte for byte beside it as `2026-12-03-generation-b11-M-export.md` (SHA-256
3e721f88…c06d).

* All seven Phase 4 gate lines evidenced: G1, G2, G3 and G7 natural; G5 and G6 natural in M
  and forced in F; G4 forced in F only (none at max_new_tokens 1024).
* M (generation-only, cap 50): 43 GENERATED, 7 FAILED; first-attempt pass 32 of 50; 78
  attempts; parse failures 10 of 78; tok/s median 37.3; pass 373 s; max 75.29 degC.
* Threads are short: 209 of 215 HOOK..TAKEAWAY segments are one sentence; 542 characters per
  thread on average; 4 of 43 state a number from the source text; 43 of 43 SOURCE segments
  are the link alone. Recorded as TD-034.
* The first tag was not `[HOOK]` in 27 of the 35 failed attempts, including every attempt of
  all 7 FAILED items. Recorded as TD-035.
* No Citation error (A12 not revisited); no repetition flag; TD-028 "None" check 0 in S, M, F.

### Verification (user's machine, 2026-12-03)

Output seen by the reviewer unless marked.

* F1: snapshot of data\arip.db with `tools/measure_ranking_pool.py snapshot` = 7a7d6541…5103
  (the Stage 2 state); data\ann_index.usearch copied in the same window; copies base, S, M, F
  equal to base.
* F2: live hashes identical before the snapshot and after every step, including a final
  `--run-dir base --after` after all runs ("LIVE DATA UNCHANGED: True"): data/arip.db
  b57d9e93…f673, data/ann_index.usearch c7cefd9c…5c0a, logs/arip.log 56d1aa8d…7b5d. The per-run
  `--after` was seen for S and M; F's was not pasted (the final base check covers it).
* F3: S pre-flight FAIL on P7 only (40 index-only ids, 0 missing; index 179, reconcile set 139);
  the reviewer's read-only query on copy S: all 40 are the pre-§5.7.1 vectors of ENRICHED
  huggingface_models (24) and huggingface_spaces (16) items. All other lines True.
* F4: S log `ann_index_reconciled checked=139 restored=0 removed_excluded_source=40`.
* F5: evidence S, M, F: PASS each.
* F6: arip-llm, HF_HUB_OFFLINE=1: `python -m pytest -q --no-cov --run-gpu
  tests/integration/test_llm_gpu.py` → 1 passed in 11.53 s.
* F7: .venv: `torch.cuda.is_available()` → False; `python -m pytest -q --no-cov` → 995 passed,
  1 skipped (85.86 s).
* F8: `git status --short` empty after the runs. No arip process left (user reported).

### Rulings (2026-12-04, 2026-12-09)

* A1 exception (2026-12-03): S may run although P7 failed; for S only and for P7 only.
* R1 (2026-12-04): Q10 extended. Raters are the user, two others (one technical, one
  non-technical), the advisor and the external model; same sample, blind, independent.
* R2: Batch 11 closes now (Q13 (a): all seven gate lines evidenced). Ratings go into a
  separate evaluation addendum commit when they arrive; Q11 is satisfied for the export now.
* R3: the output-brevity finding and the first-marker finding are recorded as new debt
  (TD-034, TD-035).
* R4: Batch 12 is generation quality calibration, before SDS Phase 5 (review), measured on the
  same M selection from copy base, so before and after are comparable.
* R5: fix the P7 false alarm in `stage9_preflight.py` (outside the repository) and the missing
  full stop in the TD-015 and TD-007 additions.

### Closure

Batch 11 closed; the SDS Phase 4 gate passed. Ratings pending, as an evaluation addendum.

* `project_log/TECHNICAL_DEBT.MD`: TD-034 and TD-035 added; full stop before "Also (Stage 8
  triage)" in TD-015 and TD-007; TD-020 (Removed Debt) records the Stage 9 confirmation.
* Outside the repository: `stage9_preflight.py` P7 now counts the index-only vectors of
  excluded-source items that the §5.7 query returns as "expected removal by reconciliation
  (§5.7.1)" and fails only on other index-only ids or any database-only id (SHA-256
  fdbb5563f5dacffce41b60060bcb76711c9a261dcb1c72e9a4fbaa8b09218382); `stage9_check.py` with
  four new P7 checks, 91/91 PASS (7fcda50210ae599ac70de9df38d2e16eadfcdc2252c927c65860b2392f28a51c);
  `stage9_measure.py` for the two measurements
  (7dc7e7896f0984599e8b93bcfc55ecba1341c45d4a920ac4db6593b8f824f3a6).
* No code, test, config or SDS change. DECISIONS unchanged: R4 is a plan, recorded here, in
  CURRENT_STATE and in ROADMAP.

# Batch 12 – Generation quality calibration

Basis: the Batch 11 closure commit 41bd760 and the Batch 12 PRE-CODE (arip-batch12-precode.txt,
SHA-256 ae7bcd85…ec1f). Purpose: TD-034 (brevity) and TD-035 (first-marker failures), ruled
2026-12-09 (R4).

### Rulings (2026-12-10)

* Q1 (a) F-A: six parts, each sized to one post.
* Q2 (b): fuller targets only when the description has at least 400 characters.
* Q3 (a): arms C, P, T, TP × 3 seeds. Q4 (a): penalty 1.0 in P and TP. Q5 (a): seeds 1000,
  2000, 3000.
* Q6 (a): experiment trees outside the repository.
* Q7 (a): parser rule FT decided after round 1 from the offline replay.
* Q8 (a): no validator change.
* Q9 (a): an invented, clearly fictional worked example, only if round 2 is needed.
* Q10 (a): temperature 0.4 only if D1 is missed after round 1.
* Q11 (a): 7B out of Batch 12.
* Q12: decision rule of section 6 approved as written.
* Q13 (a): AFTER rows shuffled with a new recorded seed.
* Q14: the Turkish version was made on the rater's side with Gemini, instructions unknown; for
  AFTER the same rater is asked to translate the same way; that rater's R2 and R4 are reported
  separately.
* Q15 (a): determinism check. Q16 (a): one D-entry D-018 at the end of the batch plus the
  evaluation record. Q17 (a): correct the LF sentence. Q18 (a): three sessions, one seed each,
  arms rotated as in section 4.6.
* Also ruled: after the human BEFORE ratings are in, the reviewer adds a non-blind faithfulness
  audit (claim by claim against the source text) of the 12 BEFORE threads, and later of the 12
  AFTER threads; it is recorded separately from the rater panel and is not part of the decision
  rule.
* The user is not a member of the blind rater panel: before rating, the user had seen one reviewer
  comment on Row 02 and the external model's ratings and comments. The user's view is recorded
  separately as the product owner's open assessment. The BEFORE panel: rater A (rated a rater-side
  Gemini translation), a second rater, the advisor, and the external model; the external model's
  BEFORE ratings were received on 2026-12-10.
* AFTER human sheet: answer lines under each row (layout only; content and criteria unchanged).

### Plan

* Arms, each a generation-only run on a fresh copy of base, cap 50, the same 50 items as Stage 9
  run M: C (shipped template, repetition_penalty 1.1), P (shipped, 1.0), T (variant template,
  1.1), TP (variant, 1.0); temperature 0.7, top_p 0.95, max_new_tokens 1024, max_retries 2.
* The variant template stays out of the repository: it is used only in an experiment tree (the
  committed code from `git archive`, with only config/prompts/thread_en.j2 replaced) until a run
  result and a ruling decide. Its wording awaits verbatim approval before any run (SHA-256
  add2c5c5…dc3d, LF).
* Three sessions, one seed each: 1 = C P T TP (1000), 2 = P T TP C (2000), 3 = T TP C P (3000).
  Session 1 adds the determinism check (C, seed 1000, cap 5, twice).
* Decision rule (PRE-CODE section 6), pooled over 3 seeds × 50 items against C: first tag not
  [HOOK] at most half of C's, with the ordering rule and a paired bootstrap (D1); numbers carried
  at least 50% (D2); papers' parts with median at least 150 characters, at least 70% in 120–280
  (D3); SOURCE a sentence ending with the link in at least 90% (D4); guards G1–G6 (GENERATED
  rate, unsupported numbers, parse failures, repetition, the 280 limit, speed, duration, A7).
  Fewest changes wins (P, T, TP). The AFTER rating then decides shipping: mean R1 may fall by at
  most 0.25 and the mean of R2–R4 must rise.
* Round 2 (worked example, temperature 0.4) only if no arm qualifies.

### Delivered

* Outside the repository (C:\Users\ASUS\arip-checks), SHA-256:
  * `b12_tree.py` 6502d735b8b28b65eb998310800eab2877795407860d7961b808fc7b95c5a4ed
  * `stage9_preflight.py` with mode `calib`
    d62ca6051960c8651acad2ff0e4cce9287cb7aa3899f5062ff650c9c3724aee3
  * `b12_measure.py` 82195db9d06223c02338fc2dee45bbfb06f565bc2d3914151fe17050da3b11f5
  * `replay_parser.py` 7fd548e20f116089c8b59f2e4e412acaecd03005df811cccf792979def021476 (as cited
    in the PRE-CODE)
  * `stage9_export.py` with `after-sheet`, the human AFTER sheet and `read-human`
    afae72cade6af4a46d180d5d1f14b0a87408243a1feb1f774f4f7a528aa419d8
  * `b12_session.ps1`, every exit path ending its children
    f1afce8701cd50f1eade03b3d8cb8c62d6d550d6e3ff832ab5a3fc33cdcf4823
  * `b12_check.py` 21b9adc5cd03dd6e69493f759ef55c12fd7c698a3c8b7d4ae0034e358829cd1e
  * `b12_thread_en_T.j2` (the variant template, for approval)
    add2c5c576a652622e3ec409b4f5f9af3b46fb8701b255774efe11f8356ddc3d
* Verification before delivery: `b12_check.py` 114/114 PASS; its 9 `b12_session.ps1 -DryRun`
  checks and 2 `-SelfTest` checks not run there (no Windows or PowerShell in that environment).
  21 of 21 deliberate code mutations of the new scripts caught, and 15 of 15 for the cleanup and
  the human sheet. `stage9_check.py` (unchanged) 91/91 PASS with the extended pre-flight and
  export.
* Repository: this section; the Q17 correction in the Stage 9 evaluation record; CURRENT_STATE and
  ROADMAP (Batch 12 in progress). No code, test, config or SDS change.

### Session 1 (2026-12-11)

* First start 20:05:14 stopped 6 s into C-1000 RUN: under `Set-StrictMode -Version 2.0`,
  `Get-HotSeconds` in `b12_session.ps1` read `.Count` of a one-line CSV (nvidia-smi had written
  only its header). The cleanup ended the child and the sampler and wrote `interrupted:` as
  designed. The run directory is kept as `runs\C-1000.aborted1`; live data unchanged. The
  self-test had not exercised this path (it passes no CSV).
* Fix by the reviewer, three lines (the three pipeline results in `Get-HotSeconds` wrapped in
  `@()`): `b12_session.ps1` SHA-256
  df5ea7906540cbcb8d1aab1d7da248dec919fe80d43e8b36fb99dc4a95fcc88e; the previous version kept as
  `b12_session.v1.ps1`; test script `b12_hot_test.ps1`
  8f4eb01107ec865e3bd21f87146e0550ec56ea7c2efaa539c6dd8920568d82e0. The 9 static cleanup checks
  of `b12_check.py` pass on the fixed file.
* Second start 20:18:56, completed 20:54 (session-1-20261211-201856.log), seed 1000:

  | Run | GENERATED/FAILED | First-attempt pass | First tag not [HOOK] | Numbers carried | Median part | tok/s median | Max °C |
  |---|---|---|---|---|---|---|---|
  | C | 46/4 | 36/50 | 23% | 11% | 94 | 37.5 | 74.8 |
  | P | 48/2 | 43/50 | 3% | 39% | 93.5 | 25.6 | 72.7 |
  | T | 48/2 | 35/50 | 0% | 60% | 105 | 37.6 | 74.2 |
  | TP | 49/1 | 37/50 | 0% | 64% | 105 | 37.5 | 75.6 |

  Live data unchanged after all six runs; determinism 5 of 5 identical; no A7 stop.
* P-1000 speed: the user played a browser game from about 20:25 to 20:32, during the P run; TP,
  with the same penalty, ran at 37.5 tok/s. Recorded as an environment effect on G6; outputs are
  unaffected (same seed, same output).
* Evidence G2 (VRAM after exit) False for T-1000 and TP-1000: the sampler is killed before
  nvidia-smi flushes its last lines, so no sample after exit exists; the next pre-flight saw
  420–470 MiB in use. A measurement artifact, not a leak.
* Reviewer reading of T-1000 and TP-1000 (without the source texts; to be confirmed in the
  faithfulness audit): the model echoes the template's instructions. In SOURCE, T 10 of the 13
  parts counted as a sentence and TP 16 of 16 are echoes ("One full sentence, not the link
  alone, …"); TP #58 echoes the format descriptions in every part and passed validation; T #61,
  #66, #67 keep a stray marker line in IMPACT. The per-marker descriptions in the variant's
  FORMAT block were the reviewer's design. Unsupported numbers: likely invented T #183, #166,
  #62, #51 and TP #62, #59, #30; rounded T #58, #61 and TP #24; measurement errors T #181 (a
  range) and TP #67 (counted from the listed names). Stars reported as users or awards in T #55,
  #66, #67 (not flagged by the measure).

### Rulings (2026-12-11)

* Q19: text that echoes the template's instructions is not a SOURCE sentence (a measurement
  correction of D4, not a change of D4).
* Q20: new guard G7: a thread whose HOOK–TAKEAWAY parts echo the template or contain a stray
  marker line is not usable; at most 2% of threads.
* Q21: number ranges (e.g. "82.8–84.6%") are read at both ends (a measurement correction).
* `b12_measure.py` is corrected for Q19–Q21 before `decide`, and session 1 is measured again
  from its stored runs (no new generation). Sessions 2 and 3 run unchanged.

### Delivered (measurement correction)

* Outside the repository (C:\Users\ASUS\arip-checks), SHA-256, measure version 2 (Q19–Q21):
  * `b12_measure.py` 66ee8a0bc8491644138b34e15f9ef71c2985b55687cb365ca95cc0690493c2ad
  * `b12_check.py` 8cc7446b45f7faf612ed09cf21aff89378f13eb6c14465532ffc1eb92bed10d7
* Verification before delivery: `b12_check.py` 136/136 PASS; its 9 `-DryRun`, 2 `-SelfTest` and
  1 `b12_hot_test.ps1` checks not run there (no Windows). 31 of 31 deliberate breakages of the
  new rules caught; the earlier 21 and 15 still caught. `stage9_check.py` 91/91 PASS.
* Session 1 is to be measured again by the user from its stored runs (no new generation).

### Ruling (2026-12-14)

* Session 1 measured again with measure version 2. Stray marker lines (Q20 a) occur in both arms
  with the shipped template: C 4 of 46 threads, P 4 of 48, every one a "[TAUGHT] …" line inside
  IMPACT (C #192, #58, #54, #18; P #175, #54, #198, #164); T 3 of 48 (#61, #66, #67); TP 0. With
  the echo, G7 was C 8.7%, P 8.3%, T 6.3%, TP 2.0% (#58). The reviewer read all eight C and P
  cases: none is a false detection. These lines are the unknown-tag lines already recorded in
  TD-035; the validator passes them, so they reach a GENERATED thread's text.
* Q22 (b): G7 compares with the control like G1–G3: a candidate arm passes when its share of
  GENERATED threads with a template echo or a stray marker line is at most max(control's share,
  2%), pooled over the seeds. It still catches what a template adds; it does not fail an arm for
  a defect the shipped system already has. Removing the stray lines is a parser or validator
  matter (TD-035, D-016; Q8 keeps the validator unchanged in Batch 12) and stays open after this
  batch.

### Delivered (Q22)

* Outside the repository (C:\Users\ASUS\arip-checks), SHA-256; G7 bound max(control, 2%):
  * `b12_measure.py` f38a396db52e2604ff063f930f783642e628739bb049a65efcf728f80d459a41
  * `b12_check.py` 6753ed17db9fb1db3df0ed333a75b9b1473ace6230d4c1872768be6997a30b6b
* Verification before delivery: `b12_check.py` 138/138 PASS; 12 Windows-only checks not run
  there. 33 of 33 deliberate breakages caught (3 for Q22); the earlier 21 and 15 still caught.