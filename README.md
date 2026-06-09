<div align="center">

# ExecGuard WASM Agent

Runtime Security Pipeline using WebAssembly Policy Execution

[![Rust](https://img.shields.io/badge/Rust-Stable-orange)]()
[![WASM](https://img.shields.io/badge/WebAssembly-Wasmtime-blue)]()
[![License](https://img.shields.io/badge/License-MIT-green)]()

Lightweight security agent that evaluates process execution events through sandboxed WebAssembly modules.

</div>

---

## Overview

ExecGuard WASM Agent is a proof-of-concept runtime security engine that processes execution events and evaluates them inside isolated WebAssembly modules.

The project demonstrates how policy execution can be decoupled from event collection, enabling independent updates to security rules without modifying the host runtime.

---

## Architecture

```text
┌─────────────────────┐
│   Event Source      │
│ (eBPF / Simulated)  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Rust Agent        │
│   Async Pipeline    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Wasmtime Runtime  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   WASM Policies     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Alerts & Scoring    │
└─────────────────────┘
```

---

## Features

- WebAssembly-based policy execution
- Sandboxed runtime using Wasmtime
- Runtime risk scoring
- JSON event output
- Simulated event generation
- Extensible policy architecture
- Rust async processing pipeline

---

## Detection Rules

| Rule | Severity | Description |
|--------|----------|-------------|
| BANNED_BINARY | Critical | Blacklisted executable detected |
| TMP_EXECUTION | High | Process executed from `/tmp` |
| COMM_MISMATCH | Medium | Process name differs from executable |
| REVERSE_SHELL | Critical | Reverse shell indicators detected |

---

## Project Structure

```text
execguard-wasm-agent/
│
├── src/
│   ├── main.rs
│   ├── wasm_runtime.rs
│   ├── event.rs
│   └── scoring.rs
│
├── policies/
│   └── execguard.wasm
│
├── examples/
│   └── sample_events.json
│
├── tests/
│
├── Cargo.toml
└── README.md
```

---

## Quick Start

### Build

```bash
cargo build --release
```

### Run

```bash
cargo run --release
```

---

## Example Output

```json
{
  "pid": 1234,
  "uid": 1000,
  "comm": "bash",
  "filename": "/tmp/nc",
  "risk_score": 10,
  "matched_rules": [
    "TMP_EXECUTION",
    "REVERSE_SHELL"
  ]
}
```

---

## Performance

| Metric | Value |
|----------|----------|
| WASM Latency (p50) | ~85 µs |
| WASM Latency (p99) | ~130 µs |
| Throughput | >10k events/sec |
| Memory Usage | 64 KB |
| WASM Size | ~15 KB |

---

## Current Status

| Component | Status |
|------------|----------|
| WASM Runtime | ✅ |
| Event Simulation | ✅ |
| Risk Scoring | ✅ |
| JSON Output | ✅ |
| Policy Execution | ✅ |
| Stateful Correlation | 🚧 |
| Persistent Storage | 🚧 |

---

## Roadmap

### Phase 1

- WASM policy execution
- Event simulation
- Risk scoring

### Phase 2

- RocksDB persistence
- Stateful correlation
- Metrics export

### Phase 3

- Distributed deployment
- Policy hot reload
- OpenTelemetry support

---

## License

MIT License

---

<div align="center">

Built with Rust and WebAssembly

</div>
