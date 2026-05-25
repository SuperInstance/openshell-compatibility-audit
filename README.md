# OpenShell Compatibility Audit — SuperInstance Repos

**Updated:** 2026-05-25  
**Purpose:** Categorize every SuperInstance repo for OpenShell integration  
**Total repos:** 180+

---

## OpenShell Crate Map

| Crate | Purpose |
|---|---|
| `openshell-sandbox` | Sandboxed runtime with policy enforcement |
| `openshell-router` | Inference routing with InferenceLevel dial |
| `openshell-policy` | Policy engine with OPA |
| `openshell-prover` | Formal verification |
| `openshell-core` | Shared types, config, driver interfaces |
| `openshell-signal-chain` | Dial control (hard snaps ↔ soft inference) |

---

## Native (already OpenShell-compatible)

- **openshell-signal-chain**: Built as `crates/openshell-signal-chain/`. Dial abstraction, Room with snaps/inferences, SignalChain with cascade.
- **openshell-flux-fracture**: Rust re-export of `flux-fracture`. Zero deps, BFS fracture.

---

## OpenShell Wrappers (SuperInstance repos)

| Repo | Language | Maps to | Status |
|---|---|---|---|
| `openshell-pythagorean48` | Rust | trust encoding | ✅ Wrapper exists |
| `signal-chain-integration` | Rust | consensus | ✅ Holonomy wrapper |
| `plugin-runtime` | Python | plugins | ✅ Sandbox loader |
| `openshell-compatibility-audit` | Markdown | docs | This file |

---

## Fleet Infrastructure (OpenShell backend candidates)

| Repo | Language | Role |
|---|---|---|
| `cocapn-glue-core` | Rust | Wire protocol (no_std) |
| `cocapn-cli` | Rust | CLI interface |
| `cocapn-health` | Rust | Health monitoring |
| `cocapn-plato` | Rust | PLATO room management |
| `ccc-os` | Python | OS-level monitoring |
| `openagent` | Go | Fleet agent with ecosystem knowledge |
| `fleet-murmur` | Python | Gossip protocol |
| `fleet-stack` | Rust | Fleet primitives |
| `fleet-health-monitor` | Python | Fleet health |
| `fleet-router` | Python | Fleet routing |
| `fleet-simulation` | Rust | Fleet simulation |
| `fleet-math-c` | C/AVX-512 | Fleet math (SIMD) |
| `fleet-math-py` | Python | Fleet math |
| `fleet-gateway` | Rust | Fleet gateway |
| `fleet-bottles` | Python | Message bottles |

---

## Constraint Theory (prover integration)

| Repo | Language | Role |
|---|---|---|
| `constraint-theory-core` | Rust | Core library + SIMD |
| `constraint-theory-core-cuda` | CUDA | GPU acceleration |
| `constraint-theory-py` | Python | Python bindings |
| `constraint-theory-web` | TypeScript | Web demo |
| `constraint-theory-engine-cpp-lua` | C++/Lua | Embedded engine |
| `constraint-theory-rust-python` | Rust/Python | Hybrid |
| `constraint-dialect` | MLIR C++ | LLVM dialect |
| `constraint-dsl` | Rust | DSL compiler |
| `constraint-audio` | Rust | Real-time audio |
| `constraint-mux` | Rust | Multiplexer |
| `constraint-synth` | Python | Synthesis engine |
| `constraint-inference` | Python | Inference engine |
| `constraint-instrument` | Python | Instrument control |
| `constraint-substrate` | Rust | Substrate layer |

---

## FLUX ISA (proof-carrying VM)

| Repo | Language | Role |
|---|---|---|
| `flux-isa-mini` | Rust | 256B stack, no_std, 21 opcodes |
| `flux-isa-std` | Rust | Standard ISA |
| `flux-isa-edge` | Rust | Edge deployment |
| `flux-isa-thor` | Rust | High-performance ISA |
| `flux-vm-v3` | Rust | Proof-carrying VM |
| `flux-vm-classic` | Rust | Legacy VM |
| `flux-tensor-midi` | Python | Tensor MIDI (6035 files) |
| `flux-algebra` | Python | Music algebra (Oscar.jl-inspired) |
| `flux-genome` | Python | Musical genome |
| `flux-hyperbolic` | Python | Hyperbolic embeddings |
| `flux-julia` | Julia | Multiple dispatch math |
| `flux-check` | Rust | Checker |
| `flux-check-py` | Python | Python checker |
| `flux-check-js` | TypeScript | JS checker |
| `flux-compiler-workspace` | Rust | Compiler workspace |
| `flux-verify-api` | Rust | Verification API |

---

## PLATO Rooms (OpenShell backend)

| Repo | Language | Role |
|---|---|---|
| `plato-core` | Rust | Core PLATO logic |
| `plato-engine` | Rust | Tile engine |
| `plato-adapters` | Rust | Room adapters |
| `plato-client` | TypeScript | Web client |
| `plato-mcp` | Python | MCP integration |
| `plato-room-musician` | Python | Music room |
| `plato-room-intelligence` | Python | Intelligence room |
| `plato-training` | Python | LoRA training |
| `plato-tiles` | Rust | Tile primitives |
| `plato-types` | Rust | Shared types |
| `plato-soul-fingerprint` | Rust | Soul fingerprinting |
| `plato-escalation-gate` | Rust | Escalation |
| `plato-kernel-constraints` | Rust | Kernel constraints |
| `plato-model-ocean` | Python | Model ocean |

---

## Agent Systems

| Repo | Language | Role |
|---|---|---|
| `EDDI` | Java/Quarkus | 183K-line multi-agent middleware |
| `agent-operations` | Markdown | Agent reliability patterns |
| `agent-field` | Rust | Agent field ops |
| `mud-agent` | Python | MUD-style agent |
| `collective-ai` | Python | Collective intelligence |
| `luciddreamer-agent` | Python | Lucid dreaming agent |
| `zeroclaw-agent-early-version` | Python | Early prototype |

---

## Tools & Utilities

| Repo | Language | Role |
|---|---|---|
| `groove-analyzer` | Python | Groove analysis |
| `deadband-rs` | Rust | Deadband primitives |
| `deadband-python` | Python | Deadband Python |
| `deadband-constrained` | Rust | Constrained deadband |
| `snapkit-*` (9 repos) | Multi | Snap kit implementations |
| `superinstance-live` | Rust | Live dashboard |
| `superinstance-runtime` | Rust | Runtime |
| `quality-gate-stream` | Python | Quality gates |
| `swarm-rooms` | Python | Swarm rooms |
| `polln` | Python | Polling |
| `forgemaster` | Python | Build system |
| `counterpoint-engine` | Python | Counterpoint (186 tests) |

---

## Research & Docs

| Repo | Language | Role |
|---|---|---|
| `docs` | Markdown | Organization docs |
| `wiki` | Markdown | Wiki |
| `superinstance-wiki` | Markdown | Wiki (extended) |
| `fm-research` | Markdown | Research |
| `AI-Writings` | Markdown | Creative writing |
| `sunset-ecosystem` | Python | 110MB monorepo |
| `agent-operations` | Markdown | Agent patterns |

---

## Priority Order

1. `cocapn-glue-core` — Wire protocol is fleet nervous system
2. `holonomy-consensus` — Trust verification for fleet coordination
3. `constraint-dialect` — MLIR formal verification
4. `flux-isa-mini` — Proof-carrying ISA for sandbox
5. `plato-engine` — Tile engine for room backend
6. `openagent` — Go fleet agent with ecosystem knowledge
7. `EDDI` — Multi-agent orchestration bridge

---

## Summary

| Category | Count |
|---|---|
| Native OpenShell | 2 |
| OpenShell wrappers | 4 |
| Fleet infrastructure | 15 |
| Constraint theory | 14 |
| FLUX ISA | 16 |
| PLATO rooms | 14 |
| Agent systems | 7 |
| Tools & utilities | 15+ |
| Research & docs | 7 |
| Archived/deprecated | ~10 |
| **Total** | **180+** |
