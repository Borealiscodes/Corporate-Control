# Auditing Public-Utility AI Under South Korea’s Official Information Disclosure Act: Target Records Across MSIT, NIPA, and MOE, and Standing Barriers for Non-Resident Researchers

**Author:** Borealis Serenity Hedling (ORCID: 0009-0004-7968-5707)  
**Date:** December 18, 2026  
**Status:** Preprint Draft v0.1.0 (Follow-Up to *Public-Utility AI vs. Citizen-Sovereign Edge Architecture*)  
**Provenance & Drafting Disclosure:** This preprint was drafted with large language model (LLM) assistance (Google Gemini) under the author's direction, building on primary Korean government notices (`msit.go.kr`, `korea.net`, `moe.go.kr`) and statutory baselines of the Republic of Korea's *Official Information Disclosure Act* (공공기관의 정보공개에 관한 법률). All legal framing, research questions, and final editorial decisions belong solely to the human author. *(Disclaimer: This document is an academic and policy research specification, not legal representation or formal legal advice.)* Not final or authoritative.
**License:** CC-BY-4.0  

---
### Meta-Note: Unauthenticated Public Disclosure Channels on `open.go.kr` and `ai4all.go.kr`

> **Editorial & Methodological Note (LLM-Assisted Synthesis):**  
> During final review of the portal interfaces for South Korea's Open Government Portal ([`open.go.kr`](http://open.go.kr)) and the official *Everyone's AI* hub ([`ai4all.go.kr`](http://ai4all.go.kr)), the drafting assistant surfaced an important operational distinction for non-resident researchers: while filing formal, binding statutory requests under Article 5 of the *Official Information Disclosure Act* requires domestic residency or real-name authentication, several substantive administrative records remain accessible **without login or residency verification**:
>
> * **Proactive & Original Records on `open.go.kr`:** The portal publicly indexes and exposes **`원문정보`** (*original approved agency documents*), **`기관장결재문서`** (*agency head-approved records*), **`정책실명제`** (*policy real-name accountability logs* tracking responsible officials), and **`사전정보`** (*proactive disclosure tables*, including operational expenses and overseas travel records).
> * **Public Governance Notices on `ai4all.go.kr`:** The official program site publishes its **`개인정보처리방침`** (*Privacy Policy* footer), consortium service overviews (`SKT · A.ll`, `카카오 · 톡톡박사`, `KT · 이음큐브`), and **`국민체험단`** (*Public Trial Group*) participation notices directly on its public pages.
>
> *Provenance Note:* This meta-note captures an analytical observation generated during LLM-assisted drafting (Google Gemini) and verified against the live portal navigation trees of `open.go.kr` and `ai4all.go.kr`.

## Abstract

When governments deploy AI agents as public infrastructure—as in South Korea’s December 2026 launch of "Everyone's AI" (*Modu-ui AI*)—democratic accountability depends on whether independent researchers can inspect procurement rules, data-retention boundaries, and algorithmic safeguards. This follow-up preprint specifies high-value Freedom of Information (FOI) inquiries across the **Ministry of Science and ICT (MSIT)**, the **National IT Industry Promotion Agency (NIPA)**, and the **Ministry of Education (MOE)** under South Korea’s *Official Information Disclosure Act* (enacted 1996, effective 1998). It then examines a critical structural barrier: because Article 5(2) of the Act restricts non-resident foreign nationals from filing direct requests through the Korea Open Government Portal (`open.go.kr`), international researchers face asymmetric visibility into state-subsidized AI systems. Finally, it outlines lawful cross-border research pathways—including proactive disclosure scraping, domestic academic partnerships, and comparative FOIA mirroring—to audit public AI governance without violating jurisdictional standing rules.

---

## 1. High-Value Information Requests Across MSIT, NIPA, and MOE

To evaluate whether public-utility AI protects citizen agency or externalizes data extraction onto telecom consortia, researchers with standing can target specific administrative records across the three primary agencies governing South Korea's AI initiatives:

### 1.1 Ministry of Science and ICT (MSIT)
* **Prompt-Data Monetization & Retention Terms:** Copies of binding data-governance clauses, privacy impact assessments (PIAs), and de-identification standards governing how consortium operators (SK Telecom, KT, Kakao) collect, retain, or monetize citizen prompt logs under the July 2026 *AI for All* solicitation (`nttSeqNo=1285`).
* **Sovereign Model Verification & Foreign Fallback Logs:** Evaluation rubrics and compliance audits verifying the mandatory **50% domestic sovereign model** and **30% third-party domestic model** thresholds, including criteria used to authorize unsubsidized foreign model fallbacks (up to 20%).
* **Administrative Error & Human Recourse Protocols:** Standard operating procedures (SOPs) and liability frameworks governing what happens when `A.ll`, `EeumCube`, or `Dr. TalkTalk` miscalculates welfare eligibility, issues erroneous official certificates, or executes unauthorized transactions.

### 1.2 National IT Industry Promotion Agency (NIPA)
* **Consortium Selection & Evaluation Scorecards:** De-identified evaluation committee scorecards, technical benchmark protocols, and comparative performance audits from the August 2026 selection process (`www.nipa.kr`), particularly addressing discrepancies between MSIT's ~90% capability estimate and independent external benchmarks.
* **512 NVIDIA B200 GPU Allocation & Telemetry Agreements:** Grant agreements and usage-monitoring reports detailing how state-provisioned B200 compute clusters are partitioned between public-service inference and private commercial model training.
* **Public Trial Feedback Synthesis (December 15–30, 2026):** Aggregated defect logs, bias reports, and accessibility audits compiled from the December 2026 public trial user group.

### 1.3 Ministry of Education (MOE)
* **AI Literacy Curricula & Vendor Neutrality (`Board 104821`):** Instructional syllabi, teacher-training guidelines, and procurement contracts under the November 10, 2025 *Strategy for Cultivating Artificial Intelligence Talent*, specifically examining whether public classrooms teach critical evaluation of LLM hallucinations and privacy risks or funnel students onto commercial platforms.
* **Student & Minor Data Protection Guardrails:** Technical specifications governing age verification, parental consent, and prohibition of student prompt harvesting when public-school or lifelong-learning programs integrate state-backed AI chatbots.
* **Disability & Senior Accessibility Standards:** Compliance checklists verifying screen-reader compatibility, plain-language fallbacks, and non-digital alternatives within MOE’s public AI education programs.

---

## 2. Anticipated Statutory Exemptions (Article 9 Friction)

Under **Article 9(1)** of the *Official Information Disclosure Act*, agencies must issue a decision within **10 days** (extendable once by up to **10 additional days**). However, requests targeting public-private AI consortia predictably collide with two statutory exemptions:

1. **Corporate Trade Secrets (`Article 9(1)(7)`):** Consortium operators (SK Telecom, KT, Kakao) routinely assert that model architectures, prompt-filtering weights, and commercial monetization formulas constitute proprietary business secrets whose disclosure would harm competitive standing. *Counter-argument under the Act:* Information necessary to protect life, health, or citizen property rights, or records revealing illegal/improper administrative acts, are statutorily carved out from trade-secret protection.
2. **Deliberative Process & Internal Review (`Article 9(1)(5)`):** Agencies may withhold ongoing evaluation notes during the December 2026 public trial phase. *Counter-argument:* Once an administrative decision (such as final consortium selection or post-trial service certification) is finalized, deliberative records generally lose exemption status.

---

## 3. Legal Restrictions on Non-Resident Independent Researchers

While South Korea enacted East Asia's first freedom-of-information statute, **Article 5** of the *Official Information Disclosure Act* establishes a strict territorial and identity boundary:

* **Citizen Standing (`Article 5(1)`):** All citizens of the Republic of Korea hold an unconditional right to request public information.
* **Foreign National Standing (`Article 5(2)` & Enforcement Decree Article 3):** Foreign nationals may file requests **only** if they meet specific domestic nexus criteria—such as holding a valid residence status/address inside South Korea, residing temporarily for academic/research purposes with verifiable local standing, or representing a corporation/organization registered in South Korea.
* **Practical Consequences for Remote International Auditors:**
  * **Authentication Barrier (`open.go.kr`):** Electronic filing via the Korea Open Government Portal requires Korean real-name identity verification (such as a Resident Registration Number, Alien Registration Card, or domestic accredited digital certificate). Independent researchers outside South Korea without domestic residency cannot authenticate or submit binding 10-day statutory requests directly.
  * **No Statutory Appeal Standing:** Without valid initial requester status under Article 5, a non-resident researcher cannot file a formal agency objection (`이의신청`, 30-day window), an administrative appeal (`행정심판`, 90-day window), or an Administrative Court lawsuit (`행정소송`).

---

## 4. Lawful Cross-Border Research & Audit Pathways

To study public-utility AI governance rigorously without misrepresenting standing or violating local laws, independent researchers outside South Korea can combine four compliant methodologies:

1. **Proactive Disclosure & Open-License Harvesting (`KOGL Type 1`):** Under the Act's proactive disclosure mandate and the *Korea Open Government License (KOGL Type 1)*—which explicitly governs MSIT press releases and policy notices—researchers worldwide may lawfully archive, translate, and analyze published budget tables, call-for-proposal PDFs, and legislative committee minutes without filing individual FOI requests.
2. **Collaborative Co-Filing with Domestic Universities or Civil Society:** Partnering with South Korean academic labs (e.g., computer science or law faculties), public-interest law centers, or domestic digital-rights NGOs enables legitimate Article 5 requests while keeping data analysis open and collaborative.
3. **Comparative FOIA Mirroring in Reciprocal Jurisdictions:** Requesting parallel records from agencies in jurisdictions with universal requester standing (such as U.S. FOIA requests to the Department of Commerce/BIS regarding export licenses for the **512 NVIDIA B200 GPUs** allocated to MSIT, or EU/member-state records on bilateral AI governance dialogues) illuminates the supply-chain side of sovereign AI without requiring Korean residency.
4. **Black-Box Behavioral & Specification Auditing (`Witness-Substrate-Lab` Protocol):** Applying deterministic recall tests, statutory-citation checks, and privacy-policy diffs against publicly accessible documentation to verify whether stated public-utility commitments match observable system behavior.

---

## 5. Summary Matrix: Target Records vs. Standing Strategy

| Target Agency | Priority Audit Artifact | Likely Exemption Hurdle | Non-Resident Research Pathway |
| :--- | :--- | :--- | :--- |
| **MSIT** | Prompt-data monetization & retention clauses (`ai4all.go.kr`) | `Art. 9(1)(7)` (Corporate trade secrets) | Analyze KOGL Type 1 solicitation PDFs + partner with domestic privacy NGOs for Article 5 filing. |
| **NIPA** | Consortium evaluation rubrics & Dec 2026 trial defect logs | `Art. 9(1)(5)` (Deliberative process) | Request post-trial finalized reports via domestic academic co-authors; mirror GPU export records via U.S. FOIA. |
| **MOE** | AI literacy curricula & minor data-protection rules | `Art. 9(1)(6)` (Personal privacy / school records) | Harvest published `Board 104821` curriculum guidelines and National Assembly education committee transcripts. |

---

## 6. Primary Sources & Statutory References

* **Official Information Disclosure Act (공공기관의 정보공개에 관한 법률):** Act No. 5242 (enacted Dec. 31, 1996, effective Jan. 1, 1998, as amended), Articles 5, 9, 11, 18–20; Korea Open Government Portal ([open.go.kr](http://open.go.kr)).
* **Everyone's AI Official Portal (`모두의 AI`):** Official service hub operated by the Ministry of Science and ICT (MSIT) and National IT Industry Promotion Agency (NIPA), covering SKT (`A.ll`), Kakao (`톡톡박사`), and KT (`이음큐브`) ([ai4all.go.kr](http://ai4all.go.kr)).
* **MSIT Program Initiation Notice (July 2026):** Call for proposals for the *AI for All Project*, detailing consortium model quotas, 512 B200 GPUs, and prompt-data revenue provisions (`msit.go.kr`, Notice `nttSeqNo=1285`).
* **Korea.net Launch Overview (December 15, 2026):** Official announcement of the nationwide *Everyone's AI* service (`korea.net`, Article `304649`).
* **Ministry of Education AI Talent Strategy (November 10, 2025):** National plan for cultivating AI literacy across all life stages (`moe.go.kr`, Board `104821`).
