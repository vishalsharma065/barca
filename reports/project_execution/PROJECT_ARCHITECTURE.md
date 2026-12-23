# Barça Intelligence — Project Architecture

**Last Updated:** 2026-12-24  
**Workspace Root:** `C:\Users\visha\Desktop\barca`  
**Backend Stack:** Python `3.13` (`.venv_barca`), Django `5.1.3`, `psycopg[binary]`, `python-dotenv`, PostgreSQL `17` (`127.0.0.1:5432`, DB `barca_intelligence`)

---

## 1. Repository & Directory Topology

```
C:\Users\visha\Desktop\barca\
├── .env                          # Local DB creds & BARCA_ENABLE_PRIVATE_STATSBOMB_ANALYTICS (gitignored)
├── .env.example                  # Committed env template
├── .gitignore                    # Ignores .env*, .venv_barca/, data/, __pycache__/, *.pyc, *.log, staticfiles/
├── .venv_barca/                  # Isolated Python 3.13 virtual environment (gitignored)
├── data/                         # Immutable raw datasets + SHA-256 manifests (gitignored)
│   └── raw/
│       ├── 11footy/              # 11footy CSV/ZIP archives + SOURCE_MANIFEST.json
│       ├── statsbomb/            # hudl/open-data subset (210 events, 210 lineups, 35 360) + STATSBOMB_SOURCE_MANIFEST.json
│       └── openfootball/         # OpenFootball Spain LL + CDR archives + OPENFOOTBALL_SOURCE_MANIFEST.json
├── docs/
│   └── DATA_COVERAGE_AUDIT.md    # Initial multi-source audit report
├── reports/
│   ├── project_execution/        # Permanent execution tracking docs (Roadmap, Log, Blockers, Completion, Architecture)
│   ├── final_coverage_audit/     # Canonical 602-match CSV & licensing register
│   ├── match_reconciliation/     # 11footy <-> StatsBomb mapping outputs
│   ├── openfootball_audit/       # OpenFootball CDR & LL validation outputs
│   ├── database_design/          # PostgreSQL ERD, schema, data dictionary & mapping specs
│   ├── stage1_validation/        # Stage 1 read-only PG validation
│   ├── stage2_validation/        # Stage 2 completion & audit report
│   ├── statsbomb_stage3/         # Stage 3 Phase A audit + Phase B verification report
│   ├── stage4_analytics/         # Stage 4 design, metric dictionary, limitations & final audit
│   └── stage5_ml_planning/       # Stage 5 ML feasibility, roadmap & Stage 5A Features 1–5 reports
└── barca_intelligence/           # Django project root
    ├── manage.py
    ├── requirements.txt          # Django==5.1.3, psycopg[binary]>=3.2.0, python-dotenv>=1.0.0
    ├── barca_intelligence/       # settings.py, urls.py (admin/ only), wsgi.py, asgi.py
    ├── core/                     # Canonical entities, Stage 1-3 ingestion & isolated sb_* tables
    └── analytics/                # Stage 4 summary tables + Stage 4/5A read-only query services
```

---

## 2. Django Apps, Models & PostgreSQL Schema (`29` Models / Tables)

### 2.1 `core` App (`core/migrations/0001` – `0004`)
Responsible solely for canonical entities, provider provenance mappings, raw ingestion logs, `DataQualityIssue` tracking, Stage 1–2 `11footy` / `OpenFootball` tables, and isolated Stage 3 `sb_*` tables:

- **Canonical & Governance (`0001_initial`, `13` tables):**
  `DataSource` (`3`: `11footy`, `openfootball`, `statsbomb`), `IngestionRun` (`7`), `Competition` (`8`), `Season` (`12`), `CompetitionSeason` (`96`), `Team` (`81`), `TeamSourceMapping` (`105`), `Venue` (`0`), `Player` (`3,221`), `PlayerIdentityMapping` (`6,695`), `Match` (`602`: `572` played, `30` scheduled), `MatchSourceMapping` (`1,268`), `DataQualityIssue` (`113`).
- **Stage 1 & 2 11footy Layer (`0002`, `0003`, `6` tables):**
  `MatchFormation` (`1,100`, `uq_mf_nulls_not_distinct`), `MatchLineup` (`22,427`), `PlayerMatchStatistic` (`22,423`), `MatchEvent` (`48,537`; custom manager `.valid_substitutions()` returns `4,206`), `Shot` (`14,586`: `10,839` tracked + `3,747` commentary), `TeamMatchStatistic` (`1,918`).
- **Isolated Stage 3 StatsBomb Layer (`0004`, `7` `sb_*` tables):**
  `SbMatch` (`210`, 1-to-1 `Match` + SHA-256 pointers to `events`/`lineups`/`three-sixty` on disk), `SbPlayer` (`1,260`: `1,251` Exact canonical links + `9` unresolved `NULL`), `SbMatchPlayer` (`7,935`), `SbEvent` (`799,763`, `yards_120x80`), `SbPass` (`227,163`), `SbShot` (`5,303`), `SbFreezeFrame` (`128,840`, indexing `2,181,953` disk 360 points).

### 2.2 `analytics` App (`analytics/migrations/0001_initial`)
Derived, idempotently rebuildable FC Barcelona analytics tables (`4` tables):
- `AnalyticsBuildRun` (`analytics_build_runs`, `2` runs)
- `AnalyticsTeamMatchSummary` (`analytics_team_match_summary`, `1,204` rows — `602` matches × 2 sides; separates `11f_core`, `11f_feed`, `11f_vesta_xg`, and `sb_*`)
- `AnalyticsTeamSeasonSummary` (`analytics_team_season_summary`, `44` rows — `32` Barça comp-seasons + `12` `ALL_COVERED` rollups)
- `AnalyticsPlayerSeasonSummary` (`analytics_player_season_summary`, `834` rows across `179` canonical Barça players; stores `minutes_with_key_passes`, `minutes_with_11f_xg`, `sb_minutes_covered_11f`)

---

## 3. Data Pipelines & Management Commands

1. `core`: `import_barcelona_matches` — loads canonical inventory CSV (`REPORTS_DIR/final_coverage_audit/canonical_barcelona_match_inventory.csv`).
2. `core`: `import_11footy_stage1` — lineups, formations, substitutions, player stats, player identity merges.
3. `core`: `import_11footy_stage2` — full events, tracked/commentary shots (`meters_105x68`), team `report`/`feed` stats, placeholder suppression, Option B shot-only players.
4. `core`: `import_statsbomb_stage3` — SHA-256 manifest verification + isolated `sb_*` ingestion (`--skip-checksum-verify` optional).
5. `analytics`: `build_analytics_stage4` — full transactional rebuild of `ATMS`, `ATSS`, `APSS` asserting Stage 1–3 snapshot invariance.

---

## 4. Analytics Services Layer (`barca_intelligence/analytics/services/`)

| Module | Responsibilities | Access Scope |
|---|---|---|
| `capabilities.py` | `StatsBombRestrictedError`, `SemanticStatus`, `require_statsbomb_enabled()`, match & comp-season coverage descriptors | Shared Guard |
| `match_queries.py` | `get_match_summary`, `get_match_timeline`, `get_match_shot_map` (`meters_105x68` -> render-only `%`) | `boxscore_only` |
| `team_player_queries.py` | `get_team_season_table`, `get_rolling_team_form` (delegates to `rolling_form`), `get_player_season_stats` | `boxscore_only` |
| `tactical_sb.py` | `get_sb_passing_network`, `get_sb_match_tactical_summary`, `get_sb_360_frame` (lazy SHA-256 disk JSON reader) | `private_local` only |
| `player_performance.py` | `safe_per_90`, `compute_midrank_percentiles`, `get_player_season_profile`, `compare_players_in_competition_season`, `get_player_career_profiles` | `boxscore_only` (optional gated `private_local`) |
| `finishing.py` | `get_player_finishing_profile`, `compare_player_finishing`, `get_player_historical_finishing` | `boxscore_only` (optional gated `private_local`) |
| `formation_substitution.py` | `get_formation_analytics`, `get_substitution_analytics`, `get_substitution_before_after_analysis` | `boxscore_only` (optional gated `sb` shifts) |
| `rolling_form.py` | `get_team_recent_form`, `get_rolling_form_series`, `get_season_to_date_form`, `get_pre_match_form_features` | `boxscore_only` (optional gated `private_local`) |
| `player_similarity.py` | `get_player_similarity_vector`, `find_similar_players`, `compare_two_players_similarity`, `get_player_season_evolution` | Separated: `11footy_similarity` (`boxscore_only`) / `statsbomb_similarity` (`private_local`) |

---

## 5. Frontend Structure & Licensing Boundaries

- **Frontend / Public APIs:** **`NOT_STARTED`**. Currently `barca_intelligence/urls.py` routes only `admin/`. No public JSON views or HTML templates exist yet (planned for Phase 6–7).
- **Licensing Firewall (`settings.BARCA_ENABLE_PRIVATE_STATSBOMB_ANALYTICS`):**
  - Every `sb_*` query service invokes `require_statsbomb_enabled()`, raising `StatsBombRestrictedError` when `False`.
  - Any future web/API deployment (Phase 6–8) **must** keep `BARCA_ENABLE_PRIVATE_STATSBOMB_ANALYTICS=False` outside local private mode.
  - `11footy` (`CC BY-NC 4.0`) and `StatsBomb` remain strictly personal/non-commercial and never redistributed raw.
