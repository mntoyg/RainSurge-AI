# ROADMAP.md — Open-Source Roadmap

_Last updated: 2026-11-29_

This roadmap describes how RainSurge AI moves from a private scaffold to a healthy open-source project. It complements `progress.md` (engineering task tracking) and does not replace it.

## Vision

Make rain-driven surge pricing **transparent, bounded and self-hostable**. Anyone running a ride, delivery or on-demand service should be able to forecast hyper-local demand shocks and compute a fair, auditable price multiplier per H3 cell, without sending data to a third-party AI API.

## Where we are today

| Area | Status |
|------|--------|
| Pricing equilibrium engine (`pricing/`) | Implemented; 16 unit tests |
| Synthetic rain/demand/supply simulator (`ml/simulation.py`) | Implemented; 4 tests |
| Demo and data scripts (`scripts/`) | Implemented |
| API, workers, infra, model training | Scaffold only (empty packages) |
| CI, license, contributor docs | Not started |

## Principles

1. **Honest scope.** Docs and repository topics describe only what exists. Planned work is labelled as planned.
2. **Self-hosted ML.** No external AI APIs, ever (see `agents.md`).
3. **Fairness by design.** Hard caps, rate limits, spatial smoothing and audit logs are product features, not afterthoughts.
4. **Safe to publish.** No secrets, personal paths, datasets or model binaries in Git.

## Open decisions

| # | Decision | Options | Recommendation | Owner |
|---|----------|---------|----------------|-------|
| 1 | License | Apache-2.0, MIT | Apache-2.0 (explicit patent grant) | Maintainer |
| 2 | Minimum Python version | 3.10, 3.11 | Pick one and align `pyproject.toml`, docs and CI | Maintainer |
| 3 | Code of Conduct | Contributor Covenant 2.1 | Contributor Covenant 2.1 | Maintainer |
| 4 | Internal agent rules (`agents.md`) | Keep public, trim quota policy, or keep local-only | TBD - maintainer to decide | Maintainer |

## Milestone M0 — Ready to announce

Goal: a stranger can understand the project, legally use it and run the demo in minutes.

- [ ] Add `LICENSE` (decision 1) and update the README license section.
- [ ] Set the GitHub repository description and homepage.
- [x] Add GitHub topics (done 2026-11-29).
- [ ] Remove personal filesystem paths from `handoff.md`.
- [ ] Review `agents.md` for content that should not be public (decision 4).
- [ ] Rewrite the README: problem statement, how it works, quickstart, sample demo output, status, roadmap link.
- [ ] Align the Python version across `pyproject.toml`, `architecture.md` and `handoff.md` (decision 2).

Exit criteria: a fresh clone runs `pip install -r requirements-dev.txt`, `pytest` and `python scripts/demo_pricing.py` successfully using only the README.

## Milestone M1 — Ready for contributors

Goal: outside contributors can propose changes and get fast, automatic feedback.

- [ ] GitHub Actions CI: `ruff check`, `ruff format --check`, `pytest` on supported Python versions.
- [ ] `CONTRIBUTING.md` (branching, Conventional Commits, test and lint commands, PR checklist).
- [ ] `CODE_OF_CONDUCT.md` (decision 3).
- [ ] `SECURITY.md` with a private vulnerability reporting channel.
- [ ] Issue templates (bug, feature) and a pull request template.
- [ ] Branch protection on `main`: PR required, CI green.
- [ ] Label a first batch of `good first issue` and `help wanted` items.
- [ ] Add `.env.example` and pre-commit configuration.

Exit criteria: a new contributor can open a PR from a fork and see CI results without maintainer help.

## Milestone M2 — v0.1.0 release

Goal: the pricing core is trustworthy enough to be cited and reused as a library.

- [ ] Calibrate default elasticity and simulator parameters so heavy simulated rain does not saturate most cells at the cap (see `handoff.md`, problem 7).
- [ ] Property-based tests (hypothesis) for monotonicity, bounds and rate-limit invariants.
- [ ] Document the pricing formula and guardrails in `docs/` with a worked example.
- [ ] Make `pricing/` installable as a package (`pip install`), with a stable public interface.
- [ ] Reproducible demo that prints before/after prices for a simulated storm.
- [ ] Tag `v0.1.0` and publish release notes.

Exit criteria: documented public API for `pricing/`, green CI, and a calibrated demo.

## Milestone M3 — Serving layer (planned)

- [ ] FastAPI skeleton with `/health` and `/v1/price`.
- [ ] H3 service (lat/lng to cell, k-ring neighbours) and Redis store with TTL.
- [ ] Docker Compose for local development (evaluate Kafka KRaft or Redpanda to keep it light).
- [ ] API authentication and rate limiting before any public deployment.

## Milestone M4 — Forecasting (planned)

- [ ] Select public weather and mobility datasets and write ingestion scripts.
- [ ] Feature engineering (time, rainfall, H3 lags).
- [ ] XGBoost/LightGBM baseline with MAE, MAPE and pinball-loss evaluation.
- [ ] Optional sequence model (LSTM/GRU) and comparison.
- [ ] Self-hosted MLflow tracking; model artifacts stored outside Git.

## Milestone M5 — Streaming and production readiness (planned)

- [ ] Kafka topics and Celery workers for scheduled forecasts and price refresh.
- [ ] Price decision audit log and fairness reporting.
- [ ] Prometheus metrics, load testing against the p95 < 50 ms price-lookup target.
- [ ] Kubernetes manifests and a release workflow.

## How we track progress

- Milestones are mirrored as GitHub milestones; each checkbox becomes an issue when work starts.
- Engineering details stay in `progress.md`; blockers and fixes stay in `handoff.md`.
- This file is reviewed at every release and updated in the same PR as any scope change.

## How to help

Until M1 lands, the most useful contributions are feedback on the pricing formula, calibration ideas and public data sources for rainfall-driven demand. Open an issue to start a discussion.
