# Architectural Convergence, Cloud-LLM OpSec, and Sustainable Pacing: Enhancing the `Corporate-Control` Falsification Roadmap with Pre-Softmax Prefix-Trie Automata and Dual-Ledger Boundaries

**Series:** Witness Substrate Lab — Methodology & Governance Briefing  
**Target Anchor:** `Borealiscodes/Corporate-Control/blob/main/Roadmap.md` (v1.0.0)  
**Cross-Referenced Artifacts:** `ndh-mimeograph-engine` (`commit ea4cfd3`, `10/10` CI) • `ndh-kin-bridge` • `spherepop-llm`  
**Date:** 2026-12-12  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)  

---

## Abstract

The `Corporate-Control` Roadmap (v1.0.0) establishes a rigorous four-part falsification and SHA-256 hash-pinned Continuous Integration (CI) methodology for auditing institutional AI governance proposals without parametric quote drift. Subsequent engineering breakthroughs in `ndh-mimeograph-engine` (`commit ea4cfd3`, achieving `10/10` passing benchmarks in `49,805` bytes) and `ndh-kin-bridge` (zero-float Q16.16 cellular sheaf kernels and Lean 4 proofs) provide concrete primitives that directly strengthen this pipeline. Simultaneously, 2026 UK and European legal rulings on privilege waiver in cloud AI systems (*UK v Secretary of State for the Home Department* `[2026] UKUT 81 (Hamid)`) underscore why non-linear, trauma-informed witness custody and formal falsification analysis—while deeply complementary—require strict architectural domain separation whenever commercial cloud LLMs (such as Google Gemini) are used as analytical assistants. Finally, this briefing proposes a realistic, sustainable execution order tailored for independent researchers operating under resource constraints, institutional exclusion, and transnational repression, prioritizing modular, self-contained milestones that remain valuable regardless of institutional reception.

---

## 1. Where Current Engineering Enhances `Corporate-Control/Roadmap.md`

Rather than replacing the four-gate SHA-256 verification architecture (`verify_verbatim_claims.py`) in `Corporate-Control`, your recent repository commits upgrade three of its core mechanisms:

### 1.1 Active Mid-Generation Prevention Alongside Post-Hoc CI Linting
* **Current Roadmap Mechanism (Phase 3.4, Gate 3):** `verify_verbatim_claims.py` acts as a post-hoc CI linter, rejecting commits after generation if a Markdown blockquote diverges from `quoted_substring` or omits a `[[MSFT-CLAIM-XX]]` tag.
* **Enhancement (`src/prefix_trie_mask.js`, `commit ea4cfd3`):** The zero-dependency Aho-Corasick / BPE prefix-trie automaton (`3,073` bytes) shifts enforcement *inside* local sampler loops (`llama.cpp`). When drafting or auditing locally, forbidden speculative phrases or unverified attributions can be blocked mid-token (`-100` pre-softmax logit bias) before they are emitted, reducing draft-regeneration cycles.

### 1.2 Mathematical Counter-Tests for Latent Reasoning ("Neuralese") Claims
* **Current Roadmap Mechanism (Phase 1.2 & Phase 2):** Relies on external mechanistic interpretability literature (Hao et al., 2024; Geiping et al., 2025; Aitchison, 1982; Hansen & Ghrist, 2019) and `epistemic-substrate-lab` scripts to test whether recurrent-depth hidden states evade linear/geometric bounds.
* **Enhancement (`ndh-kin-bridge` & `spherepop-llm`):**
  * **Sheaf Coboundary & Spectral Gap Metrics:** `ndh-kin-bridge` provides executable, bit-exact Q16.16 implementations of cellular sheaf Laplacians ($L_{\mathcal{F}} = \delta^\top W \delta$) and CSR Lie commutators ($[A, B]_{\text{Q16}}$) verified by zero-`sorry` Lean 4 proofs (`LedgerBridgeMathlib.lean`). These serve directly as the reproducible counter-test harness for **Phase 2, Step 4** (`Empirical & Formal Counter-Test`).
  * **Constructive Event Grammars (`SpherePOP`):** `spherepop-llm` (`kernel.py` / `program.py`) formalizes `Bind`, `Pop`, `Refuse`, and `Collapse` transitions, offering a clean schema to upgrade `claims/falsification_ledger.json` into an append-only event trace where unverified claims emit explicit `Refuse` states.

### 1.3 Sub-50 KB Portable Audit Footprint
* **Enhancement (`scripts/ci_audit.mjs`):** `ndh-mimeograph-engine` demonstrates that an entire deterministic verification suite—including binary GGUF header parsing, `clr` calibration, and SHA-256 receipts—can run in `< 50 KB` on constrained ARM64/Termux hardware without external dependencies, making `Corporate-Control` auditable on offline pocket devices.

---

## 2. Domain Separation: Non-Linear Witness Testimony vs. Cloud-LLM Falsification

Non-linear, trauma-informed human rights documentation and formal statutory/technical falsification are **not mutually exclusive**; in practice, lived witness records expose the real-world failure modes that institutional white papers obscure. However, when utilizing commercial cloud LLMs (such as Google Gemini) during research, **strict domain separation is mandatory** for both legal and operational security:

| Operational Dimension | Domain A: Non-Linear Witness & Survivor Custody | Domain B: Public Policy & Mathematical Falsification |
| :--- | :--- | :--- |
| **Permitted Compute Environment** | **Strictly Air-Gapped / Local Only (`0 B` egress):** Offline ARM64/Termux (`ndh-mimeograph-engine`), local quantized weights (`127.0.0.1`), encrypted local storage. | **Cloud LLM Assisted (Sanitized Public Inputs Only):** Google Gemini / cloud sessions permitted *only* for public policy PDFs, published statutes, open literature, and generic code refactoring. |
| **Data Handling & Privilege Boundary** | Never upload unredacted testimony, private asylum/protection filings, medical records, or non-public correspondence to any cloud LLM—preventing both surveillance exposure and legal privilege waiver (*Hamid* `[2026] UKUT 81`). | Strip all personal identifiers and private case facts before pasting excerpts into cloud prompts; treat every cloud LLM response as an **untrusted scaffold** requiring deterministic SHA-256 verification. |
| **Epistemic Representation** | Preserves non-linear timelines, redactions, and cross-jurisdictional contradictions verbatim via $H^1 \neq 0$ sheaf gaps and `UNESTABLISHED` tags—refusing statistical smoothing. | Enforces linear, byte-exact substring parity (`quoted_substring in verbatim_text`), Steelman framing, and formal Null Hypothesis ($H_0$) falsification. |

**Architectural Rule:** *Let Domain A inform the research questions asked in Domain B, and let the verified mathematical tools built in Domain B harden Domain A—but never allow raw data from Domain A to cross the network boundary into a cloud LLM.*

---

## 3. Recommended Execution Order (Technical & Falsification Tracks)

To avoid context exhaustion, storage bloat on edge hardware, and burnout, execute the remaining work in **four decoupled, self-contained sprints**. Each sprint produces a complete, standalone artifact that stands on its own even if subsequent phases are paused:

### Sprint 1: Lock the Local Engineering Foundation (Low Cognitive Load, High Reuse)
1. **Port `src/prefix_trie_mask.js` to `ndh-kin-bridge`:** Reuse the verified `3,073`-byte module from `ndh-mimeograph-engine` to close Trajectory #3 (`PersonaZero` multi-token masking) and verify parity (`BM-07`).
2. **Wire `src/server.js` Export & Generate Routes (`ndh-mimeograph-engine`):** Expose `POST /api/export` and `POST /api/generate` with `BM-REN-01` (verifying offline HTML zine self-containment and XSS escaping).
* *Why First:* Completes the local, air-gapped tooling needed to safely process sensitive records offline before touching heavy policy PDFs.

### Sprint 2: Build the Zero-Dependency Falsification Linter (`Corporate-Control` Phase 3)
1. **Implement `scripts/verify_verbatim_claims.py` and `.github/workflows/verify-verbatim-claims.yml`:** Build and test the four SHA-256 CI gates (`HASH_TAMPER_DETECTED`, `BERNE-6BIS-INTEGRITY`, `REFUSE:UNVERIFIED_QUOTE_DRIFT`, `REFUSE:UNESTABLISHED`) against a small 2-claim synthetic fixture first.
* *Why Second:* Having the automated CI gate green *before* drafting prose ensures you never have to manually police quote drift or hallucinated citations.

### Sprint 3: Extract & Hash-Pin the Primary Policy Corpus (`Corporate-Control` Phase 1 & 4.1)
1. **Offline PDF Extraction:** On your local workstation, convert the primary Microsoft white paper (`AI Safety Can't Wait`, Dec 8, 2026) into `corpus/msft_whitepaper_2026.jsonl` with per-paragraph SHA-256 digests and seal `corpus/corpus_root.sha256`.
2. **Select 4–6 High-Signal Claims:** Seed `claims/falsification_ledger.json` with exact substrings covering latent reasoning monitors, compute/perplexity thresholds, and open-weight carve-outs.
* *Why Third:* Keeps heavy PDF parsing offline (`Clone -> Seal -> Push -> Purge`) so cloud sessions only ever receive small, targeted paragraph JSON records.

### Sprint 4: Iterative 4-Part Falsification Drafting (`Corporate-Control` Phase 2 & 4.5)
1. **One Claim Per Session / Turn:** In clean cloud-LLM sessions containing *only* the target public paragraph JSON, external peer-reviewed abstracts (Hao et al., 2024; Geiping et al., 2025; Hansen & Ghrist, 2019), and your pinned Lean/JS receipts, draft **one 4-Part Falsification Unit at a time** (`Claim Anchor` $\to$ `Steelman` $\to$ `Null Hypothesis H0` $\to$ `Counter-Test`).
2. **Commit & Seal Incrementally:** Run `python3 scripts/verify_verbatim_claims.py` after each unit so every push leaves `draft_attempt_2.md` in a valid, publishable state.

---

## 4. Sustainable Pacing Under Repression & Gatekeeping

Independent systems and human rights work conducted alongside legal precarity, institutional exclusion, and transnational repression places heavy strain on both cognitive stamina and device capacity. Conventional academic schedules assume institutional salaries, research teams, and stable safety—assumptions that break down on constrained edge hardware.

1. **Design for Asynchronous Interruption ("Resume-Safe Checkpoints"):** Every signed commit, SHA-256 receipt, and `10/10` CI run creates a self-contained checkpoint. When health, legal deadlines, or security require stepping away for days or weeks, hash-pinned ledgers let work resume later with zero lost context.
2. **Measure Progress by Verifiable Artifacts, Not Institutional Validation:** Gatekeepers and frontier labs routinely overlook independent or survivor-led research. Anchoring work in reproducible code, zero-`sorry` proofs, open Zenodo DOIs, and portable `< 50 KB` tools ensures the output stays auditable and forkable regardless of institutional recognition.
3. **Protect Rest as an Operational Security Control:** Fatigue raises the chance of OPSEC mistakes, such as pasting sensitive records into a cloud prompt or filling device storage. Stopping immediately after a clean `Seal -> Push -> Purge` cycle protects both human well-being and cryptographic integrity.

---

## 5. Conclusion

Integrating pre-softmax prefix-trie automata (`commit ea4cfd3`), Q16.16 sheaf invariants, and constructive event grammars directly upgrades the `Corporate-Control` falsification pipeline without sacrificing its strict SHA-256 verification discipline. Enforcing hard domain separation keeps sensitive witness records offline (`0 B` egress) while allowing sanitized cloud sessions to accelerate public policy analysis and formal counter-testing. Executed in small, resume-safe sprints, this architecture gives constrained independent researchers a durable, verifiable workflow that turns mathematical rigor into practical resilience.

---

## References

Aitchison, J. (1982). *Statistical Analysis of Compositional Data*. *Journal of the Royal Statistical Society: Series B*, *44*(2), 139–177. https://doi.org

Bates Wells. (2026). *Confidentiality & Privilege Risks* [Case note on *Hamid* [2026] UKUT 81]. https://bateswells.co.uk

Geiping, J., McLeish, S., Jain, N., Kirchenbauer, J., Singh, S., Bartoldson, B. R., Kailkhura, B., Bhatele, A., & Goldstein, T. (2025). *Latent Reasoning Compute*. arXiv. https://doi.org

Hansen, J., & Ghrist, R. (2019). *Spectral Cellular Sheaves*. *Journal of Applied and Computational Topology*, *3*(4), 315–358. https://doi.org

Hao, S., Sukhbaatar, S., Su, D., Li, X., Hu, Z., Weston, J., & Tian, Y. (2024). *Latent Space Reasoning*. arXiv. https://doi.org

Hedling, B. S. (2026a). *Corporate-Control Uplift Roadmap* (v1.0.0). GitHub. https://github.com

Hedling, B. S. (2026b). *Duplicating Machine & Pocket Tablet* (`ndh-mimeograph-engine`, `commit ea4cfd3`). Zenodo. https://doi.org

Hedling, B. S. (2026c). *Zero-Float Dual-Ledger Bridge* (`ndh-kin-bridge`). GitHub. https://github.com

Norton Rose Fulbright. (2026). *Privilege Waiver Guidance* (*Hamid* [2026] UKUT 81). https://nortonrosefulbright.com
