# DECISIONS.md

## Architecture Decisions
- Shared Python package path: `shared-logic/src/shared_logic`.
Rationale: keeps aggregation and reporting on one domain/storage implementation to avoid drift.

- Snapshot export uses `sqlite3.Connection.backup`.
Rationale: provides a consistent SQLite snapshot artifact without copying live DB files directly.

- Local runtime serves two ports (`8080` main, `8081` testing) via two Werkzeug dev servers.
Rationale: convenient single-process local development topology; not a production deployment model.

- Testing data root is `test-data/` with optional `TEST_DATA_DIR` override.
Rationale: keeps testing DB/snapshots isolated from production `data/` paths.

- Runtime clock configuration requires explicit `HAA_LATITUDE` and `HAA_LONGITUDE`.
Rationale: avoids silent location defaults and forces explicit, auditable clock semantics.

## Analytics Interpretation Decisions
- Holding time and user-initiated transitions are preserved separately.
Rationale: raw occupancy mostly reflects what the active automation model caused
the system to do, while user transitions are the main corrective signal about
what the user wanted instead.

- Analytics is preference-oriented rather than occupancy-oriented.
Rationale: reporting should emphasize inferred preference from modeled dynamics,
not only actual dwell time by state.

- KDE is the temporal smoothing layer for weekly bucketed statistics.
Rationale: 5-minute time-of-week buckets are sparse enough that neighboring
times should inform each other before downstream inference.

- CTMC stationary distribution is the primary preference estimate.
Rationale: the inferred chain's expected long-run time allocation is a better
proxy for desired state than raw observed occupancy for a single model.

- Cross-model convergence is an expected validation signal.
Rationale: different automation models may induce different observed dwell-time
patterns, but if the hypothesis is right their inferred stationary
distributions should align for the same control and time bucket.
