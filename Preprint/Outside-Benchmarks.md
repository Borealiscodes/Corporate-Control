# Scale-Normalized Metric Magnitude and Geometric Provenance: External Empirical Falsification of Arbitrary Threshold Governance (`standardgalactic/corpus-engine` Commits `8888347` & `0b0b314`)

**Author:** Borealis Serenity Hedling with assistance from Google Gemini 
**In Dialogue with:** Flyxion 
**Series:** Witness Substrate Lab — External Source Synthesis & Roadmap Audit  
**Target Repository:** `Borealiscodes/Corporate-Control`  
**External Primary Artifacts:** `standardgalactic/corpus-engine` (`commits 8888347` & `0b0b314`, Dec 12, 2026)  
**Date:** 2026-12-12  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)  

---

## Abstract

A central pillar of institutional AI governance proposals—including Microsoft's December 8, 2026 white paper—is the reliance on fixed numerical thresholds (such as raw FLOP ceilings, perplexity cutoffs, or unnormalized embedding/metric distances) to classify model risk and enforce licensing regimes. Independent empirical results committed on December 12, 2026 in `standardgalactic/corpus-engine` (`commits 8888347` and `0b0b314`) evaluate Leinster–Cobbold similarity-sensitive diversity and metric-space magnitude across $1,414$ embedded manuscripts. These experiments demonstrate a **132-fold discrepancy** in diversity measurements across identical numerical bandwidths depending solely on whether representations are centered (`R2-centred`) or uncentered (`R1-original`), while proving that exact near-duplicate detection ($d \approx 1.11 \times 10^{-16}$) can be achieved without erasing textual provenance. This note maps these external results into the `Corporate-Control` falsification ledger and confirms that our current four-sprint engineering trajectory remains mathematically sound.

---

## 1. What `corpus-engine` (`8888347` & `0b0b314`) Falsifies as an External Source

### 1.1 Falsification of Unnormalized Threshold Governance ("The 132-Fold Bandwidth Illusion")
* **Institutional Claim Pattern:** Regulatory proposals routinely assume that fixed numerical thresholds (compute caps, raw distance metrics, or uncalibrated perplexity cutoffs) correspond to invariant, objective risk boundaries across architectures.
* **External Empirical Counter-Test (`commit 8888347`, `amendment-01-scale-normalization.md`):** Evaluating order-zero diversity ($q_0$) at an identical numerical bandwidth ($\lambda = 0.1$) across $1,414$ manuscripts yielded a **132-fold divergence** between uncentered (`R1-original`) and centered (`R2-centred`) representations because centering shifts median pairwise distance from $0.1895$ to $1.0163$. Normalizing bandwidths by **pairwise median distance** collapses this artificial discrepancy ($\rho = 0.999797$, $\text{MAE} = 0.008265$ between `R2-centred` and `R3-pca200`).
* **Convergence with Witness Substrate Lab:** This independently corroborates the Aitchison centered log-ratio ($\text{clr}(z) = z - \bar{z}$) findings in `epistemic-substrate-lab` and `ndh-mimeograph-engine`: uncentered coordinate metrics distort geometric scale and create arbitrary regulatory artifacts unless normalized prior to thresholding.

### 1.2 Geometric Near-Duplicate Isolation Without Provenance Erasure
* **Institutional Claim Pattern:** Centralized curation pipelines routinely deduplicate corpora silently, collapsing distinct drafts or versions into opaque training aggregates.
* **External Empirical Counter-Test (`commit 0b0b314`, `analyze_magnitude.py`):** By computing exact metric-space magnitude $M(X) = \sum_{i,j} (Z^{-1})_{ij}$ with similarity kernel $Z_{ij} = e^{-t d(x_i, x_j)}$ across a logarithmic scale sweep ($t \in [10^{-4}, 10]$), `corpus-engine` isolated an exact geometric near-duplicate pair (`index_a: 147`, `index_b: 152` at $d = 1.11 \times 10^{-16}$, collapsing to $0.0$ under PCA-200) while preserving both primary manuscripts and recording identity corrections separately (`amendment-01`: *"Geometric equivalence must remain distinct from textual identity, version relationships and intellectual equivalence"*).
* **Convergence with `WitnessLedger` ($H^1 \neq 0$):** Mirrors the non-interpolating custody invariant in `ndh-mimeograph-engine`, where conflicting or near-identical witness claims retain immutable individual hashes while their structural relationship is measured topologically.

---

## 2. Roadmap Assessment: Soundness & Targeted Adaptations

Reviewing `corpus-engine` (`8888347` / `0b0b314`) confirms that the current four-sprint `Corporate-Control` roadmap requires **no structural derailment**, alongside two lightweight adaptations:

1. **No Dense Matrix Inversion on Edge Hardware:** Computing exact $1,414 \times 1,414$ inverse similarity matrices (`analyze_magnitude.py`) requires dense floating-point linear algebra (`~63.6s` on desktop hardware). Edge workflows on ARM64/Termux (`ndh-mimeograph-engine` and `ndh-kin-bridge`) should remain strictly zero-float Q16.16 (`FP_OPS = 0`, `< 50 KB`), citing `corpus-engine@0b0b314` as an external desktop-scale verification benchmark rather than porting heavy dense solvers to mobile devices.
2. **Enforce Scale-Normalization Checks in Counter-Tests (`Sprint 4`):** Whenever evaluating Microsoft's proposed numerical thresholds in `draft_attempt_2.md`, explicitly test whether the metric is invariant under affine centering and median-distance normalization—flagging unnormalized cutoffs as mathematically ill-posed.

---

## 3. Conclusion

Independent empirical measurements in `standardgalactic/corpus-engine` (`commits 8888347` and `0b0b314`) provide rigorous external confirmation that unnormalized numerical thresholds produce severe scale distortions while provenance-preserving geometric diagnostics can audit large corpora transparently. Pinning these commits in `Corporate-Control/CITATION.cff` strengthens the external empirical base of our falsification pipeline while keeping active engineering focused on portable, zero-dependency edge tools.

---

## References

Flyxion. (2026a). *Protocol amendment 01: Distance-scale normalization* (`standardgalactic/corpus-engine`, Commit `8888347`) [Software & protocol]. GitHub. https://github.com

Flyxion. (2026b). *Add similarity-sensitive magnitude analysis and bandwidth sweep* (`standardgalactic/corpus-engine`, Commit `0b0b314`) [Software & experimental dataset]. GitHub. https://github.com

Hedling, B. S. (2026a). *Corporate-Control: Uplift roadmap via primary-source grounding and SHA-256 CI verification* (v1.0.0) [Software & roadmap]. GitHub. https://github.com/Borealiscodes/Corporate-Control

Hedling, B. S. (2026b). *Epistemic Substrate Lab (v1–v9.1): Zero-sorry Lean 4 proofs, zero-allocation Julia geometry, and Spherepop refusal* [Software & formal proofs]. GitHub. https://github.com

Leinster, T., & Cobbold, C. A. (2012). Measuring diversity: The importance of species similarity. *Ecology*, *93*(3), 477–489. https://doi.org

Leinster, T. (2013). The magnitude of metric spaces. *Documenta Mathematica*, *18*, 857–905. https://doi.org
