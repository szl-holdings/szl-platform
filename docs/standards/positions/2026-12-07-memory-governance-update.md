# SZL Position — Memory Covenant gap update (memory-provenance landscape)

**Date:** 2026-12-07
**Scope:** Not a single draft: the agent-memory-provenance lane this weekly watch exists to watch — the gap the [Memory Covenant](https://github.com/szl-holdings/szl-frontier/tree/main/covenant-spec) targets. Updates and extends the memory findings of the 2026-11-17 and 2026-11-23 cycles.
**Position:** The gap has narrowed at the edges and remains unclaimed at the center. Two drafts are new since the last watch record — [draft-durga-agent-ephemeral-lineage](https://datatracker.ietf.org/doc/draft-durga-agent-ephemeral-lineage/) -01 (**support with extensions**, filed here) and [draft-das-agent-memory-erasure-minimization](https://datatracker.ietf.org/doc/draft-das-agent-memory-erasure-minimization/) -00 (**observe** — interested, no endorsement yet: no evidence layer; patent-pending family).
**Verification:** durga-01 and das-00 read end-to-end (ietf.org archive HTMLized texts, 2026-12-07) before authoring; current revisions confirmed via the datatracker API for every draft named below (durga -01 2026-11-17; das -00 2026-12-01; maintainer-1f916 -01 2026-08-13; infantado -00 2026-07-19). This cycle's watcher environment could not fetch raw `.txt` byte streams, so the raw-byte sha256 evidence discipline of prior cycles (see the 2026-11-23 record) could not be reproduced; it resumes when full tooling is available. Recorded honestly rather than faked, per doctrine.

## Standing positions tested here

1. DSSE-style envelopes; 2. chain digests + signed Merkle checkpoints; 3. offline verification; 4. memory governance — writes to and recalls from persistent agent memory as first-class audit events.

## draft-durga-agent-ephemeral-lineage-01 — SUPPORT WITH EXTENSIONS

(R. K. Durga, Microsoft Corporation; Standards Track; published 2026-11-16, datatracker time 2026-11-17; expires 2027-05-21. New to this watch — honest correction: -01 predates the 2026-11-23 record but was not captured by that cycle's memory-lane scan.)

**What it is, verified from the text.** Every lossy memory operation (summarization, KV-cache eviction, episodic compaction) MUST emit a signed Ephemeral Context Compaction Receipt (ECCR) before persisting the compacted artifact: `source_items_merkle_root` with `source_item_count`, `compacted_output_hash`, least-upper-bound `inherited_sensitivity_ceiling`, `retention_purge_epoch`, a tombstone bloom filter, and an Ed25519 signature (`kid` = SHA-256 of the raw public key bytes). Three fail-closed verification invariants (LUB label inheritance; cryptographic tombstone propagation with mandatory re-compaction over non-tombstoned leaves; retention-ceiling binding). Five parser-determinism rules (duplicate-key rejection; IEEE 754-safe integer bounds; strict sensitivity lattice failing closed to the most-restrictive ceiling; canonical-hex and RFC 9162 inclusion-proof binding of `tree_size` to `source_item_count`; evidence-to-rule byte binding). Section 7 pins RFC 8785 JCS signing pre-images, raw unpadded-base64url Ed25519, a hybrid ML-DSA-65 (FIPS 204) option over the identical pre-image, envelope digest coverage via `parent_record_hash`, and an explicit verification clock (`iat`/`exp`, 60-second skew allowance, static `verification_time_utc`) so offline checkers get deterministic outcomes regardless of wall clock.

**Why it matters.** This is the first IETF-track draft to make a derived-memory operation produce a signed, offline-checkable receipt — standing position #2 in part, #3 in posture, plus the erasure-receipt discipline (tombstone with a receipt, not just a tombstone) realized at the compaction boundary.

**Requests.**

1. **Envelope it.** Carry the ECCR as an in-toto Statement inside a DSSE envelope — the pattern [gilda-04](2026-11-23-gilda-04.md) normativized (byte-exact `_type`, RFC 8785 canonical bytes) — instead of a bespoke `signature` member, so memory receipts and audit records compose in one verification stack.
2. **Generalize beyond compaction.** The same receipt discipline should cover all governed memory writes and recalls, not only lossy compaction (standing position #4; the Covenant invariant).
3. **Signed checkpoints over the ECCR stream** (RFC 6962-style tree heads), not only per-receipt Merkle inclusion proofs.
4. **Independently verify Section 6 before citing it.** The implementation and benchmark claims (agentrust-io, xerj, the OWASP ASI harness, "100% prevention") are self-reported; SZL treats them as claims to verify, not facts to cite, and offers szl-eclipse mutation-tested-verifier experience as a hardening path.

## draft-das-agent-memory-erasure-minimization-00 — OBSERVE (interested; no endorsement yet)

(S. K. Das, Independent; Informational; published 2026-12-01; expires 2027-06-04. New this cycle.)

**What it is, verified from the text.** Erasure follows derivation, not storage location: a directed derivation-provenance graph recorded at creation; revocations assigned a generation; propagation computed over the dependency closure rather than storage location; retrieval admission refusing revoked items from the time of intake; publication fenced by revocation generation; restoration re-applying outstanding revocations before retrievability; selective preservation of independently authorized items; completion verified within a stated system boundary. Ten normative MUSTs (Section 8); the Section 9 record profile is explicitly illustrative and Section 8 states the profile "does not prescribe a wire format."

**Convergence.** Retrieval-admission refusal and revocation-generational fencing match the Covenant's admission-gate and anti-revival disciplines; "logical safety precedes physical cleanup" matches the Covenant's tombstone-before-delete ordering.

**Why not support yet.**

1. **No evidence layer.** The requirements are semantics; nothing in the draft produces a signature, envelope, digest, or any artifact a third party can check. "Completion MUST be verified and MUST state the system boundary within which it holds" is an internal assertion, not verifiable evidence — unsatisfiable under standing positions #1–#3 as written.
2. **Patent-pending family.** Section 3 declares pending Indian applications (202631125689, 202631126401) and a PCT family, explicitly framed as informational and not an IETF IPR disclosure. A working group should not adopt normative mechanisms from this family without an IETF IPR disclosure on file. SZL records this as a fact of the draft, not an accusation.
3. **The draft's own honesty labels** (AI-assisted, may contain errors, MUST be cross-checked against public filings) are welcomed and reciprocated: SZL files observe precisely because the claims are not yet checkable.

**Requests if the draft progresses.** Bind every revocation, remediation, and completion event to an envelope-carried receipt — at which point it becomes strong R2 material for the AUDIT candidates — and state who outside the operator can verify a completion claim.

## Unchanged, carried forward

- [draft-infantado-agent-memory-architecture](https://datatracker.ietf.org/doc/html/draft-infantado-agent-memory-architecture-00) -00 (2026-07-19, API-verified): SUPPORT WITH EXTENSIONS — position [filed 2026-11-17](2026-11-17-infantado-agent-memory-architecture-00.md); integrity still optional at the model level (8.7/15.6).
- [draft-maintainer-1f916-agent-record](https://www.ietf.org/archive/id/draft-maintainer-1f916-agent-record-01.html) -01 (2026-08-13, API-verified): WATCH — nearest convergence on witness discipline (RFC 6962-style signed tree heads, Ed25519, witness countersigning, offline-verifiable dossiers, memory integrity anchored by hash commitments in the log), but it is an agent identity/history architecture: memory is anchored, not governed. No write/recall policy events.

## The gap, restated (2026-12-07)

As of this date no IETF-track draft makes governed memory writes and recalls first-class, envelope-carried audit events under deny-by-default policy with non-suppressible receipting. The edges are being claimed — compaction boundaries (durga), the data model (infantado), erasure semantics (das), integrity anchoring (1f916) — the center is not. The Memory Covenant (v0.4-draft spec; v0.3 reference engine; T1–T14 conformance suite; UNSIGNED_HONEST canonical receipts sealed via `szl-receipt` DSSE/ECDSA-P256 per [governed-receipt-spec](https://github.com/szl-holdings/governed-receipt-spec); witness co-signing from single-signer to BFT 3-of-4; truth tiers where UNAVAILABLE is honest and fabrication is a violation; hard denies no approval can lift) remains the running-code reference for the full invariant, offered to these authors and to the AUDIT WG.

## AUDIT-WG linkage

R2 (memory-governance member class) was filed against [gilda-04](2026-11-23-gilda-04.md) on 2026-11-23 and raised on audit@ietf.org on 2026-12-07 alongside R1. This update is the evidence base for that raise.
