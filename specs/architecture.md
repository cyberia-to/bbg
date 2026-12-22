---
tags: cyber, cip
crystal-type: entity
crystal-domain: cyber
---
# architecture

the authenticated state layer for [[cyber]]. individual [[cyberlinks]] are private — who linked what is never disclosed. the [[cybergraph]] is the public aggregate: [[axons]] (directed weights between [[particles]]), [[neuron]] summaries, [[particle]] energy, [[token]] supplies, φ* distribution. all derived from cyberlinks, revealing no individual contribution.

## design constraints

bbg follows the design principles described in [[design-principles]]: bounded locality (no global recompute), constant-cost verification (O(1) proof checking), structural security (algebraic binding). these are properties of the [[cyber]] architecture — bbg implements them via polynomial state and Lens openings.

## ontology

five irreducible primitives. everything in the system is composed from these.

| primitive | role | identity |
|-----------|------|----------|
| [[particle]] | content-addressed node, atom of knowledge — the identity of a [[file]] a cyberlink connects | hash of content (32 bytes) |
| [[cyberlink]] | private authenticated edge, unit of meaning | hash of (neuron, from, to, token, amount, valence, time) |
| [[neuron]] | agent with stake, identity, and focus | hash of public key |
| [[token]] | protocol-native value: [[coin]], [[card]], [[score]], [[badge]] | denomination hash / content hash |
| [[focus]] | emergent attention distribution, computed by [[tri-kernel]] | [[diffusion]], [[springs]], [[heat kernel]] |

derived: [[axon]] = H(from, to) ∈ P — aggregate of all cyberlinks between two particles. axons are particles (A6). the tri-kernel operates on axons, not individual cyberlinks.

## naming

three layers, three names:

- [[nox]] — the computation model (16 reduction patterns, deterministic costs)
- [[cybergraph]] — the data model (particles, cyberlinks, neurons, tokens, focus)
- [[bbg]] — the authenticated state structure (this spec)

## privacy model

```
PRIVATE (individual)                   PUBLIC (aggregate)
──────────────────────────────────     ──────────────────────────────────
cyberlink 7-tuple (ν, p, q, τ, a, v, t)
who linked what                        axon H(p,q): aggregate weight A_{pq}
individual conviction, valence         axon market state (s_YES, s_NO)
neuron linking history                 axon meta-score
market positions (TRUE/FALSE tokens)   neuron: focus, karma, stake, nonce
box values, owners                     particle: energy, φ*
                                       token: denominations, total supply
                                       content: availability proofs
```

see [[privacy]] for the full boundary specification and mutator set architecture.

## BBG root

```
BBG_root = H(Lens.commit(BBG_poly) ‖ Lens.commit(A) ‖ Lens.commit(N))

three 32-byte Brakedown commitments hashed together → one 32-byte root
```

BBG_poly is a multivariate polynomial over the Goldilocks field with 10 public evaluation dimensions. A(x) and N(x) are independent polynomial commitments for private state.

```
BBG_poly(index, key, t) — 10 public evaluation dimensions

  index ∈ {particles, axons_out, axons_in, neurons, locations,
           coins, cards, files, time, signals}
  key   = namespace key within that index (particle, neuron ID, etc.)
  t     = time (block height)

A(x) — commitment polynomial (independent, NOT a dimension of BBG_poly)
N(x) — nullifier polynomial (independent, NOT a dimension of BBG_poly)
```

every public query is a polynomial evaluation of BBG_poly:

```
"energy of particle P at time t"     = BBG_poly(particles, P, t)
"outgoing axons of particle P"       = BBG_poly(axons_out, P, t)
"focus of neuron N"                  = BBG_poly(neurons, N, t)
"state at historical time t_past"    = BBG_poly(index, key, t_past)
```

private queries use the independent commitments:

```
"commitment exists for record c"     = Lens.open(A, c) → v   (membership proof)
"nullifier n not yet spent"          = Lens.open(N, n) → ≠ 0 (non-membership proof)
```

one Lens opening per query. one verification per proof.

## evaluation dimensions

BBG_poly has 10 public evaluation dimensions. each former sub-root is now an evaluation dimension of the same polynomial. the data is unchanged — the commitment mechanism changes from hash trees to polynomial binding. A(x) and N(x) are separate polynomial commitments for private state (see "private polynomial commitments" below).

### particles ARE polynomials

particles are polynomial nouns. particle identity = hemera(Lens.commit(content) ‖ PARTICLE). the content of a particle is a polynomial over the Goldilocks field; its identity is the hemera-wrapped Lens commitment of that polynomial.

accessing any byte range within a particle = Lens.open(commitment, position), a proof that carries hemera Merkle paths. this enables:

- **random access** to particle content — any byte range is a Lens opening, no walk over the data tree
- **native DAS** — the polynomial extension beyond the Boolean hypercube IS the erasure code. no separate 2D Reed-Solomon encoding step. the particle's Lens commitment IS the DAS commitment
- **algebraic composability** — particle identity is a field element derived from a polynomial commitment. state operations (energy accumulation, axon aggregation, focus computation) compose algebraically with particle identity. no hash-to-field conversion boundary

the BBG_poly dimension gives aggregate state (energy, pi-star). the particle's own polynomial gives content (full data, any byte range). two levels of polynomial commitment, both served by the same Lens.

### particles — evaluation dimension

all particles in one index. content-particles and axon-particles share the same namespace. each entry stores:

- particle (32 bytes) — hemera hash, namespace key
- energy (8 bytes) — aggregate Σ weight from all incoming axons
- φ* (8 bytes) — focus ranking from tri-kernel

axon-particles carry additional fields:

- weight A_{pq} (8 bytes) — aggregate conviction
- market state: s_YES, s_NO (16 bytes) — ICBS reserve amounts
- meta-score (8 bytes) — aggregate valence prediction

direct lookup of any particle or axon: one Lens opening, O(1).

### axons_out — evaluation dimension (directional index)

axon-particles indexed by source particle namespace. querying "all outgoing from p" is a single Lens batch opening. entry data: pointer to axon-particle in particles dimension.

### axons_in — evaluation dimension (directional index)

axon-particles indexed by target particle namespace. querying "all incoming to q" is a single Lens batch opening. entry data: pointer to axon-particle in particles dimension.

cross-index consistency is structural: axons_out, axons_in, and particles are evaluation dimensions of the SAME polynomial. they cannot disagree. LogUp is unnecessary.

### neurons — evaluation dimension

one entry per neuron. namespace key: neuron_id (hash of public key). each entry stores:

- focus (8 bytes) — available attention budget
- karma κ (8 bytes) — accumulated BTS score
- stake (8 bytes) — total committed conviction

neuron linking history is private — only aggregates are committed here.

### locations — evaluation dimension

proof of location for neurons and validators. enables spatial queries, geo-sharding, and latency guarantees.

### coins — evaluation dimension

fungible token denominations. one entry per denomination τ. stores total supply and denomination parameters.

### cards — evaluation dimension

positions: an author's locked stake on an axon-particle, with a valence and a payout owner (dimension version 4, [[state]] rule 8). the stake itself is a balance at a reserved key (rule 9).

### files — evaluation dimension

content availability commitments. DAS (Data Availability Sampling) over stored content. proves that particle content is retrievable, not just that CIDs exist. without this dimension, the knowledge graph is a collection of hashes pointing to nothing.

### time — evaluation dimension

time is a native dimension of BBG_poly. historical queries are polynomial evaluations at (index, key, t_past). the 7 temporal granularities (steps, seconds, hours, days, weeks, moons, years) are encoded as evaluation regions within the time dimension. any query at any past time is one Lens opening.

### signals — evaluation dimension

finalized [[signal]] batches. a signal bundles cyberlinks with an [[impulse]] (Δφ* — the proven focus shift) and a recursive [[zheng]]-2 proof covering the entire batch. the cyberlink is the object of learning; the signal is the object of finalization. the signals dimension commits the finalization history — which batches were accepted and in what order.

## private polynomial commitments

A(x) and N(x) are independent polynomial commitments — NOT dimensions of BBG_poly. each has its own Brakedown Lens commitment (32 bytes). BBG_root combines all three: H(Lens.commit(BBG_poly) ‖ Lens.commit(A) ‖ Lens.commit(N)).

### commitment polynomial A(x)

every private record (cyberlink, box) has a commitment A(c_i) = v_i. membership proof: one Lens opening against Lens.commit(A), O(1). append-only — new records extend the polynomial by one degree.

### nullifier polynomial N(x)

N(x) = ∏(x - n_i). when a record is spent, its nullifier is absorbed into the polynomial. non-membership proof: prove N(c) ≠ 0 via one Lens opening against Lens.commit(N), O(1). double-spend = N(c) = 0 = structural rejection.

## checkpoint

```
CHECKPOINT = (
  BBG_root,           ← H(Lens.commit(BBG_poly) ‖ Lens.commit(A) ‖ Lens.commit(N)), 32 bytes
  folding_acc,        ← zheng-2 accumulator (constant size, ~30 field elements)
  block_height        ← current height
)

checkpoint size: O(1) — ~232 bytes
contains: proof that ALL history from genesis is valid
updated: O(1) per block via accumulation
proof size and verification: set by soft3 projects/proof-system-repair
```

## storage layers

```
L1: Hot state      BBG_poly (10 public dimensions), A(x) + N(x) (private polynomials)
                   in-memory, sub-millisecond, three 32-byte commitments → one 32-byte root

L2: Particle data  full particle/axon data, indexed by particle
                   SSD, milliseconds, content-addressed

L3: Content store  particle content (files), indexed by particle
                   network retrieval, seconds, DAS availability proofs

L4: Archival       historical state via polynomial time dimension
                   DAS ensures availability during active window
```

## unified primitives

| primitive | role | heritage |
|-----------|------|----------|
| Lens (Brakedown) | state commitment, completeness proofs, DAS | Brakedown (2023—) |
| BBG_poly | unified state polynomial | algebraic NMT evolution |
| commitment polynomial A(x) | private record commitments | Neptune mutator set heritage |
| nullifier polynomial N(x) | private double-spend prevention | Neptune SWBF heritage |
| Brakedown polynomial commitments | batch proofs, evaluation | Brakedown (lens) |

unified by [[hemera]] (32-byte output, hemera 0.4: 60 rounds = 6 + 48 + 6, ~1,440 constraints/perm by hemera's accounting in its `specs/README.md`), [[Goldilocks field]], and [[zheng]] (accumulation-first; sizes and times in [[soft3/projects/proof-system-repair|the proof-system repair]]).

## pipeline

the end-to-end flow from cyberlink creation to light client verification:

```
DEVICE                          NETWORK                         CLIENT
──────                          ───────                         ──────
nox execution                   include signals in block        download checkpoint
  ↓ proof-carrying                ↓ polynomial state update       ↓ one zheng decider
hemera identity                 fold into block accumulator     sync namespaces
  ↓ folded sponge                 ↓ accumulation                  ↓ Lens openings
build signal                    fold into epoch accumulator     DAS sample
  ↓ (ν, l⃗, Δφ*, σ, prev...)     ↓ universal accumulator          ↓ algebraic DAS
local sync                      publish checkpoint              query
  ↓ CRDT + Lens + DAS             ↓ root + accumulator + height   ↓ verifiable query
submit to network
  ↓ foculus φ* convergence
```

| stage | where specified | cost |
|-------|----------------|------|
| signal creation | [[nox]] reduction.md (proof-carrying) | — |
| local sync | [[foculus]] (structural sync layers 1-5) | ~200 bytes per namespace |
| block processing | [[state]] (polynomial updates) | ~3,200 constraints per cyberlink |
| epoch composition | [[foculus]] + zheng recursion.md | ~100K constraints per epoch |
| light client | [[foculus]] (checkpoint + Lens) | — |
| query | [[query]] (verifiable query compiler) | — |

see [[state]] for transaction types, [[privacy]] for the polynomial mutator set, [[cross-index]] for why LogUp is eliminated, [[foculus]] for namespace synchronization, [[data-availability]] for algebraic DAS, [[temporal]] for the time dimension, [[query]] for verifiable queries

## topological layer

BBG carries two structural properties that are topological invariants — preserved under any valid state transition, not by access control but by algebraic geometry.

focus conservation (A5): Σ φ*(p) = 1. the integral of the attention form over all particles is exactly 1. every block update preserves this — the tri-kernel update is a doubly stochastic matrix operation, which conserves the probability measure. violating it would require a non-stochastic update, which the circuit rejects.

content-address isolation (A1): particle identity = hemera(Lens.commit(content)). two distinct content polynomials produce distinct identities with probability 1 − 1/|𝔽_p| ≈ 1. particles are topologically isolated points — there is no continuous path between them. changing content changes identity; the old particle persists by A3.

### commitment as topological charge

a Lens commitment Lens.commit(f) is the topological charge of the polynomial f. the charge is defined by the evaluation of f at a random point drawn from the Fiat-Shamir transcript — a winding number in the algebraic sense. the opening Lens.open(commit, x) → v proves that the charge at x equals v, without revealing f.

the topological interpretation: `Lens.open` is the measurement of topological charge at a point. `Lens.commit` is the total charge. the conservation law: Σ charges = BBG_root. accumulation composes charges — the accumulated charge grows each block without changing the verification cost.

### implication for soft3

the serde blocker on `Commitment`/`Opening` resolves naturally from this view. a `Commitment` is a topological charge (32 bytes: the point on the algebraic curve). an `Opening` is a charge measurement at one point (proof bytes + evaluation). neither needs to serialize the polynomial that carries it — only the charge and its measurement.

```rust
// soft3 wire types — topology-aware
struct Commitment([u8; 32]);   // topological charge: Lens.commit output
struct Opening {               // charge measurement at one point
    eval:  u64,                // value at query point
    proof: Vec<u8>,            // Brakedown proof bytes (~2 KiB)
}
```

this separates topology (portable, serializable) from algebra (backend-specific, internal to lens).
