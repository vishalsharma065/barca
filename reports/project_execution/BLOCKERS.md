# Barça Intelligence — Active Blockers, Data Gaps & Decisions Register

**Last Updated:** 2026-12-24  
**Scope:** Unresolved data gaps, licensing restrictions, technical blockers, and engineering decisions requiring owner approval.

---

## 1. Active Blockers & Technical / Governance Decisions

| ID | Category | Issue / Limitation | Impacted Phases | Status | Resolution / Owner Decision Needed |
|---|---|---|---|---|---|
| **BLK-01** | **Git / Repo Setup** | Workspace `C:\Users\visha\Desktop\barca` had no `.git` repository initialized yet (migrated cleanly from `galactic-skylab`), and existing project files (`barca_intelligence/`, earlier `reports/`, `docs/`, `.gitignore`, `.env.example`) were uncommitted; `.github/modernize/` runtime hooks and `*.sqlite3` were not explicitly listed in `.gitignore`. | Repo Tracking / Phase 8 | `PARTIALLY_COMPLETED` | Initialized `.git` on `main` pointing to `https://github.com/vishalsharma065/barca.git` and committed `reports/project_execution/*`; user decision needed on staging/committing the baseline code & reports and optionally adding `.github/modernize/` + `*.sqlite3` to `.gitignore`. |
| **BLK-02** | **ML Dependencies** | `.venv_barca` currently contains only `Django==5.1.3`, `psycopg[binary]>=3.2.0`, and `python-dotenv>=1.0.0`. `numpy`, `scipy`, `pandas`, and `scikit-learn` (or `lightgbm`) are not installed. | Phase 5B, 5C | `BLOCKED` *(Approval needed before pip install)* | Phase 5A was built 100% dependency-free in pure Python; Phase 5B (`CalibratedClassifierCV` / `HistGradientBoostingClassifier` / GBDT xG & `GMM`/`K-Means`) requires owner approval to install modeling libraries in `.venv_barca`. |
| **BLK-03** | **Full-League Context Missing in DB** | Current PostgreSQL `matches` (`602`) holds **Barça fixtures only**. Opponent teams appear only `1–29` times over 12 seasons (`avg < 8`), blocking unbiased Elo ratings, Dixon-Coles Poisson strength, and external player scouting (`F30`, `F31`). | Phase 5C | `BLOCKED` *(Approval needed for DB expansion)* | Raw full-league `11footy` (`spain.la-liga.csv.zip`, `european-cups.*`) and `OpenFootball` files already exist locally on disk under `data/raw/`. Requires Phase 5C architectural approval to ingest non-Barça matches into `core` or an isolated league-context schema. |
| **BLK-04** | **StatsBomb Licensing & Non-Commercial Restriction** | StatsBomb Open Data (`210` matches `LL 2015/16`–`2020/21`) prohibits commercial use, raw data redistribution, and public raw/derived endpoints, and requires official StatsBomb logo attribution on permitted published figures. `18` matches in `2016/17–2020/21` (Messi-absent) are omitted upstream. | Phase 5B.2, 6, 8 | Permanent Governance Constraint | Keep `BARCA_ENABLE_PRIVATE_STATSBOMB_ANALYTICS=False` for any external/public-facing deployment (`StatsBombRestrictedError`), retain raw JSONs under gitignored `data/raw/statsbomb/`, and mark StatsBomb outputs `private_local`. |
| **BLK-05** | **11footy Upstream Provenance** | `11footy-dataset` carries `CC BY-NC 4.0` on its own packaging (`commercial_allowed=False`, `raw_redistribution_allowed=False`), with upstream third-party feed provenance not independently cleared for commercial/public redistribution. | Phase 6, 8 | Permanent Governance Constraint | Keep raw datasets gitignored and personal/non-commercial; defer public hosting clearance review until Phase 8. |

---

## 2. Verified Historical Data Gaps (Source-Level)

| ID | Missing Data | Exact Gap Scope | Analytical Impact | Planned Resolution Phase |
|---|---|---|---|---|
| **GAP-01** | **Copa del Rey (`CDR`)** | `2015/16–2019/20` and `2025/26–2026/27` completely absent; `2020/21–2024/25` (`22` matches) have scores/dates only (`0` lineups, `0` formations, `0` shots, `0` events, `0` xG). | Truncated cross-competition rolling form & rest-day gaps; zero `CDR` player/tactical analytics. | Phase 5D (external source / API-Football) |
| **GAP-02** | **Other Cups & Friendlies** | `Spanish Super Cup (SUP)` (`2015/16–2026/27`), `FIFA Club World Cup (CWC)` (`2015/16`), and `Club Friendlies (FR)` (`0` rows). | Same mid-season cup rest-day caveat noted in `rolling_form.py`. | Phase 5D |
| **GAP-03** | **UEFA / Non-LL Expected Goals (`xG`) & Key Passes** | `CL` (`111` matches), `EL` (`8`), `USC` (`1`), plus `BARCA_2026-27_LL_2026-11-08_11F108996` have `xg_11f_vesta=NULL` and `key_passes_11f=NULL` (`3,619` coord-bearing commentary shots have `xg=NULL`). | Zero non-LL `11footy` finishing `G - xG` today; one `CL` match (`2016-02-23` Arsenal 0–2) lacks shots entirely. | Phase 5B.1 (`internal_est_xg_v1` fills shot xG gaps non-destructively) |
| **GAP-04** | **Post-`2020/21` Event Stream (`Passes`, `Pressures`, `Carries`, `Tackles`)** | Free `StatsBomb` stops after `2020/21`; `11footy` player box scores lack passes/tackles/pressures; `10` `CL 2017/18` team rows are placeholder zeros (`is_passes_placeholder=True`). | No passing networks, progressive carries, or pressing similarity post-`2020/21` (`Pedri`/`Yamal`/`Gavi`). `Player.usual_position_group` stays coarse (`GK/DF/MF/FW`). | Commercial feed only (`Phase 5D`, currently not free) |
| **GAP-05** | **Half-Time Scores & Manager Tenures** | `Match.home_goals_half_time` / `away_goals_half_time` (`0/602` populated); no manager/coach tenure table. | Formation comparisons suffer coach-era confounding; half-time live models blocked. | Phase 5C (on-disk raw backfill) & Phase 5D (curated manager timeline) |

---

## 3. Previously Resolved Decisions & Data Quality Issues (Audit Baseline)

- **Resolved in Stage 2:** Added Option B shot-referenced players (`46984`, `47372`), quarantined `1` self-substitution defect (`1253840302584796`) via `MatchEvent.objects.valid_substitutions()`, flagged `10` `CL 2017/18` zero-coded placeholders (`ZERO_CODED_FEED_STATS_UCL_1718`), documented `2,435` upstream minute offsets verbatim.
- **Resolved in Stage 3:** Enforced conservative `1,251` exact StatsBomb player linking, keeping `9` probable/ambiguous identities (`5` + `4`) unlinked (`canonical_player=NULL`) and isolating the two 11footy over-merge collisions (`30306`, `2905`).
- **Resolved in Stage 4:** Confirmed `Own Goal` orientation (`team_id` records conceding team) in Stage 5A.3 so timeline scoreboard reconstruction hits `550/550` (`100%`).
