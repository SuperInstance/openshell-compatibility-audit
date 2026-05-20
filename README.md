# OpenShell Compatibility Audit — SuperInstance Repos

**Date:** 2026-05-20  
**Purpose:** Categorize every SuperInstance repo for OpenShell integration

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

## Wrapper Needed

| Repo | Language | Maps to | Next step |
|---|---|---|---|
| `flux-lib-py` | Python | prover | Create openshell-flux-python |
| `flux-check-py` | Python | prover | Add to sandbox image |
| `flux-check-js` | TypeScript | prover | Add to sandbox image |
| `flux-engine-c` | C | prover | FFI wrapper |
| `flux-fracture-c` | C | prover | FFI wrapper |
| `flux-gpu` | CUDA/C++ | prover | GPU prover path |
| `flux-fortran` | Fortran | prover | Create wrapper |
| `flux-chapel` | Chapel | prover | Create wrapper |
| `flux-genome-py` | Python | prover | Create wrapper |
| `flux-hyperbolic-py` | Python | prover | Create wrapper |
| `flux-snobol`, `flux-algol`, `flux-pli`, `flux-rpg`, `flux-cobol` | Various | prover | Historical reference |
| `pythagorean48-codes` | Rust | core | Check vendoring |
| `holonomy-consensus` | Rust | policy | Re-export |
| `fleet-homology` | Rust | prover | Create wrapper |
| `fleet-coordinate-js` | TypeScript | core | TypeScript bindings |
| `flux-vm-v3` | Rust | prover | Highest value target |
| `guardc-v3` | Rust | prover | Create wrapper |
| `flux-lucid` | Rust | prover + router | Create wrapper |
| `forgemaster` | Rust | prover | Create wrapper |
| `flux-isa` | Python | prover | Create wrapper |
| `constraint-theory-ecosystem` | Rust | prover | **Flagship** — 62B/sec |
| `constraint-theory-llvm` | Rust | prover | Create wrapper |

---

## Backend (PLATO room server)

| Repo | Role | Maps to | Next step |
|---|---|---|---|
| `plato-experience` | Agent breeding farm | sandbox + signal-chain | **Highest value** — PLATO room server |
| `plato-training` | LoRA lifecycle | router | Expose as PLATO room |
| `plato-room-phi` | Tile quality | sandbox | Expose as PLATO room |
| `plato-room-intelligence` | Room intelligence | policy | Expose as PLATO room |
| `plato-scout` | Fleet observation | router | PLATO room feed |
| `fleet-h1-router` | Fleet observation | router | PLATO room feed |
| `holodeck-session-manager` | Session mgmt | server | PLATO room feed |
| `fleet-constraint-monitor` | H1 violations | policy | PLATO room feed |
| `plato-twin-maker` | Creates PLATO-twin | sandbox | Integrate at creation |
| `casting-call` | LLM capability DB | router | PLATO room query |
| `flux-index` | Semantic search | sandbox | PLATO room query |
| `Equipment-Escalation-Router` | Bot→Brain→Human | policy | PLATO room query |
| `Equipment-Consensus-Engine` | Deliberation | policy | PLATO room query |

---

## Tool

| Repo | How it runs | Next step |
|---|---|---|
| `flux-check-py` | Add to sandbox image | Immediate |
| `flux-check-js` | Add to sandbox image | Immediate |
| `cocapn-cli` | Wrapper script | Package |
| `cocapn-ai-web` | Dashboard | Serve with nginx |
| `webgpu-profiler` | Debug page | Serve statically |
| `fleet-topology` | TUI panel | Integrate into TUI |
| `plugin-dashboard` | Monitoring | Deploy alongside |
| `fleet-manifest` | Startup query | Integrate at startup |

---

## Deprecated

| Repo | Why | What to do |
|---|---|---|
| `signal-chain` | Replaced by crate | Archive |
| `tile-chain` | Replaced by native | Archive |
| `bathydata-map` | Example only | Archive |
| `universe-chain` | Example only | Archive |
| `game-chain` | Example only | Archive |
| `flux-mumps` | Niche legacy | Historical ref |
| `consensus` | Python ref, superseded | Archive |
| `monge-rs`, `monge-fleet` | Unclear purpose | Investigate |
| `flux-integration-tests` | Internal test | Keep as-is |

Forked external: `openarm`, `openhuman`, `terax-ai`, `DeepGEMM`, `MemEye` — keep as-is.

---

## Priority Order

1. `openshell-signal-chain` — **Done**
2. `flux-fracture` — Easiest Rust wrapper template
3. `pythagorean48-codes` — Check vendoring
4. `constraint-theory-ecosystem` — 62B/sec formally proven
5. `plato-experience` — Highest-value backend
6. `flux-vm-v3` — Proof-carrying VM
7. `casting-call` — LLM capability DB
8. `flux-check-py` — Immediate tool
9. `holonomy-consensus` — Trust verification
10. `plato-training` — LoRA lifecycle

---

## Summary

| Category | Count |
|---|---|
| Native | 2 |
| Wrapper needed | ~23 |
| Backend | ~13 |
| Tool | ~8 |
| Deprecated | ~11 |
| **Total** | ~55 |
