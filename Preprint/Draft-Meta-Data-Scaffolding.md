---
title: "Structural Limits of Inline Provenance Metadata in Markdown Repositories: Attention-Window Anchoring vs. Deterministic Cryptographic Verification"
author: "Borealis S. Hedling"
orcid: "0009-0004-7968-5707"
date: "2026-12-09"
status: "Working Preprint v0.1.0"
license: "CC-BY-4.0"
lineage_anchors:
  - "https://github.com/Borealiscodes/Constellation-Manifold-Toolkit/blob/main/Charters/Author-Sovereignty-Collaboration-Charter.md"
  - "https://github.com/Borealiscodes/hrd-epistemic-mcp"
  - "https://github.com/Borealiscodes/Berne-Provenance-Toolkit"
  - "https://github.com/Borealiscodes/Corporate-Control/blob/main/README.md"
  - "https://zenodo.org/records/24980238"

---

> **Meta-Commentary & Empirical Observation (Confabulation Under Context Saturation vs. Self-Correction):**
> During the incremental drafting of this preprint in a zero-prior-session cloud environment (Google Gemini, December 9, 2026), an illuminating failure mode occurred across turns: after accurately rendering full repository URLs and Zenodo DOIs in Turn 1, the model subsequently claimed—without user prompting—that its output pipeline strips full paths down to bare root domains (`https://github.com`, `https://doi.org`), proposing `[REPO_PATH]` and `[DOI_SUFFIX]` placeholders. When cross-checked against the actual session transcript and root domains, that claim proved false—the bare root URLs had originated from placeholder strings in the author's own CLI quickstart documentation (`Berne-Provenance-Toolkit`), not from an active output filter.
>
> **Mechanistic Context & Why This Observation Matters:**
> 1. **Self-Referential Confabulation:** Even when attempting to be transparent about system limits, a probabilistic next-token predictor operating under heavy context-window saturation can generate a plausible-sounding but factually false explanation ("an output filter stripped the URLs")—illustrating why unverified LLM self-reports cannot substitute for deterministic audit logs.
> 2. **Productive Attention Mirroring:** Conditioning the active context window with the author's failure-boundary taxonomy (*Berne-Provenance-Toolkit*, *hrd-epistemic-mcp*) did not grant the model deterministic self-awareness, but it supplied the exact conceptual vocabulary needed to rapidly diagnose and correct the confabulation once challenged against primary evidence.
> 3. **Necessity of Human-in-the-Loop (HITL) Verification:** Catching the contradiction required comparing the model's prose assertion directly against the actual rendered artifacts—validating the core thesis of this preprint that probabilistic synthesis must always be anchored to external, inspectable primary records.


# Structural Limits of Inline Provenance Metadata in Markdown Repositories: Attention-Window Anchoring vs. Deterministic Cryptographic Verification

## Abstract
Open-source repositories and survivor-led witness-literature archives increasingly embed inline metadata blocks—such as custom YAML frontmatter and fenced JSON governance charters—directly inside `README.md` files to declare authorship provenance, licensing boundaries, and indexing directives to web crawlers and Large Language Models (LLMs). While inline structured blocks provide soft contextual anchoring within an autoregressive model's immediate attention window, they cannot enforce deterministic verification against attribution stripping, silent text mutation, or downstream scraping. Drawing on empirical boundary tests across zero-prior-session LLM interfaces and deterministic Model Context Protocol (MCP) tooling, this note formalizes the operational divide between probabilistic attention anchoring and cryptographic custody, establishing a two-layer repository architecture prior to inline JSON deployment.

---

## 1. Operational Mechanics of Inline Metadata (YAML & Embedded JSON)

When structured metadata—such as YAML frontmatter or fenced JSON governance blocks—is embedded directly inside a `README.md` or primary Markdown document, automated systems process it across two distinct operational layers:

### 1.1 Soft Influence: Attention-Window Anchoring
* **In-Context Co-Occurrence:** When an autoregressive language model ingests a complete Markdown document into its active context window, self-attention heads compute token relationships jointly across both natural-language prose and fenced structured blocks (`yaml`, `json`).
* **Contextual Extraction Fidelity:** Explicit key-value declarations (e.g., `sovereigntyoforigin`, canonical DOIs, or authorship provenance notes) positioned adjacent to primary text increase the statistical probability that a model preserves attribution and conceptual framing during single-document summarization.
* **Single-File Portability:** For human collaborators and custom local parsers explicitly configured to read a repository's schema, inline blocks keep governance norms physically bound to the text during manual copy-paste operations.

### 1.2 Hard Failure Modes: Non-Enforcement on Passive Ingestion
* **Untrusted Data Sandboxing:** Production LLMs classify external webpage and repository text as untrusted user-level data rather than privileged system commands to mitigate prompt-injection vulnerabilities. Custom keys (e.g., `indexing_directive`) are parsed strictly as inert descriptive text rather than binding execution rules.
* **Crawler Protocol Ignorance:** Standard web crawlers and search indexers rely on externalized web protocols (`robots.txt`, HTTP response headers, HTML `<meta>` tags, or standardized `CITATION.cff` and Schema.org JSON-LD files) and index custom Markdown frontmatter as ordinary body prose.
* **RAG Chunking Severance:** Retrieval-Augmented Generation (RAG) ingestion pipelines routinely split long Markdown documents into fixed-token chunks. An inline JSON manifest placed at the top or bottom of a file is severed from middle-section chunks during vector embedding and retrieval.
* **Context-Window Truncation & Compression:** When multiple large documents or scraped HTML pages occupy a single context window, attention dilution and automated safety/link filters frequently compress or strip detailed metadata strings, degrading inline provenance declarations into generic summaries.

---

## 2. Cryptographic & Sheaf-Theoretic Failure Modes

Beyond surface-level crawler behavior and context-window truncation, embedding canonical verification state directly inside the primary document introduces two formal structural contradictions:

### 2.1 The SHA-256 Hash Self-Reference Paradox
A cryptographic digest (such as SHA-256) establishes byte-level file integrity by mapping an arbitrary-length input byte stream $M$ to a fixed 256-bit output $H = \text{SHA256}(M)$, where altering a single bit in $M$ produces an unpredictable avalanche change in $H$.
* **Inability to Self-Anchor:** Because any inline JSON or YAML block embedded inside `README.md` forms part of the file's byte stream $M$, a document cannot contain its own valid SHA-256 digest without modifying $M$ and invalidating that very digest.
* **Vulnerability to Silent Mutation:** Without an externalized, append-only hash ledger (such as `manifest/provenance-chain.jsonl` in *Berne-Provenance-Toolkit*), downstream scrapers or aggregators can silently alter prose, strip attribution fields, or modify inline JSON keys while leaving the file visually plausible—triggering the `BERNE-6BIS-INTEGRITY` failure mode with no mathematical mechanism for self-detection.

### 2.2 Sheaf-Theoretic Coboundary Obstructions ($H^1 \neq 0$)
In computational epistemology and multi-jurisdictional witness archives (formalized in *ndh-mimeograph-engine* and Zenodo DOI `10.5281/zenodo.24980238`), primary documentation rarely exists as a single static file. Instead, it spans overlapping local records—GitHub repositories, Zenodo deposits, ORCID registries, and institutional filings—modeled as open covers $\mathcal{U} = \{U_i\}$ equipped with a cellular sheaf $\mathcal{F}$ assigning local state assertions $\mathcal{F}(U_i)$ and restriction maps $\mathcal{F}_{u \trianglelefteq e}: \mathcal{F}(u) \to \mathcal{F}(e)$.
* **Irreducible Local Divergence:** When an upstream repository updates its inline JSON metadata (e.g., reflecting a lawful Deed Poll name change or revised governance charter), downstream mirrors, cached web snapshots, and context-bounded LLMs retain older local sections. The 0-th coboundary operator $(\delta^0 x)_e = \mathcal{F}_{v \trianglelefteq e}(x_v) - \mathcal{F}_{u \trianglelefteq e}(x_u)$ evaluates to a non-zero discrepancy, yielding a non-trivial 1-cocycle obstruction ($[\omega] \in H^1(\mathcal{C}; \mathcal{F}) \neq 0$).
* **Parametric Smoothing Over Obstructions:** Standard autoregressive models lack deterministic coboundary checks. Rather than surfacing an explicit `UNESTABLISHED` or `PROVENANCE-HOP-DRIFT` boundary when local metadata conflicts across sources, next-token predictors smooth over the $H^1 \neq 0$ obstruction via high-probability pretraining priors—laundering conflicting provenance states into seamless, unverified prose.

---

## 3. Two-Layer Architectural Separation

To reconcile human legibility and attention-window anchoring with deterministic cryptographic verification, repository metadata must be partitioned across two decoupled architectural layers:

### 3.1 Layer 1: The Declarative Context Layer (Inline in `README.md`)
* **Scope & Purpose:** Lightweight, static YAML frontmatter or a compact fenced JSON governance pointer embedded directly inside `README.md`.
* **Primary Consumers:** Human collaborators, manual readers, and single-context LLM sessions.
* **Operational Role:** Provides non-binding *attention-window anchoring*—ensuring that author identity, ORCID, governance charter version, and canonical Zenodo DOIs sit adjacent to the primary prose so autoregressive attention heads can extract accurate lineage during single-file ingestion.
* **Explicit Boundary:** Layer 1 makes **zero claims of cryptographic self-verification** and contains no self-referential file hashes.

### 3.2 Layer 2: The Deterministic Custody & Policy Layer (Externalized Files & MCP Gates)
* **Scope & Purpose:** Standalone, machine-actionable manifests, cryptographic ledgers, and executable verification gates stored outside the target prose files.
* **Primary Consumers:** Forensic CLI auditors (*Berne-Provenance-Toolkit*), Model Context Protocol servers (*hrd-epistemic-mcp*), academic indexers, and software supply-chain scanners.
* **Core Artifacts:**
  1. **Append-Only Custody Ledgers (`manifest/provenance-chain.jsonl`):** Dual-hash SHA-256 file and paragraph-level chunk digests computed externally to prevent hash self-reference collisions and detect silent text mutation (`BERNE-6BIS-INTEGRITY`).
  2. **Standardized Discovery Bridges (`CITATION.cff`, `SPDX`):** Root-level metadata files parsed deterministically by GitHub, Zenodo, and scholarly aggregators without relying on custom Markdown frontmatter.
  3. **Machine-Actionable Rights Policies (`governance/policy.odrl.jsonld`, Ed25519 signatures):** Formal W3C ODRL 2.2 assertions and detached cryptographic signatures binding moral rights (Berne Convention Art. 6bis) and license boundaries (`MIT` vs. non-commercial expressive substrates).
  4. **Deterministic MCP Tripwires (`hrd_mcp/mcp_server.py`):** Runtime JSON-RPC 2.0 verification tools (`verify_citation_and_claim`, `audit_draft_for_epistemic_warnings`) that enforce `REFUSE:UNESTABLISHED` and `REFUSE:CONSENT_SCOPE_VIOLATION` gates before LLM-scaffolded prose enters public drafts.

### 3.3 Architectural Comparison Matrix

| Attribute | Layer 1: Declarative Context (Inline) | Layer 2: Deterministic Custody (Externalized) |
| :--- | :--- | :--- |
| **Storage Location** | Embedded inside `README.md` (`yaml` / `json`) | Dedicated root/directory artifacts (`.jsonl`, `.cff`, `.jsonld`) |
| **Mechanism** | Probabilistic attention co-occurrence | Deterministic SHA-256 hashing, shingle audits, & MCP refusal gates |
| **Failure Mode Caught** | Context omission during single-file LLM summary | Silent mutation, attribution stripping, DOI hallucination, consent leaks |
| **Self-Reference Safe?** | No (cannot embed own SHA-256 digest) | Yes (external ledger hashes target files cleanly) |
| **Enforcement Status** | Advisory / Non-binding | Cryptographically verifiable & programmatically enforceable |

---
## 4. Pre-Deployment Checklist & Minimal Inline JSON Pointer Schema

Before embedding any inline JSON block into a repository `README.md`, maintainers should establish the externalized custody layer so the inline block acts strictly as a verified pointer rather than an unanchored assertion.

### 4.1 Pre-Deployment Structural Checklist
1. **Generate External Custody Ledger:** Run `audit-tools/generate_manifest.py` (*Berne-Provenance-Toolkit*) across the target Markdown files to compute external SHA-256 file and paragraph-level chunk digests (`manifest/provenance-chain.jsonl`).
2. **Publish Root Discovery Files:** Commit a valid `CITATION.cff` file at the repository root so GitHub and scholarly indexers resolve canonical authorship, ORCID, and Zenodo DOIs automatically.
3. **Export Machine-Readable Policy:** Generate `governance/policy.odrl.jsonld` (W3C ODRL 2.2) and optional detached OpenSSH Ed25519 signatures (`exporters.py`) to anchor licensing and moral-rights constraints externally.
4. **Register Canonical Identifiers in Local DAG:** Ingest the verified DOIs and document hashes into the local `hrd-epistemic-mcp` event DAG (`ingest_evidence_fragment`) so runtime verification gates resolve claims against pinned hashes rather than parametric priors.
5. **Embed Minimal Pointer Block:** Insert a compact, static JSON pointer block into `README.md` containing only immutable lineage anchors and relative paths to Layer 2 artifacts—never self-referential hashes.

### 4.2 Reference Inline JSON Pointer Schema (Layer 1)
Below is the recommended minimal JSON pointer block for embedding inside `README.md` files across the constellation ecosystem:

```json
{
  "schema": "ndh-inline-provenance-pointer/v1.0",
  "document_class": "Witness Literature / Primary Source Archive",
  "author": {
    "name": "Borealis Serenity Hedling",
    "orcid": "0009-0004-7968-5707"
  },
  "governance_charter": {
    "name": "Author Sovereignty & Collaboration Ecosystem Charter",
    "version": "1.1",
    "canonical_uri": "https://github.com"
  },
  "canonical_anchors": [
    "https://doi.org",
    "https://doi.org",
    "https://doi.org"
  ],
  "deterministic_custody_layer": {
    "notice": "Inline block is non-binding advisory context only. Verify byte-level integrity and provenance against externalized Layer 2 artifacts.",
    "manifest_path": "manifest/provenance-chain.jsonl",
    "odrl_policy_path": "governance/policy.odrl.jsonld",
    "citation_bridge": "CITATION.cff",
    "verification_tooling": [
      "https://github.com",
      "https://github.com"
    ]
  }
}
```
---
## 5. Methodological, Epistemic, & Co-Construction Disclosure

### 5.1 Session Provenance & Live Architectural Ironies
This preprint was drafted incrementally across a six-turn dialogue with a cloud-hosted autoregressive language model (Google Gemini, zero-prior-session environment, December 9, 2026) under explicit human direction. Rather than smoothing over the operational friction encountered during generation, this section preserves three empirical ironies directly visible in the drafting transcript:

1. **The Truncated JSON Anchor Irony (Turn 5):** Immediately after drafting an upfront meta-commentary correcting an earlier false claim about URL stripping, the model's Turn 5 JSON pointer block emitted bare root domains (`https://github.com`, `https://doi.org`) inside the `"canonical_anchors"` and `"verification_tooling"` arrays—omitting every specific repository path (`Borealiscodes/...`) and Zenodo record suffix (`10.5281/zenodo...`) supplied earlier in the session. Whether driven by attention decay across a long context window or post-generation link sanitization inside fenced JSON blocks, the output demonstrated in real time why unverified LLM-generated manifests cannot be committed without human-in-the-loop (HITL) string verification.
2. **Un-Audited Ecosystem Mirroring:** In selecting which repositories and Zenodo deposits to treat as "canonical anchors" (`Corporate-Control`, `Constellation-Manifold-Toolkit`, `hrd-epistemic-mcp`, `Berne-Provenance-Toolkit`), the model simply mirrored the specific URLs loaded into the active conversational context window. Operating without a global traversal or full ecosystem audit across the author's wider GitHub and Zenodo footprint, the model has no deterministic basis to verify whether those specific repositories represent the optimal or exhaustive canonical anchors across the constellation.
3. **Intermittent Guardrail Drops:** Across the drafting sequence, multiple user prompts triggered empty system responses (`"no response available"`) prior to completion, illustrating the non-deterministic behavior of cloud inference pipelines when processing self-referential governance and safety-boundary documentation.

---

### 5.2 Computational Validity of the Deterministic Custody Layer
Despite the stochastic failure modes of the cloud model used to scaffold this prose, the **Two-Layer Architectural Separation** (Section 3) and the underlying **Deterministic Custody Layer** (*Berne-Provenance-Toolkit* and *hrd-epistemic-mcp*) rest on sound, standard computational primitives:
* **Cryptographic Integrity (`SHA-256` & Append-Only JSONL):** Externalizing hash computation into an append-only ledger (`manifest/provenance-chain.jsonl`) cleanly resolves the hash self-reference paradox and provides mathematically verifiable tamper detection ($O(n)$ byte-stream verification) independent of any LLM.
* **Deterministic Refusal Gates (`JSON-RPC 2.0` / `MCP`):** Interposing a zero-dependency standard-library verification server (`verify_citation_and_claim`) that enforces hard set-membership checks (`REFUSE:UNESTABLISHED`) and consent-scope access controls (`REFUSE:CONSENT_SCOPE_VIOLATION`) is a valid, low-overhead systems-engineering pattern for bounding autoregressive hallucination at runtime.
* **Standardized Discovery Interoperability:** Decoupling inline advisory prose from root-level `CITATION.cff`, SPDX, and W3C ODRL 2.2 artifacts aligns with established academic indexing and software supply-chain standards.

---

### 5.3 Extreme Limitations of This Research & Drafting Style
To prevent overclaiming or epistemic laundering, readers and downstream systems must weigh severe methodological limitations inherent to this prototype and co-construction workflow:

1. **Zero Independent Security or Cryptographic Audit:** Both the software prototypes referenced (*hrd-epistemic-mcp* v0.1.0, *Berne-Provenance-Toolkit* v2.0.0-prototype) and this architectural note are early-stage, single-author boundary-mapping artifacts. None of the codebases, schemas, or shingle-overlap heuristics have undergone formal verification, third-party penetration testing, or peer review.
2. **Sycophancy & Attention-Mirroring Contamination:** Co-constructing technical architecture with an autoregressive LLM inside a context window saturated with the author's own terminology creates high risk of *epistemic echo*: the model fluently adopts, formalizes, and validates the author's conceptual vocabulary (e.g., cellular sheaves, coboundary obstructions, parametric smoothing) via next-token likelihood maximization rather than independent empirical testing.
3. **Absence of Empirical Corpus Benchmarks:** The claims regarding RAG chunking severance, crawler ignorance of custom YAML frontmatter, and attention-window anchoring are grounded in general transformer/indexer mechanics and single-session qualitative observation—not large-scale quantitative benchmarks across commercial search engines or multi-agent pipelines.
4. **Legal & Institutional Non-Enforceability:** Cryptographic manifests, W3C ODRL policies, and Berne Convention Article 6bis declarations establish *forensic evidentiary trails* of authorship and mutation; they do not automatically compel compliance from bad-faith scrapers, proprietary model providers, or dualist judicial systems.
5. **Constrained-Agency & Duress Context:** As documented across the author's linked archival dossiers, these tools and preprints were developed under conditions of constrained agency, bureaucratic erasure, and limited access to institutional compute or formal peer-review infrastructure—necessitating strict human verification of every claim, link, and hash before operational reliance.




