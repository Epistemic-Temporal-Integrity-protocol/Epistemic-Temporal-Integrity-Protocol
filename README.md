# Epistemic Temporal Integrity Protocol (ETIP)

**Current specification version: v1.4.**

**Main protocol is live at: <https://epistemic.center>**

This repository stores the deployed HTML and version backups.

| Page | Role | Reader |
|---|---|---|
| `index.html` | The specification. Normative. | Implementers |
| `design.html` | Plain-English explanation of why ETIP is designed this way. | ESG and sustainability managers |
| `examples.html` | Non-normative deployment options: GitHub Actions, Cloudflare Worker, VPS, Termux, Raspberry Pi, ESP32, Solar Witness. | Both |
| `verify.html` | In-browser fingerprint verifier (POC). | Anyone checking a hash |

> **Authoritative source of truth:** [`index.html`](./index.html). The raw v1.2 specification
> markdown is archived in [`archive/Epistemic Temporal Integrity Protocol (ETIP) v1.2.md`](./archive/Epistemic%20Temporal%20Integrity%20Protocol%20%28ETIP%29%20v1.2.md).

---

## Overview

ETIP exists to solve a simple, stubborn problem: **data can be quietly rewritten**.

> *"What did you say before — and did you change it later?"*

ETIP is designed so this question always has an answer. It **makes it impossible to
rewrite the past without leaving evidence.** It does not prove truth, judge correctness,
enforce honesty, or issue assets. Etip is a post-blockchain method for preserving the
**temporal integrity of records** — the order and existence of records, and the inability
to alter them without breaking chained cryptographic evidence.

## Core mechanism

- **Fingerprinting** — every record is reduced to deterministic canonical bytes via
  RFC 8785 (JCS) and hashed with SHA-256 (its self-hash `record_fp`).
- **Append-only hash chain** — each record's `record_fp` includes the previous record's
  fingerprint (`prev_record_fp`), so any rewrite cascades and breaks the chain.
- **Merkle batch compression** — records are grouped into batches and compressed into a
  single batch root using the RFC 6962 left-balanced, domain-separated tree
  (`0x00`-prefixed leaves, `0x01`-prefixed internal nodes, no padding).
- **Chain root accumulator** — batch roots are combined into a running chain root
  (`chain_root_1 = SHA-256(batch_root_1)`, then `chain_root_k = SHA-256(batch_root_k ‖ chain_root_(k-1))`).
- **External witnessing** — chain roots are signed (Ed25519) and published to independent
  witnesses, binding each checkpoint to a point in time. Witnesses verify a chain-extension
  proof before signing (so splits are prevented, not merely detected), and receipts are
  publicly published for operator-independent audit (§10.7).

## Document structure (in `index.html`)

| Section | Content |
| --- | --- |
| 1–5 | Positioning, prior art, terminology, guarantees & threat model (incl. operator equivocation / split-view) |
| 6 / 6.1 / 6.2 | Core canonicalization, numeric precision & canonization constraints, metadata minimisation & leakage channels (incl. optional salted/keyed fingerprints) |
| 7 / 7.1–7.5 | Merkle tree compression, proof of inclusion, chain root, trade-off note, redaction & tombstoning |
| 8 | Conformance tiers: **ETIP-Core**, **ETIP-Witnessed**, **ETIP-Anchored** (Compatible/Conformant remain aliases) |
| 9 | Time semantics (upper & lower bounds, epistemic decay) |
| 10 / 10.1–10.14 | Witnessing & discovery, witness classes, equivocation detection, extension verification & public receipt publication, Class C RFC 3161 timestamp profile, algorithm agility & multi-key operation, key-management guidance (T0–T3) |
| 11 | Infrastructure philosophy (low-resource, low-energy) |
| 12 / 12.1–12.4 | Data model: commit, batch marker, checkpoint (with extension proof), key rotation records |
| 13–14 | ESG context & mandatory non-claims |
| Appendix A | Normative test vectors: domain-separation prefixes (0x00–0x04), self-hash, Merkle leaves/batch root, chain root, chain-extension, and canonicalisation conformance vectors (A.6) |
| Appendix B | Minimal zero-dependency Python reference verifier (incl. `verify_chain_extension`) |
| Appendix C | Witness Receipt test vector (canonical JCS bytes + self-hash) |

## Conformance tiers

Three cumulative tiers, matching the reference software components (core / witness / anchor).
Each is useful on its own.

- **ETIP-Core** (`core`) — canonicalisation, SHA-256 fingerprints, RFC 6962 Merkle batches,
  chain root, link continuity, immutability. Tamper-evident *local* history; needs no witness
  and no network. *(Previously `ETIP-Compatible`.)*
- **ETIP-Witnessed** (`core` + `witness`) — adds signed checkpoints, publication to at least one
  independent witness, receipt retention, witness continuity memory and offline-verifiable
  receipts. The "existed no later than" time bound begins here. *(Previously `ETIP-Conformant`.)*
- **ETIP-Anchored** (`core` + `witness` + `anchor`) — adds witnesses drawn from distinct trust
  domains (independence / substrate / assurance weight), cross-witness equivocation resistance,
  and an optional anchor commitment over the witness population.

The earlier names `ETIP-Compatible` and `ETIP-Conformant` remain valid aliases, so no existing
conformance claim becomes false.

## Non-claims (what ETIP does **not** do)

ETIP does not verify correctness, certify compliance, adjudicate truth, ensure
completeness, issue assets, protect against key compromise, or offer perpetual
cryptographic security. It only preserves temporal integrity.

## Disclaimer

Provided "as is" without warranty. ETIP is a tool for history preservation; it does not
validate the truth, accuracy, or legality of the data being hashed. The author is not
liable for any claims or damages arising from its use.

---

© 2026 Y. Chen. Licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).
