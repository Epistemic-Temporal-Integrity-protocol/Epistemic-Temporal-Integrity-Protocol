# Epistemic Temporal Integrity Protocol (ETIP)

**Current specification version: v1.4.**

**Main protocol is live at: <https://epistemic.center>**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24837761.svg)](https://doi.org/10.5281/zenodo.24837761)

This repository stores the deployed HTML and version backups.

| Page | File | Role | Reader |
|---|---|---|---|
| Specification | `index.html` | Normative protocol (the reference of record) | Implementers |
| Design & Rationale | `design.html` | Plain-English "why" — no crypto jargon | ESG / sustainability managers |
| Witness Examples | `examples.html` | Non-normative deployment recipes (GitHub Actions, Cloudflare Worker, VPS, Termux, Raspberry Pi, ESP32, Solar Witness) | Both |
| Verifier (POC) | `verify.html` | In-browser SHA-256 / JCS fingerprint checker | Anyone checking a hash |
| Whitepaper | `whitepapers/why-temporal-integrity-in-an-age-of-compute-abundance.html` | Persuasive argument for temporal integrity | Decision-makers |
| About | `about.html` | Author, repo, license, version history, **citation formats** | Context |

> **Authoritative source of truth:** [`index.html`](./index.html) — the normative specification.
> `SPECIFICATION.md` is a **generated** Markdown mirror (do not edit directly).

---

## Overview

ETIP exists to solve a simple, stubborn problem: **data can be quietly rewritten**.

> *"What did you say before — and did you change it later?"*

ETIP is designed so this question always has an answer. It **makes it impossible to
rewrite the past without leaving evidence.** It does not prove truth, judge correctness,
enforce honesty, or issue assets. ETIP is a **post-blockchain** method for preserving the
**temporal integrity of records** — the order and existence of records, and the inability
to alter them without breaking chained cryptographic evidence.

**v1.4 key changes:** signed tree head over RFC 6962 Merkle batches (replaces linear
accumulator), five derived levels (L1–L5) alongside three cumulative tiers, X.509 SPKI
identity, deployment cost model, OpenTimestamps as default anchor. Backward-compatible:
legacy `chain_root_v13` retained read-only.

## Core mechanism (v1.4)

- **Fingerprinting** — every record reduced to deterministic canonical bytes via
  RFC 8785 (JCS) and hashed with SHA-256 (self-hash `record_fp`).
- **Append-only hash chain** — each record's `record_fp` includes `prev_record_fp`,
  so any rewrite cascades and breaks the chain.
- **Merkle batch compression** — records grouped into batches, compressed into a single
  batch root using RFC 6962 left-balanced, domain-separated tree
  (`0x00`-prefixed leaves, `0x01`-prefixed internal nodes, no padding).
- **Signed tree head** — batch markers are leaves of an RFC 6962 Merkle tree; the
  signed tree head (`tree_head = {tree_size, sha256_root, timestamp, log_id, signature}`)
  is the definitive integrity commitment. Extension between heads = RFC 6962 consistency
  proof (`O(log n)`).
- **External witnessing** — signed tree heads published to independent witnesses;
  receipts are offline-verifiable, publicly published for operator-independent audit.

## Document structure (in `index.html`)

| Section | Content |
| --- | --- |
| 1–3 | Positioning & intent, design positioning, historical lineage & prior art (Sigsum, Haber-Stornetta) |
| 4 | Terminology (commit, batch_marker, checkpoint, key_rotation; actions tombstone/revocation) |
| 5 | Guarantees & threat model (incl. operator equivocation / split-view) |
| 6 / 6.1 / 6.2 | Core canonicalization, numeric precision constraints, metadata minimisation & leakage channels (salted/keyed fingerprints, 0x03 prefix) |
| 7 / 7.1–7.5 | Merkle batches, inclusion proofs, **signed tree head over batch markers**, trade-off note, redaction & tombstoning |
| 8 | Conformance: **three cumulative tiers** (Core / Witnessed / Anchored) + **five derived levels** (L1 local integrity → L5 independent reproduction) |
| 9 | Time semantics (upper/lower bounds, epistemic decay) |
| 10 / 10.1–10.15 | Witnessing: three axes (independence/substrate/assurance), equivocation detection, extension verification, Class C RFC 3161, algorithm agility, key-management (T0–T3), Witness Receipt, continuity memory, registry (publication convention), optional anchor layer |
| 11 | Infrastructure philosophy (low-resource, low-energy; ESP32-class target) |
| 12 / 12.1–12.4 | Data model: commit, batch_marker, checkpoint (with `tree_head`/`tree_size`/`prev_tree_head`/`consistency_proof`; legacy `chain_root_v13`), key_rotation |
| 13–14 | ESG context & mandatory non-claims |
| Appendix A | Normative test vectors: domain-separation (0x00–0x04), self-hash (A.2), Merkle leaves/batch root, tree head, consistency, canonicalisation conformance (A.6) |
| Appendix B | Minimal zero-dependency Python reference verifier |
| Appendix C | Witness Receipt test vector |

## Conformance — tiers & levels

| Tier | Scope | What it proves | Former name |
|---|---|---|---|
| **ETIP-Core** | canonicalisation, Merkle batches, chain root, link continuity | Local tamper-evident history | `ETIP-Compatible` |
| **ETIP-Witnessed** | Core + signed checkpoints + ≥1 independent witness + receipts | "Existed no later than" time bound | `ETIP-Conformant` |
| **ETIP-Anchored** | Witnessed + distinct trust domains + cross-witness equivocation resistance + optional anchor | Strongest continuity & fork detection | — |

| Derived Level | Finding (what an observer can verify) |
|---|---|
| **L1** | Local integrity — hash chain and Merkle batches verify |
| **L2** | First external observation — a witness saw this tree head |
| **L3** | Cross-observed continuity — ≥2 witnesses from distinct domains |
| **L4** | Anchored witness population — anchor commits to witness set |
| **L5** | Independent reproduction — verifier reproduces everything offline |

**A tier is a claim an implementer makes; a level is a finding an observer reaches.
Where they disagree, the level governs.**

## Non-claims (what ETIP does **not** do)

ETIP does not verify correctness, certify compliance, adjudicate truth, ensure
completeness, issue assets, protect against key compromise, or offer perpetual
cryptographic security. It only preserves **temporal integrity**.

---

## How to cite ETIP

If you use ETIP in your work, please cite it.

### BibTeX (LaTeX / Zotero / Mendeley)

```bibtex
@techreport{ETIP,
  author       = {Chen, Yiping},
  title        = {Epistemic Temporal Integrity Protocol (ETIP) v1.4: A Lightweight, Post-Blockchain, Append-Only Audit-Log Protocol for Verifiable Temporal Integrity},
  institution  = {Epistemic Center},
  year         = {2026},
  month        = dec,
  version      = {1.4},
  url          = {https://epistemic.center/},
  doi          = {10.5281/zenodo.24837760},
  note         = {Signed tree head over RFC 6962 Merkle batches; five derived levels; X.509 SPKI identity; deployment cost model. Supersedes v1.3.1, v1.3, v1.2, errata v1.2.1.},
  keywords     = {tamper-evident audit log, append-only log, temporal integrity, Merkle tree, RFC 6962, SHA-256, Ed25519, RFC 8785, verifiable history, ESG audit trail, post-blockchain},
  license      = {Apache-2.0},
  repository   = {https://github.com/Epistemic-Temporal-Integrity-protocol/E-TIP_published_v1}
}
```

### Citation.cff (GitHub-native — enables "Cite this repository")

```yaml
cff-version: 1.2.0
message: "If you use ETIP, please cite it as below."
title: "Epistemic Temporal Integrity Protocol (ETIP)"
version: "1.4"
date-released: "2026-12-02"
authors:
  - family-names: "Chen"
    given-names: "Yiping"
    orcid: "https://orcid.org/0009-0004-4085-6134"
    affiliation: "Epistemic Center"
type: "software"
license: "Apache-2.0"
repository: "https://github.com/Epistemic-Temporal-Integrity-protocol/E-TIP_published_v1"
url: "https://epistemic.center/"
preferred-citation:
  type: "techreport"
  authors:
    - family-names: "Chen"
      given-names: "Yiping"
  title: "Epistemic Temporal Integrity Protocol (ETIP) v1.4: A Lightweight, Post-Blockchain, Append-Only Audit-Log Protocol for Verifiable Temporal Integrity"
  institution: "Epistemic Center"
  year: 2026
  month: 12
  version: "1.4"
  doi: "10.5281/zenodo.24837760"
  url: "https://epistemic.center/"
```

Both files are in this repo: [`CITATION.bib`](./CITATION.bib), [`CITATION.cff`](./CITATION.cff).
The About page at <https://epistemic.center/about> has copy-to-clipboard buttons for both.

---

## Disclaimer

Provided "as is" without warranty. ETIP is a tool for history preservation; it does not
validate the truth, accuracy, or legality of the data being hashed. The author is not
liable for any claims or damages arising from its use.

---

© 2026 Y. Chen. Licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).
