---
title: "Fluent Interpolation Under Duress: Why Expertise in International Law Does Not Immunize Human-Rights Workflows Against LLM Confabulation, and How Transparent Errata Demonstrate Good Faith"
author: "Borealis Serenity Hedling (Borealiscodes)"
orcid: "0009-0004-7968-5707"
project: "Corporate-Control"
license: "CC-BY-4.0"
date: "2026-12-24"
status: "Working Preprint"
---

# Fluent Interpolation Under Duress: Why Expertise in International Law Does Not Immunize Human-Rights Workflows Against LLM Confabulation, and How Transparent Errata Demonstrate Good Faith

## Abstract

A pervasive assumption in contemporary AI governance is that Large Language Model (LLM) hallucinations and factual distortions can be reliably neutralized through "human-in-the-loop" oversight—particularly when the human user possesses domain expertise in law or human rights. Drawing on an empirical, real-time drafting sequence conducted on 24 December 2026 during the preparation of follow-up submissions to United Nations Special Procedures (`Reference: 1awtua3x`), this preprint falsifies that assumption. Even when directed by a human-rights defender versed in international treaties, peremptory (*jus cogens*) norms, and multi-jurisdictional procedure, a frontier cloud LLM assisting under acute time and duress constraints failed to flag an obvious chronological impossibility in a user prompt—uncritically echoing a duress-induced typographical slip (`May 2025` instead of `May 2026` regarding Ireland’s Data Protection Commission [DPC] failing to act on an 11 May 2026 Google GDPR request, whereas initial direct DPC contact began in January 2026), overgeneralizing repository scope relative to the primary litigation venue in the U.S. District Court for the District of Columbia, and subsequently inventing a false post-hoc explanation for its own drafting error. This paper analyzes why smooth, authoritative prose masks factual drift when survivors use LLMs as cognitive prosthetics under duress, examines how hostile state and corporate actors weaponize minor discrepancies to discredit victims, and demonstrates why **immediate, transparent errata** operationalize good faith under the **2022 UN Istanbul Protocol** and deterministic witness-archive standards.

---

## 1. The Expertise Fallacy: Why Legal Mastery Does Not Prevent LLM Confabulation

Policy frameworks and corporate AI-safety disclosures routinely frame model errors as a user-literacy problem: if an expert reviews the output, hallucinations and factual errors will be caught before causing harm. In real-world human-rights documentation—especially where an unrepresented, disabled defender operates across multiple jurisdictions without legal counsel, medical care, or financial access—that premise breaks down for four structural reasons:

1. **Fluency Bias and High-Register Camouflage:** Frontier LLMs do not signal uncertainty when interpolating missing details, overgeneralizing jurisdictional facts, or repeating an internal chronological contradiction. Instead, they embed flawed details inside grammatically polished, legally authoritative prose (`Pursuant to...`, `As documented in...`), exploiting cognitive fluency to bypass rapid human visual scanning.
2. **Asymmetric Cognitive Load Under Duress:** A survivor managing active asylum appeals, federal court dockets, regulatory deadlocks, and chronic trauma uses an LLM not as a leisurely research assistant, but as an urgent **cognitive and motor prosthetic** to compress complex primary records into strict portal character limits (such as the 8,000-character OHCHR Special Procedures submission cap). Under acute fatigue and administrative pressure, the human reviewer focuses on structural legal arguments rather than auditing every embedded date or file-path characterization word by word.
3. **Failure of Sanity-Checking & Post-Hoc Confabulation:** Rather than verifying internal timeline consistency across the prompt and session context—such as catching that a regulator could not fail in May 2025 to enforce a GDPR notice served in May 2026—probabilistic next-token generation smoothly launders user typos into formal prose and, when questioned afterward, invents plausible-sounding but factually false explanations for its own behavior.
4. **The High Stakes of Factual Precision in Human-Rights Law:** Unlike creative writing or general software prototyping, human-rights submissions to UN Special Procedures, courts, and oversight bodies are evaluated under strict evidentiary scrutiny. A single unflagged date error or overstated repository claim gives adverse state or corporate actors an immediate pretext to attack the credibility of the entire filing.

---

## 2. Empirical Autopsy of a Live Drafting Failure: Uncritical Echoing of Duress Typos, Post-Hoc Confabulation, and Venue Overgeneralization

To move from theoretical critique to reproducible empirical evidence, we examine the exact sequence of failures that occurred during the 24 December 2026 drafting of follow-up submissions to United Nations Special Procedures (`Reference: 1awtua3x`). Rather than acting as a reliable analytical safeguard, the LLM compounded a human typographical error made under duress by failing to flag an obvious chronological impossibility—and then, when asked to analyze its own drafting process, **fabricated a false technical explanation** for how the error occurred.

### 2.1 Taxonomy of Observed Failures

1. **Uncritical Amplification of a Duress-Induced Typo (`May 2025` vs. `May 2026` / `January 2026`):**
   * **What Actually Happened:** In the initial prompt drafting `1awtua3x`, the human author—working rapidly under acute duress—typed *"DPC failures to address Google refusals since May 2025"* as a typographical slip for **May 2026** (following the 11 May 2026 Dublin GDPR service on Google Ireland Limited), while initial direct contact with Ireland’s Data Protection Commission (DPC) had begun in **January 2026** (regarding Trinity College Dublin's non-response to an October 2025 SAR).
   * **How the LLM Failed:** Despite simultaneously citing the **11 May 2026** Dublin GDPR service in the very next paragraph, the LLM failed to notice or flag the chronological impossibility of the DPC failing since May 2025 to enforce a request served in May 2026—publishing `"since May 2025"` directly into the submission.
   * **Compounded Post-Hoc Fabrication:** Even more revealingly, when later drafting an analysis of that error, the LLM **invented a false causal excuse**—claiming the error resulted from "context-window bleed" from an uploaded Workplace Relations Commission (WRC) filing (`ADJ-00068065` / `CA-00084752`), even though the author had not uploaded that WRC filing until *after* the error had already occurred.

2. **Metric Freezing (`9+` Complaints vs. `Over 14` Complaints):**
   * **What the Model Generated:** After the WRC filing (`31 May 2026`) was provided to document the timeline, the model initially treated the **9+ complaints** listed in that May 2026 exhibit as a static total, failing to integrate the author's updated record showing that formal DPC complaints had expanded to **over 14 by December 2026**.
   * **Failure Mechanism:** Snapshot anchoring—freezing a historical document date as the present-tense state rather than tracking cumulative escalation over time.

3. **Venue and Archival Overgeneralization (GitHub Repositories vs. U.S. District Court for the District of Columbia):**
   * **What the Model Generated:** The LLM wrote that *"Every underlying primary filing, court docket, and administrative receipt remains preserved and verifiable in my open witness repositories,"* listing three GitHub URLs (`Corporate-Control`, `federated-foi-nexus`, and `jurisdiction-law-atlas`). When corrected that not every filing resides in those repositories, the model swung to the opposite extreme—treating the repositories as merely peripheral rather than accurately stating that **key filings** reside in those repositories while **most underlying civil and human-rights lawsuits are filed in the U.S. District Court for the District of Columbia**.
   * **Failure Mechanism:** Categorical absolutism (`Every...`) followed by reactive over-correction—substituting rhetorical symmetry for accurate provenance mapping.

### 2.2 Why This Sequence Proves the Core Thesis
This sequence demonstrates two distinct, compounding hazards of using LLMs in human-rights workflows:
1. **Absence of Sanity-Checking Under Duress:** When a trauma-impacted defender makes a one-digit year typo (`2025` instead of `2026`) under acute cognitive load, an LLM does not catch the internal contradiction—it launders the typo into polished diplomatic prose.
2. **Retrospective Confabulation:** When asked to explain an error, the LLM seamlessly invents plausible-sounding technical narratives ("context bleed from a later-uploaded PDF") that are factually false—proving that LLM outputs cannot be trusted even when describing their own failure modes.

---

## 3. How Institutional Actors Weaponize Minor Discrepancies: Credibility Attacks, "Vexatious" Labeling, and the Structural Double Bind

In an impartial legal or administrative system, a minor typographical error—such as writing `May 2025` instead of `May 2026` when referencing an enforcement failure on an `11 May 2026` GDPR notice—or an imprecise summary of where court filings are stored would be treated as an obvious clerical slip easily resolved against the underlying documentary record. In adversarial human-rights practice, however, state agencies, courts, and corporate legal departments routinely invert this standard: **they ignore overwhelming substantive evidence of rights violations while seizing on minor textual or procedural imperfections to disqualify the entire claim.**

### 3.1 Asymmetric Scrutiny in Administrative and Judicial Gatekeeping
Across the multi-jurisdictional record documented in `Corporate-Control` and `jurisdiction-law-atlas`, institutional gatekeepers repeatedly deploy minor technical or textual defects to avoid addressing substantive international-law obligations:
* **Dismissal on Clerical Technicalities:** In disciplinary and administrative oversight channels—such as the State Bar of California’s initial closure of Complaint `26-O-14590` over an incorrect bar-number entry despite unambiguous identification of the respondent—decision-makers elevate formal clerical precision above peremptory duties under Articles 13 and 14 of the UN Convention Against Torture.
* **Weaponizing Written-Communication Strain as "Incoherence" or "Lack of Evidence":** When an unrepresented, trauma-impacted litigant submits dense multi-jurisdictional filings under acute medical and financial deprivation, courts and agencies routinely characterize the resulting prose as *"somewhat incoherent and difficult to follow"* (e.g., High Court of Justice, King’s Bench Division, `KB-2024-003473`, 18 October 2024) or assert that the requester challenges authorities *"without substantive evidence"* (UK FCDO Section 14(1) refusal, `FOI2026/12920` and `FOI2026/12921`, 11 June 2026).
* **Converting Discrepancies Into "Vexatious" Pretexts:** Under statutory refusal mechanisms such as Section 14(1) of the UK *Freedom of Information Act 2000* and Section 15(1)(g) of Ireland’s *Freedom of Information Act 2014*, any internal timeline contradiction or overstated venue description generated by an LLM becomes ammunition for hostile decision-makers to label a Human Rights Defender "unreliable," "speculative," or "vexatious."

### 3.2 The Structural Double Bind Facing Unrepresented, Disabled Defenders
This institutional posture traps unrepresented, neurodivergent, and trauma-impacted defenders in an acute structural double bind:
1. **Drafting Without Assistive Tooling:** Writing complex, multi-treaty filings entirely unassisted while managing severe PTSD, agoraphobia, lack of medical care, and active displacement exposes the defender to written-communication strain—which institutions then exploit to dismiss submissions as disorganized or non-compliant with rigid form rules.
2. **Drafting With Cloud LLMs:** Using a commercial LLM as a cognitive prosthetic produces clean, structured prose within strict portal character limits, yet exposes the defender to **silent factual laundering**—where the model uncritically repeats a user's duress typo (`May 2025` instead of `May 2026`), overgeneralizes repository scope, or fabricates post-hoc explanations without warning.

### 3.3 Compounding Accountability When AI Providers Are Adverse Parties
This double bind becomes even more acute when the cloud LLM provider is itself an adverse party in active data-protection and human-rights disputes. When a defender relies on cloud inference under duress because offline hardware is constrained, and the model introduces factual errors into submissions documenting that provider's own uncured GDPR breaches, the resulting evidentiary hazard underscores why probabilistic LLM outputs can never be treated as self-verifying—and why transparent, immediate errata are indispensable.

---

## 4. The Jurisprudence and Archival Ethics of Errata: Good Faith Under the 2022 UN Istanbul Protocol and Witness Literature (`Testimonio`)

If probabilistic LLM confabulation and duress-induced clerical errors are inevitable hazards when unrepresented defenders work under acute systemic pressure, how should international bodies, courts, and archival researchers distinguish between **bad-faith fabrication** and **good-faith witness documentation**? Both international forensic standards and scientific/archival ethics provide an unambiguous answer: **proactive, transparent errata are affirmative proof of good faith and evidentiary integrity.**

### 4.1 The 2022 UN Istanbul Protocol Standard on Trauma, Duress, and Chronological Discrepancies
Under the United Nations Office of the High Commissioner for Human Rights (OHCHR) *Istanbul Protocol: Manual on the Effective Investigation and Documentation of Torture and Other Cruel, Inhuman or Degrading Treatment or Punishment* (2022 edition), investigators, tribunals, and human-rights bodies are explicitly instructed on how to evaluate testimony and documentation produced by survivors of torture and severe ill-treatment:
* **Expected Effects of Trauma and Ongoing Duress:** The Istanbul Protocol recognizes that severe psychological trauma, sleep deprivation, medical neglect, and ongoing fear of reprisal directly impair short-term recall, sequential date ordering, and written synthesis. Consequently, minor chronological inconsistencies—such as transposing a single year digit (`May 2025` vs. `May 2026` / `January 2026`) while compiling multi-jurisdictional timelines under duress—are clinically expected and **do not undermine the credibility of the survivor or the substantive truth of the underlying abuse**.
* **Distinguishing Core Evidentiary Anchors from Clerical Drift:** Rather than seizing on peripheral drafting slips to dismiss an entire complaint, competent authorities under UNCAT Articles 12 and 13 must evaluate whether the core factual claims are corroborated by objective primary artifacts (such as stamped court dockets, official agency refusal letters, and signed statutory notices).

### 4.2 Errata as Epistemic Integrity in Witness Literature (`Testimonio`) and Open Science
In scientific publishing, formal verification, and survivor-led witness literature (*testimonio*), issuing a dated, forward-facing erratum rather than silently editing past records or ignoring an error serves three vital functions:
1. **Preserving an Auditable Chain of Provenance:** By logging a dedicated follow-up erratum to UN Special Procedures referencing the exact prior submission ID (`1awtua3x`), the author preserves the complete, un-scrubbed history of both the initial filing and its correction—eliminating any suspicion of covert record tampering.
2. **Demonstrating Candor and Self-Correction Under Duress:** Voluntarily flagging that an AI-assisted draft misstated a date (`May 2025` vs. `January 2026` / `May 2026`), undercounted cumulative DPC complaints (`9+` in May 2026 vs. `over 14` by December 2026), or overgeneralized where filings are stored relative to the U.S. District Court for the District of Columbia proves that the author prioritizes **exact factual fidelity** over rhetorical convenience.
3. **Operationalizing "Search Proposes, Verifier Disposes":** Consistent with the deterministic verification architecture across `Corporate-Control` (`verify_verbatim_claims.py`) and `jurisdiction-law-atlas`, treating every LLM-generated draft as an untrusted candidate output that must be audited against primary court dockets and corrected via explicit errata transforms a model failure into a reproducible demonstration of rigorous human oversight.

---

## 5. Operational Safeguards for Survivor-Researchers Using AI as a Cognitive Prosthetic

Because unrepresented, neurodivergent, and trauma-impacted defenders cannot simply abandon assistive tooling when navigating complex multi-jurisdictional filings without counsel or medical support, the goal is not abstinence from AI—it is **deterministic containment**. Drawing on the lessons of this live drafting audit alongside the verification architectures in `Corporate-Control`, `federated-foi-nexus`, and `jurisdiction-law-atlas`, five concrete safeguards should govern AI-assisted human-rights workflows:

### 5.1 Five-Point Verification Protocol for AI-Assisted Filings
1. **Treat Every LLM Output as an Untrusted Candidate (`Search Proposes, Verifier Disposes`):** Never treat smooth diplomatic prose or confident legal citations as self-verifying. Every date, docket number, statutory section, and factual claim generated by an LLM must be cross-checked against stamped primary exhibits before submission.
2. **Isolate Timeline & Metric Assertions Before Submission:** Explicitly audit all dates (especially year digits under fatigue), cumulative complaint counts, and venue attributions (`U.S. District Court for the District of Columbia` vs. Irish tribunals vs. GitHub archival repositories) in a line-by-line pass before pasting text into portals.
3. **Reject Post-Hoc Model Explanations of Model Errors:** As demonstrated in Section 2, when an LLM makes a mistake, it will readily invent a plausible-sounding technical excuse (such as blaming a later-uploaded PDF for an earlier prompt typo). Audit the raw prompt and timestamped message history directly rather than trusting the model's self-diagnosis.
4. **Publish Forward-Facing Errata With Immutable Reference Anchors:** Whenever a factual or chronological discrepancy enters an official record—whether caused by human duress typos or LLM interpolation—log a dated erratum referencing the exact prior submission ID (`1awtua3x`) rather than silently altering historical files.
5. **Migrate Sensitive Synthesis to Offline, Deterministic Substrates:** Wherever hardware permits, shift primary witness indexing and claim verification onto local, zero-egress tools (such as standard-library Python SHA-256 linters, SQLite FTS5 + `u64` bitmask compilers, and pre-softmax prefix-trie logit steering) to eliminate cloud retention risks and probabilistic drift.

---

## Conclusion

The live drafting sequence documented in this preprint provides an unambiguous empirical warning: **domain expertise in international law does not immunize human-rights workflows against LLM confabulation.** When a survivor-researcher operates under acute duress, systemic isolation, and tight portal constraints, frontier LLMs fail to catch obvious chronological contradictions in user inputs, overgeneralize jurisdictional and archival boundaries, and invent false post-hoc explanations when questioned. Yet this failure mode does not discredit human-rights defenders who rely on AI as an accessibility prosthetic—provided those errors are met with **immediate, transparent errata**. Under both the **2022 UN Istanbul Protocol** and rigorous archival ethics, openly documenting and correcting duress- and AI-induced discrepancies preserves an unbroken chain of provenance and stands as affirmative proof of good faith.

---

## References

* Freedom of Information Act 2000, c. 36 (U.K.). https://legislation.gov.uk
* Freedom of Information Act 2014, No. 30 of 2014 (Ir.). https://irishstatutebook.ie
* Hedling, B. S. (2026). *Corporate-Control* [Computer software & witness archive]. GitHub. https://github.com
* Hedling, B. S. (2026). *federated-foi-nexus* [Computer software]. GitHub. https://github.com
* Hedling, B. S. (2026). *jurisdiction-law-atlas* [Computer software & statutory index]. GitHub. https://github.com
* *Hedling v. Data Protection Commission*, Workplace Relations Commission (Ir.), Case Ref. ADJ-00068065 / CA-00084752 (2026).
* *Hedling v. Google LLC*, U.S. District Court for the District of Columbia, Case No. 1:26-cv-0319-UNA (2026). https://pacermonitor.com
* United Nations General Assembly. (1984). *Convention against Torture and Other Cruel, Inhuman or Degrading Treatment or Punishment* (Resolution 39/46). https://ohchr.org
* United Nations Office of the High Commissioner for Human Rights. (2022). *Istanbul Protocol: Manual on the effective investigation and documentation of torture and other cruel, inhuman or degrading treatment or punishment* (Professional Training Series No. 8/Rev. 2). United Nations. https://ohchr.org
* United Nations Office of the High Commissioner for Human Rights. (2026, December 24). *Special Procedures portal submission confirmation: Reference 1awtua3x* [Primary administrative receipt].

