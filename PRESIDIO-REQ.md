# Presidio-Hardened Toolkit: presidio-hardened-arch-translucency

## Overview
Build a production-ready Python CLI tool named `presidio-hardened-arch-translucency` that implements MVP 0.1.0 of the "architectural translucency" concept (defined 20 years ago by Vladimir Stantchev). It analyzes where replication should be applied (new Docker container vs. Kubernetes Pod vs. multi-node Deployment with replicas) to maximize performance (throughput ω(δ) and response time) for a given workload.

Architectural translucency is the ability to monitor and control non-functional properties (especially performance) architecture-wide in a cross-layered way. It states that the same measure (e.g. replication) has different implications on throughput and response time when applied at different layers. Key layers for Docker/K8s: container level (new container), Pod level, Deployment/ReplicaSet level, or cluster-node level. The goal is to choose the layer that gives the highest performance gain with the lowest overhead.

Target: Docker and Kubernetes deployments in cloud-native environments.

Users run `pat analyze --requests-per-second 500 --avg-latency-ms 80 --current-layer container` and receive a layer recommendation with estimated throughput/response-time improvement.

## Mandatory Presidio Security Extensions
- Input sanitization for all workload parameters (bounds checking, type validation, rejection of malformed inputs)
- Secure logging of replication recommendations (no sensitive data, no secrets in log output)
- On-run CVE/dependency check for Docker/K8s client libraries (pip-audit or safety check on startup)
- Security event logging ("Presidio architectural-translucency recommendation applied")
- ~~Rate-limit / abuse guard on CLI invocations (configurable max calls per session)~~ —
  withdrawn 2026-10-18 (#124): never implemented in `src/`; not pursued for a local,
  single-operator CLI
- Strict output sanitization: recommendations never echo raw user input without escaping
- Full GitHub security files: SECURITY.md, .github/dependabot.yml, .github/workflows/codeql.yml + pytest workflow

## Technical Requirements
- Python 3.11+ (`requires-python = ">=3.11"`); `pyproject.toml` (hatchling) + `uv`
- `src/presidio_arch_translucency/` layout; Typer CLI `pat` (entry point
  `presidio_arch_translucency.cli:app`)
- Replication model from the architectural-translucency equations — throughput `ω(δ)`,
  M/M/δ response time, layer-specific α/β — driving the cross-layer recommendation
- CLI control plane: `analyze` · `what-if` · `slo` · `cost` (AWS/GCP/Azure, on-demand/
  reserved/spot/Fargate) · `calibrate` · `observe` · `optimize` (SMA/ARIMA + HPA patch) ·
  `export` (Prometheus / OTLP / Pushgateway) · `rules` · `annotate` · `scaler` · `demo`
- Optional `[evidence]` extra (`cryptography>=50,<51`) for the v0.17.0
  `evidence_producer` (`evidence-ref@1` signing); HMAC + the canonical/hash layer
  are stdlib
- ≥80% test coverage, enforced in CI (`--cov-fail-under=80`); `ruff` format + lint (incl.
  bandit `S`); `pip-audit` on run
- MIT license; Keep a Changelog + SemVer; full GitHub security files (SECURITY.md,
  dependabot, CodeQL)
- Current version: **0.27.0** (signed `observed_at` in SLO evidence; `pip-audit` cwd fix; features otherwise as 0.25.0/0.26.0)

---

# Version Registry & Deliberation Log

Every deliberation about future versions and roadmap is persisted here.

---

## Roadmap Summary

| Version | Theme | Status |
|---|---|---|
| v0.1.0 | MVP — Layer analysis & recommendation | Released |
| v0.2.0 | Refactor & multi-Python CI hardening | Released |
| v0.3.0 | HPA lag model (`pat what-if`, `pat slo`) | Released |
| v0.4.0 | Cost-aware replication analysis (`pat cost`) | Released |
| v0.5.0 | Cloud billing integration — AWS on-demand | Released |
| v0.6.0 | Cloud billing — reserved/spot + GCP + Azure | Released |
| v0.7.0 | Autoresearch — `pat calibrate` + cost/α-β fixes | Released |
| v0.8.0 | Autoresearch — `pat observe`/`pat optimize`, Prometheus source, ARIMA + HPA patch | Released |
| v0.9.0 | Per-layer + benchmark calibrate, ARIMA order bounds, observe daemon, security audit | Released |
| v0.10.0 | Monitoring arc · Expose — Prometheus exporter + official Grafana dashboard | Released |
| v0.11.0 | Monitoring arc · Alert — `pat rules` recording + alerting rules | Released in v0.13.0 |
| v0.12.0 | Monitoring arc · Visualize & Annotate — Grafana provisioning + `pat annotate` | Released in v0.13.0 |
| v0.13.0 | Monitoring arc · Speak OTLP — vendor-neutral `pat export --otlp` | Released |
| v0.14.0 | Monitoring arc · Reach ephemeral — Pushgateway target (remote-write deferred) | Complete (included in v0.15.0 release) |
| v0.15.0 | Monitoring arc · Close the loop — `pat scaler` (KEDA / HPA on the forecast) | Complete (released) |
| v0.16.0 | Monitoring arc · Package & operate — `charts/pat-exporter` Helm chart + Dockerfile (Grafana panel plugin deferred) | Released |
| v0.17.0 | **Evidence arc · Sign the signal** — `evidence_producer` + `pat evidence-emit` (L-EV-3): runtime-posture degradation as signed `evidence-ref@1`, consumed by `presidio-hardened-x402`. Key-less daemon; signing in a sidecar | Complete (2026-06-21) |
| v0.18.0 | **Training arc · Same question, new domain** — ML training parallelism as a domain profile (`training.py`: data/fsdp/tensor/pipeline; memory as hard constraint), `pat train-analyze`/`train-what-if`, `training-run@1` Layer-0 evidence + provenance-parents convention (ADR-0009) | Implemented + 3rd-party audited (2026-07-02, Codex); all P1/P2 findings remediated same day (`SECURITY-AUDIT-2026-07-02-v0.18.0-remediation.md`); founder tag/publish gate open (delta audit recommended) |
| v0.19.0 | **Evidence-hardening arc · Prove the history, bind the fit** — hash-chained observations (`pat observe verify`) with strict tamper vs legacy exit codes; calibration commitments binding fitted models to source observations; ADR-0010 accepted | Shipped v0.19.0 (2026-07-05); third-party audit finding ARCH-01 remediated before release |
| v0.19.1 | **Evidence-hardening patch release** — publish the accepted ADR-0010 line with remediated GitHub Actions pins and CodeQL code-scanning alert fixes | Release gate for v0.19.1 (2026-07-07) |
| v0.20.0 | **Energy arc · Model the watt** — analytic per-layer energy model (α_E/β_E, `E(δ)`), J/req + Watts + EEI in `analyze`/`what-if`/`slo`, `pat calibrate --energy-observation` fitting into the committed fit record (ADR-0011 accepted) | Implemented; third-party findings ARCH-020-01…08 remediated and release gate green (2026-07-14) |
| v0.21.0 | Energy arc · Measure the watt — platform-gated direct-hardware mode (RAPL/DCGM; Kepler attribution refused), parallel verified `energy_observations` chain, energy gauges + rules | Implemented and third-party release gate remediated (2026-07-16) |
| v0.22.0 | Energy arc · Budget the watt — `pat budget` (max output within Wh / min energy for demand), carbon intensity (static citable snapshot + optional live via `PAT_CARBON_TOKEN`), `what-if --energy-aware` idle-vs-trough dual, `cost --carbon`, `scaler --signal energy` | Implemented; third-party findings remediated and release gate green (2026-07-16) |
| v0.23.0 | Energy arc · Train the watt — `pat train-calibrate` from step-time logs (discharges L-TR-1) with committed training fits, samples/s/W ranking, `training-run@1` optional energy fields (string-decimal wire) | Implemented; third-party findings remediated and release gate green (2026-07-17) |
| v0.24.0 | Energy arc · Sign the watt — `pat energy-evidence-emit` (`energy-reading@1`, store-only figures, span-overlap closure) + `observe verify --emit-head` chain-head anchoring from a single verified snapshot (discharges the ADR-0010 deferral); arc retro | Released after third-party findings were remediated (2026-07-18) |
| v0.24.1 | Family-vector conformance patch — pin the nominal Kepler energy vector and energy-bearing training vector to the authoritative family records while preserving PAT's Kepler emission refusal | Released (2026-07-18) |
| v0.24.2 | Dependency security patch — ship the `[evidence]` extra at `cryptography>=50.0.0,<51.0.0` (still major-bounded; lock-pinned 50.0.0) so downstream installs get the CVE-2026-69247 / GHSA-g6cj-pr64-35w5 fix, floor the audit extra's `pip` at `>=26.2` (PYSEC-2026-3721) and core `urllib3` at `>=2.8.0` (PYSEC-2026-4175/4176/4177) | Released (2026-10-07) |
| v0.25.0 | Gate certificates as parents (#120) — `--gate-certificate`/`--gate-trust` on `train-evidence-emit` and `energy-evidence-emit` verify an ikigov-assess `gate-certificate@1` (decision `OPEN`) before its ADR-0006 identity becomes a parent; `[gate]` extra. Inference Arc Phases 0–1h (ADR-0012): `infer-analyze`/`infer-what-if`, `infer-calibrate`/`infer-validate`, `infer-observe`, `infer-benchmark`, replica layouts, EUR price catalog, measured GPU energy and the H4 verdict | Released (2026-10-18) |
| v0.26.0 | Python 3.10 support dropped (`requires-python >=3.11`) so the lock carries no `pillow` 12.3.0 fork (39 Dependabot alerts, 5 critical); strategy enums move to `StrEnum`; no functional changes | Released (2026-10-23) |
| v0.27.0 | Signed `observed_at` (observation time, UTC, second precision) in `slo-reading@1` content for x402 0.16.0's freshness check; `pip-audit` child runs as `python -P` from a private directory (2026-11-22 audit, medium) | Released (2026-11-30) |
| v0.25.2 | Dependency security patch — `pillow` 13.0.0 (35 advisories in 12.3.0, via matplotlib) on Python 3.11+ and in the GHCR image; Python 3.10 keeps 12.3.0 (no fixed release); no functional changes | Merged (2026-10-22), not published; ships in v0.26.0 |
| v0.25.1 | Trust-store security patch — the lock and GHCR image carry `certifi` 2026.10.19, which drops emSign ECC Root CA - G3 (eMudhra intermediates with trivially recoverable keys, Mozilla bug 2083449); no functional changes | Released (2026-10-22) |

---

## v0.5.0 — Cloud Billing Integration (AWS, On-Demand)

**Deliberated:** 2026-03-27

### Scope decision
On-demand pricing only. AWS only. Reserved/Spot and other providers deferred to v0.6.0.

### Goal
Replace manual `--cost-per-X-hour` inputs with live on-demand pricing fetched from the
AWS public Pricing API (no auth required for on-demand rates).

### New CLI surface
```bash
# Auto-fetch AWS on-demand pricing by instance type
pat cost --cloud aws --region us-east-1 --instance-type m5.large \
    --requests-per-second 500 --avg-latency-ms 80

# Fargate/serverless-pod pricing
pat cost --cloud aws --region us-east-1 --fargate \
    --vcpu 0.5 --memory-gb 1 \
    --requests-per-second 500 --avg-latency-ms 80
```

### Layer-to-AWS pricing mapping
| Layer | AWS pricing source |
|---|---|
| `container` | Fargate task (fractional vCPU/memory) or EC2 fraction |
| `pod` | Fargate task (full task unit) |
| `deployment` | EC2 instance (EKS worker node) |
| `node` | EC2 instance (dedicated/standalone) |

### Pricing data source
- AWS Pricing API — public JSON endpoint, no auth needed for on-demand
- EC2: `https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/current/<region>/index.json`
- Fargate: `https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonECS/current/index.json`

### Local price cache
- Path: `~/.pat/pricing-cache.json`
- TTL: 24 hours
- Offline fallback: use last cached prices + emit timestamped warning
- Cache keyed by `(provider, region, instance_type)`

### New flags
| Flag | Description |
|---|---|
| `--cloud aws` | Activate cloud pricing mode |
| `--region` | AWS region (e.g. `us-east-1`) |
| `--instance-type` | EC2 instance type (e.g. `m5.large`) |
| `--fargate` | Use Fargate pricing instead of EC2 |
| `--vcpu` | vCPU allocation (Fargate mode) |
| `--memory-gb` | Memory allocation in GB (Fargate mode) |
| `--no-cache` | Bypass local pricing cache |

### Security
- No AWS credentials required (public pricing API)
- Never accept API keys via CLI flags — env vars only if needed in future versions
- Cache file must not store any auth tokens

---

## v0.6.0 — Cloud Billing: Reserved/Spot + GCP + Azure

**Deliberated:** 2026-03-27

### Scope decision
Extends v0.5.0 with: (1) reserved and spot/preemptible pricing tiers for AWS,
(2) full GCP support, (3) full Azure support. On-demand remains the default.

### Reserved & Spot pricing (AWS)
- 1-year and 3-year reserved instance pricing columns (shown with `--show-reserved`)
- Spot pricing from EC2 Spot Price History API (requires env: `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`)
- Spot shown with risk annotation: `⚠ spot — interruption risk`

### GCP integration
| Layer | GCP pricing source |
|---|---|
| `container` | Cloud Run per-request / Autopilot pod |
| `pod` | GKE Autopilot pod pricing |
| `deployment` | GKE Standard node |
| `node` | GKE Standard node (dedicated) |

- Public API: GCP Cloud Billing Catalog REST — no auth required
- Preemptible VM pricing shown with `--spot` flag

### Azure integration
| Layer | Azure pricing source |
|---|---|
| `container` | Azure Container Instances per container |
| `pod` | ACI per container group |
| `deployment` | AKS node |
| `node` | AKS node (dedicated) |

- Public API: Azure Retail Prices API (`https://prices.azure.com/api/retail/prices`) — no auth
- Spot: Azure Spot VMs shown with `--spot` flag

### New flags
| Flag | Description |
|---|---|
| `--cloud gcp` / `--cloud azure` | Activate GCP or Azure pricing |
| `--show-reserved` | Add 1yr/3yr reserved columns to output |
| `--spot` | Include spot/preemptible pricing column |

### Cache extension
Spot prices TTL 5 minutes (volatile). Reserved and on-demand TTL 24h.

---

## v0.7.0 — Autoresearch: `pat demo` Observation + Simple Moving Average

**Deliberated:** 2026-03-27

### Scope decision
Observation source: `pat demo` measurements only (Docker-based). No Prometheus in this version.
Prediction model: simple moving average (SMA). ARIMA and Prometheus deferred to v0.8.0.

### `pat calibrate` — Model self-calibration
Fits layer-specific α (fixed overhead) and β (coordination cost) in the intensity formula
`ι(δ) = rps/δ + α·rps + β·rps·ln(δ)` using `scipy.optimize.curve_fit`.

Two modes — both supported from v0.7.0:

**Analytical mode** (no Docker required): user supplies measured throughput/latency at two
or more replica counts from any source (APM, load tests, prior `pat demo` output).
```bash
pat calibrate \
  --layer container \
  --measurements "1:500rps:80ms,2:920rps:45ms,4:1600rps:28ms"
```

**Benchmark mode** (Docker required): runs controlled sweeps across replica counts, then fits.
```bash
pat calibrate --layer container --replicas 1 2 4 8 --duration-s 30 --benchmark
```

Output: fitted α, β, confidence interval, residual error. Persisted to `.pat-model.json`.

### `pat observe` — Rolling measurement collection
Runs `pat demo` at configurable intervals and stores results in a local SQLite database.
```bash
pat observe --interval-minutes 5 --duration 1h
```
Storage: `~/.pat/observations.db`. Schema: timestamp, rps, avg_latency_ms, p99_latency_ms,
throughput, layer, replicas.

### `pat optimize` — SMA-based proactive recommendation
Reads observation history, applies SMA over last N samples (default 10) to smooth noise,
outputs a proactive scaling recommendation.
```bash
pat optimize --window 10
```
Example output:
```
Based on 10 observed samples (SMA):
  Trend:      +12% throughput demand over last 50 min
  Predicted:  ~680 req/s in ~10 min
  Recommend:  Scale container → 5 replicas in ~8 min
```

### Persistence layout
```
.pat-model.json          # project-local fitted α/β params
~/.pat/observations.db   # global rolling measurement store (SQLite)
~/.pat/pricing-cache.json  # from v0.5.0
```

### Findings from 2026-04-20 dogfood (incorporate into v0.7.0 scope)

Two observations surfaced while dogfooding the `pat` Agent Skill against a
realistic K8s scaffolding scenario (500 req/s, 80 ms, AWS m5.large):

1. **Default α/β may be over-aggressive.** `pat analyze -r 500 -l 80 -c container`
   recommends **64 replicas**, implying each replica is modelled at ~12 req/s of
   capacity. That is plausible for a single-threaded Python worker but wrong for
   a typical async service. Action: during `pat calibrate` development, validate
   the current defaults against ≥2 reference workloads (async Python, Go) and
   either (a) ship improved defaults or (b) make `pat analyze` warn when no
   local `.pat-model.json` exists and the workload profile is outside the
   default's validity envelope.

2. **Cost/request display precision is too coarse.** The `pat cost` top panel
   shows `Cost/request: $0.000000` at very low per-request costs — the value is
   truncated to 6 decimals. Action: widen to 7–8 decimals (or switch to
   scientific notation below $1e-6) in the top-panel Cost/request field and
   per-layer table. Tiny fix, should ship with v0.7.0 alongside `pat calibrate`.

---

## v0.8.0 — Autoresearch: Prometheus Integration + ARIMA

**Deliberated:** 2026-03-27

### Scope decision
Extends v0.7.0 with: (1) Prometheus/metrics-server as live observation source,
(2) ARIMA time-series model replacing SMA in `pat optimize`.

### Prometheus integration
```bash
pat observe --prometheus http://prometheus.monitoring.svc:9090 \
    --duration 1h --interval-minutes 1
```
- Queries: `rate(http_requests_total[1m])`, `histogram_quantile(0.99, ...)`, pod count
- Auth: bearer token from env `PAT_PROMETHEUS_TOKEN` or kubeconfig — never a CLI arg
- `pat demo` observation remains available as fallback

### ARIMA model
```bash
pat optimize --model arima --horizon-minutes 15
```
- `statsmodels` ARIMA(p,d,q), order auto-selected by AIC minimisation
- Output includes 95% confidence interval bands
- Automatic fallback to SMA if fewer than 30 samples available

### HPA patch YAML output
```bash
pat optimize --model arima --emit-hpa-patch > hpa-patch.yaml
kubectl apply -f hpa-patch.yaml
```
Emitted YAML sanitized — no secrets, no raw user input echoed.

### New dependencies
- `statsmodels` — ARIMA
- Direct HTTP to Prometheus API (no heavy client library)
- `kubernetes` Python client (optional, for kubeconfig auth)

### Security
- Prometheus token from env `PAT_PROMETHEUS_TOKEN` only
- kubeconfig path validated and never logged
- HPA YAML output sanitized before emission

### Design decisions (locked 2026-06-10)

Context: v0.7.0 shipped `pat calibrate` (analytical mode) plus the cost-precision
and α/β-recalibration fixes, but deferred the rest of the autoresearch scope
(`pat observe`, `pat optimize`). v0.8.0 builds that foundation and then layers
Prometheus + ARIMA on top. The following decisions are locked.

**D1 — Foundation-first sequencing.** Build the autoresearch base before the
advanced models: (1) `pat observe` SQLite store + source-agnostic ingestion,
(2) `pat optimize --model sma` over that store, then (3) Prometheus as an
observation source and (4) ARIMA as an opt-in model on top. This honours the
existing "SMA before ARIMA" cross-cutting decision, and ARIMA's
`<30 samples → SMA` fallback hard-requires SMA to exist first.

**D2 — `pat observe` process model: cron/launchd, single-shot.** `pat observe`
is a single-shot collection script — it takes one measurement (or one Prometheus
scrape), appends it to the store, and exits. It is **not** a daemon and **not** a
foreground polling loop. Users schedule recurring collection externally (cron,
launchd, a Kubernetes CronJob, CI). This keeps the tool stateless, testable, and
crash-safe, and avoids owning a long-running process. The earlier
`--duration/--interval` framing is superseded by this decision.

**D3 — Prometheus auth: env token only for v0.8.0.** Prometheus authentication
uses the bearer token from `PAT_PROMETHEUS_TOKEN` only. kubeconfig-based auth (and
the optional `kubernetes` client dependency) is **deferred** beyond v0.8.0. Tokens
are never accepted as CLI args and never logged.

**D4 — Calibrate: build to the original spec in v0.8.0.** Extend the shipped
calibrate (global concurrency κ + β, analytical-only) toward the original
contract as new work: add **per-layer α/β fitting** via `--layer web/worker/cache/db`
and a **Docker benchmark mode** that runs controlled replica sweeps and fits from
the measured results. The v0.7.0 analytical, global-fit path remains supported.

**D5 — Model file location: project-local overrides global.** Fitted parameters
may live in a project-local `.pat-model.json` (cwd) and/or a global
`~/.pat/model.json`. The loader checks **project-local first and falls back to
global** — project-local overrides global. (This matches the behaviour already in
`model._model_search_paths`; the divergence in earlier notes that implied a single
location is resolved in favour of this two-tier scheme.)

### v0.8.0 Delivery (shipped 2026-06-10)

Released as **v0.8.0** on 2026-06-10. Built foundation-first per D1, one PR per
phase. This record closes the loop between the spec/decisions above and what
actually shipped.

#### What shipped (Phases 1–5)

| Phase | Deliverable | PR | Notes |
|---|---|---|---|
| 1 | `pat observe` — source-agnostic SQLite store | #26 | `~/.pat/observations.db`; record one measurement or `--list` recent; `--db` override; `--source` tag |
| 2 | `pat optimize --model sma` | #27 | SMA over `--window` recent samples, projects `--horizon-minutes` ahead, recommends replicas |
| 3 | Prometheus observation source | #28 | `pat observe --prometheus <url> --layer <layer>`; PromQL matches spec (`sum(rate(http_requests_total[1m]))`, `histogram_quantile(0.99, …)`, `count(up == 1)`); token from `PAT_PROMETHEUS_TOKEN` env only |
| 4 | `pat optimize --model arima` | #29 | `statsmodels` ARIMA, order AIC-minimised over a bounded grid (p,q ∈ [0,3], d ∈ [0,2]); 95% CI bands + replica range; auto-falls back to SMA below 30 samples |
| 5 | `pat optimize --emit-hpa-patch` | #30 | Emits a sanitised `HorizontalPodAutoscaler` to stdout; `minReplicas` = point estimate, `maxReplicas` = ARIMA upper-CI bound when available |

All security commitments from the spec held: the Prometheus token is read from
`PAT_PROMETHEUS_TOKEN` only (never a CLI arg, never logged), and the emitted HPA
manifest is sanitised (target/namespace validated as RFC 1123 names, no raw user
input echoed).

#### Deviations from the original 2026-03-27 spec

1. **`pat observe` process model — single-shot, not a daemon.** The original
   spec framed collection as `pat observe --duration 1h --interval-minutes 1`
   (a long-running poller). Per **D2** (locked 2026-06-10), `pat observe` ships
   as a single-shot command — one measurement (or one Prometheus scrape) per
   invocation, scheduled externally via cron/launchd/CronJob. The
   `--duration`/`--interval` flags were not implemented.

2. **D4 (extended `pat calibrate`) deferred — not delivered in v0.8.0.** D4
   called for extending calibrate toward the original contract in v0.8.0:
   **per-layer α/β fitting** (`--layer web/worker/cache/db`) and a **Docker
   benchmark mode** (`--benchmark`) that runs controlled replica sweeps. Neither
   shipped. The v0.7.0 analytical, global-fit path (`--observation
   rps:latency:replicas`, fitting global concurrency κ + β) remains the only
   calibrate mode. **Carried to v0.9.0.** Rationale: the observe→optimize loop
   (D1's higher-priority autoresearch base) consumed the v0.8.0 sprint, and the
   shipped analytical calibrate is sufficient to seed the model for `pat
   optimize`.

3. **HPA emitter requires `--target`.** The spec sketched `pat optimize
   --model arima --emit-hpa-patch > hpa-patch.yaml` with no target. The shipped
   command requires `--target <deployment>` (and accepts `--namespace`) because
   a valid `HorizontalPodAutoscaler` must name its `scaleTargetRef`. This is a
   refinement, not a reduction, of scope.

4. **kubeconfig auth + optional `kubernetes` client — deferred (as planned).**
   Per **D3**, Prometheus auth is env-token-only for v0.8.0; kubeconfig-based
   auth and the optional `kubernetes` dependency remain deferred beyond v0.8.0.

#### Python 3.9 deprecation (out-of-band, #32)

Not part of the original autoresearch scope. During the sprint, GitHub
Dependabot flagged **19 vulnerability alerts** on the default branch, all in
transitive dependencies whose patched releases require Python ≥ 3.10
(`requests`, `urllib3`, `filelock`, and others pinned by `matplotlib`/`pillow`
on 3.9). Resolving them required dropping Python 3.9. `requires-python` is now
`>=3.10`; the CI matrix, trove classifiers, and `ruff target-version` are
3.10–3.12; `uv.lock` was regenerated with all 19 alerts cleared. (A stale
"Test (Python 3.9)" required status check in branch protection was also removed
so PRs could merge.)

#### Python 3.10 deprecation (out-of-band, after v0.25.2)

Same pattern as the 3.9 drop. After v0.25.2, Dependabot still reported **39
alerts** (5 critical) against `uv.lock`, all for `pillow` 12.3.0 (pulled in by
`matplotlib`). The fix, pillow 13.0.0, requires Python 3.11, so the lock kept a
3.10 resolution fork on the vulnerable release. CPython 3.10 reaches end of
life in October 2026. `requires-python` is now `>=3.11`; the CI matrix, trove
classifiers, and `ruff target-version` are 3.11–3.12; the `pillow` and
`atheris` markers are gone, as is the unused `tomli` build requirement.
`uv.lock` was regenerated with no 3.10 fork. The "Test (Python 3.10)" required
status check was removed from branch protection.

#### Carried to v0.9.0 planning

- **D4 calibrate extension** — per-layer α/β fitting and Docker benchmark mode
  (the only unshipped locked decision from this cycle).
- Optional kubeconfig auth for Prometheus (D3 follow-on).

---

## v0.9.0 — Calibrate Depth, Prediction Tuning, Observe Daemon + Security Audit

**Deliberated:** 2026-03-27 (carried from v0.8.0) · **Backfilled write-up:** 2026-06-17

### Status

Merged to the default branch but **not yet cut as a formal release** — the work
sits under `[Unreleased]` in `CHANGELOG.md` with no `Release v0.9.0` commit or
tag. This section is a backfilled delivery record reconstructed from the merged
PRs (#37–#43) and the changelog, since no fuller v0.9.0 write-up existed at the
time the v0.10.0 deliberation was logged.

### Scope decision

v0.9.0 picks up the locked-but-unshipped work carried out of the v0.8.0 cycle —
the **D4 calibrate extension** and the **D3 follow-on (kubeconfig Prometheus
auth)** — and adds prediction-model tuning, an opt-in observe scheduler, an ADR
backfill, and a full security-audit hardening pass.

### What shipped

| Theme | Deliverable | PR | Notes |
|---|---|---|---|
| Calibrate (D4, per-layer half) | Per-layer `pat calibrate --layer <name>` | #37 | Fits per-layer params into `~/.pat/model.json` under `layers.<name>`, preserving the global pooled fit and other layers. `--show-global` prints both. `analyze`/`what-if`/`slo`/`optimize` take `--layer` (per-layer → global → built-in default). Model file stays backward-compatible (no `layers` key → resolves as before). |
| Prometheus auth (D3 follow-on) | kubeconfig bearer-token auth for `pat observe` | #38 | **Subsequently reverted — see deviations.** |
| Prediction tuning | Configurable ARIMA order bounds + `--auto-diff` | #39 | `--max-p/--max-d/--max-q` set the AIC sweep bounds (defaults 3/2/3 reproduce the prior 4×3×4 = 48-model search). `--auto-diff` replaces the `d` sweep with a dependency-free variance heuristic (raw vs. 1st- vs. 2nd-difference), capped at `--max-d`. Flags affect `--model arima` only. |
| Observe scheduler (extends D2) | `pat observe daemon install/uninstall/status` | #40 | Writes a platform-native scheduler unit — launchd LaunchAgent on macOS, systemd `--user` `.service`+`.timer` on Linux; other platforms error. Accepts `--prometheus`, `--layer`, `--interval` (default 60 s). **Observe stays single-shot** — the scheduler invokes it; it does not become a daemon. No new dependencies. |
| Documentation | Backfilled ADRs 0001–0005 | #41 | Records the v0.8.0 design decisions D1–D5 as ADRs under `docs/adr/`. |
| Security | 2026-06-16 audit hardening pass | #43 | See Security below; documented in `SECURITY-AUDIT-2026-06-16.md`. |
| CI | Bump `codecov/codecov-action` 4.6.0 → 7.0.0 | — | Routine maintenance. |

### Security (audit hardening, #43)

- **Prometheus bearer auth tightened to env-only.** `pat observe --prometheus`
  no longer auto-reads kubeconfig tokens; bearer auth is env-only via
  `PAT_PROMETHEUS_TOKEN`, token use requires an **HTTPS** Prometheus URL, and
  URLs/query strings reject control characters.
- **Daemon unit generation hardened.** Scheduler inputs validated, control
  characters rejected, systemd `ExecStart=` arguments quoted and `%` specifiers
  escaped, generated unit files written owner-only where supported.
- **Demo isolation tightened.** `pat demo` publishes Docker ports to `127.0.0.1`
  only; the embedded workload image runs as an unprivileged user with a
  healthcheck.
- **Local store permissions tightened.** `~/.pat` created owner-only;
  observation and model store files chmod'd `0o600` where supported.
- **Security policy refreshed.** `SECURITY.md` updated with supported versions,
  features, known limitations, and a reference to the 2026-06-16 audit.

### Deviations from plan

1. **Kubeconfig Prometheus auth (D3 follow-on) was added then reverted — net
   not delivered.** Phase 2 (#38) implemented kubeconfig bearer-token auth, but
   the 2026-06-16 security audit (#43) reverted it: auth is now **env-only via
   `PAT_PROMETHEUS_TOKEN`**, requires HTTPS, and rejects control characters.
   Auto-reading tokens from kubeconfig was judged too broad an ambient-credential
   surface for the hardened posture. Net v0.9.0 state matches the original v0.8.0
   **D3** decision (env-token-only). The roadmap-summary one-liner deliberately
   omits "kubeconfig auth" for this reason.
2. **D4 fully delivered.** Per-layer α/β fitting shipped first (#37); the
   **Docker `--benchmark` mode** (controlled replica sweeps that measure the
   operating points and fit from them) landed subsequently in a new `benchmark`
   module that reuses the `demo` Docker harness and feeds the existing analytical
   fitter. Both axes of D4 — per-layer fitting and Docker benchmark — are now
   discharged. (`calibrate` stays Docker-free; all Docker orchestration lives in
   `benchmark`.)
3. **Not formally released.** Work is merged under `[Unreleased]`; cutting a
   tagged v0.9.0 release is outstanding.

### Carried forward

- **Cut a tagged v0.9.0 release** — move `[Unreleased]` entries under a dated
  `[0.9.0]` heading and tag. (Now the only open item for this cycle: with the
  Docker `--benchmark` calibrate mode delivered, every locked decision from the
  v0.8.0/v0.9.0 cycles is discharged.)

---

## Monitoring Integration Arc (v0.10.0 → v0.16.0) — "The Translucency Control Plane"

**Deliberated:** 2026-06-17

The monitoring-integration direction chosen for v0.10.0 is the first step of a
deliberate seven-version arc. `pat` graduates from a CLI advisor into a
monitoring-native control plane: it publishes its model as metrics, alerts on
translucency mismatches, visualizes them, speaks every monitoring dialect, and
ultimately feeds autoscaling — without ever mutating infrastructure directly.

This arc is **directional, not a rigid commitment.** Each version still gets its
own dated deliberation entry (and may re-scope) when it is built. Recorded here
so the through-line is legible and individual versions don't drift.

### Governing invariant (locked 2026-06-17)

**`pat` emits, it never applies.** Across the entire arc, `pat` only *exposes*
metrics and *emits* declarative artifacts (rules, dashboards, scaler configs). It
**never holds write credentials to the cluster and never applies changes
itself** — humans / GitOps / operators apply what it emits. This extends the
existing v0.8 HPA-emitter pattern (`pat optimize --emit-hpa-patch | kubectl
apply`) and is the security spine that keeps "monitoring integration" from
becoming "a daemon with cluster admin." Any future proposal to let `pat` apply
directly must reopen this decision explicitly.

### The seven steps

| Ver | Title | Deliverable | Security step |
|---|---|---|---|
| v0.10.0 | **Expose** | Read-only Prometheus exporter (`pat export` → `/metrics`) + official Grafana dashboard JSON | localhost-default bind, read-only, no new surface |
| v0.11.0 | **Alert** | `pat rules --emit prometheus` → recording + alerting rules from the model (predicted demand > capacity within horizon; cost/req > budget; layer translucency mismatch); Alertmanager routing docs | Declarative YAML, still read-only |
| v0.12.0 | **Visualize & Annotate** | Grafana provisioning bundle (datasource + dashboard provisioning), per-concern dashboard library (forecast / cost / per-layer), and `pat annotate --grafana <url>` pushing annotations when a recommendation fires | *First outbound write* — env token only, HTTPS-only, explicit opt-in |
| v0.13.0 | **Speak OTLP** | `pat export --otlp <endpoint>` — vendor-neutral exposition so Datadog / New Relic / Honeycomb / Grafana Cloud ingest `pat` data without Prometheus | OTLP auth headers from env only |
| v0.14.0 | **Reach ephemeral contexts** | Prometheus remote-write + Pushgateway targets so single-shot `observe`/`optimize` runs in cron / CI / CronJob can land metrics where no scrape endpoint exists | Complements D2 single-shot model; env-only auth |
| v0.15.0 | **Close the loop (emit, don't apply)** | `pat optimize --emit-keda-scaledobject` / `--emit-prometheus-adapter` so HPA scales on `pat`'s predicted-demand metric (exposed since v0.10) instead of lagging CPU | Emit-only, sanitized YAML; GitOps applies |
| v0.16.0 | **Package & operate** | `charts/pat-exporter` Helm chart (Deployment + ServiceMonitor for Prometheus Operator; rules + dashboards as ConfigMaps via Grafana sidecar); optional small Grafana panel plugin rendering the layer recommendation natively | Least-privilege RBAC + NetworkPolicy; exporter read-only |

### Three movements

1. **Expose & Alert** (v0.10–v0.11) — publish the model, make it actionable in
   the existing alerting pipeline. Purely declarative; no outbound writes yet.
2. **Visualize & Generalize** (v0.12–v0.14) — richer Grafana surface, the first
   (gated) outbound write, then vendor-neutral and ephemeral-context reach.
3. **Control & Package** (v0.15–v0.16) — feed autoscaling from the predicted
   metric, then ship the whole thing as a cluster-native bundle.

### Ordering rationale

- **Metrics before everything** (v0.10) — every later step consumes the exposed
  model.
- **Alerts before dashboards-at-scale** (v0.11 before v0.12) — alerting is higher
  operational value and stays declarative, so the first write-path (annotations)
  is deferred until v0.12 where there is a concrete payoff.
- **OTLP before remote-write** (v0.13 before v0.14) — vendor-neutrality is more
  broadly useful than the ephemeral-context niche; remote-write/pushgateway is a
  targeted complement to the single-shot model.
- **Control last** (v0.15) — closing the loop only makes sense once the
  predicted-demand metric has existed long enough to trust; packaging (v0.16)
  then caps the arc with cluster-native deployment.

### Decisions (locked 2026-06-17)

- **A1 — Emit-only invariant.** As above; the security spine of the arc.
- **A2 — Seven-version arc.** Full arc retained rather than the 6-version
  compression (folding remote-write into OTLP). Ephemeral-context support earns
  its own version (v0.14) because the single-shot model (D2) is a first-class
  constraint worth a dedicated, well-tested target.
- **A3 — Closed-loop autoscaling is in scope (v0.15)** — but strictly as
  *emit-only* KEDA / Prometheus-Adapter config, consistent with A1. `pat` never
  calls the Kubernetes API to scale.

---

## v0.10.0 — Monitoring Integration: Prometheus Exporter + Grafana Dashboard

**Deliberated:** 2026-06-17

### Roadmap fork considered

Two future directions were weighed: **(a) adding a GUI** vs. **(b) integrating with
standard monitoring tools (Grafana et al.)**. Direction (b) was chosen.

### Rationale

1. **Completes a half-built loop.** `pat` already *ingests* from Prometheus
   (`pat observe --prometheus`) and *emits* Kubernetes-native artifacts
   (`pat optimize --emit-hpa-patch`). Exposing its recommendations and
   predictions *back* as scrapeable metrics closes the observe → predict →
   visualize circuit using infrastructure teams already run.
2. **It is the thesis.** Architectural translucency is "monitor and control
   non-functional properties architecture-wide." Grafana is the surface where
   that monitoring is consumed — this is the concept's natural home, not a
   bolt-on.
3. **Preserves the hardened posture.** A read-only Prometheus exporter adds no
   auth system, no write paths, and no new injection surface. A standalone GUI
   (web or desktop) would mean auth, sessions, CSRF/XSS surface, frontend CVE
   exposure, and cross-OS packaging — the opposite of the Presidio security
   mandate every prior version has guarded.
4. **Near-false dichotomy.** A Grafana dashboard *is* the visual interface a
   "GUI" would provide, but delivered through infra users already operate and
   secure. It captures the bulk of the GUI value at a fraction of the cost and
   zero new attack surface.
5. **Small, shippable increment.** Reuses existing `model`/`cost`/`optimize`
   code; the new code is metric exposition + a dashboard. Fits a single release.

A dedicated GUI is **deferred** — revisit only if real users hit a wall the
dashboard cannot cover, and even then prefer a thin read-only web view over a
stateful app.

### Scope decision

Exposition model: **Prometheus exporter** (pull-based `/metrics` endpoint),
chosen over a Grafana JSON datasource or a dashboard-only deliverable. Pull-based
exposition is idiomatic for the cloud-native stack, stateless, and adds no write
paths. An official Grafana dashboard JSON ships alongside it.

### New CLI surface

```bash
# Expose pat's recommendations/predictions as Prometheus metrics
pat export --port 9847 \
    --requests-per-second 500 --avg-latency-ms 80 --current-layer container
```

### Proposed metrics (illustrative — finalize at build time)

| Metric | Type | Labels |
|---|---|---|
| `pat_recommended_replicas` | gauge | `layer` |
| `pat_predicted_rps` | gauge | `model` (sma/arima) |
| `pat_predicted_rps_upper` / `_lower` | gauge | `model` (CI bands) |
| `pat_throughput_gain_ratio` | gauge | `layer` |
| `pat_cost_per_request` | gauge | `layer`, `cloud`, `region` |
| `pat_response_time_ms` | gauge | `layer` |

### Deliverables

- `pat export` command exposing the metrics above over HTTP `/metrics`.
- Official Grafana dashboard JSON (committed to the repo, e.g. `grafana/`)
  built on those metrics.
- README section: wiring `pat export` into a Prometheus scrape config and
  importing the dashboard.

### Security

- **Read-only.** The exporter serves metrics only — no mutation endpoints.
- Bind to `127.0.0.1` by default; explicit opt-in flag required to bind a
  routable interface.
- No secrets, no raw user input, and no auth tokens in exposed metric labels or
  values (output sanitization rules from prior versions carry over).
- No new authenticated surface introduced in v0.10.0.

### Deferred

- Dedicated standalone GUI (web/desktop) — revisit only on demonstrated need.
- Grafana JSON datasource and push/remote-write exposition models.

### Delivery — Phase 1 (2026-06-17)

Shipped the read-only Prometheus exporter foundation:

- **`pat export`** — new `export` module + CLI command. Serves the analytical
  per-layer recommendation for a workload as Prometheus gauges on `GET /metrics`
  (`pat_recommended_replicas`, `pat_estimated_throughput_rps`,
  `pat_response_time_ms`, `pat_throughput_gain_ratio`, `pat_layer_recommended`,
  plus `pat_workload_*` and `pat_build_info`). `--once` renders the exposition
  and exits.
- **Security per the exposition decision:** read-only (only `GET`; other methods
  → `501`), binds `127.0.0.1` by default, `--listen-public` required to bind a
  routable host, fixed metric names, escaped label values. Exposition text
  hand-rolled (text format 0.0.4) — no new dependencies, consistent with the
  hardened posture.

### Delivery — Phase 2 (2026-06-17)

Shipped the prediction metrics, making the exporter reflect the live
observe→predict loop:

- **`pat export --predict`** runs an `optimize` pass over the observation store
  on every scrape and exposes `pat_predicted_rps{model}`,
  `pat_predicted_recommended_replicas{layer}`, `pat_observed_rps`,
  `pat_observed_latency_ms`, `pat_optimize_trend_ratio`,
  `pat_optimize_horizon_minutes`, and `pat_optimize_samples` (reads `0` on an
  empty store). `--model arima` adds 95% CI bounds. `--window`,
  `--horizon-minutes`, `--predict-layer`, and `--db` tune the pass.
- A pure `prediction_metrics_from_result` (testable with a fabricated result,
  no model fit) is split from the store-reading `build_prediction_metrics`.
- SMA is the cheap default; ARIMA refits each scrape (warned at startup).

### Delivery — Phase 3 + cost (2026-06-17): v0.10.0 scope complete

- **Cost metrics.** `pat export --cost-per-replica-hour` adds per-layer
  `pat_cost_per_request` and `pat_hourly_cost_usd` gauges from a uniform replica
  cost. Live cloud pricing (AWS/GCP/Azure) stays in `pat cost` — the exporter
  keeps one uniform rate to remain scrape-cheap and network-free. (The arc's
  `cloud`/`region` labels are therefore deferred to a future cloud-priced
  exporter mode if demanded; not blocking v0.10.0.)
- **Official Grafana dashboard.** `grafana/pat-dashboard.json` — importable
  (datasource template var), visualising observed-vs-predicted demand with the
  ARIMA CI band, recommended replicas per layer, response time, throughput gain,
  and cost-per-request. A test (`tests/test_grafana.py`) asserts every metric the
  dashboard queries is one the exporter emits, so the two cannot drift.

With Expose (Phase 1), predict (Phase 2), cost, and the dashboard shipped, the
**v0.10.0 "Expose" milestone of the monitoring-integration arc is complete.**
Next on the arc: v0.11.0 — Alert (`pat rules` recording + alerting rules).

---

## v0.11.0 — Alert: `pat rules` (delivered 2026-06-17)

Second step of the monitoring-integration arc. `pat rules` emits a Prometheus
rule file (recording + alerting rules) derived from the v0.10.0 exporter's
metrics, so the model's signals become actionable inside the existing
Prometheus / Alertmanager pipeline. **Emit-only** (arc invariant A1): `pat`
produces declarative YAML and never loads, applies, or reloads anything.

### What shipped

- **`pat rules`** — new `rules` module + CLI command, emits to stdout.
- **Recording rules** (`pat.recording`): `pat:predicted_rps`, `pat:observed_rps`,
  `pat:demand_growth_ratio` (predicted/observed, `clamp_min` guarded),
  `pat:trend_ratio`.
- **Alerting rules** (`pat.alerts`): `PatDemandSurgeForecast`,
  `PatDemandTrendRising`, `PatExporterAbsent` (always); `PatLayerTranslucencyMismatch`
  (when `--current-layer` given); `PatCostPerRequestOverBudget` (when
  `--cost-budget` given — the cost metric exists only under the exporter's
  `--cost-per-replica-hour`).
- **Tuning flags:** `--demand-surge-ratio`, `--trend-threshold`, `--for`.

### Security

- Only validated values reach the YAML: layer (one of the four known layers),
  numeric thresholds (rendered as numbers), and a `for:` duration validated
  against `\d+[smhdw]`. Every string scalar is double-quoted with `\` and `"`
  escaped, so the emitted rule file is always valid YAML and cannot smuggle
  content. Hand-rolled (no PyYAML dependency), matching `hpa_patch`. Verified by
  round-tripping the output through a YAML parser (escaped exprs parse back to
  the exact PromQL).

### Deviation from the arc sketch

The arc listed `pat rules --emit prometheus`. Prometheus is the only target, so
the redundant `--emit` flag was dropped — `pat rules` emits a Prometheus rule
file directly. (If a second target is ever added, a `--format` flag can be
introduced then.)

**Next on the arc:** v0.12.0 — Visualize & Annotate (Grafana provisioning +
`pat annotate`).

---

## v0.12.0 — Visualize & Annotate (delivered 2026-06-17)

Third step of the monitoring-integration arc, and the point where the arc takes
its **first outbound write** — gated and security-hardened.

### What shipped

- **Grafana provisioning bundle** — `grafana/provisioning/datasources/` and
  `grafana/provisioning/dashboards/` configs so `grafana/pat-dashboard.json`
  loads automatically (datasource URL honours `PROMETHEUS_URL`). `grafana/README.md`
  documents the mount paths + a docker example. The existing multi-panel
  dashboard already covers the forecast / cost / per-layer concerns, so it is
  loaded as-is rather than split into separate boards.
- **`pat annotate`** — new `annotate` module + CLI command. Runs the analysis and
  posts an annotation to Grafana's `/api/annotations` marking the recommendation.

### First-outbound-write security (the notable part)

This is the only place `pat` writes outward. It mirrors the Prometheus source
hardening (decision D3) and the export exposure guard:

- **Informational only.** It posts a Grafana annotation (a dashboard marker),
  never an infrastructure change — arc invariant A1 holds (`pat` informs/emits,
  it does not mutate infra).
- **Token from `PAT_GRAFANA_TOKEN` only** — required, never a CLI arg, never
  logged. The security event logs the Grafana host, not the URL or token.
- **HTTPS required** when sending the token; `--insecure-http` is an explicit,
  warned opt-out for localhost.
- URL + tags reject control characters; the annotation text is pat-generated.
- `--dry-run` previews the payload with no token and no network.
- `urllib` only — no new dependency.

### Deviation from the arc sketch

The arc mentioned a "per-concern dashboard library (forecast / cost / per-layer)".
The shipped `pat-dashboard.json` already presents those three concerns as panel
groups in one board, so v0.12.0 provisions that single board rather than
authoring three. Splitting into separate boards remains an easy drop-in later
(the provider loads every dashboard JSON in the mounted directory).

**Next on the arc:** v0.13.0 — Speak OTLP (vendor-neutral `pat export --otlp`).

---

## v0.13.0 — Speak OTLP (delivered 2026-06-17)

Fourth step of the monitoring-integration arc — vendor-neutrality. The exporter
can now **push** its metrics over OTLP to an OpenTelemetry Collector, which fans
out to any vendor (Datadog / New Relic / Honeycomb / Grafana Cloud), so pat data
reaches them **without Prometheus**.

### What shipped

- **`pat export --otlp <endpoint>`** — a new `otlp` module + an OTLP push mode on
  the export command. Single-shot: builds the metric set (including `--predict`
  forecasts and `--cost-per-replica-hour` cost gauges), encodes it as an OTLP
  `ExportMetricsServiceRequest` (JSON), and POSTs it to `<endpoint>/v1/metrics`,
  then exits — schedule externally (cron) for recurring push, consistent with
  the single-shot ethos (D2). `--service-name` sets the OTLP `service.name`.

### Transport decision — see ADR-0006

Per **[ADR-0006](docs/adr/0006-otlp-export-transport.md)** the transport is
**hand-rolled OTLP/HTTP+JSON, Collector-targeted** — no `opentelemetry` SDK, no
`protobuf`, no `grpcio`. This preserves the zero-client-dependency hardened
posture (the fifth wire format `pat` emits by hand, after Prometheus text, rules
YAML, HPA YAML, and Grafana JSON). Bounded trade-off: JSON/HTTP-only, no
vendor-direct protobuf/gRPC — that remains a future opt-in `[otlp]` extra (the
ADR's revisit trigger).

### Security

Mirrors the Prometheus source / annotate writer: optional bearer token from
`PAT_OTLP_TOKEN` only (collectors are usually unauthenticated in-cluster), HTTPS
required when a token is sent (unless `--insecure-http`, warned), URL +
`service.name` reject control characters, non-finite samples dropped (no
OTLP/JSON form), `urllib` only. End-to-end validated against a real local HTTP
listener (valid OTLP/JSON received at `/v1/metrics`).

**Next on the arc:** v0.14.0 — Reach ephemeral contexts (Prometheus remote-write
+ Pushgateway targets).

---

## v0.14.0 — Reach ephemeral contexts (delivered 2026-06-17)

Fifth step of the monitoring-integration arc. Single-shot / batch jobs (cron, CI,
Kubernetes `Job`/`CronJob`) have no scrape endpoint; this version lets them push.

### What shipped

- **`pat export --pushgateway <url> --job <job>`** — a new `pushgateway` module +
  push mode on the export command. Builds the metric set (incl. `--predict` /
  `--cost-per-replica-hour`), renders the **existing Prometheus text exposition**,
  and PUTs it to `<url>/metrics/job/<job>{/<label>/<value>}`, then exits.
  `--grouping key=value` (repeatable) adds grouping labels; `--otlp` and
  `--pushgateway` are mutually exclusive.
- Reuses the exporter's exposition output verbatim — **zero new dependencies**
  (`urllib` only). Security mirrors `otlp.py`: optional bearer token from
  `PAT_PUSHGATEWAY_TOKEN` only (HTTPS-when-token, control chars rejected on token,
  URL, job, and labels; path segments percent-encoded). End-to-end validated
  against a real local PUT listener.

### Scope decision — remote-write deferred

The arc sketched "remote-write **+** Pushgateway." Only **Pushgateway** shipped;
**Prometheus remote-write is deferred**. Remote-write's wire format is protobuf
encoded inside snappy compression — adding it means a `protobuf` dependency (and
snappy), which is exactly the zero-client-dependency tension **ADR-0006** already
resolved against for OTLP. Pushgateway is Prometheus's *native* answer for
ephemeral/batch jobs and fully covers the version's "reach ephemeral contexts"
goal, so it is sufficient on its own. Remote-write remains a future opt-in extra
if a concrete need (e.g. Grafana Cloud / Mimir direct ingest without a gateway)
arises — at which point it warrants its own ADR following the ADR-0006 pattern.

**Next on the arc:** v0.15.0 — Close the loop (emit KEDA ScaledObject /
Prometheus-Adapter configs, emit-only).

---

## v0.15.0 — Close the loop (delivered 2026-06-17)

Sixth step of the monitoring-integration arc, and its **conceptual payoff**:
translucency-aware autoscaling. The exporter already publishes
`pat_predicted_recommended_replicas` (v0.10.0 `--predict`); this version emits the
declarative glue so an autoscaler scales a Deployment to *track that forecast* —
the model's prediction becomes the scaling signal, while `pat` still never
touches infrastructure.

### What shipped

- **`pat scaler`** — a new `scaler` module + CLI command, emit-only (YAML to
  stdout).
- **`--format keda`** (default) — a KEDA `ScaledObject` with a Prometheus trigger.
  `threshold: "1"` makes KEDA's `desiredReplicas = ceil(query / 1)`, so the
  Deployment's replica count equals pat's predicted recommendation.
- **`--format prometheus-adapter`** — an HPA v2 on an External metric
  (`target.type: Value`, `value: "1"` → the same identity) plus a commented
  Prometheus-Adapter `externalRules` snippet registering the metric.
- `--layer` filters the default query (`max(pat_predicted_recommended_replicas
  {layer=…})`), `--query` overrides it, `--min/-max-replicas` bound the range,
  `--namespace`/`--name` set the object.

### Security & posture

Names RFC 1123-validated; Prometheus URL + PromQL query reject control characters
and are double-quoted/escaped in the YAML; **emit-only** (arc invariant A1) — no
apply, no cluster credentials. Hand-rolled YAML, no new dependencies (like
`rules` / `hpa_patch`). Both formats validated by parsing the emitted YAML (KEDA
threshold and the escaped query round-trip exactly; HPA External `Value` target).

### Scope note — Prometheus-Adapter ConfigMap

The arc said "KEDA ScaledObject / Prometheus-Adapter configs." KEDA ships as a
fully appliable `ScaledObject`. For the adapter path, the **HPA** is fully
appliable, but the literal adapter `externalRules` are emitted as a *commented
example* rather than a standalone ConfigMap: Prometheus Adapter reads one
cluster-wide config, so a per-app rule must be merged into it, not applied. This
is honest about how the adapter works; a generated, mergeable rules ConfigMap
could be a follow-on if demanded.

**Next on the arc:** v0.16.0 — Package & operate (Helm chart + optional Grafana
panel plugin). Also outstanding from ADR-0007: a hand-rolled remote-write target
(its own slot).

---

## v0.16.0 — Package & operate (delivered 2026-06-18)

Seventh and final step of the monitoring-integration arc. Everything the arc
built — the read-only exporter, recording/alerting rules, the Grafana dashboard —
is bundled into one cluster-native, installable artifact: the `charts/pat-exporter`
Helm chart, plus a root `Dockerfile` for the exporter image. This caps the arc:
`pat` is now deployable as a monitoring-native component, not just a CLI.

### What shipped

- **`charts/pat-exporter`** — a Helm chart (apiVersion v2). Always renders a
  hardened `pat export` Deployment (read-only `/metrics`), a Service, and a
  no-token ServiceAccount. Opt-in (default off) objects: a Prometheus-Operator
  `ServiceMonitor`, a `PrometheusRule`, a Grafana-sidecar dashboard `ConfigMap`,
  and a `NetworkPolicy`. Off-by-default keeps a bare `helm install` working on
  any cluster (no Operator/sidecar/NP controller assumed).
- **Root `Dockerfile`** — slim, non-root (UID 10001) image that `pip install`s
  the published package and runs `pat`.
- **`tests/test_chart.py`** — exact sync of the bundled dashboard + rules to
  their sources (the chart's analogue of `test_grafana.py`), security-posture
  invariants, and a full `helm lint`/`helm template` render gated on a `helm`
  binary being present.

### Security & posture

Hardened by default and verified on the rendered manifests: pod `runAsNonRoot` +
UID 10001 + `seccompProfile: RuntimeDefault`; container `readOnlyRootFilesystem`,
`allowPrivilegeEscalation: false`, all capabilities dropped. **No RBAC** Role /
ClusterRole / bindings exist in the chart and `automountServiceAccountToken` is
`false` — the read-only exporter needs no Kubernetes API access. **Emit-only**
(arc invariant A1): the chart deploys the exporter and emits declarative
artifacts; it applies nothing and the exporter has no mutation path.

### Decisions

- **P1 — Static chart, not a `pat chart` emitter.** Helm charts are the
  idiomatic packaging unit and (unlike rules/scaler) carry no per-invocation
  logic, so they live as static files under `charts/` — mirroring the existing
  static `grafana/` bundle rather than adding a CLI command.
- **P2 — Rules injected via `.Files.Get`, not Helm templating.** The `pat rules`
  output contains Prometheus's own Go-template annotations (`{{ $value }}`).
  Embedding the verbatim `files/pat-rules.yaml` with `.Files.Get` (which does not
  re-template) lets that pass through Helm untouched; the bundled copy is kept in
  exact sync with `pat rules` by a test.
- **P3 — Operator/sidecar objects default off.** ServiceMonitor / PrometheusRule
  (CRDs) and the dashboard ConfigMap assume Prometheus Operator / a Grafana
  sidecar; defaulting them off keeps the chart universally installable.
- **P4 — No K8s API access ⇒ no RBAC, no token.** The exporter only computes from
  CLI args and serves metrics, so the least-privilege posture is *zero* cluster
  permissions and an unmounted SA token.

### Scope notes

- **Grafana panel plugin deferred.** The arc listed an *optional* "small Grafana
  panel plugin rendering the layer recommendation natively." The shipped Grafana
  dashboard (since v0.10.0) already delivers the visual surface through infra
  users already run; a bespoke TS/React panel plugin is a separate frontend
  artifact with its own build/release surface and is **deferred** (consistent
  with the "Grafana instead of a dedicated GUI" cross-cutting decision) until a
  user hits a wall the dashboard can't address.
- **Image publishing is out of band.** The `Dockerfile` builds the image; wiring
  a CI job to publish `ghcr.io/presidio-v/pat-exporter` is a follow-on.
- **Still outstanding from ADR-0007:** a hand-rolled Prometheus remote-write
  target (its own future slot).

This completes the seven-step monitoring-integration arc (v0.10.0 → v0.16.0).

---

## Cross-cutting decisions

| Decision | Rationale |
|---|---|
| `~/.pat/` as global store | Consistent home for cache, observations, and fitted models |
| `.pat-model.json` (project-local) overrides `~/.pat/model.json` (global) | Fitted params are environment-specific; project-local wins, global is the fallback (see D5) |
| Analytical calibrate mode from v0.7.0 | CI compatibility — no Docker daemon required |
| SMA before ARIMA | Ship fast, validate prediction usefulness before adding complexity |
| On-demand before reserved/spot | Universally available without credentials |
| AWS before GCP/Azure | Largest K8s adoption share; proves the integration pattern first |
| Grafana instead of a dedicated GUI | A dashboard delivers the visual-interface value through infra users already run, at lower cost and zero new attack surface; a standalone GUI is deferred indefinitely, not merely sequenced later |
| Read-only Prometheus exporter over a web app | Pull-based exposition is idiomatic and adds no auth/write surface, preserving the hardened posture |

## Evidence Arc (v0.17.0) — "Sign the Signal"

**Deliberated:** 2026-06-21

### Direction

The monitoring arc (v0.10–v0.16) made `pat` a control plane that *observes*, *predicts*,
and *scales*. The evidence arc makes its degradation signals **authenticatable** so
downstream family consumers can act on them safely — but only if the report is a **signed,
verified `presidio-hardened/evidence-ref@1` envelope** (the family signed-evidence contract).
This realizes presidio-evidence backlog item **L-EV-3** (arch-translucency as the fifth,
runtime-posture evidence producer).

### Decision — arch-translucency stays key-less; a sidecar signs

The v0.16 fork chose a read-only exporter precisely to add **no auth, no write paths, no key
custody** (roadmap-fork rationale #3). Signing introduces an Ed25519 private key — exactly
that surface. To preserve the posture, the **signing key lives in a separate bridge sidecar**,
never in the `pat` runtime. This mirrors `treasury` in evidence ADR-0001 ("no secrets to
steal"): the producer code may ship in the package, but the *running exporter holds no key*.

### Scope

- [x] **`evidence_producer.py`** — vendored-contract `evidence-ref@1` producer (canonical
  JSON + SHA-256 Layer 0; Ed25519/HMAC detached signature Layer 1), golden-vector pinned to
  the family vector; `observation_to_evidence()` maps an `Observation` (p99) to a degradation
  envelope. Optional `[evidence]` extra (`cryptography>=49,<50`). Landed
  2026-06-21.
- [x] **Layer-0 emission** — key-less `build_layer0_reading` / `observation_to_layer0` /
  `is_degraded` + the **`pat evidence-emit`** CLI command. Emits the *unsigned* reading
  (`{slo, value, threshold, window, observed_at}` as `slo-reading@1`; `observed_at` signed since v0.27.0) to stdout, only when degraded
  (`--always` to override), for the sidecar to sign. Landed 2026-06-21.
- [x] **Signing-bridge sidecar** — `evidence-bridge/` in the x402-internal monorepo holds the
  Ed25519 key (fail-closed load, 0600-enforced, never logged) and signs Layer-0 readings into
  `evidence-ref@1` (`sign_layer0` re-verifies the `content_hash`). Cross-repo chain validated:
  `pat evidence-emit` → bridge → x402 `verify_ref` → pay.
- [x] **Docs** — key custody + trust-store wiring + rotation: `evidence-bridge/README.md` and
  x402's `plan/v07-arch-tlc-trigger-spec.md`. (x402 holds only the public key.)

### Conformance + dependency posture

`presidio-evidence` is private; this repo is public, so the producer **vendors the contract**
(schema + golden vectors) and implements its own signing — exactly as `presidio-hardened-x402`'s
`mica.py` does — rather than importing `presidio_evidence`. The golden vector is pinned in
`tests/test_evidence_producer.py`; the same vector is pinned on the x402 side, so the producer
and consumer cannot silently drift. Cross-repo round-trip validated 2026-06-21
(real `Observation` → sidecar-sign → x402 `verify_ref` → pay; wrong-key rejected).

**Family-vector upgrade (2026-07-03, presidio-evidence v0.2.1):** the degradation chain now has
its own normative anchor, `presidio-evidence vectors/slo-reading/` — cross-checked at creation
as byte-identical (content hash **and** deterministic Ed25519 signature) to `build_slo_evidence`
/ `build_layer0_reading` output, with `item_id "SLO-DEGRADED"` and
`ledger_ref "arch-translucency:obs"` pinned in both language suites. **L-EV-7 delivered
2026-07-03:** `test_build_slo_evidence_matches_family_slo_reading_vector` in
`test_evidence_producer.py` pins the family vector's content hash AND deterministic Ed25519
signature (plus `item_id`/`ledger_ref` and the key-less Layer-0 binding), matching the
`test_training.py` pattern for `vectors/training-run/`. Both degradation and training chains
now break here before any consumer if the canonical profile drifts.

### Design decisions

| Decision | Rationale |
|---|---|
| Reuse the family `evidence-ref@1` wire format | One contract across ikigov / hardened-ai / x402 / treasury / scoutsuite; x402 already verifies it |
| Key-less daemon, sidecar signs | Preserves the v0.16 "no secrets to steal" posture; mirrors treasury |
| Integers only (round p99 to ms) | The canonical profile rejects floats so the content hash is portable |
| Vendor the contract, do not import private evidence | Public repo cannot depend on the private evidence package; mirrors mica.py |

## Training Arc (v0.18.0, MVP) — "Same Question, New Domain"

**Deliberated:** 2026-07-02 (suite-strategy session: evidence as fundament,
eai-classificator as workshop door-opener, presidio suite as the compliant AI
implementation environment; strategy memo persisted in
`presidio-projects-overview/analysis/`).

### Direction

The suite covers *classify* (eai-classificator → ikigov bridge), *govern*
(ikigov gates), and *operate* (pat serving posture, x402 payment gating) — but
not the **build/train** phase of an AI use case. Distributed training is a
textbook translucency problem: the same replication decision applied as data /
sharded-data / tensor / pipeline parallelism yields different throughput at
different overhead. Extending `pat` here (a) fills the suite gap, (b) turns a
training run into a signed provenance artifact that can support—but does not
replace—applicable AI Act technical documentation, and (c) is in peto before detailed
healthcare-workshop planning starts (~August 2026), so workshops can
demonstrate classify → gate → train → evidence end-to-end if the pitch calls
for it.

### Decision — domain profile, not new layers (ADR-0009)

Training strategies live in a separate `training.py` domain module with their
own enum and CLI surface; the serving `ReplicationLayer` enum and its call
sites (cost, scaler, exporter, rules) are untouched. Two semantic departures
from serving, both deliberate: **per-device memory is a hard feasibility
constraint** (infeasible points excluded, not scored down) and **throughput is
compute-bound** (no demand cap). `pipeline` uses the exact bubble formula
`(1 − α)·m/(m+δ−1)` instead of the α/β approximation.

### Scope (MVP, implemented 2026-07-02)

- [x] **`training.py`** — strategies `data` (DDP, full replica/device),
  `fsdp` (ZeRO-3, `model/δ`), `tensor` (max δ=8, intra-node), `pipeline`
  (bubble formula, default m=8); α/β defaults as documented MVP placeholders;
  calibration overrides via the `training` section of `.pat-model.json` /
  `~/.pat/model.json` (ADR-0005 mechanism); 0.9 memory-headroom reserve.
- [x] **`pat train-analyze`** — cross-strategy recommendation (most gain,
  fewest devices, memory-feasible only); **`pat train-what-if`** — single
  (strategy, δ) point, `--json`.
- [x] **`training-run@1` Layer-0 evidence** — `build_training_run_reading()` +
  **`pat train-evidence-emit`**: key-less unsigned record (run id, strategy,
  degree, samples/s, duration, devices, optional `model_hash`/`dataset_hash`)
  for the signing-bridge sidecar (v0.17.0 pattern). Payload carries
  **`parents`** — content hashes of upstream evidence (classification, gate
  decision), attested *inside* the signed content per the family
  provenance-parents convention (presidio-evidence ADR-0002): envelopes become
  a verifiable provenance DAG while `evidence-ref@1` stays frozen. Fail-closed
  parent-hash validation; floats rejected on the wire.
- [x] **Tests** — 32 new (model equations, memory feasibility, recommendation,
  calibration overrides, evidence shape/hash stability, CLI round-trips);
  full suite 764 passed, ruff clean. +14 audit regressions (2026-07-02
  remediation) and +1 family-vector re-pin: the `training-run@1` hash test now
  pins the presidio-evidence `vectors/training-run/` golden vector
  (byte-identity verified 2026-07-02, both evidence suites green — Rust lane
  first green run same day), replacing the self-referential golden-ish test.

### Deferred (recorded, not built)

- L-TR-1: step-time log ingestion + α/β fitting (`pat train-calibrate`),
  NVML/DCGM metric source.
- L-TR-2: hybrid/3D parallelism as strategy composition.
- L-TR-3: reserved — tracked in private planning notes
  (`presidio-hardened-x402/plan/`).
- L-TR-4: federated learning as a third domain (`presidio-hardened-fl`);
  triggers the engine-generalization revisit in ADR-0009.

### Design decisions

| Decision | Rationale |
|---|---|
| Domain profile, not new enum members | Serving call sites iterate `ReplicationLayer`; training strategies there would poison cost/scaler/exporter paths |
| Memory = hard constraint | An oversized DDP replica is impossible, not suboptimal; feasibility ≠ score |
| Pipeline bubble exact, others α/β | Exact form is well-known and cheap; α/β stays honest as an approximation elsewhere |
| Parents inside the signed payload | Provenance without touching the frozen `evidence-ref@1` envelope; tampering with lineage changes the content hash |
| No version bump in the MVP commit | Founder-signed release discipline; v0.18.0 gate stays with V.S. |

## Evidence-Hardening Arc — "Prove the history, bind the fit"

**Deliberated:** 2026-07-05

### Direction

Two creed violations remained after the Evidence Arc signed the *outgoing*
signal. (1) The observation store is **mutable SQLite** — the local history a
recommendation rests on can be silently rewritten. (2) Calibrated model
parameters (κ/β) enter `pat analyze`'s recommendation with **no binding** to the
observations that produced them. This arc closes both against the Computational
Jurisprudence creed (Stantchev, arXiv 2026): *evidence by cryptography, not by
mutable logs; the honest path is O(1) local; fail closed.* Governed by
[ADR-0010](docs/adr/0010-observation-chain-and-calibration-commitment.md).

### Scope

- [x] **Hash-chained observations.** Each new observation is linked into a
  per-store SHA-256 hash chain (parallel `observation_chain` table; the
  `observations` measurement schema and what `pat observe` records are
  untouched). Record hash = `SHA-256(canonical({content, prev_hash, seq}))`;
  genesis `prev_hash` is the documented sentinel `"0"*64`. **`pat observe
  verify`** walks the chain and reports the first break — detecting post-hoc row
  edit, deletion, insertion, or reorder relative to the chain head (exit 1 on
  break).
- [x] **Honest legacy handling.** Rows predating the chain carry no link and are
  reported as an **UNVERIFIABLE legacy prefix**, never counted as verified;
  new observations always chain. Existing databases keep working with no
  migration.
- [x] **Calibration commitments.** `pat calibrate` writes a
  `calibration_commitment` (`{schema, digest}`) into the fit record — a SHA-256
  over the calibration inputs (observation set) and outputs (κ, β, R², RMSE,
  point count). **`pat analyze` fails closed** when a present commitment no
  longer matches the stored parameters (the model file was edited after
  calibration); the recommendation output carries the commitment digest for
  provenance.
- [x] **Legacy models reported, not rejected.** A model file written before
  commitments has no `calibration_commitment`; it is classified *legacy* and
  used, with the output stating the parameters are unbound. A NEW calibration
  always writes the commitment. No opt-in strictness flag is added (no repo
  precedent for one); fail-closed is scoped to present-but-mismatched
  commitments, so existing files never break.
- [x] **Float discipline.** The family canonical profile rejects bare floats
  (non-portable across encoders); the existing rounding convention is *lossy*.
  Both hashes therefore encode float readings (rps/latency/throughput, κ/β,
  R²/RMSE) as shortest **round-trip decimal strings** (`repr(float(x))`) —
  portable and lossless — the repo's string-decimal encoding for numeric
  readings.
- [x] **Tests** — 28 new: chain build + verify; each tamper class (row edit,
  row delete, row insert, reorder); legacy-prefix reporting; calibration
  commitment roundtrip; tampered model file fails closed; legacy model reported
  not rejected; per-layer commitments; CLI round-trips. Full suite green,
  ruff clean, no regressions.

### Bounded claim (no overclaiming)

The observation chain proves the local history was **not rewritten after the
fact relative to the chain head**. It does **not** prove the readings were honest
at capture time — a source can still record a false measurement; the chain only
makes silent *rewriting* of what was recorded detectable. Signing/externally
anchoring the chain head (or emitting it as `evidence-ref@1`) is the natural
next step and is deferred.

### Design decisions

| Decision | Rationale |
|---|---|
| Parallel chain table, not new columns | The `observations` column set is test-pinned; a parallel table keeps the measurement schema untouched and lets pre-chain rows read as legacy |
| Hash `seq` and `prev_hash` | Binding both makes insertion/deletion/reorder detectable, not just neighbour edits |
| String-decimal float encoding | Honours "no bare floats in a hash" without the precision loss of rounding — two distinct readings never collide |
| Fail-closed only on mismatch | Present-but-wrong commitment is tamper; *absent* commitment is legacy and used — existing model files never break |
| No strictness flag | No repo precedent for opt-in strictness; the honest-legacy default is the safe one |

## Energy Arc (v0.20.0 → v0.24.0) — "Watts as a First-Class NFP"

**Deliberated:** 2026-07-12 (Cowork session; raw material: the pat × SEANERGYS
briefing in `plan/pat-seanergys-energy-arc.md`, local only). Verified baseline
before this arc: zero occurrences of energy/watt/joule/carbon/power in README,
CHANGELOG, or this file — the energy axis was greenfield.

### Direction

EuroHPC SEANERGYS (CMI monitoring / AIDAS-DAIS analytics / DSRM scheduling;
FZ Jülich + LRZ et al.) validates the translucency question with **energy as
the NFP** at Exascale. pat already answers the same question for throughput,
latency, and cost in the cloud-native serving + training domains; this arc adds
the joules axis — and pat's differentiator SEANERGYS lacks: **cryptographically
evidenced energy readings**, converting an optimization metric into a
traceable input that can support broader EnEfG management-system records and
EU AI Act GPAI technical documentation without claiming standalone compliance.

**Governing invariant E1:** *pat measures, models, and evidences energy; it
never actuates power.* A1 extended to the energy domain — no DVFS, no power
capping, no node power API writes. Anyone proposing `pat powercap` must reopen
A1/E1 explicitly.

**Corollary E1a (added 2026-07-13, from the L-EN-3 spike):** *pat never signs a
watt it did not measure.* Modelled/analytic energy is an honest, documented
*estimate* rendered by `analyze`/`what-if`/`slo`; it never enters the chained
`energy_observations` store and never becomes an `energy-reading@1`. Rationale:
Kepler on power-interface-less platforms emits plausible, monotonic,
correctly-attributed joules that are fabricated (≈80 W attributed to one
busybox loop on an Apple Silicon node — falsifiable without ground truth); a
signed estimator value would be a cryptographically attested fiction offered as
a regulatory artifact. Worse than no energy feature at all.

### Arc plan (one theme per version, strict ordering)

| Version | Theme | Depends on |
|---|---|---|
| v0.20.0 | Model the watt — analytic α_E/β_E energy model, J/req, EEI | — |
| v0.21.0 | Measure the watt — platform-gated measured mode (E1a), chained `energy_observations` | v0.20 (params in committed fit) |
| v0.22.0 | Budget the watt — `pat budget`, carbon intensity, energy scaler signal | v0.21 (measured/fitted energy) |
| v0.23.0 | Train the watt — L-TR-1 + samples/s/W, `training-run@1` energy fields | v0.22 |
| v0.24.0 | Sign the watt — `energy-reading@1` + chain-head anchoring (ADR-0010 deferral) | stable reading shape |

Zero new runtime dependencies anywhere in the arc. Deliberately out of scope,
recorded as decisions: power actuation/DVFS (E1); Slurm as a third domain
(ADR-0009 revisit trigger is L-TR-4, not this arc); DAIS-style co-scheduling
(belongs to L-TR-2 machinery); remote-write (ADR-0007 unchanged).

## v0.20.0 — Model the watt (implemented 2026-07-12)

### Direction

Analytic energy as a first-class output of the existing commands — zero new
dependencies, zero new network surface, no new stores. The translucency insight
for energy is the **idle-power asymmetry across layers**: a container on a
shared kernel adds ~constant ≈2 W standing draw (Tadesse/Chiasserini/Malandrino
2018), while a new node buys the full server idle floor (fleet idle ≈36% of
peak for 2023 servers; SPECpower_ssj2008 trend, CMG analysis). The same
replication decision therefore has *different energy implications per layer* —
the founding claim, now in watts.

### Scope (implemented)

- [x] **`energy.py`** — parallel per-layer `EnergyParams` (α_E idle fraction,
  β_E ln-scaled coordination energy; MVP placeholders with citations, the v0.18
  training-defaults framing). `E(δ) = P_idle·δ + e_dyn·ω(δ)·(1 + β_E·ln δ)`;
  J/req = `E(δ)/ω(δ)`; **EEI** = (throughput ratio)/(J-per-req ratio) vs the
  single-replica baseline (dimensionless; >1 = replication buys more throughput
  than it costs in energy intensity). One new knob: `--replica-power-watts`
  (default 15 W ≈ 700 W peak 2023 2-socket server / ~48 usable vCPU slices).
- [x] **CLI** — `analyze --show-all` gains Watts / J/req / EEI columns +
  recommendation panel line (marks defaults vs calibrated); `what-if` gains the
  energy point estimate; `slo` frontier gains the J/req axis (p99 × $/req ×
  J/req). No budget flags (v0.22).
- [x] **`pat calibrate --energy-observation rps:latency_ms:replicas:watts`** —
  fits (P_idle, e_dyn, β_E) via the house scipy pattern (≥4 unique,
  identifiable points fit all three; 2–3 points hold β_E and fit the two power
  terms; <2, duplicate, same-δ, rank-deficient, or ill-conditioned sets are
  rejected). Fitted keys live in the **same fit record**, so the
  v0.19 `calibration_commitment` binds them with zero changes to the analyze
  gate — tampered energy coefficients fail closed (ADR-0011 §1).
- [x] **Commitment backward compat** — a record without energy keys re-hashes
  byte-identically to the v0.19 scheme; every existing committed fit still
  verifies `ok`. Pinned by test.
- [x] **Tests** — 101 new (equations, asymmetry-as-a-test, parse/fit bounds,
  synthetic-recovery, commitment compat + energy tamper classes, CLI columns,
  calibrate round-trip, and third-party-audit regressions). Full suite 916
  passed, 96.60% coverage, ruff clean.
- [x] **Pre-audit adversarial review** (same session, before third-party
  audit): found and remediated a cross-scope tamper-escape (named-layer
  `analyze` consuming an unverified *global* energy fit — the gate now
  verifies the record the energy figures actually come from), extended the
  commitment tamper gate to `what-if`/`slo` (previously `analyze`-only, per
  the model.py "every model consumer" creed), and hardened both observation
  parsers against non-finite floats (NaN/±inf passed positivity checks).

### Deferred (recorded, not built)

- L-EN-1: measured energy (RAPL/DCGM preset + chained store) — v0.21.
- L-EN-2: energy/carbon budgets and `pat budget` — v0.22.
- L-EN-3: Kepler fidelity on non-RAPL hardware — **spike done 2026-07-13**
  (results local-only in `plan/`). Verdict: gate measured mode on a real power
  source and fail closed; never ship estimator or attribution mode. Findings: Kepler legacy
  (≤0.9) fabricates plausible joules without a power interface (tell: empty
  `source=""` label); Kepler ≥0.10.0 removed the estimator *and* arm64 support
  and hard-exits without RAPL zones; the metric is now
  `kepler_container_cpu_joules_total` (+ `zone` label), not the legacy
  `kepler_container_joules_total`. v0.21 must therefore: probe for a readable
  power source at `observe` start (powercap RAPL zone or DCGM) and refuse to
  record energy rows without one; drop any sample carrying the estimator tell;
  initially appeared suitable after the v0.10 reboot. The v0.21 third-party
  audit invalidated that conclusion: current Kepler still supports a synthetic
  CPU meter and workload energy is proportional attribution, while metric/zone
  shape does not distinguish it. The release therefore refuses Kepler and
  admits direct node-exporter RAPL/DCGM counters only. Elevated to E1a.
- L-EN-4: `energy-reading@1` family vector reservation — **PR #14 merged
  2026-07-14; emittable DCGM/training vector pinned in v0.24.0**
  (presidio-evidence `reserve-energy-reading-v1`, 2026-07-13); both lanes
  green. Field-naming decisions taken 2026-07-13 (drop payload-internal
  `reading` id; `source`→`meter` with family enum `rapl|kepler|dcgm`, while this
  producer deliberately emits only direct `rapl|dcgm`, no `analytic`
  per E1a; `layer` XOR `strategy`; RFC3339 `window_start`/`window_end`
  instants; add `LAYER0_READING_SCHEMA_IDS` registry constant in the same PR).
  Answers to apply on the PR: `plan/pr14-answers.md`. Merge freezes the shape
  v0.24 consumes.

### Design decisions

| Decision | Rationale |
|---|---|
| Parallel `EnergyParams`, not new `LayerParams` fields | The serving layer-param surface is test-pinned; a parallel table mirrors ADR-0010's parallel-chain precedent and keeps the diff additive |
| Fit (P_idle, e_dyn, β_E), display α_E | The briefing's α_E/β_E fraction form needs a peak-power anchor to fit total watts; fitting standing + dynamic power directly is identifiable from 2 distinct-δ points, and α_E stays the human-readable derived fraction |
| Energy params in the same fit record | The v0.19 commitment digest binds them for free — fail-closed tamper detection with zero new verification code (the §3.1 "design decision that writes itself") |
| Commitment fields conditional on presence | v0.19 records must re-hash byte-identically; additive-only evolution of a hash surface |
| EEI vs single-replica baseline of the same layer | Cross-layer comparison stays in the J/req column; EEI answers "does replicating *here* pay for itself energetically" |
| No energy flags on `rules`/`export`/`scaler` yet | Alerting and gauges belong to the measured domain (v0.21); modeling first keeps every number attributable to a documented equation |

## v0.21.0 — Measure the watt (implemented 2026-07-16)

### Direction

The CMI analog: real joules enter the store — under corollary E1a, *pat never
signs a watt it did not measure*. Everything measured flows through the
existing Prometheus source (single-shot D2, `PAT_PROMETHEUS_TOKEN` env-only,
HTTPS-with-token, urllib-only — the security surface already existed); pat
gains no local power-reading code. The ADR-0011 §2 amendment's "probe for a
real power source" is interpreted for the remote source as a **gate query**:
the cluster proves it has a power interface by exposing real
zone/path/gpu-labelled counters under the pinned metric names. No usable gated
series ⇒ exit non-zero, nothing written.

### Scope (implemented)

- [x] **Parallel measured store** — `energy_observations` +
  `energy_observation_chain` in the same `~/.pat/observations.db` (same 0700/
  0600 discipline), hash-chained with the byte-identical ADR-0010 rule
  (`SHA-256(canonical({content, prev_hash, seq}))`, genesis `"0"*64`,
  string-decimal numerics). All nine fields bound: timestamp, watts, joules,
  window_s, rps, layer, replicas, meter, source. `meter` is a strict enum
  (`rapl|dcgm`) — deliberately no `manual`, `analytic`, or attributed meter (E1a).
  `joules ≈ watts×window_s` enforced at validation.
- [x] **`pat observe --prometheus URL --energy --energy-meter rapl|dcgm`**
  — single-shot capture through the E1a gate: pinned metric names
  (`node_rapl_package_joules_total` + `path`;
  `DCGM_FI_DEV_TOTAL_ENERGY_CONSUMPTION` mJ + `gpu`), gate-label proof for
  **every** supported meter, estimator value-tells refused normalized
  (`components_power_source="estimator"`, `cpu_architecture="unknown"`).
- [x] **Query overrides are chain-marked.** Overriding the gate or watts query
  records the reading with `source="prometheus-override"` (hash-chained, so
  permanently distinguishable from a preset-attested reading) + a CLI warning.
  The pinned-metric attestation never silently extends to operator queries.
- [x] **Collector-sealed persistence + verified consumers.** The public record
  API accepts only process-local collector-sealed observations (an API boundary,
  not remote attestation). Calibration/export open existing storage read-only,
  verify the entire chain in the same snapshot, validate decoded rows, and fail
  closed on tampering; a missing store is empty and creates no HOME state.
- [x] **Window/query consistency.** RAPL/DCGM watts use
  `increase(counter[window]) / window` with the same bounded whole-second window
  recorded in joules, preventing measurement-range drift.
- [x] **`pat observe verify`** walks both chains (two report sections); exit
  codes per ADR-0011 §2: break in either ⇒ 1, legacy-incomplete ⇒ 2,
  `--allow-legacy` downgrades only 2.
- [x] **`pat calibrate --energy-from-store`** — fits the v0.20 energy model
  from measured rows (≥2 distinct δ), same committed fit record, mutual
  exclusion with `--energy-observation`; DB values re-validated on read.
- [x] **Exporter** — modelled gauges `pat_energy_per_request_joules`,
  `pat_power_watts`, `pat_energy_efficiency_index` (HELP marks them
  *modelled*) + `pat_measured_power_watts{layer,meter}` (HELP *measured*,
  emitted only when the store has rows). Grafana energy panel row + sync test;
  Helm chart pass-through (chart 0.21.0).
- [x] **`pat rules --energy-budget <J/req>`** — `PatEnergyPerRequestOverBudget`
  (mirrors the cost-budget gate) + `PatIdleEnergyWaste` (standing energy with
  falling demand — the SEANERGYS "job not using its allocation", translated);
  default rules output byte-identical without the flag.
- [x] **Tests** — 135 new (store/chain tamper classes per table, gate refusal
  matrix incl. tell normalization and per-meter label proof, override
  marking + chain-hash distinction, verify exit-code matrix, calibrate
  round-trip + non-numeric-store hardening, exporter/rules/grafana/chart).
  Full remediated suite 1048 passed, 95.99% coverage, ruff clean.
- [x] **Pre-audit adversarial review** (same session): found the gate
  overridable without trace (fixed via chain-marked `prometheus-override`
  source), and incomplete gate-label proof. The third-party audit additionally
  found Kepler attribution/synthetic-meter ambiguity, unverified consumer reads,
  a caller-mintable persistence path, fixed PromQL windows, read-only Helm
  failure, stale lock/release metadata, and absent container publication. All
  are remediated in the 2026-07-16 release gate.

### Bounded claim (no overclaiming)

The gate proves a real power interface exists on the cluster **at gate time**;
gate and watts are separate instant queries, so the gate does not bind the
specific watts sample to the gated series. This rides on the same capture-time
honesty bound ADR-0010 concedes; external anchoring remains v0.24.

### Design decisions

| Decision | Rationale |
|---|---|
| Gate query as the platform probe | pat has no cluster-local execution; the remote source proves its power interface by exposing real labelled counters under pinned names — fail-closed without them |
| Overrides marked, not forbidden | Renamed metrics are legitimate; an override that silently kept the preset attestation would be the E1a loophole. `source="prometheus-override"` is hashed into the chain — honesty is structural, not procedural |
| Kepler refused; RAPL/DCGM only | Kepler's synthetic CPU meter and proportional workload attribution share the normal metric/zone shape, so labels cannot prove a direct measurement |
| Collector seal + read-only verified load | Ordinary callers cannot mint preset-labelled records through the public API, and downstream model/export paths never consume broken chains; the local seal is not remote attestation |
| Strict meter enum, no `manual` | A hand-entered watt in the measured store would be E1a's loophole; reopening it requires reopening E1a explicitly |
| `joules ≈ watts×window_s` enforced | A signed self-inconsistent figure is an audit finding waiting to happen; tolerance-checked at validation |
| Energy alerts in the existing group | Default `pat rules` output stays byte-identical; chart bundle sync test keeps its pin |

## v0.22.0 — Budget the watt (implemented 2026-07-16)

### Direction

The SEANERGYS objective function, translated: **maximum output within an
energy budget / minimum energy for demanded output**, answered per layer by
the calibrated-or-default analytic model. Plus the carbon overlay that turns
joules into placement-relevant gCO₂eq. Everything here is a **modelled
estimate**: budget and carbon figures never enter the chains and never become
evidence readings (E1/E1a); every rendered number is attributable to a
documented equation or a cited dataset.

### Scope (implemented)

- [x] **`pat budget`** (new `budget.py`) — Direction 1: `--energy-budget-wh W
  --window-h H` sweeps each layer for the max-throughput δ with `E(δ)·H ≤ W`;
  infeasible layers excluded, not scored (the v0.18 memory precedent);
  headroom reported. Direction 2 (default): smallest δ saturating demand,
  ranked by Wh — "less energy for the same output". `--carbon-budget-g`
  converts via resolved intensity (requires `--region`). Honors the
  calibration-commitment gate exactly as `analyze` (incl. cross-scope energy
  rule); `--json` additive.
- [x] **`carbon.py`** — region → gCO₂eq/kWh. Default: embedded static table of
  **location-based annual averages** (Ember CC-BY-4.0 country data + Google
  region-carbon-info; snapshot year stated; MVP-placeholder framing).
  Optional live: Electricity Maps behind env-only `PAT_CARBON_TOKEN` (HTTPS,
  `auth-token` header, never logged, never cached), `~/.pat/carbon-cache.json`
  owner-only, TTL 1 h, live→cache→static fallback that **never fails the
  command**. Methodology documented: location-based average (not
  market-based, not marginal) is the correct basis for cross-region placement
  ranking. Unknown region fails closed listing known regions.
- [x] **Intensity bounds discipline** (from pre-audit review): every intensity
  crossing a trust boundary (live response, cache read, CLI conversion) is
  validated finite and `0 < v ≤ 2000 gCO₂eq/kWh`; malformed/poisoned values
  are refused and resolution falls back to the cited static snapshot.
- [x] **`pat what-if --energy-aware`** — the idle-energy dual: standing energy
  of warm minReplicas over the simulated window (Wh and $, via
  `--electricity-cost-per-kwh`, default 0.12 placeholder) vs trough
  missed-request revenue (existing `trough_cost_usd`); verdict line flips when
  idle joules outweigh trough revenue. Off by default; default output
  byte-identical.
- [x] **`pat cost --carbon`** — gCO₂/req + gCO₂/hour columns and a
  cheapest-greenest marker (documented [0,1] normalization of $/req and
  gCO₂/req, mean combined); works across on-demand/reserved/spot (spot ×
  carbon combined via the tiered path); intensity source annotated.
- [x] **`pat scaler --signal energy`** — KEDA/Prometheus-Adapter trigger on
  `pat_energy_per_request_joules{layer}` with `--energy-budget-j-per-req`
  threshold; emit-only (A1/E1 note + EEI>1 caveat in generated YAML).
  Deliberate deviation from the briefing's "trigger on EEI": J/req has an
  operator-meaningful absolute budget; EEI is a target-less ratio.
- [x] **Tests** — 109 new incl. remediation regressions (carbon resolution
  matrix, poisoned-cache/live-response refusal, budget known-values +
  infeasibility + tie-breaks + tamper gate, verdict flip both sides,
  byte-identical default pins, YAML round-trips, markup-escape). Full suite
  1149 passed, 95.63% coverage, ruff clean.
- [x] **Pre-audit adversarial review** (same session): one root cause at four
  sites — grid-intensity values crossed the live-response, cache-read, and
  CLI-conversion boundaries unvalidated (crash or silent corruption on
  poisoned values); fixed with a shared validator + `TypeError` in the
  fallback tuple, making the "carbon-source trouble never fails the command"
  claim true. Plus Rich-markup escaping of `--region` in error paths and
  strengthened byte-identity pins.

### Design decisions

| Decision | Rationale |
|---|---|
| Static citable table as default, live behind a token | No globally-usable no-auth live intensity API exists; a cited annual-average snapshot is honest, offline-correct, and auditable — the pricing-cache precedent extended |
| Location-based average methodology | Market-based obscures grid physics (carbon arbitrage); marginal is for intra-day shifting, not placement ranking |
| Budget infeasibility = exclusion | An over-budget layer is impossible under the constraint, not merely expensive — the v0.18 memory-hard-constraint semantics |
| Idle-vs-trough behind `--energy-aware` | The flip changes a recommendation; opt-in keeps the default what-if byte-identical and the new claim explicit |
| J/req scaler trigger, not EEI | A budget threshold must be absolute; EEI is a ratio without an operator target — deviation recorded against the briefing |
| Intensity ceiling 2000 gCO₂eq/kWh | No real grid exceeds ~1600; the ceiling turns a poisoned figure into a refused figure |

## v0.23.0 — Train the watt (implemented 2026-07-16)

### Direction

Discharge deferral **L-TR-1** — the v0.18 training α/β defaults stop being
placeholders the moment a user has step-time logs — and give the training
domain its energy dimension: **samples/s per watt** beside samples/s. The
regulatory by-product is useful but deliberately bounded: a signed
`training-run@1` carrying `energy_wh` / `mean_power_w` can contribute one
provenance record to broader GPAI technical documentation. It is not, by
itself, EU AI Act or EnEfG compliance evidence. Article 53/Annex XI require a
broader technical-documentation set; EnEfG §12 requires continuous component
power/energy measurement within an applicable management system.

### Scope (implemented)

- [x] **Step-log contract + `pat train-calibrate`** (new `train_calibrate.py`)
  — JSON-Lines ingestion (`{"step", "duration_s", "samples", optional
  "power_w"}`), fail-closed: 10 MB / 100k-line bounds, strict unknown-key
  rejection, per-line errors naming the line, descriptor-bound non-symlink
  regular-file check, bounded numeric fields, strictly increasing step ids,
  UTF-8 strict, deep-nesting `RecursionError` re-raised as `StepLogError`
  (pre-audit finding). Partial `power_w` coverage rejected — no silent
  averaging over gaps.
- [x] **Per-strategy fit** — model mirrors `scaling_efficiency` exactly incl.
  the δ≤1 short-circuit (a fit inconsistent with the domain model it
  calibrates was the one synthetic-recovery failure, fixed structurally) and
  the pipeline bubble form. Every fit requires a δ=1 anchor (without it,
  baseline/α are non-identifiable). ≥3 distinct degrees for (baseline, α, β); 2 →
  hold β at the strategy default; pipeline ≥2 (baseline, α). Exactly-
  determined fits carry a `saturated` flag and the CLI renders R²/RMSE as
  uninformative rather than green (pre-audit finding: a trivial R²=1.0 must
  not read as fit quality).
- [x] **Committed training fits** — `training[<strategy>]` records gain a
  `training-calibration-commitment@1` digest (string-decimal discipline);
  `resolve_strategy_params` fails closed on a present-but-mismatched
  commitment (`train-analyze`/`train-what-if` exit 2 — a tamper-escape in
  `train-what-if`'s exception handling was found and fixed during the build);
  no-commitment records stay legacy-honest (v0.18 hand-written sections keep
  working). Training writes preserve every other model-file section; the
  serving commitment survives byte-safe. Persistence is owner-only and atomic,
  rejects symlink targets and malformed existing models, and a record cannot be
  transplanted under a different strategy key while retaining trust.
- [x] **`train-analyze` / `train-what-if` energy column** — samples/s/W from
  fitted `mean_power_w` or `--device-power-watts` (bounds 1–2000, MVP
  placeholder); energy-best marker distinct from the recommendation and emitted
  only with complete comparable power for every feasible strategy; energy
  never changes the recommendation and never excludes (memory stays the only
  hard constraint — pinned by test). Defaults byte-identical without power
  data.
- [x] **`training-run@1` optional energy fields** — `energy_wh` /
  `mean_power_w`: floats (and bools) rejected by type before any coercion;
  int ≥ 0 and decimal strings must round-trip IEEE-754 losslessly
  (`Decimal(s) == Decimal(repr(float(s)))`) and are normalized to the
  canonical string repr (so an int and equivalent string have one hash) —
  accepted grammar is Python's float grammar, documented;
  negative zero collapses to `"0.0"` (one value, one hash — pre-audit
  finding). When both energy and mean total run power are present, they must
  agree with `duration_s` within 2% or 0.01 Wh. Fields included only when provided:
  a power-free record re-hashes
  **byte-identically** to the v0.18 family vector (pinned). Energy-bearing
  shape self-pinned pending the family vector (L-EV-7 pattern; prompt in
  `plan/`).
- [x] **Tests** — full suite 1264 passed, 94.47% coverage, ruff clean.
- [x] **Pre-audit adversarial review** (same session): P2 deep-nesting
  ingestion escape fixed; R² saturation annotated; wire grammar documented +
  negative-zero normalization; `write_training_fit`'s deliberate
  non-verification of the record it supersedes documented (fresh fits consume
  only step logs and defaults — consumers remain the fail-closed gate).

### Trust boundary (restated for the audit)

`energy_wh`/`mean_power_w` in a training-run record are **producer-measured
claims** under the v0.18 trust boundary (inputs come from CLI arguments, the
invoking process is the boundary, the sidecar signs). E1a governs pat's own
stores and readings; a training-run's energy figures are attributed to the
producer exactly like `duration_s` and `samples_per_second` always were —
validated in the library fail-closed, never invented by pat.

### Design decisions

| Decision | Rationale |
|---|---|
| Fit mirrors the domain model exactly (δ≤1 short-circuit) | Calibrating with a structurally different curve than the one consumed biases the baseline — correctness, not tolerance |
| Committed training records, legacy honest | ADR-0010/0011 discipline extended verbatim; hand-written v0.18 sections must keep working |
| Energy is a score, memory is the constraint | An infeasible point is impossible; an energy-hungry point is merely expensive — the v0.18 semantics, unchanged by the new column |
| String-decimal energy on the wire, floats rejected by type | The family canonical profile; ints and equivalent accepted spellings normalize to one canonical hash |
| Saturated fits flagged | R²=1.0 from an exactly-determined system is not evidence; honesty in rendering is part of the evidence posture |

## v0.24.0 — Sign the watt (implemented 2026-07-18)

### Direction

The arc finale: a measured-energy window leaves pat as a key-less Layer-0
`energy-reading@1` (frozen family shape, presidio-evidence PR #14) carrying
the **energy-chain head hash inside the signed content** — each signed
reading attests the unrewritten history behind it. This discharges
ADR-0010's deferral ("signing/externally anchoring the chain head") and
closes the v0.19 bounded-claim gap the honest way: rewriting becomes
*externally* detectable; capture-time honesty remains out of scope, restated
verbatim.

### Scope (implemented)

- [x] **`build_energy_reading`** (evidence_producer.py) — the frozen PR #14
  shape: no payload-internal type id; RFC3339 UTC `window_start`/`window_end`
  (strict, `Z`-tolerant, non-UTC rejected, start<end); `energy_wh`/
  `mean_power_w` under the v0.23 string-decimal discipline; `meter` restricted
  pat-side to `VALID_METERS` (`rapl`/`dcgm` — the family enum's `kepler` is
  never emitted after the v0.21 audit refusal, cross-check-tested); `layer`
  XOR `strategy`; `energy_chain_head` lowercase-hex-64; optional `parents`
  (ADR-0002). Wire-shape validation fail-closed in the library; the
  trust-boundary caveat states shape ≠ measured-ness (the CLI derivation
  enforces provenance). The builder cross-checks energy and mean power against
  the elapsed window and pins the merged PR #14 DCGM/training vector.
- [x] **`pat energy-evidence-emit`** — figures come EXCLUSIVELY from the
  chained measured-energy store (E1a): no flags for energy values exist.
  **Span-overlap closure** semantics (from the pre-audit review): the signed
  window is the fixed-point transitive coverage of every measurement
  overlapping it, so the override-row refusal scans exactly what the window
  claims — no boundary sliver where an unattested row overlaps a signed
  interval. Mixed meter/layer refused (one reading, one meter, one subject);
  `prometheus-override` rows refuse emission; `--parent` passthrough. Multiple
  rows must be consecutive: overlap would double-count energy and a gap would
  claim unmeasured coverage, so both fail closed.
- [x] **Single-snapshot chain gate** (from the pre-audit review):
  `verified_energy_snapshot()` walks the chain, loads rows, and returns the
  **last verified link** as head from one explicit read transaction on a
  read-only SQLite connection — the
  anchored head can never cover a row the walk didn't verify, by
  construction, not by timing. Emission refuses on anything but a clean walk
  (broken chain → exit 1, nothing emitted).
- [x] **`pat observe verify --emit-head`** — the periodic external-anchoring
  path: sends the normal two-chain report to stderr and emits pipe-pure JSON on
  stdout for the full-store
  energy-reading from the same verified snapshot. Serving-chain anchoring is
  **deferred** — no family-reserved reading type exists for a bare chain
  head; recorded as L-EN-5 below rather than inventing an unfrozen shape.
- [x] **Golden-vector conformance** — deterministic self-pins plus a byte-exact
  pin of merged presidio-evidence PR #14's emittable DCGM/training vector (the
  family nominal Kepler vector remains intentionally refused by pat).
- [x] **Tests** — 82 new incl. remediation regressions (wire-validation
  matrix, closure growth/termination/the review's exact boundary scenario,
  snapshot head-bounding, exit-code matrix, byte-identical default verify).
  Full suite 1346 passed, 94.27% coverage, ruff clean.
- [x] **Pre-audit adversarial review** (same session): found the E1a
  boundary hole (override row overlapping the signed window while outside
  the timestamp selection — demonstrated empirically) → fixed with the
  closure semantics; found the three-connection chain-gate TOCTOU → fixed
  with the single-snapshot primitive; trust-boundary docstring aligned with
  the training builder's.

### Deferred (recorded, not built)

- L-EN-5: serving-chain head anchoring — needs a family-reserved reading
  type (`chain-head@1` or similar); prompt material in `plan/` when wanted.
  The energy chain (the arc's subject) anchors today.

### Design decisions

| Decision | Rationale |
|---|---|
| Store-only figures, no value flags | E1a structurally: the CLI cannot be handed a watt; the library's shape-only trust boundary is documented for sidecar authors |
| Span-overlap closure | A signed window must cover exactly what was scanned — interval semantics, not timestamp-selection convenience |
| Head = last verified link, one snapshot | An anchor that can outrun its own verification is not an anchor |
| Serving-chain anchoring deferred | The family freezes wire shapes; pat does not emit shapes the family has not reserved — the house rule that made PR #14 orderly |
| Emission gated on a clean walk | A broken chain must never be externally anchored; refusing is the evidence posture |

## Energy Arc retro (v0.20.0 → v0.24.0)

Five versions, one axis: **watts became a first-class NFP** with the same
translucency question answered at every altitude — modelled (v0.20), measured
(v0.21), budgeted (v0.22), trained (v0.23), signed (v0.24). What held: the
governing invariants E1/E1a survived contact with implementation and grew
teeth (platform gate, meter enum without `manual`, store-only emission); the
ADR-0010 parallel-structure discipline made each extension a copy of a proven
mechanism (parallel params table, parallel chain, conditional-on-presence
commitments); zero new runtime dependencies across the arc; every version
shipped with a same-session adversarial review that found real, demonstrable
holes before the third-party auditor did (cross-scope tamper-escape,
neutered gate, intensity poisoning, ingestion escape, window-coverage
sliver, chain-gate TOCTOU) — the two-layer review is now house practice.
What changed against the briefing, honestly: Kepler fell out entirely (the
L-EN-3 spike, then the v0.21 audit refused its attribution — the metric pin
and direct-hardware meters are the operative guards); EEI lost the scaler
trigger to J/req (no operator-meaningful absolute target); α_E became the
derived fraction, (P_idle, e_dyn, β_E) the fitted truth. SEANERGYS's DSRM
actuates power; pat's answer stayed emit-only and gained what the consortium
lacks — **cryptographically evidenced energy under an honest, bounded
claim**. Position paper (briefing §4 v0.24) remains outstanding: outline in
`plan/position-paper-outline.md`, to be written against released artifacts.

## Inference Arc — "Where to Replicate an LLM" (Phase 0 implemented 2026-10-09)

### Direction

Apply the translucency question to LLM inference serving: for a GPU budget N,
is capacity best bought as single-GPU replicas, tensor parallelism, or
replicas of TP groups? The arc feeds a paper whose publishable claim is
out-of-sample prediction of the layer crossover from ≤6 calibration points,
a fixed-scope EU inference placement audit, and a signed EU inference
benchmark index. `pat` stays emit-only (A1); it never serves or resells
inference.

### Phases

| Phase | Scope | Status |
|---|---|---|
| 0 | Inference profile: `inference.py`, `pat infer-analyze`, `pat infer-what-if` (ADR-0012) | Implemented 2026-10-09 |
| 1a | `pat infer-calibrate` (bounded least squares, committed named profiles, hardware binding); `pat infer-validate` (held-out and leave-one-out error); `--calibration` on `infer-analyze` / `infer-what-if` | Implemented 2026-10-09 |
| 1b | `pat infer-observe`: one vLLM window from Prometheus as a calibration point (vLLM 0.31 names; single-engine, preemption, request-count and idle gates; prefill only at low load) | Implemented 2026-10-09 |
| 1c | `pat infer-benchmark`: closed-loop calibration and open-loop λ sweeps against an operator-run vLLM (stagger and output jitter against lockstep, unique prompts, `usage`-verified lengths); prefix-cache and spec-decode gates in `infer-observe` | Implemented 2026-10-09 |
| 1d | `pat infer-validate --sweep`: measured λ_max brackets vs the recommender's predicted λ_max, interval error and H3 verdict, binding-constraint check, capacity mechanism check, ranking logic at equal GPU budget; `--refine K` bisection, per-level `ttft_cdf` and raw readings in `infer-benchmark` | Implemented 2026-10-10 |
| 1e | Replica layouts: `--endpoint` per replica with random client-side routing (or one data-parallel endpoint, marked `server`), per-engine observe gates plus a 25 % batch-balance gate, pooled per-instance point, any-engine saturation, `infer-validate --sweep` for n ≥ 2 | Implemented 2026-10-10 |
| 1f | Dated EUR GPU price catalog: `pat infer-prices` (template, commit, list), `--price-catalog` on `infer-analyze` / `infer-what-if`, instance-packing layout prices, cheapest layout meeting the SLO | Implemented 2026-10-11 |
| 1g | `--energy-gpu` on `infer-benchmark`: DCGM energy per level through the E1a gate (named GPUs, cadence and power cross-check, power-limit and landing checks), J per output token from vLLM's in-window token counters, idle baselines and a drift-control repeat | Implemented 2026-10-12 |
| 1h | `infer-validate --sweep … --energy-at λ*`: H4 verdict (diverge / coincide / cost_tied / inconclusive) from measured J per output token and catalog €/h at a pre-registered common λ, with qualification gates, drift-widened tie margin, host-scope guard and per-level verdicts | Implemented 2026-10-18 |
| 2 | `pat report` audit/benchmark bundle; `inference-run@1` evidence schema; paper pilot | Planned |
| 3 | Hosted continuous-report shell; only after two paid audits | Gated |

### Scope (Phase 0, implemented)

- Configuration search over `(tp, n)`, `tp ∈ {1,2,4,8,16}`, `tp ≤
  gpus_per_node`, `tp·n ≤ N`; labels `replica`/`tensor`/`hybrid` derived.
- KV-cache capacity and weight fit as hard feasibility constraints;
  bandwidth-bound decode step, prefill rate, Little's-law batch (closed form),
  M/M/c TTFT via Erlang C; saturation reported, never recommended.
- Objective: fewest GPUs meeting TTFT p99 / TPOT SLOs at demand; optional
  uniform `--cost-per-gpu-hour` for $/h and $/Mtok.
- Library validation is fail-closed independently of the CLI
  (`InferenceDomainError`: finite, bounded numbers; supported tp; budget).

### Bounded claim (no overclaiming)

Every figure is modelled; α/β and engine efficiencies are MVP placeholders
and the output says so. TTFT p99 is queueing-derived, TPOT is a mean. The
crossover is predicted conditionally on `W/(h·M)`; whether it exists on real
vLLM is the Phase 1 pilot's question (kill criterion: >25% crossover error
after calibration by 2026-11-30 drops the predictive claim).

### Design decisions

| ID | Decision | Rationale |
|----|----------|-----------|
| I1 | Separate domain profile; serving and training untouched | ADR-0012; same reasoning as ADR-0009 |
| I2 | No `inference` model-file section until it can be born committed | Avoid a legacy path like training's pre-v0.23 records |
| I3 | `pipeline` and cross-node layouts deferred (L-INF-1, L-INF-2) | Inference PP pipelines requests, not microbatches; needs an interconnect parameter |
| I4 | Recommend fewest GPUs meeting the SLO, not max goodput | Demand is an operator input; capacity is reported |
| I5 | α_replica fixed at 0; decode reads the live context `P + O/2` | α_replica is unidentifiable from single-instance data; `P + O` biased η (adversarial review) |
| I6 | Calibration profiles are named, opt-in, committed, and bound to hardware (±1%) | A fit does not transfer across models or GPUs; "calibrated" must not be a label on a mismatched fit |
| I7 | Bounded refinement reports parameters at a bound instead of refusing | α/β are near-collinear with few tp levels; predictions stay accurate while the split is uncertain |
| I8 | Measured λ_max is a bracket and error an interval; H3 pass at worst ≤ 20 %, fail at nearer edge > 25 %, non-monotone always inconclusive | An unrefined ×1.25 bracket passes only predictions in [λ_lo, 1.2·λ_lo]; `--refine` narrows it instead of interpolating a convex, often missing metric |
| I9 | TTFT SLOs only on histogram bucket edges, judged from the recorded CDF | `histogram_quantile` interpolates inside coarse vLLM buckets; the edge fraction is exact |
| I10 | λ* replaced by the λ_max ranking at equal GPU budget (measurable since 1e) | With a fixed budget the switching rate is trivial; the layer question is which layout serves more |
| I11 | Replicas measured as independent servers behind pat's uniformly random router; data-parallel endpoints readable but kept out of H3 | Random routing splits Poisson into Poisson λ/n, the modelled object; a queue-aware balancer smooths arrivals and could decide a ranking within 2 % |
| I12 | Replica levels are validation data only; calibration stays single-engine | Keeps n ≥ 2 an out-of-sample extrapolation (the router and host cost α_replica = 0 is tested, not fitted) |
| I13 | No price data in the package; catalogs are operator files, committed by digest, refused past 90 days | List prices move monthly; a stale price in a published audit is a liability, and freshness sits on the closed side of the open-core line |
| I14 | Layout prices by single-SKU instance packing (TP group never spans an instance; committed minimums billed) | Uniform per-GPU pricing makes cost ∝ GPUs, leaving H4 no cost structure to diverge from |
| I15 | Energy per level from the DCGM firmware counter on operator-named GPUs, refused unless it changes at least every 10 s and agrees with sampled power within 15 % | At dcgm-exporter's default 30 s cadence `increase()` extrapolates a whole cadence per window edge, up to 25 % at a 120 s window (advisor review) |
| I16 | Energy verdict independent of the capacity verdict; J per output token from vLLM's in-window token counters, also on saturated levels (`steady` flag) | H3 must not lose levels to an exporter hiccup; joules cover in-flight work that completions × O miss, and the saturated level can be the energy optimum |
| I17 | H4 compared at a pre-registered common λ on one level ladder; GPU board energy only, hosts recorded | At fixed λ cost-optimal is λ-independent while energy-optimal is not; prices cover whole instances, joules only GPUs |
| I18 | H4 cost ranks €/h (€ per nominal token λ*·O); energy ranks measured J/token; layouts off λ*·O by > 5 % do not qualify | Measured tokens would let counter noise break exact price ties between equal-GPU layouts (advisor review) |
| I19 | `cost_tied` is an H4 fail; `diverge` needs every other layout beyond max(5 %, both sweeps' drift) of the least-energy one, and no qualifying layout on fewer hosts | A cost optimiser with an energy tie-break loses nothing; drift-passing sweeps can still differ by ~10 %; joules omit host draw, which can only help layouts on fewer hosts |

## v0.25.0 — Gate certificates as parents (issue #120, implemented 2026-10-18)

### Direction

`--parent` on `train-evidence-emit` records the gate decision that authorized
a run, but only checks that the value is lowercase hex. A BLOCKED or expired
gate becomes a signed parent just as easily. ikigov-assess already ships a
self-contained verifier for its `gate-certificate@1`. This version runs it at
emission time, so "the gate admitted this run" is checked before it is signed.

### Scope (implemented)

- `--gate-certificate PATH` (repeatable) and `--gate-trust PATH` on
  `pat train-evidence-emit` and `pat energy-evidence-emit`.
- Verification is mandatory when a certificate is given: ikigov-assess
  `verify_certificate(doc, trust)` (schema, issuer signature, issuer = signer,
  tier, predicate identity, `not_after` against the wall clock, every embedded
  evidence-ref, decision recompute, grounding consistency). The verified
  decision must also be `OPEN`. Any refusal exits 1 before the observation
  store is read or anything is printed to stdout. `--gate-trust` without a
  certificate, or a certificate without `--gate-trust`, is refused.
- Parent value: the certificate identity per the family evidence contract
  (ADR-0006 G1): SHA-256 over canonical JSON of the document minus
  `signature`. Appended after the bare `--parent` values, deduplicated against
  them and each other, order preserved; validated by the existing hex rule.
- Bare `--parent` behaviour and every output without the new options are
  unchanged (content hashes pinned in `tests/test_gate_certificate.py`).
- Files read are bounded (1 MiB, regular files, UTF-8, strict JSON). The
  security log records counts and 16-hex identity prefixes, never paths or
  certificate content.

### Design decisions

- **ikigov-assess as an optional `[gate]` extra**, not a core dependency, and
  imported only when the option is used. Re-implementing the verifier would
  fork the decision rule; the extra keeps one authority. Floor 0.28.0 (the
  release the family vector was cross-checked against), ceiling on the major.
- **Identity computed locally.** ikigov-assess 0.28.0 signs these bytes but
  does not name their hash. The helper is pinned to the family contract vector
  (`dbb7c6a3…2a83ebd4a`) and cross-checked against ikigov's `signing_bytes`.
  When ikigov-assess exports `certificate_content_hash`, the floor moves and
  the helper delegates.
- **OPEN only.** ADR-0006 G4 leaves verification policy to the producer. A
  PARTIAL or BLOCKED gate did not admit the run, so it is refused even though
  it verifies.
- **No `--gate-at` clock override.** Expiry is checked at emission time; a
  certificate that has expired cannot admit new work.

## SDLC

These requirements are delivered under the family-wide Presidio SDLC:
<https://github.com/presidio-v/presidio-hardened-docs/blob/main/sdlc/sdlc-report.md>.
