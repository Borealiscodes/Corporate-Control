---
title: "Roadmap: Uplifting Draft Attempt 2 via Primary-Source Grounding, Impartial Falsification, and SHA-256 CI Verification"
author: "Borealis Serenity Hedling"
orcid: "0009-0004-7968-5707"
date: "2026-12-09"
status: "Engineering & Research Uplift Roadmap (v1.0.0)"
license: "CC-BY-4.0"
lineage_anchors:
  - "https://github.com"
  - "https://github.com"
  - "https://github.com"
  - "https://github.com"
---

# Roadmap: Uplifting Draft Attempt 2 via Primary-Source Grounding, Impartial Falsification, and SHA-256 CI Verification

## Objective
To uplift **Draft Attempt 2** (*Sovereign Geometry vs. Institutional Gatekeeping*) from an AI-scaffolded working skeleton into a formally verified, peer-auditable preprint. This roadmap eliminates context-window inference and parametric quote drift by enforcing:
1. **Direct Primary-Source Ingestion** (raw policy PDFs, external peer-reviewed mechanistic interpretability literature, and pinned code artifacts).
2. **An Impartial 4-Part Falsification Framework** (Steelman + Null Hypothesis $H_0$ + Counter-Test) for every Microsoft claim.
3. **A Zero-Dependency SHA-256 GitHub CI Pipeline** that blocks any build containing unverified quotes, mutated substrings, or unanchored citations.

---

## Phase 1: Primary Source Ingestion Package (Zero-Inference Grounding)

To prevent model confabulation or reliance on secondary news summaries, start a fresh session and supply **only raw, un-summarized primary artifacts** across three categories:

### 1.1 Primary Policy Corpus
* **Artifact:** Microsoft Corporation (December 8, 2026), *AI Safety Can't Wait: A framework for bold action to protect the public* (complete 65-page PDF / raw extracted text).
* **Purpose:** Extract exact statutory definitions, proposed perplexity/FLOP threshold mechanics, cloud KYC obligations, and open-weight exemption carve-outs directly from the primary source rather than blog summaries or media articles.

### 1.2 External Peer-Reviewed Mechanistic Interpretability & Mathematical Literature
To ensure the paper's mathematical critique is grounded in established external consensus rather than relying solely on single-author repositories, supply the primary texts/theorems from:
* **Superposition & Sparse Autoencoders (SAEs):**
  * Bricken et al. (2023), *Towards Monosemanticity* (Anthropic).
  * Cunningham et al. (2023), *Sparse Autoencoders Find Highly Interpretable Features in Language Models*.
* **Linear Representation Hypothesis & Geometric Steering:**
  * Park et al. (2024), *The Linear Representation Hypothesis and the Geometry of Large Language Models*.
  * Zou et al. (2023), *Representation Engineering: A Top-Down Approach to AI Transparency*.
* **Latent / Recurrent-Depth Reasoning ("Neuralese" Mechanics):**
  * Hao et al. (2024), *Training Large Language Models to Reason in a Continuous Latent Space* (Coconut).
  * Geiping et al. (2025), *Scaling up Test-Time Compute with Latent Reasoning* (demonstrating that continuous hidden-state iteration is standard tensor computation rather than an autonomous language).
* **Compositional Data Analysis (Pre-Softmax Logit Geometry):**
  * Aitchison (1982), *The Statistical Analysis of Compositional Data* (formalizing the centered log-ratio $\text{clr}$ isometry mapping the open simplex to Euclidean space).
* **Cellular Sheaves & Spectral Topology:**
  * Hansen & Ghrist (2019), *Toward a Spectral Theory of Cellular Sheaves* (formalizing restriction maps, coboundary operators $\delta^0$, cohomology $H^1$, and Sheaf Laplacians).

### 1.3 Local Formal Verification & Code Artifacts
* **Artifacts:** Raw source files and exact Git commit hashes from `Borealiscodes/epistemic-substrate-lab` (`lean/EpistemicAudit.lean`, Julia $\text{clr}$ / sheaf integrators, and single-file Rust differential gate).
* **Purpose:** Ensure every mathematical formula, numerical tolerance ($\approx 10^{-15}$), and refusal gate name in the prose matches compiled, zero-`sorry` code byte-for-byte.

---

## Phase 2: Impartial Verbatim Falsification Framework

To evaluate Microsoft's claims rigorously without straw-manning or sycophantic bias, structure every analytical unit in Draft 2 using a standardized **4-Part Falsification Schema**:

1. **Verbatim Claim Anchor (`[[MSFT-CLAIM-XX]]`):**
   * Exact, unedited substring quoted directly from the Microsoft white paper, bound to its page number, paragraph index, and SHA-256 digest.
2. **Steelman / Charitable Engineering Reading:**
   * Articulate the strongest legitimate systems-engineering concern behind Microsoft's assertion (e.g., *replacing token-level Chain-of-Thought with recurrent-depth hidden states genuinely reduces the effectiveness of text-based output monitors*).
3. **Falsification Criterion (Null Hypothesis $H_0$):**
   * State the exact empirical or mathematical condition that would **validate Microsoft's position** and **falsify this paper's critique** (e.g., *$H_0$ is confirmed if continuous latent vectors in recurrent-depth models exhibit non-linear cryptographic obfuscation that cannot be linearly probed or bounded by pre-softmax $\text{clr}$ and sheaf coboundary invariants*).
4. **Empirical & Formal Counter-Test:**
   * Present reproducible evidence from external mechanistic interpretability literature and local Lean 4 / Julia / Rust benchmarks evaluating whether $H_0$ holds or fails.

---

## Phase 3: SHA-256 Hash-Pinned GitHub CI Verification Pipeline

Extend the forensic architecture of `Berne-Provenance-Toolkit` and `hrd-epistemic-mcp` to enforce a deterministic CI gate (`.github/workflows/verify-verbatim-claims.yml`) that rejects any commit where a claim is unanchored or mutated.

### 3.1 Repository Directory Structure
```text
├── corpus/
│   ├── msft_whitepaper_2026.pdf          # Raw primary PDF (or hash-pinned reference)
│   ├── msft_whitepaper_2026.jsonl        # Immutable paragraph-level SHA-256 ledger
│   └── corpus_root.sha256                # Root digest pinning the corpus ledger
├── claims/
│   └── falsification_ledger.json         # Registry mapping claim_id -> para_sha256 + exact substring
├── drafts/
│   └── draft_attempt_2.md                # Preprint manuscript with [[MSFT-CLAIM-XX]] tags
├── scripts/
│   └── verify_verbatim_claims.py         # Zero-dependency Python 3.11+ stdlib CI auditor
├── CITATION.cff                          # Pinned external DOIs and primary source metadata
└── .github/
    └── workflows/
        └── verify-verbatim-claims.yml    # Automated CI enforcement workflow
```

### 3.2 Canonical Paragraph Ledger (`corpus/msft_whitepaper_2026.jsonl`)
Split the extracted white paper text into immutable paragraph records with individual SHA-256 hashes:
```json
{
  "doc_id": "MSFT-ASCW-2026-12-08",
  "page": 14,
  "para_index": 3,
  "verbatim_text": "Exact paragraph text extracted from Microsoft's white paper...",
  "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
}
```

### 3.3 Claim-Binding Registry (`claims/falsification_ledger.json`)
Bind every analytical claim in the preprint to a specific paragraph hash and exact substring:
```json
{
  "claim_id": "MSFT-CLAIM-01",
  "target_doc_id": "MSFT-ASCW-2026-12-08",
  "target_para_sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "quoted_substring": "exact substring cited inside draft_attempt_2.md",
  "steelman_present": true,
  "null_hypothesis_defined": true,
  "falsification_status": "TESTED_AGAINST_PRIMARY"
}
```

### 3.4 Four Deterministic CI Audit Checks (`scripts/verify_verbatim_claims.py`)
On every `push` and `pull_request`, the Python stdlib verifier must execute four sequential gates and exit with code `1` on any failure:

1. **Gate 1 — Corpus Root Integrity (`HASH_TAMPER_DETECTED`):**
   * Recompute the SHA-256 digest of every line in `corpus/msft_whitepaper_2026.jsonl` and verify against `corpus/corpus_root.sha256`.
2. **Gate 2 — Substring Byte-Parity (`BERNE-6BIS-INTEGRITY`):**
   * Confirm that `quoted_substring` in `claims/falsification_ledger.json` exists as an exact, case-sensitive byte-for-byte substring (`quoted_substring in record["verbatim_text"]`) of the paragraph matching `target_para_sha256`.
3. **Gate 3 — Preprint Markdown Linter (`REFUSE:UNVERIFIED_QUOTE_DRIFT`):**
   * Parse `drafts/draft_attempt_2.md` for all blockquotes and `[[MSFT-CLAIM-XX]]` anchors. Fail the build if:
     * A blockquote attributing a claim to Microsoft lacks a registered `[[MSFT-CLAIM-XX]]` tag.
     * The rendered blockquote text diverges by even a single character from `quoted_substring`.
     * A claim section omits the required `Steelman`, `Null Hypothesis (H0)`, or `Counter-Test` subsections.
4. **Gate 4 — External Citation Pinning (`REFUSE:UNESTABLISHED`):**
   * Cross-check every inline citation (`(Aitchison, 1982)`, `(Park et al., 2024)`, `(Hao et al., 2024)`, etc.) against pinned DOIs/arXiv identifiers in `CITATION.cff`.

---

## Phase 4: Step-by-Step Execution Schedule

| Step | Environment | Action Item | Output Artifact |
| :--- | :--- | :--- | :--- |
| **1. Corpus Extraction** | Local Offline Workstation | Extract text from Microsoft's 65-page PDF, generate paragraph SHA-256 digests, and seal `corpus_root.sha256`. | `corpus/msft_whitepaper_2026.jsonl` |
| **2. CI Harness Setup** | Local Offline Workstation | Implement `verify_verbatim_claims.py` and `.github/workflows/verify-verbatim-claims.yml`; run negative tamper tests. | Passing CI test suite |
| **3. Claim Selection** | Local Offline Workstation | Select 6–8 core verbatim claims from `msft_whitepaper_2026.jsonl` covering latent reasoning, KYC, perplexity/FLOP caps, and open-weight exemptions. | Seed `claims/falsification_ledger.json` |
| **4. Clean LLM Session** | Fresh Zero-Prior Session | Upload *only* the target paragraphs from `msft_whitepaper_2026.jsonl` + external mech-interp abstracts + raw Lean/Julia/Rust snippets. | Zero-saturation context window |
| **5. Iterative Drafting** | Fresh Zero-Prior Session | Draft one **4-Part Falsification Unit** per turn with strict `[[MSFT-CLAIM-XX]]` markers and explicit LaTeX equations. | `drafts/draft_attempt_2.md` |
| **6. CI Audit & Deposit** | Local Workstation / GitHub | Run `python3 scripts/verify_verbatim_claims.py` locally, push to GitHub Actions, and archive verified build on Zenodo. | Hash-verified Preprint v2.0 |
