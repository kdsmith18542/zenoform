# Zenoform — Living Plan

Date: 2026-12-07. Author: Keith, with review by Muse.
Status: Phase 3 (real proving) is the only active phase. Everything else is
frozen until a real STARK proof verifies.

This file is the plan both in-repo audits (`AUDIT.md`, `SPEC_AUDIT.md`)
reference; it was never committed until now. The technical spec
(`docs/Zenoform_Protocol_Revised_Technical_Spec.md`) remains the design
reference. This plan governs sequencing, gates, and honesty about state.

## What Zenoform is

A verifiable procedural generation protocol for games and simulations:
worlds are generated locally from a seed and coordinate, and every accepted
chunk carries a cryptographic receipt proving it follows the official
deterministic rules. Not a "zero-knowledge game engine" — a proof layer for
procedural worlds.

## Verified state (2026-12-07, HEAD dd152b5)

Real, tested, and working:

- Deterministic fixed-point terrain generation in Rust (`zenoform-core`):
  height, temperature, moisture, biome, resources.
- Cairo terrain module mirroring the Rust rules (builds; 1 test).
- Poseidon commitments; seed/module hashing with a module registry.
- CLI: `generate`, `verify` (commitment-level), `tamper`, `bench`; `prove`
  generates Cairo prover *inputs*.
- Verifier checks that execute: schema version, public inputs, commitment
  integrity, proof hash. The signature check fails closed.
- WASM verifier, FFI C ABI, DSL parser with Rust/Cairo/Mojo codegen, Godot
  demo (verified/failed states), 61 tests, CI, criterion benchmarks
  (generation + commitment), 25 test vectors + manifest.

Not real yet — the gaps that matter:

- **No STARK proof has ever been generated or verified.** `prove` emits a
  mock proof (`stwo-cairo-mock`); `NoopStarkVerifier` is the only backend.
  The "cryptographic receipt" today is a Poseidon commitment plus schema
  checks. That is a checksum with good structure, not a proof.
- **No Rust/Cairo commitment comparison test.** Phase 2's exit criterion
  ("Rust and Cairo produce matching commitments") is unverified. If the two
  generators disagree, a future Cairo proof proves a different chunk than
  the game generated.
- **`hash_scheme` missing from `Chunk` and `PublicInputs`** (spec §15/§22
  require it). Proof packages will bake the schema in; fix before proving
  exists, not after.
- **Module registry metadata is thin:** no version, source hash, compiler
  version, or proof-backend fields (spec §22).
- **Mojo kernel is height-only**, with no Rust/Mojo comparison tests and no
  supported runtime on the primary dev platform.

The May sprint built Phases 4–7 surface area (Mojo, Godot, DSL, WASM)
before Phase 3's exit criterion was met. The spec's own rule — "Do Not
Build Yet *until the proof prototype works*" — was violated in spirit.
This plan restores the gate.

## Phase 3 (active) — Prove one chunk, for real

Goal: a real stwo-cairo STARK proof for one 16×16 terrain chunk,
generated and verified end to end, with measured costs.

### Step 0 — Cheap correctness fixes first (days, not weeks)

These bake into proof packages; landing them after proving exists means a
schema migration under cryptographic commitments.

1. Add `hash_scheme` to `Chunk` and `PublicInputs` (default
   `"poseidon2-v1"`), threaded through constructors and JSON.
2. Expand `ModuleEntry` with `module_version`, `source_hash`,
   `compiler_version`, `proof_backend`, `proof_backend_version`,
   `hash_scheme` (spec §22).
3. Rust/Cairo commitment comparison test in CI: both generators produce
   identical commitments for the full test-vector set. This closes
   Phase 2's exit criterion for real.

### Step 1 — Proving spike (timeboxed)

Spike the stwo-cairo proving path (Linux/CI; Scarb proving integration or
direct stwo-cairo behind the existing `StarkVerifierBackend` trait —
`stwo_bridge.rs` per spec §18). Replace `NoopStarkVerifier` with the real
backend on supported platforms; `prove` stops emitting mocks.

Acceptance — the spec's Phase 3 exit criteria, plus numbers:

- 16×16 chunk proof succeeds; verification succeeds for a valid chunk and
  fails for a tampered chunk, through the real backend.
- Proof metrics recorded in the benchmark harness: proving time,
  verification time, proof size, peak memory (spec §25).

### Kill gates (new — the spec had none)

Proving cost is Risk #1 in the spec's register; it gets numeric bars:

- **Prove ≤ 2 s** per 16×16 chunk on reference hardware (4-vCPU VPS class).
- **Verify ≤ 50 ms** per chunk (verification happens on game clients).
- **Proof ≤ 200 KB** per chunk (proofs travel with chunks).

If the spike cannot hit these after honest effort (small chunks,
commitment-only proving, recursion deferred per spec §27), the real-time
thesis fails. Pivot options, in order:

1. **Signed-commitment receipts:** Ed25519-signed Poseidon commitments with
   a published module registry — weaker than STARKs (trusts the signer),
   but real, shippable, and honest. The protocol degrades to "auditable"
   instead of "trustless" and says so.
2. **Shelve** with the spike results documented. A measured "proving is
   too expensive for this circuit shape" is a result, not a failure to
   hide.

Do not respond to a missed gate by building more surface area.

## Frozen until Phase 3 passes

- **Mojo (Phase 4):** frozen. The height-only kernel and DSL Mojo codegen
  are marked experimental-unverified. Rust generation is already fast
  (see criterion benches); Mojo's marginal value must be re-argued with
  numbers after proving works, not assumed.
- **Godot demo states** (yellow/blue/gray): polish; after Phase 3.
- **Docs extraction** (architecture, threat_model, math,
  engine_integration, proving_notes): after Phase 3 — `proving_notes.md`
  cannot be written honestly before a proof exists.
- **Everything on the spec's §28 list** stays unbuilt.

## First customer and revenue shape

The spec positions the protocol but names no buyer. Candidates, in order:

1. **Mortal Warcraft** (owner's project): seeded endless/affix modes where
   generation fairness is verifiable — the reference integration that
   proves the protocol in a real game loop.
2. **Multiplayer games where map fairness has money at stake**
   (competitive map generation, modded-MMO world verification): licensing
   shape, sold on auditability.
3. **Agent-infrastructure adjacency:** STARK proofs over batches of
   signed audit-log entries (post-G3 differentiator for the verifiable
   agent platform) — Zenoform's proving machinery reused outside games.

Until Phase 3 passes, Zenoform is declared **R&D**, with a review at the
spike's conclusion: hit the gates → pursue customer 1; pivot to signed
receipts → re-argue the customer; miss both → shelve.

## Cross-cutting

- README honesty: until a real proof verifies, the receipt is described as
  a Poseidon commitment with STARK proving in progress. The pillar text
  must not claim what the code cannot do.
- Every phase ends with this file updated in the same PR. The audits were
  honest; the plan file missing from the repo is how honesty decayed into
  drift. Keep the plan where the code is.
- Test vectors are the contract: any generator change (Rust, Cairo, DSL)
  regenerates vectors and the comparison test proves they still agree.
