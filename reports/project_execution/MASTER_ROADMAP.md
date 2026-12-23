# Barça Intelligence — Master Project Roadmap

**Repository Root:** `C:\Users\visha\Desktop\barca`  
**Remote:** `https://github.com/vishalsharma065/barca.git`  
**Last Updated:** 2026-12-24  
**Status Vocabulary:** `NOT_STARTED` | `IN_PROGRESS` | `BLOCKED` | `COMPLETED` | `PARTIALLY_COMPLETED`

---

## 1. Project Vision & Core Principles

Build **Barça Intelligence**, a personal, non-commercial FC Barcelona historical football analytics platform covering seasons `2015/16` through `2026/27` and future seasons, built on a canonical PostgreSQL database and Django backend (`core` + `analytics`), progressing sequentially from audited historical ingestion and deterministic analytics into calibrated machine learning, full-league opponent context, a complete web match centre, and interactive football mini-games.

**Non-Negotiable Architecture & Licensing Rules:**
1. **Never overwrite raw data (`data/raw/`)** or mix provider statistical definitions (`11footy_vesta_xg` vs `statsbomb_xg`).
2. **Preserve `NULL` vs. genuine zero (`0`):** Unavailable competitions/layers remain `NULL`, never coerced to zero.
3. **StatsBomb isolation & private-local firewall:** `sb_*` tables and `statsbomb_similarity` / tactical / 360 analytics stay strictly gated behind `BARCA_ENABLE_PRIVATE_STATSBOMB_ANALYTICS` (`private_local` only; never exposed on public endpoints or redistributed commercially/publicly; attribution logo required on permitted local visualizations).
4. **Canonical match & identity integrity:** Internal `canonical_match_key`, conservative `'Exact match'` identity linking for StatsBomb (`1,251` linked, `9` unresolved excluded), and zero retroactive corruption of played/scheduled boundaries (`572` played / `30` scheduled).

---

## 2. Phase Overview & Status Matrix

| Phase | Scope | Overall Status | Dependencies |
|---|---|---|---|
| **Pre-Phase / Audit** | Multi-source data coverage audit, reconciliation, OpenFootball validation, final audit | `COMPLETED` | Raw manifests & source repos |
| **Phase 1** | Database design (`reports/database_design/`), Django + PostgreSQL setup, canonical schema & `602` Barça fixtures import | `COMPLETED` | Audit complete |
| **Phase 2 — Stage 1** | 11footy player identities (`3,219`), lineups (`22,427`), formations (`1,100`), substitutions (`4,207`), player stats (`22,423`) | `COMPLETED` | Phase 1 |
| **Phase 2 — Stage 2** | 11footy full events (`48,537`), shots (`14,586`), team stats (`1,918`), Option B shot players (`2`) | `COMPLETED` | Phase 2 Stage 1 |
| **Phase 3 (Stage 3)** | Isolated StatsBomb `sb_*` schema (`210` matches, `799,763` events, `227,163` passes, `5,303` shots, `128,840` 360 frames) | `COMPLETED` | Phase 1 & 2 |
| **Phase 4 (Stage 4)** | `analytics` Django app, precomputed rollups (`ATMS` `1,204`, `ATSS` `44`, `APSS` `834`), read-only query services & firewall | `COMPLETED` | Phases 1–3 |
| **Phase 5A** | Deterministic Analytics & ML Feasibility Planning + Features 1–5 (Performance, Finishing, Formations/Subs, Rolling Form, Similarity) | `COMPLETED` | Phase 4 |
| **Phase 5B** | High-value calibrated ML on existing ingested data (`internal_est_xg_v1` + private-local StatsBomb xT & progression motifs) | `NOT_STARTED` | Phase 5A + Tracking Commit |
| **Phase 5C** | Full-league non-Barça ingestion from on-disk archives -> Chronological Opponent Elo, Dixon-Coles Poisson & match outcome prediction | `NOT_STARTED` *(Design-gated by ingestion approval)* | Phase 5B (or independent approval) |
| **Phase 5D** | Historical competition & external gap expansion (`CDR` earlier seasons/lineups, `SUP`, `CWC`, post-`2020/21` tactical/odds sources) | `NOT_STARTED` | External source approval / licensing |
| **Phase 6** | Complete Django web frontend, interactive Match Centre, Player & Team Hubs (respecting StatsBomb firewall) | `NOT_STARTED` | Phases 4–5A (5B/5C progressive enhancements) |
| **Phase 7** | Interactive FC Barcelona football mini-games (guess the XI, match/player trivia, stat duels) powered by canonical DB | `NOT_STARTED` | Phase 6 UI shell & Phase 4 data layer |
| **Phase 8** | Productization, hardening, automated CI, performance tuning, backup/recovery, licensing compliance review & release | `NOT_STARTED` | Phases 5–7 |

---

## 3. Detailed Phase Specifications & Remaining Execution Plan

### Phase 5B — Advanced Analytics & Machine Learning (Existing Data)
- **Status:** `NOT_STARTED`
- **Dependencies:** Phase 5A complete; PostgreSQL `Shot` (`10,839` LL tracked, `3,619` coord-bearing commentary), `SbPass` (`227,163`), `SbEvent` (`186,699` Carries), `SbShot` (`5,303`); `scikit-learn` / modeling packages installation decision if needed.
- **Tasks:**
  1. **5B.1 Internal Calibrated Shot xG Model (`internal_est_xg_v1`):**
     - Train & calibrate on `10,839` `LL` `Shot(layer='tracked')` using strictly shared geometry/context features (`distance_m`, `angle_degrees`, `x_raw`, `y_raw`, `body_part`, `situation`, `is_penalty`, `home_away`).
     - Enforce chronological splits (Train `2015/16`–`2021/22` -> Val `2022/23`–`2023/24` -> Out-of-time Test `2024/25`–`2026/27`) plus 5-fold `GroupKFold(groups=match_id)`.
     - Benchmark Logistic Regression -> Spline Logistic Regression -> calibrated GBDT (`CalibratedClassifierCV`) against held-out `is_goal` (Log Loss, Brier Score, ECE) and `11footy_vesta_xg` rank correlation.
     - Persist predictions for uncovered coordinate-bearing `CL`/`EL`/`USC`/`2026-11-08` shots in an **additive `analytics` table/model (`xg_model_name='internal_est_xg_v1'`)** without altering `core.Shot.xg` (`NULL` preserved).
  2. **5B.2 StatsBomb Markov Expected Threat (xT) & Progression Motif Clustering (`private_local` only):**
     - Compute `12x8` Markov xT value iteration surface over `227,163` passes + `186,699` carries + `5,303` shots (`210` matches).
     - Fit `K-Means` / `GMM` spatial progression clusters (`k` selected via Silhouette/BIC) with sensitivity check excluding `26` `xy_fidelity_version=NULL` matches.
     - Store local-only artifacts outside public routes, gated behind `require_statsbomb_enabled()`.
- **Acceptance Criteria:** Calibrated test Log Loss & Brier improve over uncalibrated baseline; Spearman correlation verified vs `11footy_vesta_xg`; zero contamination of `core.Shot.xg`; StatsBomb firewall preserved; tests & execution log updated.

### Phase 5C — Full-League Ingestion & Predictive Modelling
- **Status:** `NOT_STARTED` *(Currently gated on approval to expand `core`/auxiliary full-league tables from `data/raw/`)*
- **Dependencies:** User approval to ingest non-Barça matches from `data/raw/11footy/` (`spain.la-liga.csv.zip`, `european-cups.champions-league.csv.zip`, `europa-league.csv.zip`) and `data/raw/openfootball/`.
- **Tasks:**
  1. Ingest full-league fixtures & results (`~4,300+` matches `2015/16`–`2026/27`) cleanly without breaking FC Barcelona canonical keys or `analytics` Barça-only assumptions.
  2. Backfill `Match.home_goals_half_time` / `away_goals_half_time` if approved.
  3. Implement zero-leakage chronological **Elo / Glicko-2** and **Dixon-Coles Poisson** team attack/defense ratings updated strictly prior to each kickoff.
  4. Train and backtest match outcome (`W/D/L`) & scoreline (`GF, GA`) models (Elo baseline, Dixon-Coles Poisson GLM, Ordered Logit, Regularized GBDT) with expanding season-by-season validation (RPS, Log Loss, Brier, Poisson Deviance).
  5. Optional full-league La Liga `11footy` box-score player ingestion for league-wide scouting comparisons (`F31`).
- **Acceptance Criteria:** Strict `t - 1` shift invariance tests pass; zero leakage from future fixtures; expanding-window calibration beats home/away base rates.

### Phase 5D — Historical Competition & Data-Gap Expansion
- **Status:** `NOT_STARTED`
- **Dependencies:** Decision on external/commercial data acquisition (`API-Football`, historical cup archives, manager tenures CSV, closing odds CSV).
- **Tasks:**
  1. Acquire/backfill `Copa del Rey` (`2015/16–2019/20`, `2025/26–2026/27` + lineups/events/stats across all seasons), `Spanish Super Cup` (`2015/16–2026/27`), and `FIFA Club World Cup` (`2015/16`).
  2. Add curated Barça manager/coach tenure timeline (`Luis Enrique` -> `Valverde` -> `Setién` -> `Koeman` -> `Xavi` -> `Flick`) to remove coach-era confounding in formation analytics.
  3. Evaluate optional closing market odds archive (`SP1`) strictly for Stage 5C model benchmarking.
- **Acceptance Criteria:** Target competition gaps ingested idempotently with provenance manifests and updated `FINAL_COVERAGE_REPORT` metrics.

### Phase 6 — Complete Website & Match Centre
- **Status:** `NOT_STARTED`
- **Dependencies:** Phases 4 & 5A (`analytics/services/`), URL routing & template/frontend architecture approval, StatsBomb public-vs-local isolation policy enforcement (`BARCA_ENABLE_PRIVATE_STATSBOMB_ANALYTICS=False` on any public views).
- **Tasks:**
  1. Build Django views / templates / JSON endpoints for:
     - **Season & Competition Dashboard:** Results, standings/points-per-match, rolling form trends (`11footy`/canonical).
     - **Match Centre:** Timeline (goals, cards, score-state substitutions), starting XI, bench & formation diagrams, `11footy` shot map (`meters_105x68` -> render projection).
     - **Player Analytics Hub:** Season performance percentiles (`270/450/900`), finishing (`G - xG`), season evolution, and `11footy_similarity` explorer.
     - **Formation & Substitution Explorer:** Coach-era/formation tables and timing/score-state charts.
     - **Optional Private-Local StatsBomb Lab:** Conditionally mounted ONLY when `BARCA_ENABLE_PRIVATE_STATSBOMB_ANALYTICS=True` & local host guard passes, carrying mandatory StatsBomb logo attribution.
- **Acceptance Criteria:** Zero `StatsBomb` data exposed when firewall is `False`; responsive match centre & player pages backed 100% by verified `analytics/services/`; Django view & permission tests passing.

### Phase 7 — Football Mini-Games
- **Status:** `NOT_STARTED`
- **Dependencies:** Phase 6 web shell & static asset pipeline, Phases 1–4 verified match/player/lineup records.
- **Tasks:**
  1. **Barça XI Builder / Guess the Starting XI:** Pick a famous historical match (e.g., *Clásico*, UCL knockouts) and reconstruct the starting XI & formation from `MatchLineup` + `MatchFormation`.
  2. **Who's That Blaugrana / Stat Duel:** Compare anonymized seasonal box-score profiles from `AnalyticsPlayerSeasonSummary` or guess teammates/opponents across `2015/16`–`2026/27`.
  3. **Season & Scoreline Trivia / Higher-or-Lower:** Match scores, top scorers, sub timings, and appearance streaks backed by live PostgreSQL queries.
- **Acceptance Criteria:** Game generators exclude `scheduled` matches and incomplete `CDR` lineup gaps automatically; deterministic seeding & scoring unit tests pass.

### Phase 8 — Productization & Final Release
- **Status:** `NOT_STARTED`
- **Dependencies:** Phases 5–7 complete.
- **Tasks:**
  1. Security & licensing compliance audit (confirm zero raw data in Git, `BARCA_ENABLE_PRIVATE_STATSBOMB_ANALYTICS=False` production defaults, no exposed `.env` or debug mode).
  2. Query optimization, caching/indexing verification, PostgreSQL backup/restore runbook, and one-command reproducible rebuild verification.
  3. GitHub Actions CI (`manage.py check`, `makemigrations --check --dry-run`, automated unit tests against PostgreSQL service container).
  4. Final release documentation & deployment readiness checklist.
- **Acceptance Criteria:** Clean CI pipeline, verified reproducible fresh database rebuild, zero open `BLOCKED` compliance issues.
