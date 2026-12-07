# Weekly Standards Watch Record — 2026-12-07

Watcher scope: draft-sato-soos-gar, draft-piehl-agent-rule-provenance,
draft-sharif-agent-audit-trail, draft-mw-spice-inference-chain; new drafts
covering agent memory provenance or agent audit (Memory Covenant gap).

## Findings

**Tracked drafts** (datatracker API-verified 2026-12-07)

- [draft-sharif-agent-audit-trail](https://datatracker.ietf.org/doc/draft-sharif-agent-audit-trail/) — **unchanged at -11** (2026-11-21; expires 2027-05-25). SZL position current ([2026-11-23-aat-11.md](2026-11-23-aat-11.md)); the four requested extensions all remain open.
- [draft-sato-soos-gar](https://datatracker.ietf.org/doc/draft-sato-soos-gar/) — **unchanged at -08** (2026-09-07; expires 2027-03-11). No filing.
- [draft-piehl-agent-rule-provenance](https://datatracker.ietf.org/doc/draft-piehl-agent-rule-provenance/) — **unchanged at -00** (2026-10-11; expires 2027-04-14). Position filed 2026-11-17; the rebaseline from sharif-06 to the current AAT revision is still pending.
- [draft-mw-spice-inference-chain](https://datatracker.ietf.org/doc/draft-mw-spice-inference-chain/) — **still -00, expired** (2026-09-19; no -01 posted). Disposition unchanged: track for revival; the RATS lane continues to carry the inference-receipt idea separately.

**AUDIT WG / second BoF**

- audit@ietf.org **reopened 2026-12-03** as the chairs planned (focus: issues raised at the first BoF, preparing for a potential **second BoF, subject to IESG approval**). **SZL filed its list position on 2026-12-07**: R1 — a signed set-level completeness statement over gilda-04 §4.9 sets in the shape of AAT-11 §8.5/§14.7, with R2 (memory-governance event class) and R3 (offline-verification conformance pin) noted as tracked asks. Sent from stephen@szlholdings.com; the list may gate a first post from a non-member address — the owner should watch for any confirmation/challenge email and release it.
- [draft-gilda-audit-agent-audit-record](https://datatracker.ietf.org/doc/draft-gilda-audit-agent-audit-record/) — **unchanged at -04** (2026-11-19; expires 2027-05-23). Position [filed 2026-11-23](2026-11-23-gilda-04.md). The outbound author comment (R1–R3) remains drafted and **send-gated on owner go** (Gmail draft thread 1a208db96fa7e6a6).

**Memory-governance gap (Memory Covenant lane)**

- [draft-durga-agent-ephemeral-lineage](https://datatracker.ietf.org/doc/draft-durga-agent-ephemeral-lineage/) — **-01 (2026-11-17), new to this watch.** Honest correction: -01 predates the 2026-11-23 record but was not captured by that cycle's memory-lane scan. The closest convergence yet on derived-memory provenance: signed ECCR compaction receipts, RFC 8785 JCS pre-images, Ed25519 with a hybrid ML-DSA-65 option, RFC 9162 inclusion-proof binding, fail-closed invariants, and an explicit offline verification clock. Position: **SUPPORT WITH EXTENSIONS** — [2026-12-07-memory-governance-update.md](2026-12-07-memory-governance-update.md).
- [draft-das-agent-memory-erasure-minimization](https://datatracker.ietf.org/doc/draft-das-agent-memory-erasure-minimization/) — **-00 (2026-12-01), new this cycle.** Erasure-follows-derivation semantics: derivation-provenance graph, revocation generations, retrieval-admission refusal, publication fencing, restoration re-validation, stated-boundary completion verification. No evidence layer (no envelopes, digests, or signatures); a pending-patent family is declared in §3. Position: **OBSERVE** — same update doc.
- [draft-maintainer-1f916-agent-record](https://www.ietf.org/archive/id/draft-maintainer-1f916-agent-record-01.html) -01 (2026-08-13) and [draft-infantado-agent-memory-architecture](https://datatracker.ietf.org/doc/html/draft-infantado-agent-memory-architecture-00) -00 (2026-07-19) — both **unchanged** (API-verified).
- Gap restated: the edges are being claimed (compaction, data model, erasure semantics, integrity anchoring); the center is not — **no draft yet makes governed memory writes/recalls first-class, envelope-carried audit events.** See the update doc for the full restatement.

**Owner actions (carried, unchanged)**: (1) submit `draft-lutar-governed-action-receipt-00` through the datatracker I-D submission tool if it is to be cited in second-BoF discussion; (2) de-collide the "GAR" acronym vs draft-sato-soos-gar.

## Actions this cycle

1. Memory-governance landscape update filed: [2026-12-07-memory-governance-update.md](2026-12-07-memory-governance-update.md) — durga-01 support with extensions; das-00 observe; infantado/maintainer carried forward.
2. This watch record; README index updated.
3. SZL position raised on audit@ietf.org (R1 core; R2/R3 referenced) — the list-raise the 2026-11-23 record identified for the reopened window. AUDIT-WG note refreshed with the status update.
4. The gilda-04 author comment remains send-gated on owner go.

## Verification evidence (this cycle)

- Revision checks via datatracker API (2026-12-07): aat -11 (2026-11-21); soos-gar -08 (2026-09-07); piehl -00 (2026-10-11); spice -00 (expired 2026-09-19); gilda -04 (2026-11-19); durga -01 (2026-11-17); das -00 (2026-12-01); maintainer-1f916 -01 (2026-08-13); infantado -00 (2026-07-19).
- durga-01 and das-00 read end-to-end via ietf.org archive HTMLized texts before authoring the update. Raw `.txt` byte-sha256 capture was not possible in this cycle's watcher environment (no direct network egress); the byte-evidence discipline of prior cycles resumes when tooling allows. Recorded honestly rather than faked — per doctrine.
