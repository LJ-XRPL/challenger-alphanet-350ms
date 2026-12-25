# Challenger Alphanet 350ms

![Challenger](docs/assets/challenger-hero.jpg)

A **350 ms block-time** XRP Ledger Alphanet (`NetworkID: 21339`) built on [Challenger](https://github.com/LJ-XRPL/challenger) — pure Rust XRPL consensus, TxEngine, and Bonneville flat-state storage with audited sub-second RCPA timing, zero wall-clock drift, and 4/5 BFT fault tolerance.

**Experimental 350ms Alphanet** · Mainnet parity untouched by default · Audited with Codex `gpt-6.3-astra` (0 CRITICAL / 0 HIGH / 0 MEDIUM) · [Security](SECURITY.md)

[Get started](#how-to-get-started) · [Why 350ms needed protocol fixes](#what-changed-for-350ms-consensus) · [Configuration](#configuration) · [Measured performance](#measured-performance) · [Architecture](#architecture) · [Verify](#verify-it-yourself) · [Docs](#documentation) · [Licence](#licence)

---

## How to Get Started

Builds use stable Rust **1.89+**, a C toolchain, Make, and Perl for vendored OpenSSL.

```bash
git clone https://github.com/LJ-XRPL/challenger-alphanet-350ms
cd challenger-alphanet-350ms
cargo build --release --locked -p xrpl-validator
```

### Spin up a 5-validator 350ms local Alphanet

Initialize a 5-validator TLS 1.3 UNL mesh (`quorum = 4/5`, 1-node fault tolerance) with deterministic Genesis ledger 1 and all 96 Mainnet amendments:

```bash
target/release/challenger init \
  --dir ./alphanet-350ms \
  --cluster 5 \
  --rpc-port 21501 \
  --peer-port 21701 \
  --rpc-ip 127.0.0.1 \
  --peer-ip 127.0.0.1 \
  --peer-tls tls
```

Append the Alphanet `[network_id]`, `[peer_private]`, and `[consensus]` timing block to each validator's `xrpld.cfg`:

```bash
for i in 0 1 2 3 4; do
  cat <<'EOF' >> "./alphanet-350ms/node$i/xrpld.cfg"

[network_id]
21339

[peer_private]
1

[consensus]
ledger_idle_interval_ms = 166
enforce_resolution_idle_floor = false
use_monotonic_idle_timer = true
allow_subsecond_validation_signing_time = true
ledger_min_close_ms = 166
ledger_min_consensus_ms = 175
ledger_max_consensus_ms = 1500
ledger_granularity_ms = 20
ledger_abandon_consensus_ms = 10000
av_min_consensus_time_ms = 350
av_min_rounds = 1
EOF
  chmod 600 "./alphanet-350ms/node$i/xrpld.cfg"
done
```

Launch all five validators from fresh Genesis (pass `--load` on subsequent restarts to resume from Bonneville FlatState):

```bash
for i in 0 1 2 3 4; do
  target/release/challenger --conf "./alphanet-350ms/node$i/xrpld.cfg" --start --fg &
done
```

Query live status or attach the Pitwall TUI:

```bash
curl -s http://127.0.0.1:21501/ -d '{"method":"server_info","params":[{}]}' \
  | jq '.result.info | {server_state, peers, complete_ledgers, seq: .validated_ledger.seq, hash: .validated_ledger.hash}'

target/release/challenger tui --rpc http://127.0.0.1:21501
```

> **Keep RPC on loopback.** The HTTP listener has no authentication. Generated configs bind RPC to `127.0.0.1` and gate admin methods (`submit`, `sign`, `feature`, `consensus_info`) behind the `admin` allowlist. Read the [operating guide](docs/OPERATING.md#security) before exposing any port.

---

## What Changed for 350ms Consensus

Stock XRPL (`rippled`) assumes 3–4 second ledger closes and whole-second timestamps. Simply lowering timers to 350 ms breaks liveness and clock invariants in four distinct ways. Every fix below is **opt-in** and defaults to `false`, leaving default consensus behavior unchanged when `[consensus]` is omitted.

| Problem at 350 ms (~2.86 ledgers/s) | What would fail in stock RCPA | Fix in this fork |
|---|---|---|
| **Validation `sign_time` wall-clock drift** | `sign_time = max(now_s, last_sign + 1)` advances +1 s every 350 ms (+1.86 s/s drift). After ~161 s (~450 ledgers), `sign_time > now + 300s` (`validation_valid_wall_s`) and every validation is rejected as `Stale`, **halting the network**. | `allow_subsecond_validation_signing_time = true` signs with `now_s.max(last_validation_time_s)` and relaxes tracker check to `signing_time >= old_sign` while `SeqEnforcer` & `by_seq` continue strictly enforcing monotonic `ledger_seq` and anti-double-signing. |
| **Ledger `close_time` wall-clock drift** | `eff_close_time` clamps to `parent_close_time + 1`, pushing ledger time +39 minutes ahead per 21 minutes of wall time and breaking time-dependent transactions (`Escrow`, `PayChan`, offer expirations). | `eff_close_time_subsecond()` clamps to `>= parent_close_time` (monotonic non-decreasing) in sub-second mode, keeping `close_time` bounded by the active close-time resolution (10 s nominal, up to 120 s on disagreement) with no cumulative +1 s/ledger drift. |
| **Whole-second idle quantization & stalls** | `phase_open` computes `since_close_ms = (now_s - last_close_time) * 1000`, which quantizes idle closes to 1,000 ms boundaries or stalls if `last_close_time > now_s`. | `use_monotonic_idle_timer = true` measures idle open duration using the monotonic millisecond `open_time_ms` timer. |
| **Event-loop tick quantization & fairness** | Fixed 50 ms consensus tick adds up to +100 ms jitter across Open → Establish → Close; resetting overlay burst counters on faster ticks would weaken fairness under load. | Adaptive tick `(effective_establish_step_ms() / 2).clamp(5, 50)` (10 ms at 20 ms granularity) with overlay burst fairness decoupled from timer ticks. |

### 350 ms Round Lifecycle

```mermaid
flowchart LR
  O["Open Phase<br/>166 ms monotonic<br/>(idle or tx-driven)"] --> E["Establish Phase<br/>175 ms min consensus<br/>(10 ms event-loop tick,<br/>20 ms avalanche step)"]
  E --> C["Close &amp; Persist<br/>~5–9 ms Bonneville<br/>FlatState + TxLog"]
  C --> V["Validate &amp; Quorum<br/>4/5 UNL signatures<br/>(non-drifting sign_time)"]
  V --> O
```

---

## Configuration

The `[consensus]` section in `xrpld.cfg` exposes full consensus tuning with strict startup validation (`ConsensusParms::validate()`), enforced on both INI parsing and programmatic `ValidatorNode::start()`:

| Key | 350 ms Alphanet | Default (`rippled_modern`) | Constraints |
|---|---:|---:|---|
| `ledger_idle_interval_ms` | `166` | `15000` | `20..=600000` |
| `ledger_min_close_ms` | `166` | `2000` | `10..=600000` |
| `ledger_min_consensus_ms` | `175` | `1950` | `10..=600000` |
| `ledger_max_consensus_ms` | `1500` | `15000` | `100..=600000`, `>= ledger_min_consensus_ms` |
| `ledger_abandon_consensus_ms` | `10000` | `120000` | `1000..=600000`, `>= ledger_max_consensus_ms` |
| `ledger_granularity_ms` | `20` | `1000` | `5..=10000` |
| `av_min_consensus_time_ms` | `350` | `5000` | `50..=60000` |
| `av_min_rounds` | `1` | `2` | `1..=10` |
| `enforce_resolution_idle_floor` | `false` | `true` | Must be `false` for sub-second blocks |
| `use_monotonic_idle_timer` | `true` | `false` | Must be `true` for sub-second blocks |
| `allow_subsecond_validation_signing_time` | `true` | `false` | Must be `true` for sub-second blocks |

Unknown keys, duplicate keys, inverted bounds (`abandon < max < min`), and inconsistent sub-second flag combinations are rejected at startup before the node opens any sockets.

---

## Measured Performance

Recorded during local validation runs on a 5-validator TLS 1.3 cluster (`NetworkID: 21339`, Bonneville FlatState, all 96 Mainnet amendments enabled, 4/5 BFT quorum, using the 350 ms `[consensus]` config above; note that the in-repo `five_validator_subsecond_consensus_benchmark` test uses a separate faster CI fixture):

| Metric | Measured Result |
|---|---|
| **Steady-state block interval** (199 consecutive ledgers) | **p50 349.2 ms** · mean 349.1 ms · p90 355.5 ms · p99 363.8 ms · min 330.0 ms · max 364.9 ms |
| **End-to-end transaction finality** (submit on `node0` → validated on remote peer `node4`) | **260.8 ms** (`tesSUCCESS`, bit-identical state & ledger hash across all 5/5 validators) |
| **1-node fault tolerance** (`node4` stopped for 4.0 s, 4/5 quorum active) | **11 ledgers validated (363.6 ms/ledger)** · zero stall · clean catch-up on restart |
| **Wall-clock drift check** (audited binary, `seq=41`) | **+2 s** (within 10 s close-time resolution, zero secular drift; verified over 600 rounds in engine regression tests) |

### Security & Defensive Audit

Audited against upstream `c803597` using Codex `gpt-6.3-astra` with Trail of Bits `differential-review`, `rust-review`, `sharp-edges`, and `post-patch-validation` criteria:

- **Initial audit**: 0 CRITICAL · 2 HIGH (inverted clamp-bound panic, sub-second `close_time` drift) · 3 MEDIUM · 3 LOW — all remediated.
- **Post-patch verification**: **0 CRITICAL · 0 HIGH · 0 MEDIUM** remaining.

---

## Architecture

```mermaid
flowchart TB
  subgraph Apps["Binaries, Clients &amp; Verification"]
    VAL["xrpl-validator<br/>(challenger node, [consensus] config, RPC, TUI)"]
    LC["xrpl-light-client / wasm / ffi<br/>(trustless Merkle verifier)"]
    LR["xrpl-light-relay &amp; challenger-mesh"]
    PW["xrpl-pitwall &amp; xrpl-formal<br/>(diff oracle, Kani, Lean 4, TLA+)"]
  end

  subgraph Core["Independent Core Subsystems"]
    OV["xrpl-overlay<br/>(TLS 1.3, XRPL/2.3)"]
    CON["xrpl-consensus<br/>(350ms RCPA, SeqEnforcer, eff_close_time_subsecond)"]
    TX["xrpl-tx-engine<br/>(78 tx types, invariants)"]
    ST["xrpl-bonneville &amp; xrpl-nodestore<br/>(flat state + tx log)"]
  end

  subgraph Prim["Shared Primitives"]
    CODEC["xrpl-codec"]
    SHA["xrpl-shamap"]
    CRY["xrpl-crypto"]
  end

  VAL --> OV & CON & TX & ST
  OV & CON & TX --> CODEC & SHA
  ST --> SHA & CRY
  CODEC & SHA --> CRY
```

### Modified Files (Relative to Upstream Challenger `c803597`)

| File | Change |
|---|---|
| [`crates/xrpl-consensus/src/parms.rs`](crates/xrpl-consensus/src/parms.rs) | Sub-second flags, `effective_establish_step_ms()`, and `ConsensusParms::validate()` |
| [`crates/xrpl-consensus/src/timing.rs`](crates/xrpl-consensus/src/timing.rs) | `eff_close_time_subsecond()` preventing ledger `close_time` drift |
| [`crates/xrpl-consensus/src/engine.rs`](crates/xrpl-consensus/src/engine.rs) | Monotonic idle timer, non-drifting `sign_time`, defensive clamp cap, and 600-round engine regression test |
| [`crates/xrpl-consensus/src/validation.rs`](crates/xrpl-consensus/src/validation.rs) | Same-second advancing-sequence validation admission + 600-ledger tracker test |
| [`crates/xrpl-consensus/src/adaptor.rs`](crates/xrpl-consensus/src/adaptor.rs) | Updated `CloseLedgerRequest` close-time semantics documentation |
| [`crates/xrpl-validator/src/config.rs`](crates/xrpl-validator/src/config.rs) | Strict `[consensus]` INI parser, duplicate-key rejection, `effective_consensus_parms()`, unit tests |
| [`crates/xrpl-validator/src/node.rs`](crates/xrpl-validator/src/node.rs) | Startup `parms.validate()`, adaptive tick period, decoupled overlay burst fairness |
| [`crates/xrpl-validator/tests/validator_cluster.rs`](crates/xrpl-validator/tests/validator_cluster.rs) | Updated 5-validator sub-second cluster benchmark fixtures |

---

## Verify It Yourself

```bash
# Formatting check on modified crates
cargo fmt -p xrpl-consensus -p xrpl-validator -- --check

# Consensus unit + integration tests (57 unit + 7 integration, including 600-round zero-drift test)
cargo test -p xrpl-consensus --locked

# Validator library tests (289 tests, including [consensus] INI & bounds validation)
cargo test -p xrpl-validator --lib --locked

# 5-validator TLS 1.3 sub-second cluster benchmark
cargo test -p xrpl-validator --test validator_cluster five_validator_subsecond_consensus_benchmark --locked

# Release build
cargo build --release --locked -p xrpl-validator
```

---

## Documentation & Upstream

This repository is a dedicated 350 ms Alphanet fork of **[LJ-XRPL/challenger](https://github.com/LJ-XRPL/challenger)**.

| Guide | What it covers |
|---|---|
| [Operating guide](docs/OPERATING.md) | Builds, startup, dashboard, restarts, troubleshooting, and security |
| [Configuration](docs/CONFIGURATION.md) · [Example config](challenger-example.cfg) | Config sections, CLI flags, and environment variables |
| [HTTP and JSON-RPC](docs/API.md) | Methods, telemetry schema, and Prometheus metrics |
| [Architecture](docs/ARCHITECTURE.md) | Crate boundaries, transaction flow, and state machines |
| [Alphanet observer archive](docs/ALPHANET.md) | Original Alphanet (`NetworkID: 21339`) observer guide |
| [Formal verification](crates/xrpl-formal/README.md) · [Proof ledger](crates/xrpl-formal/PROOFS.md) | Kani, Lean 4, TLA+, and Miri proofs |
| [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) | Security policy and contribution guidelines |

## Licence

[MIT](LICENSE). Challenger is an independent project. It is not affiliated with or endorsed by Ripple or the XRP Ledger Foundation.
