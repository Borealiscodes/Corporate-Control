# Public-Utility AI vs. Citizen-Sovereign Edge Architecture: Lessons from South Korea's "Everyone's AI" Rollout for Verifiable, Zero-Egress Civic Infrastructure

**Author:** Borealis Serenity Hedling (ORCID: 0009-0004-7968-5707)  
**Date:** December 18, 2026  
**Status:** Preprint Draft v0.1.0 (Comparative Policy & Systems Architecture)  
**Provenance & Drafting Disclosure:** This preprint was drafted with large language model (LLM) assistance (Google Gemini) under the author's architectural direction, using primary government press releases, official launch notices, and independent journalism verified in a zero-prior cross-check session. All analytical framing, comparative invariants, and final editorial sign-off remain solely with the human author.  It is not fully vetted or final.
**License:** CC-BY-4.0 (Prose & Analysis) / MIT (Referenced Edge Schemas)  

---

## Abstract

In December 2026, the Government of the Republic of Korea launched "Everyone's AI" ("AI for All" / *Modu-ui AI*), a state-backed, zero-fee national AI service delivered through domestic telecommunications and messaging platforms (SK Telecom, KT, and Kakao). By offering voice, SMS, television, and messaging interfaces alongside direct public-service execution, the initiative establishes a major international precedent for treating artificial intelligence as universal public infrastructure. However, cross-examining official Ministry of Science and ICT (MSIT) initiation notices against citizen-sovereign edge invariants (`FP_OPS = 0`, `0 B` cloud egress, and deterministic non-interpolation) reveals critical structural trade-offs. Specifically, MSIT's funding model explicitly encourages participating corporations to monetize citizen prompt logs collected during public-service delivery—creating surveillance, data-breach, and administrative-opacity risks. This preprint evaluates both the inclusive strengths and governance hazards of state-consortium public AI, proposing how deterministic rule bitmasks, explicit `UNESTABLISHED` uncertainty halts, and zero-egress edge capsules can uplift public-utility AI from centralized data collection into verifiable civic infrastructure.

---

## 1. Institutional Architecture of South Korea's "Everyone's AI"

Following its December 2019 *National Strategy for Artificial Intelligence* and the Ministry of Education's November 10, 2025 *Strategy for Cultivating Artificial Intelligence Talent*, the South Korean government moved to operationalize public-facing AI infrastructure in 2026:

1. **Program Initiation & Sovereign Model Quotas:** On July 13, 2026, MSIT (led by Deputy Prime Minister and Minister Bae Kyung-hoon) opened a one-month call for proposals managed alongside the National IT Industry Promotion Agency (NIPA, President Park Yun-kyu). To counter reliance on foreign platforms—which accounted for 23.45 million monthly active users for ChatGPT, 8.45 million for Gemini, and 2.41 million for Claude in April 2026—MSIT required selected consortia to build at least 50% of their service on domestically developed sovereign foundation models and at least 30% on domestic models from other Korean firms, leaving at most 20% for unsubsidized foreign models.
2. **Compute & Fiscal Backing:** MSIT allocated 512 NVIDIA B200 GPUs to support initial deployment in 2026 and budgeted 250 billion won (\$189 million) for 2027 operations, alongside a broader 550 trillion won (\$407.5 billion) regional data-center investment plan involving SK Group, GS Group, and Naver.
3. **Nationwide Rollout (December 15, 2026):** Announced on December 14, 2026, under President Lee Jae Myung's administration, the nationwide rollout launched on December 15, 2026, with a public trial running through December 30, 2026, across three specialized services:
   * **SK Telecom (`A.ll`):** Accessible via standard voice calls and SMS (`1532-1000`) without requiring a smartphone app, executing phone calls, KTX high-speed rail bookings, and official certificate retrieval after identity verification.
   * **KT (`EeumCube`):** Accessible via telephone (`100`), television, and mobile apps across seven daily-life domains, including welfare screening, finance, real estate, education, and public administration.
   * **Kakao (`Dr. TalkTalk`):** Embedded inside KakaoTalk to book KTX tickets, edit documents in the domestic Hangul word processor, issue official certificates, reserve public facilities, and notify citizens of personalized welfare benefits.

---

## 2. Public-Utility Strengths: Multi-Modal Universal Access

From an accessibility and digital-inclusion perspective, the South Korean rollout addresses three barriers common to commercial frontier AI:

* **Zero-Fee Removal of Subscription Tiering:** Eliminating usage caps and subscription paywalls prevents basic civic information retrieval from stratifying into a paid luxury good.
* **Non-Smartphone & Low-Friction Channels:** Delivering agentic services over landline/mobile voice calls, SMS, and television—paired with public AI classrooms for senior citizens and people with disabilities—reaches populations routinely excluded from app-store ecosystems.
* **Direct Civic Integration:** Connecting natural-language interfaces directly to official civil registries, public facility reservations, and benefit notifications reduces bureaucratic navigation friction for everyday tasks.

---

## 3. Structural & Governance Hazards in the State-Consortium Model

Auditing the official MSIT program specifications and independent technical assessments against human-rights and sovereign-edge benchmarks exposes four significant risks:

### 3.1 Commercial Monetization of Citizen Prompt Data
While state budgets subsidize baseline service delivery starting in 2027, MSIT's July 2026 initiation notice explicitly stipulates that participating private companies are expected to develop self-sustaining revenue models *"by utilizing user prompt data collected in the course of providing their services."* Funneling sensitive citizen queries regarding welfare eligibility, personal finance, healthcare, and civil certificates into corporate data pipelines converts public-service necessity into commercial behavioral surveillance.

### 3.2 Centralized Breach Surface
Concentrating identity-verified citizen transcripts inside major telecom and e-commerce conglomerates creates high-value targets for data exfiltration. Independent reporting on the December 2026 launch noted major recent security incidents across South Korean consumer platforms, including a breach at consortium operator SK Telecom affecting approximately 27 million SIM card records, alongside breaches at Coupang (over 30 million customers) and Lotte On (over 7 million members).

### 3.3 "Access Without Agency" in Administrative Decisions
As AI Art Forum chair Mika Noh observed regarding the rollout, *"access is not the same as agency."* When a probabilistic language model screens citizens for welfare eligibility or drafts administrative filings, opaque weights prevent citizens from inspecting why a benefit was denied, contesting errors, or reaching a human adjudicator.

### 3.4 Capability Overstatement vs. Independent Benchmarks
Although MSIT officials stated that the domestic services perform at roughly 90% of paid foreign rivals, independent evaluations by Artificial Analysis scored the underlying models between 8 and 11 on its intelligence index (compared to 65 for the top-ranked frontier model), with early trial users reporting failures on routine tasks.

---

## 4. Uplifting Public-Utility AI with Citizen-Sovereign Edge Primitives

To retain South Korea's inclusive public-access channels while eliminating data extraction and opaque administrative guesswork, public-utility AI can be uplifted using deterministic edge architecture developed across `ndh-mimeograph-engine-lite`, `zen-acoustic-thoughtboard`, and `Witness-Substrate-Lab`:

| Design Dimension | State-Consortium Public Utility ("Everyone's AI") | Citizen-Sovereign Edge Architecture (Proposed Uplift) |
| :--- | :--- | :--- |
| **Data Custody & Revenue** | Centralized corporate clouds; citizen prompt logs monetized for operator revenue. | **Zero-Egress Local Custody (`0 B` egress):** Statutory queries processed locally or in ephemeral memory without behavioral logging. |
| **Administrative & Welfare Logic** | Probabilistic neural chatbots advising on benefits without formal audit trails. | **Deterministic Rule Bitmasks (`checkpoint_eval_u32`):** Welfare eligibility evaluated via transparent, versioned integer rules (`FP_OPS = 0`). |
| **Uncertainty & Missing Records** | Fluent neural completion prone to smoothing over statutory gaps. | **Hard `[UNESTABLISHED]` Halts:** Any claim lacking verified statutory or documentary entailment halts rather than guessing. |
| **Compute Footprint** | Heavy GPU clusters (512 B200 GPUs) requiring continuous network connectivity. | **Tiered Edge Execution:** `< 150 KB` Rust/WASM Snap-Circuits or `12.80x` compressed ternary `.m8` weights (`~40 MB`) runnable on low-cost mobile devices. |
| **Governance Boundary** | User-authorized agent execution (payments, certificates) inside telecom apps. | **Strict Non-Activation (`advisory_only: true`):** Software prepares verifiable receipts; humans retain exclusive execution authority. |

### Three Concrete Design Recommendations for Public AI Systems
1. **Prohibit Prompt Monetization in Public Infrastructure:** Publicly funded civic agents must operate under strict zero-retention, zero-training covenants rather than cross-subsidizing operations through citizen prompt harvesting.
2. **Replace Neural Guessing with Deterministic Statutory Gates:** For high-stakes domains (welfare, legal certificates, healthcare), pair natural-language voice/SMS frontends with deterministic rule engines (`Q16.16` / `u32` bitmasks) that emit verifiable citations and halt with `UNESTABLISHED` whenever statutory criteria are ambiguous.
3. **Publish Lightweight Edge Capsules Alongside Cloud Endpoints:** Governments funding sovereign AI should release compact, auditable open-weight or ternary-quantized capsules (`< 50 MB`) alongside server APIs so citizens, journalists, and disability advocates can run civic tools offline without surveillance.

---

## 5. Methodological Limitations & Provenance Note

* **Source Scope:** Analysis of South Korea's "Everyone's AI" program is bounded strictly to official English-language releases from MSIT, Korea.net, and the Ministry of Education, alongside the December 17, 2026 Al Jazeera English report. Internal technical specifications of `A.ll`, `EeumCube`, and `Dr. TalkTalk` beyond public disclosures were not inspected.
* **LLM Assistance Attribution:** In accordance with transparent scholarly provenance standards, this manuscript was drafted with assistance from Google Gemini to structure comparative tables and synthesize verified primary-source citations provided by the author.

---

## 6. Primary Sources

* **MSIT Program Notice (July 2026):** Official call for proposals for the sovereign AI public service initiative, detailing the 50%/30% domestic model quotas, 512 B200 GPUs, and prompt-data revenue provisions ([msit.go.kr, Notice nttSeqNo=1285](https://msit.go.kr)).
* **Korea.net Launch Report (December 15, 2026):** Official government announcement of the nationwide "Everyone's AI" rollout across SK Telecom (`A.ll`), KT (`EeumCube`), and Kakao (`Dr. TalkTalk`) ([korea.net, Article 304649](https://korea.net)).
* **MSIT National AI Strategy (December 17, 2019):** Foundational 2030 national AI roadmap ([msit.go.kr, Policy nttSeqNo=9](https://msit.go.kr)).
* **Ministry of Education Talent Strategy (November 10, 2025):** National plan for cultivating AI literacy across all life stages ([moe.go.kr, Board 104821](https://moe.go.kr)).
* **Al Jazeera English Report (December 17, 2026):** Independent coverage of the rollout, Artificial Analysis benchmark scores, data-breach context, and policy commentary by Juho Kim and Mika Noh ([aljazeera.com](https://aljazeera.com)).
