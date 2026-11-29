# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

For the change history of releases prior to 0.7.0, see the Version Registry in
`PRESIDIO-REQ.md`.

## [Unreleased]

## [0.27.0] - 2026-11-30

The SLO degradation evidence now signs when the reading was taken, so a consumer can
refuse a stale or replayed reading, plus a fix for the medium finding of the
2026-11-22 security audit.

### Added

- **Signed `observed_at` in SLO evidence.** `build_slo_evidence`,
  `build_layer0_reading`, their `observation_to_*` helpers and `pat evidence-emit`
  put `observed_at` into the attested content, so the signature covers it. It is
  UTC ISO-8601 at second precision (`normalize_observed_at`); a string without a
  timezone is refused. The helpers and `evidence-emit` sign the observation's own
  timestamp, not the time of emission, so a stale stored observation stays stale
  downstream. `presidio-hardened-x402` 0.16.0 refuses triggers older than 15 minutes
  and will require the field from 0.17.0.
- `observed_at` is an optional field of `slo-reading@1` (ADR-0001 D5: optional
  additions stay within the major). Consumers that hash the whole content, such as
  x402 0.15.x, accept the new envelopes unchanged. `sign_observed_at=False` emits the
  pre-0.27.0 four-field content, which still reproduces the family vector.

### Security

- The per-run dependency audit runs `python -P -m pip_audit` from a fresh private
  directory. `python -m` put the working directory first on `sys.path`, so a
  `pip_audit.py` in the directory `pat` ran from (a cloned repository, a shared
  directory) ran as the operator, with any `PAT_*_TOKEN` in the environment, and was
  logged as a passed audit (2026-11-22 audit, medium).

## [0.26.0] - 2026-10-23

### Changed

- `ReplicationLayer`, `ParallelismStrategy` and `ServingStrategy` are now
  `StrEnum`s, so `str()` and f-strings give the bare value (`"container"`)
  instead of `"ReplicationLayer.CONTAINER"`. Equality, hashing and JSON output
  are unchanged.

### Removed

- Python 3.10 support. `requires-python` is now `>=3.11`. CPython 3.10 reaches
  end of life in October 2026, and its lock fork kept `pillow` 12.3.0 (39
  Dependabot alerts, 5 critical) because pillow 13.0.0 requires Python 3.11.
  Python 3.10 users stay on 0.25.1.

### Security

- `pillow>=13.0.0` now applies on every supported Python, so the lock carries
  no vulnerable pillow.

## 0.25.2 - 2026-10-22 (not published)

Merged but never tagged or published; its change ships in 0.26.0.

### Security

- Floor `pillow>=13.0.0` on Python 3.11+. Pillow 12.3.0, pulled in by
  matplotlib, carries 35 advisories first fixed in 13.0.0, and the blocking
  `pip-audit` gate on `main` failed on it. Pillow 13 requires Python 3.11, so
  Python 3.10 installs keep 12.3.0 (see SECURITY.md, Known Limitations).

## [0.25.1] - 2026-10-22

### Security

- Container image: `certifi` 2026.5.20 → 2026.10.19 in `uv.lock`. The new bundle
  drops emSign ECC Root CA - G3, the root behind the eight eMudhra intermediates
  whose private keys were trivially recoverable (Mozilla bug 2083449). Python
  HTTPS clients trust certifi and do not check revocation.

## [0.25.0] - 2026-10-18

### Added

- `--gate-certificate PATH` (repeatable) with `--gate-trust PATH` on
  `pat train-evidence-emit` and `pat energy-evidence-emit` (#120). Each
  certificate is an ikigov-assess `gate-certificate@1` and is verified with
  ikigov-assess's own `verify_certificate` before anything is emitted: schema,
  issuer signature against the trust store, predicate identity, expiry, every
  embedded evidence-ref and the recomputed decision. The decision must be
  `OPEN`. A refusal exits 1 with the reason and emits nothing. The
  certificate's identity, SHA-256 over the canonical document minus its
  `signature` (the bytes the issuer signs; family evidence contract ADR-0006),
  is appended to `parents` after the bare `--parent` values, once. Bare
  `--parent` is unchanged, and so is the output when the option is not used.
- `[gate]` extra: `presidio-hardened-ikigov-assess[crypto]>=0.28.0,<1`, which
  provides the verifier. Without it the option exits 1 and names the extra;
  nothing else imports it. The `dev` extra pulls it in for the tests, and the
  security-audit job installs it so pip-audit covers it.
- `gate_certificate` module: `certificate_identity()`,
  `verify_gate_certificates()`, `merge_parents()`. The identity is computed
  here because ikigov-assess 0.28.0 does not expose it; it is pinned to the
  family contract vector and cross-checked against ikigov's `signing_bytes`.
  Once an ikigov-assess release exports `certificate_content_hash`, the `[gate]`
  floor can move to it and this helper can delegate.

- LLM inference serving domain profile (ADR-0012, Inference Arc Phase 0).
  `pat infer-analyze` sweeps every `(tp, n)` layout of a GPU budget, from
  single-GPU replicas and tensor-parallel instances to replicas of TP groups.
  It recommends the fewest GPUs meeting a TTFT p99 / TPOT target at a given
  request rate. `pat infer-what-if` evaluates one layout. KV-cache capacity
  (`tp·h·M − W`) is a hard constraint, so a model that nearly fills a GPU
  pushes the recommendation towards tensor parallelism. All figures are
  modelled and uncalibrated; no model-file section is read until
  `pat infer-calibrate` lands with calibration commitments.
- `pat infer-calibrate` fits bandwidth efficiency, per-step overhead, the
  tensor-parallel α/β and the prefill rate from measured vLLM points (Inference
  Arc Phase 1a). The fit is stored as a committed, named profile under
  `inference.<profile>` and is bound to its weights, KV size, bandwidth and GPU
  memory. `infer-analyze` and `infer-what-if` use it only with
  `--calibration NAME`, and fail closed on tamper or on a hardware mismatch
  above 1%. `pat infer-validate` reports TPOT and prefill error on held-out
  points or by leave-one-out.

- `pat infer-observe` reads one steady-state window of a single vLLM engine
  from Prometheus (vLLM 0.31 metric names) and prints it as a calibration
  point, so `>> points.jsonl` builds the input for `pat infer-calibrate`.
  All queries share one evaluation instant. Windows that are not steady are
  refused: more than one engine series over the window, a restart, a
  preemption, a running batch that dropped to 0 or varied too much,
  completions inconsistent with Little's law, a window shorter than five mean
  request latencies, or too few requests. `instant_query` and
  `instant_query_vector` accept an optional evaluation time. Prefill time is included only when the
  queue was empty and the batch small.

- `pat infer-benchmark` drives load against a vLLM engine you run (pat never
  launches engines) and records each level with `infer-observe`'s gates.
  `--concurrency 1,4,16,64` keeps N requests in flight for calibration points;
  `--rate` sends Poisson arrivals for SLO-capacity sweeps and stops at the
  first saturated level. Initial submits are staggered and output lengths
  jittered ±20 % so completions do not synchronise; every prompt is unique so
  the prefix cache cannot share blocks; a probe calibrates prompt length and a
  level whose achieved mean P or O misses the target by more than 5 % is
  refused. Points go to stdout, every level to `--report`. API key from
  `PAT_VLLM_API_KEY` only, https required, redirects refused.
- `pat infer-observe` also refuses windows with a prefix-cache hit rate of
  1 % or more, or with speculative-decoding draft tokens.
- `pat infer-validate --sweep` checks a profile against open-loop sweeps,
  one per layout (Inference Arc Phase 1d). For capacity and for the given
  TPOT / TTFT SLOs it brackets the measured λ_max between the last passing
  and first failing level, predicts λ_max with the recommender's own
  criteria, and reports the error as an interval with a verdict: pass when
  the worst case is within 20 %, fail when even the nearer edge is more than
  25 % off, otherwise inconclusive. It says whether the SLO or utilisation
  ended each range, and words the capacity comparison as a consistency check.
  A TTFT SLO must sit on a histogram bucket edge.
- `pat infer-benchmark --refine K` runs K bisection levels inside each
  measured bracket after an open-loop sweep (saturation, and TPOT with
  `--tpot-slo-ms`, which requires `--refine`), so a ×1.25 sweep resolves
  λ_max to about ±3 %. Each level
  now records the TTFT fraction under every histogram edge (`ttft_cdf`) and,
  for refused levels too, the ungated window readings (`observed`).
- Replica layouts are measurable (Inference Arc Phase 1e). `pat
  infer-benchmark --rate` takes `--endpoint` once per replica and routes each
  arrival to a random endpoint, which is the model's even Poisson split; one
  endpoint with `--instances n` reads a vLLM data-parallel engine set, but its
  report is marked `routing: server`. Every engine must pass every observe
  gate, engine batches must agree within 25 % (two replicas, growing with
  √log₂ n), and a queue on any engine saturates the level. A level refused
  for uneven load, or with failures on some endpoints only, carries no
  capacity information. Replica levels never print calibration points, and
  `infer-validate --sweep` accepts them, flags them as extrapolated, and
  marks server-routed rows as outside H3, so the ranking at equal GPU budget
  can now be measured.

- `pat infer-prices` and `--price-catalog` on `infer-analyze` / `infer-what-if`
  price layouts from a dated EUR GPU price catalog (Inference Arc Phase 1f).
  pat ships the schema and loader, no prices. A catalog is one retrieval
  campaign with a source URL and time per price, committed by digest and
  refused after any edit or past 90 days (warned past 30). Each layout is
  priced by packing TP groups onto the cheapest instance type that holds one,
  so equal GPU counts can cost different amounts; JSON cites the catalog and
  every price used and names the cheapest layout meeting the SLO.
- `--energy-gpu` on `pat infer-benchmark` records measured GPU energy per level
  from the DCGM exporter (Inference Arc Phase 1g), over the same window as the
  vLLM readings. The named GPUs must pass the E1a gate before any load and an
  idle window before the first level; a level's energy is refused when the
  counter updates less than every 10 s, disagrees with sampled power by more
  than 15 %, the power limit moves, or the load did not land on those GPUs.
  Each level reports watts and joules per output token from vLLM's token
  counters, independent of its capacity verdict; the first level is repeated
  at the end as a drift control.
- `--energy-at λ*` on `pat infer-validate --sweep` answers H4 (Inference Arc
  Phase 1h): at a pre-registered common rate, is the layout with the least
  measured energy per output token among the cheapest per hour? With
  `--price-catalog` it reports `diverge` (H4 passes), `coincide` or
  `cost_tied` (fails), or `inconclusive` with a reason, plus the energy saved
  and the price premium. Layouts qualify only when they meet the SLO, their
  energy is clean and steady and their token rate matches λ*; sweeps of
  different GPUs or power limits are refused.

### Changed

- Inference model: the decode step reads the mean live context `P + O/2`
  (`P + O` stays the footprint for the maximum batch), and α_replica is fixed
  at 0 because single-instance data cannot separate it from the per-step
  overhead.

## [0.24.2] - 2026-10-07

### Security

- Floor the core dependencies' transitive `urllib3` at `>=2.8.0`, remediating
  PYSEC-2026-4175, PYSEC-2026-4176 and PYSEC-2026-4177 in `uv.lock` (repinned
  2.7.0 -> 2.8.0). `urllib3` reaches PAT via `docker` and `requests`, so
  nothing held the resolver above the vulnerable version and the blocking
  `pip-audit` gate on push would fail. Like the `pip` and `msgpack` guards, the
  floor is declared in `pyproject.toml` and also covers downstream installs.
- Pin the audit extra's transitive `pip` dependency to `>=26.2`, remediating
  PYSEC-2026-3721 in `uv.lock` (repinned 26.1.2 -> 26.2.1). `pip` reaches the
  extra via `pip-audit` -> `pip-api`, so nothing held the resolver above the
  vulnerable version and the blocking `pip-audit` gate on push failed. The
  floor is declared in `pyproject.toml` rather than hand-edited into the lock,
  matching the `msgpack>=1.2.1` guard, so a future `uv lock` cannot silently
  resolve back to a vulnerable `pip`.

### Changed

- Move the optional `[evidence]` extra to `cryptography>=50.0.0,<51.0.0` and
  repin `uv.lock` to 50.0.0. Dependabot proposed widening the range to
  `>=49.0.0,<51.0.0`, which would have let the two majors resolve
  interchangeably; the v0.17.0 audit remediation requires this dependency to
  stay **major-bounded** and lock-pinned, so the floor moves with the ceiling
  instead. The Ed25519 signing surface (`evidence_producer.py`) is unchanged —
  `pip-audit` reports no advisories for 50.0.0 and the family golden vectors
  still verify byte-for-byte.

## [0.24.1] - 2026-07-18

### Fixed

- Pin the authoritative `presidio-evidence` nominal Kepler
  `energy-reading@1` payload and content hash byte-for-byte, while asserting
  that PAT continues to reject Kepler at its producer boundary.
- Promote the existing energy-bearing `training-run@1` hash from a local
  self-pin to the merged family vector, closing the remaining L-EV-7
  documentation placeholder without changing runtime behavior or wire format.

## [0.24.0] - 2026-07-18

### Added

- **`pat energy-evidence-emit` — sign the watt (Energy Arc finale, L-EV-8).**
  A new command emits a **key-less** Layer-0 `energy-reading@1` record (JSON to
  stdout) derived exclusively from the chained measured-energy store. Default
  mode selects the observations recorded in the last `--window-minutes N`
  (1–1440, default 5), sums the *measured* joules into `energy_wh`, computes the
  window-consistent `mean_power_w`, and carries the meter, layer, UTC window, and
  the measured-energy **chain head hash** the reading anchors on. A signing-bridge
  sidecar (arch-translucency holds no key) turns it into a signed `evidence-ref@1`
  envelope; publishing that reading externally makes any later silent rewrite of
  the local store detectable, discharging ADR-0010's anchoring deferral. Optional
  repeatable `--parent HASH` attests upstream provenance (ADR-0002). There is
  deliberately **no** override flag for the energy figures — the store is the
  only source (E1a). Multiple rows are emitted only when their measurement spans
  are exactly consecutive: overlap would double-count energy and a gap would
  claim unmeasured coverage, so either condition refuses emission.
- **`build_energy_reading()` in `evidence_producer.py`** (`energy-reading@1`,
  schema id `presidio-hardened/energy-reading@1`). Fail-closed library validation
  independent of the CLI: RFC3339 UTC window instants with explicit offset and
  `start < end` (naive/non-UTC/garbage/control-char/overlong rejected); `energy_wh`
  / `mean_power_w` via the shared string-decimal coercer (floats rejected,
  IEEE-754 round-trip enforced); `meter` restricted to pat's emittable measured
  meters (`rapl`/`dcgm` — `kepler` refused per the v0.21 audit); exactly one of
  `layer` (serving) XOR `strategy` (training); a 64-char lowercase-hex
  `energy_chain_head`; optional `parents` included only when non-empty. Energy
  and mean power must agree with the signed window; contradictory content is
  rejected before hashing. The merged presidio-evidence PR #14 DCGM/training
  golden vector is pinned byte-for-byte.
- **`pat observe verify --emit-head`** — with the normal two-chain report sent
  to stderr (keeping stdout as one pipe-safe JSON record), and
  only on a CLEAN energy-chain walk with at least one row, additionally emits an
  `energy-reading@1` for the full measured-energy store window (the periodic
  external-anchoring path). A broken chain keeps exit 1 and emits nothing; an
  empty energy chain (including serving-only stores) exits 2 with the reserved
  serving-anchoring deferral message. Serving-chain state never gates energy
  emission; default `verify` output without the flag is byte-identical.
- **Public chain-head accessors** `observe.energy_chain_head_hash()` and
  `observe.chain_head_hash()` — the current head `record_hash` of each chain
  (`None` when empty), documented as meaningful only next to a clean verify.
  They use SQLite read-only mode and never create or migrate a store.

### Security

- **E1a enforced over the span-overlap closure — the signed window covers
  exactly the scanned coverage (*pat never signs a watt it did not measure*).**
  A row's measurement span is `[timestamp − window_s, timestamp]`. Selection is
  no longer a naive `timestamp ∈ [now−N, now]`: it is the span-overlap **closure**
  — start with rows whose span intersects the requested interval, then iterate to
  a fixed point pulling in every store row whose span intersects the emitted
  `[min span-start, max timestamp]` window. The E1a provenance check runs over
  that closure, so a `prometheus-override` row that overlaps the signed window
  can no longer hide in the sliver just outside a naive selection — the whole
  reading is refused with a message naming the row count. The emitted figures
  come exclusively from the preset-attested store (`source == "prometheus"`);
  one reading carries one meter and one layer (mixed → refuse); modelled/analytic
  values are unreachable from this path.
- **Single-snapshot chain gate — the anchored head is the last verified link by
  construction.** Both emit paths derive their `(chain report, rows, head)`
  triple from one explicit read transaction on a read-only
  `observe.verified_energy_snapshot` connection instead
  of separate verify / load / head-hash calls. The anchored `energy_chain_head`
  is the record_hash of the **last verified link** (never a fresher chained row),
  and a row committed after the snapshot is outside both the figures and the head
  — by construction, not by timing luck (closing a chain-gate TOCTOU window). An
  `energy-reading@1` is still only emitted after a clean energy-chain walk — a
  broken chain is never anchored.
- **Window-integrity and wire-contract gate.** Strict RFC3339 UTC syntax rejects
  permissive ISO-8601 variants; `energy_wh` and `mean_power_w` are cross-checked
  against elapsed time; malformed verified rows fail closed. Overlapping spans
  are never summed and unmeasured gaps are never represented as continuous
  energy. This closes double-counting and contradictory-evidence paths found by
  the v0.24.0 third-party audit.
- **Bounded closure availability.** Span-overlap closure is computed as sorted
  interval components in `O(n log n)`, removing the candidate's quadratic
  fixed-point rescan on adversarial overlap chains.
- **ADR-0010 anchoring deferral discharged.** External anchoring of the
  energy-chain head makes post-hoc rewriting of the local store externally
  detectable. The honest bound is restated unchanged: a clean chain plus an
  external anchor proves the recorded history was not rewritten after the fact;
  it does NOT attest that the meter was honest at capture time.

## [0.23.0] - 2026-07-16

### Added

- **`pat train-calibrate` — fit training overhead from step-time logs
  ("Train the watt", L-TR-1).** A new `train-calibrate` command and
  `train_calibrate.py` module. Given one JSON-Lines *step log* per run
  (`--strategy S --run degree:path ...`), it parses run-level aggregates,
  fits the efficiency model `tp(δ) = baseline · δ · eff(δ)` for the strategy
  (every fit requires a δ=1 anchor; α/β strategies need ≥3 distinct degrees
  for the full fit; exactly 2 hold β at the strategy default; pipeline needs
  ≥2), and writes a **committed**
  record into `~/.pat/model.json` under `training.<strategy>`. The fit model
  mirrors `training.scaling_efficiency` exactly (a single device carries no
  overhead, `eff(δ≤1)=1`, so a δ=1 run pins the baseline). `--json` emits the
  fitted parameters, per-run observations, and fit quality (R²/RMSE).
  Fail-closed on malformed logs or too-few distinct degrees (exit 2).
- **Committed training-calibration fits.** A distinct commitment schema
  (`presidio-hardened/training-calibration-commitment@1`) binds the fitted
  α/β/baseline, calibration time, pipeline microbatch setting, fit metadata,
  the per-run observation set, and — conditional on
  presence — the energy aggregate, following the serving commitment's exact
  string-decimal (`_num_str`) discipline. `train-analyze` / `train-what-if`
  render a per-strategy commitment line (digest prefix for `ok`, a flag for
  uncommitted `legacy` hand-written fits) and fail closed on tamper.
- **`samples/s/W` ranking in `train-analyze` / `train-what-if`.** When a
  committed training fit carries fitted per-device power — or an explicit
  `--device-power-watts` (1–2000) is given — an additive `Samples/s/W` column
  is shown. The energy-best *feasible* strategy is marked only when all feasible
  strategies have comparable power; partial calibration is labelled incomplete
  and makes no cross-strategy claim. Energy never changes the
  recommendation and never excludes a strategy; memory stays the only hard
  constraint. Without any power data or flag the table is byte-identical to
  before (test-pinned).
- **`training-run@1` optional energy fields.** `build_training_run_reading()`
  and `train-evidence-emit` gain optional `--energy-wh` / `--mean-power-w`,
  each independently optional and canonicalized to string-decimal wire values.
  When both are present they must agree with `duration_s` within the documented
  measurement tolerance. They are **producer claims / modelled estimates**
  under the v0.18 trust boundary (Energy Arc invariant E1a), never
  observation-chain readings. A field is added to the attested content only when
  provided, so a record with no energy re-hashes byte-identically to a pre-v0.23
  record for the same core inputs (family golden vector unchanged).

### Security

- **Training-fit tamper fails closed (ADR-0010 semantics).** A committed
  `training[<strategy>]` record whose stored parameters no longer re-hash to
  their embedded commitment raises `TrainingCalibrationTamperError` at the
  shared `resolve_strategy_params` boundary and in every consuming CLI
  (`train-analyze`, `train-what-if`) → exit 2, rather than silently falling
  back to defaults. Tampering any bound field (α, β, baseline, R², RMSE,
  strategy, run set, or energy aggregate) is detected. A record with **no**
  commitment is honoured as legacy (hand-written / pre-v0.23) with unchanged
  behaviour; the serving `calibration_commitment` is a separate schema and is
  never touched by a training write (and vice-versa).
- **Step-log ingestion is bounded and fail-closed.** Files must be regular,
  non-symlink, ≤10 MB and ≤100 000 lines, read through one bounded file
  descriptor as strict UTF-8;
  each line must be a JSON object carrying exactly `{step, duration_s, samples,
  power_w?}` — unknown keys are rejected (a typo'd `"power"` cannot silently
  vanish), types and bounds are enforced (integers where required, finite
  positive bounded numbers, NaN/±∞ refused), step ids must be strictly
  increasing, and a malformed line raises naming its 1-based number. `power_w`
  must be present on every line of a run or none —
  partial coverage is an error (no silent averaging over gaps), enforced again
  across runs at fit time.
- **Wire floats rejected and values canonicalized for energy fields.** `energy_wh` / `mean_power_w` on
  the `training-run@1` wire accept only an `int ≥ 0` or a decimal *string* that
  survives an IEEE-754 round-trip losslessly (`Decimal(s) == Decimal(repr(float(s)))`,
  else rejected as not representable); a bare `float` is refused before any
  coercion (floats are non-portable across encoders). Integers and equivalent
  decimal strings now land on the same canonical string and content hash.
- **Atomic model persistence and scoped commitments.** Training-fit upserts use
  an owner-only temporary file plus atomic replace, reject symlink targets, and
  refuse to overwrite a malformed existing model. Consumers also verify that a
  committed record's declared strategy matches the map key, preventing a clean
  commitment from being transplanted across strategies.
- The energy figures on a `training-run@1` and the fitted per-strategy power are
  **producer claims** under the v0.18 trust boundary (E1a): attributed as such,
  emit-only, never chained into the observation/energy stores, never turned into
  an `energy-reading@1`, and never signed by this suite.

## [0.22.0] - 2026-07-16

### Added

- **`pat budget` — the SEANERGYS objective in both directions ("Budget the
  watt").** A new `budget` command and `budget.py` solver. *Direction 1*
  (`--energy-budget-wh W --window-h H`, or `--carbon-budget-g G` with
  `--region`): for each layer it sweeps δ = 1..max_replicas and picks the
  feasible δ that maximises throughput while modelled `E(δ) = W(δ)·H` stays
  within the budget, reporting achieved throughput, energy Wh, J/req, and
  headroom; a layer whose δ=1 already exceeds the budget is reported
  **infeasible** and excluded from the recommendation (the v0.18
  memory-hard-constraint precedent). *Direction 2* (default): the minimum
  modelled energy meeting demand — reuses the `analyze` sweep (same
  base-capacity resolution, same optimal-δ, same commitment gating) and
  recommends the layer meeting demand for the fewest watt-hours ("less energy,
  same output"). `--region` adds gCO₂/req and gCO₂/window columns to either
  direction; `--json` emits an additive dict including the intensity source.
  Every figure is a **modelled estimate** — never chained, never signed (E1a).
- **Grid carbon intensity (`carbon.py`).** Region → gCO₂eq/kWh with an embedded
  location-based annual-average table (`CARBON_INTENSITY_DEFAULTS`, 2023
  snapshot) covering the AWS/GCP/Azure regions the pricing modules know, plus a
  country-level fallback. `resolve_carbon_intensity(region)` returns
  `(intensity, source)` with `source ∈ {live, cache, static}`: with
  `PAT_CARBON_TOKEN` set it prefers a live Electricity Maps reading (cached
  owner-only in `~/.pat/carbon-cache.json`, TTL 3600 s), and a live failure
  **never fails the command** — it warns and falls back to the documented static
  snapshot. Unknown regions fail closed listing the known regions.
  `grams_per_request` / `grams_per_hour` are exact conversions.
- **`pat what-if --energy-aware` — the idle-energy dual (the FLIP).** After the
  scale-event output, an "Idle energy vs trough" section weighs the standing
  energy of warm `minReplicas` over the simulated window (idle watts × replicas
  × window, priced with `--electricity-cost-per-kwh`, placeholder 0.12 USD/kWh)
  against the trough's missed-request revenue loss (`--cost-per-request`), with
  a verdict that flips: warm replicas cost more in standing energy than the
  trough loses in revenue, or the reverse. `--region` adds a gCO₂ line. Without
  `--energy-aware`, output is byte-identical to before (test-pinned).
- **`pat cost --carbon` — greenest-cheapest ranking.** Per-layer gCO₂/req and
  gCO₂/hour columns (modelled watts at each layer's recommended δ × resolved
  intensity) plus a combined rank: cost/req and gCO₂/req are each min-max
  normalised to [0,1] across layers, the mean is the combined score, and the
  lowest wins a `cheapest-greenest` marker. Works on the on-demand/reserved/spot
  tiered path too. Requires an explicit `--region`; default output (no
  `--carbon`) is byte-identical (test-pinned).
- **`pat scaler --signal energy`.** `VALID_SIGNALS = ("replicas", "energy")`;
  `--signal energy` emits a KEDA trigger / Prometheus-Adapter rule querying
  `pat_energy_per_request_joules{layer="<layer>"}` (the exact exporter gauge)
  with the threshold from the required `--energy-budget-j-per-req`, scaling OUT
  when modelled J/req exceeds the budget. The generated YAML carries the caveat
  that more replicas amortise standing power only when the layer's EEI > 1, and
  the emit-only A1/E1 note. J/req (not EEI) is the trigger because it has a
  natural absolute budget threshold (documented deviation). Default
  `--signal replicas` output is byte-identical.

### Security

- Carbon token is env-only (`PAT_CARBON_TOKEN`), never a CLI argument, never
  logged (it travels in the `auth-token` header, not the URL); a control-char
  token is rejected. The carbon cache is written owner-only (`0o600`), mirroring
  the cloud pricing-cache discipline. The static intensity table is cited
  (Ember yearly electricity data CC-BY-4.0; Google region-carbon-info) and
  stamped with its snapshot year, and marked a documented MVP placeholder.
- Grid-intensity values are bounds-validated (finite, `0 < v ≤ 2000
  gCO₂eq/kWh`) at both untrusted boundaries — the live Electricity Maps
  response and the cache read. Malformed or poisoned values (negative, zero,
  NaN, ±∞, absurdly large) are refused: an invalid live reading is treated as a
  fetch failure and never cached, an invalid/poisoned cache entry is dropped as
  a miss, and resolution falls back to the cited static snapshot. The live path
  also treats wrong-typed responses (`carbonIntensity: null` or list-shaped) as
  fetch failures, so the command never fails on carbon-source trouble.
- Every carbon/energy figure produced by these features is a **modelled
  estimate** (analytic energy model × documented grid intensity). Per invariants
  A1/E1/E1a it is emit-only, never enters the observation/energy chains, never
  becomes an `energy-reading@1`, and is never signed.
- Bounds validation on every new CLI parameter (`--energy-budget-wh`,
  `--window-h` 0.01–8760, `--carbon-budget-g`, `--electricity-cost-per-kwh`
  0.001–10, `--energy-budget-j-per-req`, `--replica-power-watts`), with nan/inf
  rejected via `sanitize_bounded_number`. Zero new runtime dependencies (urllib
  + stdlib).
- Third-party release review remediations: the minimum-energy solver now refuses
  to recommend a layer that cannot meet demand; calibrated parameters are
  commitment-gated at their shared library boundary and in every consuming CLI;
  energy scalers require one explicit layer; malformed, insecure, future-dated,
  or oversized cache data is rejected; cache writes are atomic; live carbon
  responses are bounded and redirects refused; invalid carbon ranking values
  cannot win. Static region values are pinned to the cited Google 2023 dataset
  (with explicitly named same-grid proxies where necessary).

## [0.21.0] - 2026-07-16

### Added

- **Measured-energy store + parallel chain ("Measure the watt").** A new
  `energy_observations` table (with its `energy_observation_chain`) stores
  **measured** watt readings, hash-chained with the identical ADR-0010
  discipline as the serving chain: `record_hash = SHA-256(canonical({content,
  prev_hash, seq}))`, genesis `"0"*64`, numerics as round-trip decimal strings,
  chain link appended in the same transaction as the insert. The `observations`
  measurement schema and its chain are untouched (additive-only); the energy
  table is new, so it carries no legacy prefix by construction. `EnergyObservation`
  validates watts/joules/rps ≥ 0 finite, window_s > 0, replicas ≥ 1, and a strict
  `meter ∈ {rapl, dcgm}` enum — deliberately **no** `manual`, `analytic`, or
  attributed workload meter. The public record API accepts only observations
  sealed by the supported collector; a private unchecked primitive exists only
  for tests and migrations (ADR-0011 §2 amendment, corollary E1a).
- **Prometheus energy source with meter presets + the E1a platform gate.**
  `prometheus.instant_query_vector` returns every series with its label set;
  `fetch_energy_observation` runs a fail-closed platform gate before recording
  any watt — it refuses (distinct "no real power source detected" message,
  nothing written) when the meter's gate query returns no series, when any series
  lacks the hardware identity label (`path` for RAPL, `gpu` for DCGM), or carries
  an estimator tell. A missing watts metric is refused rather than recorded as a
  fabricated `0`. Presets pin node-exporter RAPL and DCGM hardware counters and
  derive watts with `increase(counter[window]) / window`; the PromQL range and
  recorded energy window therefore cannot diverge. Kepler is explicitly refused:
  current Kepler supports a synthetic CPU meter and attributes node energy to
  workloads, so its series shape is not proof of direct measurement.
- **`pat observe --energy`.** Single-shot measured-energy mode:
  `pat observe --prometheus URL --energy --energy-meter rapl|dcgm
  [--energy-window-s 60] [--energy-watts-query …] [--energy-gate-query …]
  --layer …` scrapes one gated watt reading and records it (chained), printing a
  one-line confirmation with meter, watts, window, and chain seq. `--energy-meter`
  is required with `--energy` (no default — an explicit meter is a claim).
  `pat observe --list --energy` lists the energy store. Without `--energy`,
  behaviour is byte-identical to before.
- **`pat observe verify` walks BOTH chains.** Renders a serving section and an
  energy section; exits 0 when both are intact and covered, 1 when either is
  broken, 2 on incomplete coverage (only the serving chain can carry a legacy
  prefix). `--allow-legacy` still downgrades only the exit-2 case.
- **`pat calibrate --energy-from-store [--layer X]`.** Fits the energy
  parameters from the chained measured-energy store instead of
  `--energy-observation` quads (mutually exclusive with it), writing the same
  committed record shape — existing calibration commitments verify and
  tamper-fail unchanged.
- **Exporter energy gauges.** `pat export` gains three **modelled** per-layer
  gauges (`pat_energy_per_request_joules`, `pat_power_watts`,
  `pat_energy_efficiency_index`) from the analytic energy model — HELP text says
  "modelled (analytic energy model)" — plus one **measured** gauge
  `pat_measured_power_watts{layer,meter}` from the latest energy observation per
  (layer, meter), emitted only when the store has readings (HELP "measured
  (chained energy observation store)"). A new `--replica-power-watts` flag mirrors
  `pat analyze`.
- **Verified, read-only energy consumption.** Calibration and exporter consumers
  open an existing database read-only, verify complete energy-chain coverage in
  the same SQLite snapshot, validate decoded rows, and fail closed on tampering
  or malformed content. A missing store is empty and never creates `~/.pat`, so
  the hardened Helm deployment works with a read-only root filesystem.
- **Rules: energy alerts.** `pat rules --energy-budget <J/req>` emits
  `PatEnergyPerRequestOverBudget` on the modelled `pat_energy_per_request_joules`
  gauge (annotation states the budget and that the metric is modelled);
  `--energy-budget` or the new `--energy` flag also emits `PatIdleEnergyWaste`
  ("standing energy with falling demand: replicas exceed what demand needs",
  composed from `pat_power_watts` and the prediction-vs-recommendation replica
  pair). Default `pat rules` output is unchanged.
- **Grafana + Helm.** The dashboard gains an Energy panel row (modelled watts,
  J/req, EEI, and measured watts when present); the `pat-exporter` chart passes
  `workload.replicaPowerWatts` through to the deployment and bundles the updated
  dashboard (chart bumped to 0.21.0).

### Security

- **The platform gate and estimator-tell rejection are the security property of
  measured mode (ADR-0011 §2 amendment, corollary E1a: *pat never signs a watt
  it did not measure*).** Measured energy is platform-gated and fail-closed: on
  a host with no real power interface the gate refuses and writes **no** rows —
  there is no estimator fallback and no fidelity-warning mode, because Kepler's
  workload energy may be synthetic or proportionally attributed rather than a
  direct hardware measurement; signing it would weaponise exactly the
  capture-time honesty gap ADR-0010 concedes. The chained energy store makes
  post-hoc rewriting of the recorded watts detectable; it does not attest
  capture-time honesty (external anchoring of chain heads remains a later
  deliverable). The gate proves a real power interface exists on the cluster at
  gate time; the gate and watts values come from separate instant queries, so it
  does not bind the watts sample to the gated series — the same capture-time
  bound.
- **The gate label-proof applies to every supported meter.** A real power interface is
  proven only when at least one gate series carries a non-empty identity label
  for that interface — rapl→`path`, dcgm→`gpu`. If every returned series lacks
  it, the gate refuses.
- **Value-tells are refused (normalized).** A gate series carrying `components_power_source =
  "estimator"` or `cpu_architecture = "unknown"` is refused at the door, matched
  after `strip()` + `casefold()` so casing/whitespace variants cannot slip
  through. Kepler is rejected independently of labels because neither its metric
  name nor zone shape distinguishes a direct hardware meter from its supported
  synthetic/attribution modes.
- **Query overrides are permanently marked in the chain.** When a caller
  overrides either the gate query or the watts query away from the meter's pinned
  preset, the reading is recorded with `source = "prometheus-override"` instead
  of `"prometheus"`, and the CLI warns that the pinned-metric attestation does
  not apply. Because `source` is hash-chained, an overridden reading is
  permanently distinguishable from a preset-attested one.
- **Recorded energy is checked for internal consistency.** `EnergyObservation`
  validation enforces `joules ≈ watts × window_s` (relative tolerance 1e-6),
  refusing a record whose energy does not match its measured power over the
  window.
- **Metric names and release artifacts are pinned.** Presets pin
  `node_rapl_package_joules_total` and
  `DCGM_FI_DEV_TOTAL_ENERGY_CONSUMPTION`. The Helm chart defaults to the 0.21.0
  image, the Docker build uses a digest-pinned base and checked-out source, and a
  release workflow publishes multi-architecture GHCR images with provenance.

## [0.20.0] - 2026-07-12

### Added

- **Energy model ("Model the watt").** A new `energy.py` module models the
  *energy* an architecture spends serving a workload, in parallel to the
  throughput/latency model (ADR-0010 parallel-structure precedent — no fields
  added to `LayerParams`). Each layer carries an idle-power fraction α_E and a
  ln-δ coordination overhead β_E; `pat analyze` derives per-replica standing
  power and per-request dynamic energy from a `--replica-power-watts` peak
  (MVP-placeholder ≈15 W). The container-vs-node idle-power asymmetry — a
  container adds almost no standing draw, a node buys the whole ~36 % server
  idle floor — is the translucency insight for energy.
- **Energy columns and EEI.** `pat analyze --show-all` gains **Watts**, **J/req**
  and **EEI** (Energy-Efficiency Index) columns, and the recommendation panel
  reports estimated watts / J-per-req / EEI at the recommended layer with a note
  on whether the figures are MVP defaults or calibrated. EEI > 1 means
  replicating at that layer buys more throughput than it costs in energy
  intensity. `pat what-if` reports estimated power / J-per-req for the evaluated
  point; `pat slo` gains a **J/req** column (the frontier's third axis:
  p99 × $/req × J/req).
- **Energy calibration (`pat calibrate --energy-observation`).** Repeatable
  `rps:latency_ms:replicas:watts` energy points (total system watts) fit
  `(P_idle, e_dyn, β_E)` — a three-parameter `scipy` fit at ≥4 unique,
  full-rank points / ≥2 replica counts; 2–3 points hold β_E at its default and
  fit the two power terms. Duplicate, rank-deficient, ill-conditioned, or
  out-of-bounds sets fail closed.
  The fit is written into the **same** model record as the throughput fit and
  drives `pat analyze`'s energy columns in place of the MVP defaults.

### Changed

- **Fit record and calibration commitment extended additively.** The persisted
  fit record and its SHA-256 calibration commitment now bind the fitted energy
  parameters and their energy observation set **when an energy fit is present**.
  When it is absent the committed content is byte-for-byte identical to the
  v0.19 scheme, so **every calibration commitment written before v0.20 still
  verifies `ok` under v0.20 code**; tampering any energy field of an
  energy-bearing record flips it to `tampered` and `pat analyze` fails closed
  through the existing gate. The `observations` DB schema and the
  `evidence-ref@1` / `training-run@1` wire formats are unchanged.
- **`what-if` and `slo` now honour the calibration-commitment tamper signal**
  (previously only `analyze` did). Both commands consume calibrated κ — and now
  calibrated energy — so they run the same `_resolve_commitment_or_exit` gate
  `analyze` uses (including the cross-scope energy rule below): a model file
  hand-edited after calibration now fails closed in `what-if`/`slo` too, rather
  than silently driving an HPA-trough or SLO-frontier read from tampered
  parameters. Legacy (uncommitted) and absent-model runs are unaffected.

### Fixed

- **Cross-scope energy tamper escape.** `pat analyze --layer <named>` gated only
  the named layer's record, but the energy fit could fall back to the **global**
  record — so a tampered global `energy_idle_w` rendered "calibrated"
  Watts/J-per-req/EEI with no error. `analyze`/`what-if`/`slo` now also verify
  the commitment of whichever record supplies the energy fit and fail closed.
- Reject non-finite (`NaN`/`inf`) numeric fields in `parse_energy_observation`
  and `parse_observation`: the positivity checks let them through (`nan <= 0`
  is `False`), so a smuggled `NaN`/`inf` could reach the fit. Both parsers now
  require every numeric field to be `math.isfinite` with a clear
  `CalibrationError`.
- **Third-party audit closure (ARCH-020-01 through ARCH-020-08).** Bound all
  calibration inputs, normalize optimizer failures to clean domain errors,
  reject duplicate/non-identifiable energy fits, ignore uncommitted legacy
  energy coefficients, validate commitment schema/digest shape, and audit the
  exact locked dependency set in CI. Regenerated the v0.20.0 lock with patched
  Pillow 12.3.0.

## [0.19.1] - 2026-07-07

### Changed

- Publish the ADR-0010 evidence-hardening line as the current patch release:
  hash-chained observations and calibration commitments remain the v0.19
  feature set, with the accepted ADR included in the release source.
- Remediate GitHub Actions dependency drift: `actions/checkout`,
  `actions/setup-python`, and `astral-sh/setup-uv` are bumped, and CodeQL
  `init` / `autobuild` / `analyze` stay pinned to the same action commit so
  future patch updates do not split the workflow into incompatible versions.

### Fixed

- Remediate all 23 open CodeQL code-scanning alerts: explicit replication-layer
  iteration/membership, non-empty Docker/URL exception handling, closed test
  file handles, and unused local/global variables.

## [0.19.0] - 2026-07-05

### Added

- **Hash-chained observations (evidence-hardening).** Each new observation is
  linked into a per-store SHA-256 hash chain (parallel `observation_chain`
  table; the `observations` measurement schema is untouched). A new
  `pat observe verify` verb walks the chain and reports the first break,
  detecting any post-hoc row edit, deletion, insertion, or reorder relative to
  the chain head. Rows recorded before chaining existed carry no link and are
  reported as an UNVERIFIABLE **legacy prefix** — never counted as verified.
  Numeric readings (rps / latency / throughput) are hashed as shortest
  round-trip decimal strings, following the family's float discipline
  ([ADR-0010](docs/adr/0010-observation-chain-and-calibration-commitment.md)).
- **Calibration commitments (evidence-hardening).** `pat calibrate` now writes
  a `calibration_commitment` digest into the model file: a SHA-256 over the
  calibration inputs (the observation set) and outputs (fitted κ/β, R²/RMSE).
  `pat analyze` re-hashes the stored parameters and **fails closed** if they no
  longer match the commitment (tamper detection); an uncommitted legacy model
  is reported as such, never rejected, and the recommendation output now carries
  the commitment digest for provenance.

### Notes

- Honest scope: the observation chain proves the local history was not rewritten
  after the fact relative to the chain head; it does **not** prove the readings
  were honest at capture time. Grounded in the Computational Jurisprudence
  program (Stantchev, arXiv 2026) — "evidence by cryptography, not by mutable
  logs".
- Additive only: existing databases and model files keep working; no migration
  is required.

## [0.18.1] - 2026-07-04

### Changed

- Documentation pass: producer docs, docstrings, CLI help, and agent-skill
  files now describe downstream verification generically ("downstream
  family consumers") instead of naming specific consumers.
- ADR-0009 accepted (status update + index row).

### Added

- `test_evidence_producer.py` now pins the family `slo-reading` golden
  vector (content hash and deterministic signature) from
  presidio-evidence v0.2.1, matching the existing `training-run` pin
  (L-EV-7).

## [0.18.0] - 2026-07-02

**Training arc (MVP) · "Same question, new domain".** The architectural
translucency question — *at which layer does replication yield the highest
throughput gain with the lowest overhead?* — extended from serving
(container / pod / deployment / node) to ML **training** parallelism.

### Added

- **`training.py` — training parallelism domain model.** Strategies `data`
  (DDP), `fsdp` (FSDP/ZeRO-3), `tensor`, `pipeline` as the training analog of
  replication layers. `data`/`fsdp`/`tensor` reuse the α/β efficiency form
  `1 − α − β·ln(δ)`; `pipeline` uses the exact bubble formula
  `(1 − α) · m/(m + δ − 1)` for `m` microbatches. Two deliberate departures
  from the serving model: **per-device memory is a hard feasibility
  constraint** (infeasible (strategy, δ) points are excluded, not scored down;
  `data` holds a full replica, sharded strategies hold `model/δ` under a 0.9
  headroom reserve) and **throughput is compute-bound** (no demand cap).
  Per-strategy α/β are calibratable via a `training` section in
  `.pat-model.json` / `~/.pat/model.json`; fitting from step-time logs is
  deferred past the MVP.
- **`pat train-analyze`** — cross-strategy recommendation (most gain, fewest
  devices, memory-feasible only) with a Rich table; **`pat train-what-if`** —
  evaluate one (strategy, degree) point, `--json` for automation.
- **`training-run@1` Layer-0 evidence + provenance-parents convention.**
  `build_training_run_reading()` / **`pat train-evidence-emit`** emit a
  key-less, unsigned training-run record (run id, strategy, degree, samples/s,
  duration, devices, optional `model_hash`/`dataset_hash`) for the
  signing-bridge sidecar — the same pattern as `slo-reading@1`. The payload
  carries **`parents`**: content hashes of upstream evidence (classification,
  gate decision) attested *inside* the signed content, turning family
  envelopes into a verifiable provenance DAG without touching the frozen
  `evidence-ref@1` envelope. Fail-closed validation of parent hashes against
  the family lowercase-hex discipline; floats rejected on the wire (rounded
  upstream). This provenance artifact can support broader operator technical
  documentation; it is not standalone regulatory compliance evidence.

### Security

Remediation of the 2026-07-02 third-party release-gate audit
(`presidio-third-party-audits/arch-translucency-third-party-security-audit-v0-18-0.md`;
status in `SECURITY-AUDIT-2026-07-02-v0.18.0-remediation.md`):

- **Finite-input validation (audit P1).** New `sanitize_bounded_number`
  rejects `nan`/`inf`/out-of-range on every training CLI number; the library
  independently guards all model math (`TrainingDomainError`) so API callers
  get the same fail-closed behavior. Invalid input → clean exit 2
  (analyze/what-if) or 1 (evidence-emit), never a traceback.
- **`training-run@1` contract enforced in the library (audit P1).**
  `build_training_run_reading` now validates strategy against the domain set,
  rejects control characters / blank / >512-char `run_id`, rejects negative
  or non-integral numerics (no silent truncation — rounding is the caller's
  explicit decision), and wraps conversion failures in
  `EvidenceProducerError`. The security log records a SHA-256 digest of
  `run_id`, never the raw value.
- **`train-what-if` domain guard (audit P2).** `evaluate_strategy` rejects
  `degree` outside `[1, max_degree]` — out-of-domain configurations can no
  longer be reported as feasible.
- **CI `pip-audit` is now blocking on push (audit P2)** — advisory only on
  pull requests, so a release cannot ship with known-vulnerable dependencies.

## [0.17.0] - 2026-06-21

**Evidence arc · "Sign the signal" (L-EV-3).** arch-translucency's runtime-posture
degradation signal becomes authenticatable so downstream family consumers can
verify it fail-closed before acting on it.

### Added

- **`evidence_producer.py` — signed runtime-posture evidence.** Turns a degradation
  reading / `Observation` into a `presidio-hardened/evidence-ref@1` envelope (canonical
  JSON + SHA-256 Layer 0; Ed25519/HMAC detached signature Layer 1). Golden-vector pinned
  to the family wire format; optional `[evidence]` extra (`cryptography`).
  `observation_to_evidence()` maps p99 latency (rounded to an int — the canonical profile
  rejects floats).
- **Key-less Layer-0 emit** — `build_layer0_reading` / `observation_to_layer0` /
  `is_degraded`, plus the **`pat evidence-emit`** CLI command. Emits an *unsigned*
  Layer-0 SLO reading as JSON (from an explicit p99 or the latest stored observation),
  only when the observed p99 breaches the target (`--always` to override). Pipe it to the
  signing-bridge sidecar, which adds the signature — `pat` itself never holds a key.

### Security

- **Key-less posture preserved.** The producer ships as a library primitive and
  `pat evidence-emit` emits unsigned readings only — the `pat` runtime holds **no signing
  key**. Signing runs in a separate bridge sidecar that holds the Ed25519 key (mirrors
  `treasury` in evidence ADR-0001, "no secrets to steal"); x402 holds only the **public**
  key. The bridge re-verifies the reading's `content_hash` before signing. See
  `PRESIDIO-REQ.md` "Evidence Arc (v0.17.0)".
- **Third-party audit remediation.** The optional Ed25519 dependency is now included in
  the CI `pip-audit` release gate, `cryptography` is major-bounded and lock-pinned,
  Ed25519 keys are enforced as raw 32-byte lowercase-hex seeds, and the local
  observation-store trust boundary is documented and regression-tested.
- Pin the audit extra's transitive `msgpack` dependency to `>=1.2.1`, remediating
  GHSA-6v7p-g79w-8964 in `uv.lock`.

## [0.16.0] - 2026-06-20

### Added

- **`charts/pat-exporter` — Helm chart (v0.16.0, "Package & operate").** The
  seventh and final step of the monitoring-integration arc: cluster-native
  packaging of the read-only `pat export` endpoint. `helm install` deploys a
  hardened `pat export` Deployment serving `/metrics`, a Service, and a
  no-privilege ServiceAccount; opt-in flags add a Prometheus-Operator
  `ServiceMonitor`, a `PrometheusRule` (the verbatim `pat rules` recording +
  alerting groups, injected via `.Files.Get` so Prometheus's own `{{ $value }}`
  templating survives Helm rendering), the official Grafana dashboard as a
  sidecar-discovered `ConfigMap`, and a `NetworkPolicy` restricting ingress to
  the metrics port. Operator/sidecar objects default **off** so the chart
  installs on any cluster. **Hardened by default:** `runAsNonRoot`, non-root UID
  10001, `readOnlyRootFilesystem`, all capabilities dropped,
  `seccompProfile: RuntimeDefault`, and `automountServiceAccountToken: false`
  (the exporter holds no Kubernetes API credentials). **Emit-only** — the chart
  applies nothing to the cluster and the exporter has no mutation path,
  preserving arc invariant A1. Adds a root `Dockerfile` (slim, non-root) that
  builds the `pat-exporter` image from the published package. No new runtime
  dependencies; `tests/test_chart.py` keeps the bundled dashboard + rules in
  exact sync with their sources and locks the security posture (with an extra
  full `helm template`/`helm lint` render when a `helm` binary is present).

## [0.15.0] - 2026-06-18

### Added

- **`pat scaler` — translucency-aware autoscaling (v0.15.0, "Close the loop").**
  Emits the declarative glue so an autoscaler scales a Deployment to track pat's
  forecast metric `pat_predicted_recommended_replicas` (from `pat export
  --predict`, scraped into Prometheus). `--format keda` (default) emits a KEDA
  `ScaledObject` with a Prometheus trigger (`threshold: "1"` → replicas == the
  prediction); `--format prometheus-adapter` emits an HPA v2 on an External
  metric (`target.type: Value`, `value: "1"`) plus a commented Prometheus-Adapter
  `externalRules` snippet. `--layer` filters the default query, `--query`
  overrides it, `--min-replicas`/`--max-replicas` bound the range,
  `--namespace`/`--name` set the object. **Emit-only** — prints YAML to stdout;
  `pat` never applies or scales anything (arc invariant A1). Names are RFC 1123
  validated, the URL/query reject control characters and are quoted; hand-rolled
  YAML, no new dependencies. The conceptual payoff of the monitoring arc.
- **`pat export --pushgateway` — Prometheus Pushgateway target (v0.14.0, "Reach
  ephemeral contexts").** Pushes the exporter's metric set once to a Prometheus
  Pushgateway (Prometheus text format) and exits — for cron / CI / Kubernetes
  `Job`/`CronJob` contexts that have no scrape endpoint. `--job` sets the job
  (default `pat`); repeat `--grouping key=value` for grouping labels (validated +
  percent-encoded). Reuses the exporter's existing exposition output verbatim —
  no new dependencies (`urllib` only). Optional bearer token from
  `PAT_PUSHGATEWAY_TOKEN` only (HTTPS required unless `--insecure-http`, control
  characters rejected). `--otlp` and `--pushgateway` are mutually exclusive.
  Prometheus **remote-write** is intentionally deferred (its protobuf + snappy
  wire format would breach the zero-dependency posture — the same tension
  ADR-0006 resolved; Pushgateway already covers the ephemeral-job use case).

### Security

- Outbound Grafana, OTLP, Prometheus, Pushgateway, and scaler Prometheus URLs now reject embedded credentials before request construction, YAML emission, or audit-log host extraction.
- Env telemetry tokens (`PAT_PROMETHEUS_TOKEN`, `PAT_GRAFANA_TOKEN`, `PAT_OTLP_TOKEN`, `PAT_PUSHGATEWAY_TOKEN`) now reject raw control characters before trimming whitespace.

### Fixed

- Grafana datasource provisioning now uses a static Prometheus default URL that Grafana loads correctly; the prior shell-style default expansion could provision an empty datasource URL in Grafana 13.


## [0.13.0] - 2026-06-17

### Added

- **`pat export --otlp` — vendor-neutral OTLP push (v0.13.0, "Speak OTLP").**
  Pushes the exporter's metrics once over OTLP/HTTP+JSON to an OpenTelemetry
  Collector (which fans out to Datadog / New Relic / Honeycomb / Grafana Cloud),
  so pat metrics reach any vendor **without Prometheus**. Single-shot — schedule
  externally for recurring push. Per **ADR-0006** it is hand-rolled OTLP/HTTP+JSON
  (no `opentelemetry` SDK, no `protobuf`, no `grpcio`) targeting a Collector;
  vendor-direct protobuf/gRPC is a non-goal. An optional bearer token is read from
  `PAT_OTLP_TOKEN` only (HTTPS required unless `--insecure-http`); `--service-name`
  sets the OTLP `service.name`; non-finite samples are dropped (no OTLP/JSON
  representation). No new dependencies (`urllib` + `json`). Works with `--predict`
  and `--cost-per-replica-hour`. Third-from-last step of the
  monitoring-integration arc.

- **`pat annotate` — post recommendations to Grafana (v0.12.0, "Visualize &
  Annotate").** The arc's first **outbound write**: runs the analysis and posts
  an annotation to Grafana's `/api/annotations` so the recommendation shows up as
  a marker on dashboards. Still emit-only in spirit — it writes an informational
  annotation, never infrastructure. The token is read from `PAT_GRAFANA_TOKEN`
  only (never a flag, never logged), HTTPS is required unless `--insecure-http`
  (warned), tags are sanitised, and `--dry-run` previews the payload without
  posting. `--dashboard-uid` scopes to one dashboard; `--tag` adds tags. `urllib`
  only — no new dependency.
- **Grafana provisioning bundle (v0.12.0).** `grafana/provisioning/` adds
  datasource + dashboard-provider configs so `grafana/pat-dashboard.json` loads
  automatically on startup (mount instead of importing by hand). See
  `grafana/README.md`.

- **`pat rules` — Prometheus recording + alerting rules (v0.11.0, "Alert").**
  Emits a declarative Prometheus rule file (YAML) built from the exporter's
  metrics, so the model's signals fire through the existing Prometheus /
  Alertmanager pipeline. Recording rules normalise the metrics
  (`pat:predicted_rps`, `pat:observed_rps`, `pat:demand_growth_ratio`,
  `pat:trend_ratio`); alerts are **PatDemandSurgeForecast**,
  **PatDemandTrendRising**, **PatExporterAbsent** (always),
  **PatLayerTranslucencyMismatch** (`--current-layer`), and
  **PatCostPerRequestOverBudget** (`--cost-budget`). `--demand-surge-ratio`,
  `--trend-threshold`, and `--for` tune the thresholds. Emit-only — `pat`
  produces the YAML and never loads or applies it. The layer name, numeric
  thresholds, and `for:` duration are validated, and every YAML scalar is
  double-quoted/escaped, so the rule file is always valid and cannot smuggle
  content. No new dependencies (hand-rolled YAML, like `hpa_patch`). Second step
  of the monitoring-integration arc.

### Security

- Grafana, OTLP, and Prometheus env bearer tokens now reject control characters before constructing Authorization headers, closing header-injection edge cases while preserving env-only token handling.

## [0.10.0] - 2026-06-17

### Added

- **`pat export` — read-only Prometheus exporter (v0.10.0).** Publishes the
  architectural-translucency model's per-layer recommendations for a workload as
  Prometheus gauges on a read-only `GET /metrics` endpoint, for scraping into
  Prometheus/Grafana. Exposes `pat_recommended_replicas`,
  `pat_estimated_throughput_rps`, `pat_response_time_ms`,
  `pat_throughput_gain_ratio`, and `pat_layer_recommended` (per `layer`), plus
  `pat_workload_*` inputs and `pat_build_info`. `--once` prints the exposition
  and exits instead of serving. The server is read-only (only `GET` is
  implemented; other methods return `501`) and binds `127.0.0.1` by default —
  binding a routable interface requires the explicit `--listen-public` opt-in.
  Metric names are fixed and label values escaped. Exposition text is generated
  by hand (Prometheus text format 0.0.4); no new dependencies. First step of the
  monitoring-integration arc ("The Translucency Control Plane").
- **`pat export --predict` — forecast metrics from the observation store
  (v0.10.0 Phase 2).** When `--predict` is set, the exporter also runs an
  `optimize` pass over `~/.pat/observations.db` on every scrape and exposes the
  live forecast: `pat_predicted_rps{model}`,
  `pat_predicted_recommended_replicas{layer}`, `pat_observed_rps`,
  `pat_observed_latency_ms`, `pat_optimize_trend_ratio`,
  `pat_optimize_horizon_minutes`, and `pat_optimize_samples` (reads `0` on an
  empty store). `--model arima` adds 95% CI bounds (`pat_predicted_rps_lower`/
  `_upper` and matching replica bounds); `--window`, `--horizon-minutes`,
  `--predict-layer`, and `--db` tune the pass. SMA is the default (cheap); ARIMA
  refits on each scrape. Turns the exporter into the moving front of the
  observe → predict → visualize loop.
- **`pat export --cost-per-replica-hour` — cost metrics (v0.10.0).** Adds
  per-layer `pat_cost_per_request` and `pat_hourly_cost_usd` gauges from a
  uniform replica cost. (Live cloud pricing stays in `pat cost`; the exporter
  keeps one uniform rate to remain scrape-cheap and network-free.)
- **Official Grafana dashboard (`grafana/pat-dashboard.json`, v0.10.0).** A
  ready-to-import dashboard visualising observed-vs-predicted demand (with the
  ARIMA CI band), recommended replicas per layer, response time, throughput
  gain, and cost-per-request. A test keeps every metric the dashboard queries in
  sync with what the exporter actually emits. Completes the v0.10.0
  monitoring-integration scope (Expose → predict → visualize).

### Fixed

- Command help and version-only exits skip the on-run dependency audit, avoiding
  network work and false CVE warnings while rendering help. Normal command
  execution still runs `pip-audit` unless `--skip-audit` is supplied.

## [0.9.0] - 2026-06-17

### Added

- **`pat observe daemon` — continuous collection (v0.9.0).** `pat observe daemon
  install` writes a platform-native scheduler unit that fires `pat observe` on an
  interval: a launchd LaunchAgent
  (`~/Library/LaunchAgents/eu.presidio-group.pat.observe.plist`) on macOS, or a
  systemd `--user` `.service` + `.timer` (`~/.config/systemd/user/`) on Linux;
  other platforms error. `install` accepts `--prometheus`, `--layer` and
  `--interval` (default 60 s). `daemon uninstall` removes the unit(s) (and
  best-effort `launchctl bootout` on macOS); `daemon status` reports
  loaded/running, installed-but-inactive, or not-installed. This is an opt-in
  convenience on top of cron/launchd — observe stays single-shot (decision D2 is
  extended, not reversed): the scheduler invokes it, it does not become a
  long-running process. No new dependencies (`subprocess` / `pathlib` /
  `shutil`).
- **Per-layer `pat calibrate` (v0.9.0 Phase 1).** `pat calibrate --layer <name>`
  tags an observation set with a service layer and fits per-layer model
  parameters, upserting them into `~/.pat/model.json` under `layers.<name>`
  while preserving the global (pooled) fit and every other layer. `--show-global`
  prints the pooled fit alongside a per-layer fit. `pat analyze`, `what-if`,
  `slo`, and `optimize` accept `--layer` to select the calibrated per-layer
  capacity, falling back to the global fit then the built-in default. The model
  file stays backward-compatible: a pre-v0.9.0 file with no `layers` key resolves
  exactly as before. Delivers the per-layer fitting half of design decision D4. (#37)
- **Docker benchmark mode for `pat calibrate` (v0.9.0).** `pat calibrate
  --benchmark` sweeps a set of replica counts (`--replicas`, default `1 2 4`) on
  the local Docker daemon, load-testing each count with the same Monte Carlo
  workload as `pat demo`, then fits the model to the measured throughput/latency
  instead of user-supplied `--observation` points. `--requests`, `--concurrency`,
  and `--iterations` tune the load; `--layer` writes per-layer parameters as in
  analytical mode. At least two distinct replica counts are required, and
  `--benchmark` is mutually exclusive with `--observation`. Workload containers
  are published to `127.0.0.1` only. Completes the remaining (benchmark) half of
  design decision D4 — no new dependencies (reuses the `demo` Docker harness).
- **Configurable ARIMA order bounds for `pat optimize` (v0.9.0 Phase 3).** The
  AIC order grid is no longer hard-coded: `--max-p`, `--max-d` and `--max-q`
  set the upper bounds of the `p`/`d`/`q` sweep (defaults `3`/`2`/`3`, exactly
  reproducing the previous 4×3×4 = 48-model search). `--auto-diff` replaces the
  `d` sweep with a single differencing order chosen by a dependency-free
  variance heuristic — raw vs. first- vs. second-difference variance — which
  shrinks the search and side-steps guessing `d`; the heuristic's choice is
  capped at `--max-d`. All flags are optional and only affect `--model arima`.

### Security

- **Prometheus bearer auth hardened.** `pat observe --prometheus` no longer reads
  kubeconfig bearer tokens automatically. Bearer auth is now env-only via
  `PAT_PROMETHEUS_TOKEN`, token use requires an HTTPS Prometheus URL, and
  Prometheus URLs/query strings reject control characters.
- **Daemon unit generation hardened.** `pat observe daemon install` validates
  scheduler inputs, rejects control characters, quotes systemd `ExecStart=`
  arguments, escapes systemd `%` specifiers, and writes generated unit files
  owner-only where supported.
- **Audit log context redaction tightened.** Security log context now redacts
  scalar values whose keys look credential-bearing (`token`, `secret`,
  `password`, `key`, `credential`, or `auth`) instead of passing them through.
- **Demo isolation tightened.** `pat demo` publishes Docker ports to
  `127.0.0.1` only. The embedded workload image now runs as an unprivileged user
  and includes a healthcheck.
- **Local store permissions tightened.** Default observation and calibrated
  model stores create `~/.pat` owner-only and chmod store files to `0o600` where
  supported.
- **Security policy refreshed.** `SECURITY.md` now records current supported
  versions, security features, known limitations, and the 2026-06-16 and
  2026-06-17 audit reports.

### Fixed

- **AWS cloud demo pricing result handling.** `pat demo --cloud aws` now handles
  both flat and tiered pricing results and uses the on-demand tier for demo cost
  parameters.
- **Linux observe-daemon timer cadence.** The systemd `--user` timer now uses
  elapsed scheduling (`OnBootSec` / `OnUnitActiveSec`) rather than an invalid
  seconds-field `OnCalendar` expression for default and custom second intervals.

## [0.8.0] - 2026-06-10

The **autoresearch** release: an observe→optimize loop that records live
workload measurements and turns them into proactive scaling recommendations,
plus an apply-able HPA manifest. Built foundation-first per the v0.8.0 design
decisions (D1–D5 in `PRESIDIO-REQ.md`).

### Added

- **`pat observe` — source-agnostic observation store (Phase 1).** Records a
  single workload measurement (`--layer`, `--rps`, `--avg-latency-ms`,
  `--p99-latency-ms`, `--throughput`, `--replicas`) into a local SQLite store at
  `~/.pat/observations.db`, or lists recent rows with `--list`. Single-shot by
  design — schedule recurring collection externally (cron / launchd /
  Kubernetes CronJob). `--db` overrides the store path. (#26)
- **`pat optimize --model sma` — proactive scaling recommendation (Phase 2).**
  Reads the observation store, smooths the most-recent samples with a simple
  moving average (`--window`, default 10), projects demand `--horizon-minutes`
  ahead, and recommends the replica count to serve it. (#27)
- **Prometheus observation source (Phase 3).** `pat observe --prometheus <url>
  --layer <layer>` scrapes one sample (rps, p99, replica count) from the
  Prometheus HTTP API and records it with `source='prometheus'`. Single-shot;
  bearer token read from `PAT_PROMETHEUS_TOKEN` only — never a CLI argument,
  never logged. (#28)
- **`pat optimize --model arima` — ARIMA time-series forecast (Phase 4).** Fits
  a `statsmodels` ARIMA model with a 95% confidence interval and emits a replica
  range alongside the point recommendation. Automatically falls back to SMA when
  fewer than 30 samples are available, with a stderr notice. Adds `statsmodels`
  as a runtime dependency. (#29)
- **`pat optimize --emit-hpa-patch` — HPA manifest emitter (Phase 5).** Emits an
  apply-able `HorizontalPodAutoscaler` manifest to stdout for a `--target`
  Deployment (optional `--namespace`). `minReplicas` is the point
  recommendation; `maxReplicas` is the ARIMA upper-CI bound when available. The
  manifest is sanitised — target/namespace are validated as RFC 1123 names, no
  user input is echoed raw. (#30)

### Changed

- **Dropped Python 3.9; minimum supported version is now 3.10.** The CI matrix,
  trove classifiers, and `ruff target-version` are 3.10–3.12. This was required
  to pull patched releases of several transitive dependencies (see Security).
  (#32)
- Trove classifier promoted from `Development Status :: 3 - Alpha` to
  `Development Status :: 4 - Beta`, reflecting v0.7.0 maturity. (#24)

### Security

- **Resolved all 19 open Dependabot vulnerability alerts** on the default
  branch by dropping Python 3.9 and bumping the affected transitive
  dependencies to their patched versions in `uv.lock`. (#32)

### Tests

- Backfilled offline/error/fallback coverage for the security and cloud-pricing
  modules — `security.py`, `cloud.py`, `cloud_gcp.py`, and `cloud_azure.py` are
  now all ≥99% covered. All paths are mocked; no live API calls. (#23)

## [0.7.0] - 2026-06-10

### Added

- **`pat calibrate` (analytical mode).** Fits the per-replica capacity model —
  concurrency (κ) and coordination overhead (β) — to one or more measured
  `rps:latency_ms:replicas` observations via `scipy.optimize.curve_fit`, writes
  the fitted parameters to `~/.pat/model.json`, and prints a per-observation
  prediction/residual table plus overall R² and RMSE. No Docker required. Adds
  `scipy` as a runtime dependency.
- **Envelope warning.** `pat analyze`, `cost`, `what-if`, and `slo` warn on
  stderr when no calibrated model (`.pat-model.json` or `~/.pat/model.json`)
  exists, naming the reference workload envelope (~50–2000 req/s, ~10–250 ms)
  and suggesting `pat calibrate`. The warning is suppressed once a model is
  calibrated.

### Fixed

- **Replica over-provisioning for async workloads.** The capacity model assumed
  serial, single-in-flight replicas (~12 rps/replica), recommending ~64
  container replicas for the 500 rps / 80 ms async reference workload.
  Per-replica capacity now models async concurrency
  (`concurrency × 1000/latency`, default 8 ≈ 100 rps/replica), and the
  recommendation selects the fewest replicas that saturate demand. The reference
  workload now lands at 6 container replicas.
- **Cost-per-request display precision.** Sub-microdollar `Cost/request` values
  no longer truncate to `$0.000000`. The formatter switches to scientific
  notation below `$1e-4` and keeps up to 8 significant figures above it, applied
  across `pat cost`, `pat analyze --show-all`, and `pat demo`.

[Unreleased]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.27.0...HEAD
[0.27.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.26.0...v0.27.0
[0.26.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.25.1...v0.26.0
[0.25.1]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.25.0...v0.25.1
[0.25.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.24.2...v0.25.0
[0.24.2]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.24.1...v0.24.2
[0.24.1]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.24.0...v0.24.1
[0.24.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.23.0...v0.24.0
[0.23.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.22.0...v0.23.0
[0.22.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.21.0...v0.22.0
[0.21.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.20.0...v0.21.0
[0.20.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.19.1...v0.20.0
[0.19.1]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.19.0...v0.19.1
[0.19.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.18.1...v0.19.0
[0.18.1]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.18.0...v0.18.1
[0.18.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.17.0...v0.18.0
[0.17.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.13.0...v0.15.0
[0.13.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.10.0...v0.13.0
[0.10.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/releases/tag/v0.9.0
[0.8.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/releases/tag/v0.8.0
[0.7.0]: https://github.com/presidio-v/presidio-hardened-arch-translucency/releases/tag/v0.7.0
