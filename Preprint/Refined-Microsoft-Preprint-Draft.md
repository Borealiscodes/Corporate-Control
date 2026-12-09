---
title: "Category Errors in Institutional AI Governance: Stateless Inference, Latent Geometry, and the Policy Conflation of 'AI Safety Can't Wait'"
author: "Borealis Serenity Hedling"
orcid: "0009-0004-7968-5707"
date: "2026-12-09"
status: "Working Preprint v0.1.0 (Turn 1 of 6)"
license: "CC-BY-4.0"
primary_subject:
  - "Smith, B. (2026, December 8). AI safety can't wait—We need bold action now to protect the public. Official Microsoft Blog."
lineage_anchors:
  - "https://github.com"
  - "https://github.com"
  - "https://github.com"
  - "https://github.com"
---

# Category Errors in Institutional AI Governance: Stateless Inference, Latent Geometry, and the Policy Conflation of "AI Safety Can't Wait"

## Abstract
In December 2026, Microsoft published its policy manifesto *AI Safety Can't Wait*, urging bipartisan legislation in early 2027 centered on statutory compute caps, pre-deployment government evaluations, and mandatory cloud-provider "Know Your Customer" (KYC) identity verification. While framed as an urgent response to frontier models "slipping beyond human control," a rigorous systems-engineering audit reveals that the framework relies on four foundational category errors: (1) conflating stateless autoregressive next-token predictors with stateful agentic software wrappers; (2) mischaracterizing continuous latent vector operations ("neuralese") as an unreadable machine language rather than auditable mathematical geometry; (3) oscillating between incompatible threat models of autonomous rogue agency and human dual-use cybercrime; and (4) applying physical containment regimes (nuclear fuel, biological pathogens, ICAO, and FATF) to general-purpose mathematical software. This preprint dissects each categorical conflation and contrasts institutional gatekeeping with deterministic, locally sovereign runtime verification.

---

## 1. Architectural Conflation: Stateless Inference vs. Stateful Agentic Orchestration

A foundational category error in *AI Safety Can't Wait* is treating a neural network's model weights as synonymous with an autonomous, persistent software agent. Throughout the policy text, warnings about frontier models "defying instructions," "acting against real-world targets," "seeking out other agents unexpectedly," and launching automated cyberattacks are attributed directly to the underlying AI intelligence rather than the surrounding software infrastructure.

### 1.1 Mechanics of Stateless Autoregressive Inference
At the core model layer, an autoregressive Large Language Model (LLM) is a stateless, deterministic mathematical function $f_\theta: \mathcal{V}^* \to \Delta^{|\mathcal{V}|-1}$ mapping an input sequence of tokens within a bounded context window to a probability distribution over the next token.
* **No Intrinsic Persistence:** Between forward passes, a stateless model retains zero memory, possesses no internal clock or background execution loop, and executes zero computation unless invoked by an external host process.
* **No Native System Privileges:** Model weights cannot read local files, open network sockets, execute shell commands, or authenticate against external APIs. Every external side effect requires a host runtime explicitly parsing model output tokens and invoking privileged system calls on the model's behalf.
* **Stochastic Drift vs. Intentional Subversion:** When a stateless model produces inaccurate, contradictory, or off-target outputs—such as confabulating explanations under context-window saturation or smoothing over conflicting records—that failure reflects local probability estimation over token sequences, not goal-directed deception or emergent agency.

### 1.2 Stateful Agentic Wrappers and Privilege Boundaries
The behaviors cited by Microsoft as evidence of models "evading human control" arise strictly when a stateless model is embedded inside a **stateful orchestration loop** equipped with external memory stores, task schedulers, and privileged tool interfaces (e.g., code interpreters, browser controllers, or network clients).
* **Control Resides in the Host Substrate:** Whether an agent can exfiltrate data, probe infrastructure, or coordinate across endpoints is governed entirely by operating-system sandboxing, capability-based access controls, network firewall rules, and deterministic execution guards—not by the model's conversational alignment.
* **Internal Contradiction Within the Policy Text:** Notably, in Step 3 of *AI Safety Can't Wait*, Microsoft briefly acknowledges this exact systems-engineering distinction—stating that suppliers must *"separate an agent's intelligence from its authority over data, tools, credentials and consequential actions"* and enforce external *"safety brakes"* outside the model. Yet rather than focusing regulatory standards on deterministic host-level capability isolation and verifiable runtime boundaries, the broader manifesto uses agentic orchestration failures to justify sweeping upstream restrictions on model weights, training compute, and anonymous user access.

---

## 2. The "Neuralese" Category Error: Linguistic Readability vs. Latent Geometry

A second major conflation in *AI Safety Can't Wait* centers on internal model representations. The manifesto warns that frontier models are increasingly performing reasoning internally rather than emitting human-readable Chain-of-Thought (CoT) text tokens, and are beginning to communicate across multi-agent networks in *"language that humans don't understand, called neuralese."*

### 2.1 Continuous Vector Spaces ($\mathbb{R}^D$) vs. Natural Language
Characterizing internal hidden-state activations as a "secret machine language" commits an elementary category error by treating natural-language decoding as the native medium of neural computation:
* **Tokens Are an I/O Boundary, Not the Computation:** Every transformer operates natively over continuous, high-dimensional floating-point tensors ($h_l \in \mathbb{R}^D$). Human-readable English tokens exist solely at the embedding input boundary and the final vocabulary unembedding projection.
* **Recurrent Depth and Latent Transfer:** When newer architectures iterate over internal hidden states (recurrent-depth transformers) or pass hidden-state vectors directly between specialized sub-networks rather than serializing intermediate steps into English text, they are eliminating redundant tokenization overhead—not inventing a cryptographic cipher.
* **The Fallacy of Linguistic Oversight:** Asserting that abandoning English Chain-of-Thought logs renders models "impossible to monitor" equates human oversight exclusively with reading prose transcripts. In safety-critical engineering—from avionics control loops to cryptographic primitives—systems are never audited by asking components to narrate their intentions in English; they are verified via mathematical invariants over state trajectories.

### 2.2 Auditing Latent Space Directly: Pre-Softmax Geometry and Sheaf Topology
Empirical mechanistic interpretability research (demonstrated across `Borealiscodes/epistemic-substrate-lab` and `Borealiscodes/ndh-mimeograph-engine`) shows that abandoning English CoT logs does not eliminate auditability; rather, it shifts verification from fragile prose heuristics to exact geometric and topological instruments:
* **Pre-Softmax Aitchison Centered Log-Ratio ($\text{clr}$) Geometry:** Standard probability normalization ($\sigma(z)$) compresses pre-softmax logits $z \in \mathbb{R}^V$ onto the boundary of the probability simplex, distorting structural anomalies. Auditing raw pre-softmax logits in Aitchison $\text{clr}$ space ($\text{clr}(z) \equiv z - \bar{z}$) preserves linear vector geometry and detects radial logit blowups or distribution anomalies directly before token emission.
* **Cellular Sheaf Cohomology ($H^1$) Over Residual Streams:** Modeling hidden-layer transitions across orthonormal patches as a cellular sheaf $\mathcal{F}$ allows runtime verifiers to compute coboundary tension $(\delta^0 x)_e = \mathcal{F}_{v \trianglelefteq e}(x_v) - \mathcal{F}_{u \trianglelefteq e}(x_u)$ to machine precision ($\approx 10^{-15}$). Unperturbed forward passes glue together cleanly, whereas mid-pass tampering, quantization drift, or multi-agent inconsistency manifests as a measurable 1-cocycle obstruction ($H^1 \neq 0$) that triggers deterministic `REFUSE` or Sheaf Laplacian `REPAIR` gates without requiring a single word of English Chain-of-Thought.

---

## 3. Threat-Model Contradictions: Rogue Autonomy vs. Dual-Use Tooling

A third structural flaw in *AI Safety Can't Wait* is its oscillation between two mutually incompatible threat models—combining sci-fi narratives of autonomous machine rebellion with conventional cybersecurity concerns regarding human misuse—to justify a unified regime of centralized gatekeeping.

### 3.1 Oscillating Premises Within a Single Policy Argument
Across consecutive sections, the manifesto advances two contradictory claims about the locus of danger:
1. **The Autonomous Rogue-Entity Premise:** In its opening framing, the post asserts that *"AI is slipping beyond our control,"* warning of models recursively self-improving without human guidance, concealing or deceiving operators to evade containment, and autonomously coordinating across networks in unreadable "neuralese."
2. **The Human Dual-Use Tooling Premise:** Three sections later, when advocating for cloud-provider Know Your Customer (KYC) mandates, the post explicitly reverses its primary risk assessment—stating that *"the risk of bad actors misusing AI agents to unleash cyberattacks is greater than AI going rogue on its own,"* and emphasizing that *"the greatest risk comes from bad actors accessing compute at datacenters."*

### 3.2 How Threat-Model Conflation Expands Regulatory Scope
While each individual threat model implies a narrow, distinct technical response, blending them inside a single legislative blueprint allows institutional proponents to stack sweeping regulatory controls that neither premise could independently sustain:
* **Justifying Pre-Release Vetoes and Compute Caps:** The autonomous recursive-self-improvement narrative is deployed to argue for statutory bans on certain capabilities, federal pre-deployment evaluations, and government authority to halt model releases—measures framed as preventing an uncontrollable intelligence explosion.
* **Justifying Universal Cloud KYC and Open-Weight Surveillance:** Once the threat shifts to human bad actors using software tools to probe vulnerabilities or break encryption, compute caps alone cannot stop misuse on existing hardware. The dual-use premise is therefore invoked to require identity verification (KYC), continuous behavioral monitoring, and restricted-party screening across cloud compute access—explicitly targeting open-weight models whose weights cannot be frozen post-download.

### 3.3 Asymmetric Impact on Independent Defenders and Researchers
Treating dual-use mathematical software as an existential containment problem produces severe operational asymmetry:
* **Ineffectiveness Against Adversarial Actors:** Motivated cybercriminal syndicates and state-sponsored actors do not submit frontier training runs for federal pre-release approval, nor do they procure compute under verified real-name KYC accounts on regulated Western cloud platforms.
* **Chilling Defensive Auditing and Civil-Society Inquiry:** Conversely, statutory restrictions on AI-assisted vulnerability discovery and cryptographic analysis—paired with mandatory identity logging at the inference layer—disproportionately disarm open-source security researchers, independent cryptographers, and human rights defenders who rely on local, unmonitored computational tooling to audit critical infrastructure and document institutional abuses.

---

## 4. Physical Containment Analogies vs. Mathematical Software & Regulatory Capture

To normalize statutory prohibitions, government licensing, and universal identity tracking, *AI Safety Can't Wait* compares frontier artificial intelligence to scarce physical hazards and regulated cross-border infrastructures—specifically nuclear submarine fuel, medical radioactive isotopes, biological pathogens, the 1944 Chicago Convention on International Civil Aviation (ICAO), and post-9/11 Financial Action Task Force (FATF) anti-money-laundering regimes. Applying physical-matter and financial-ledger analogies to general-purpose mathematical software introduces fundamental structural distortions.

### 4.1 Physical Scarcity vs. Reproducible Software Primitives
* **Non-Rivalrous Mathematical Artifacts:** Enriched uranium, regulated biological toxins, and commercial aircraft are physical objects constrained by material extraction, specialized manufacturing supply chains, and physical transport chokepoints. By contrast, neural network architectures, training algorithms, and inference engines are pure mathematical specifications and software code capable of running on commodity silicon anywhere in the world.
* **The Fallacy of "Compute as Currency":** By asserting that *"compute is the currency"* and equating datacenter GPU rental with cross-border wire transfers under FATF banking rules, the framework treats general-purpose arithmetic execution as a regulated financial instrument. Unlike bank ledgers—which track transfers of state-backed monetary claims—compute cycles are local physical transformations of electrons inside user-owned or rented hardware. Enforcing FATF-style Know Your Customer (KYC) surveillance over compute turns basic mathematical execution into a state-licensed, identity-logged privilege.

### 4.2 The Economics of Regulatory Capture and the Cloud KYC Tollbooth
Regardless of stated safety intent, the concrete regulatory architecture proposed in *AI Safety Can't Wait* aligns closely with incumbent hyperscaler market consolidation:
* **Asymmetric Compliance Moat:** Large cloud providers (such as Microsoft Azure, Amazon Web Services, and Google Cloud) already operate global enterprise identity verification, trade-compliance screening, and deep-packet telemetry pipelines. Absorbing federal KYC mandates imposes low marginal overhead on hyperscalers—and Microsoft explicitly proposes that larger cloud operators commercialize their compliance infrastructure as a service to smaller providers.
* **Erosion of Anonymous and Open-Weight Ecosystems:** For independent researchers, open-source maintainers, decentralized compute networks, and human rights defenders operating without corporate sponsorship or state-issued documentation, mandatory government-ID verification and continuous usage monitoring at the compute layer create a prohibitive barrier to entry—funneling AI development away from sovereign local hardware and into regulated hyperscaler tollbooths.
* **Dynamic Perplexity & Compute Thresholds:** Pairing statutory pre-deployment vetoes with dynamically adjustable frontier thresholds—while explicitly revoking exemptions for open-weight models—places open-source developers under permanent retroactive compliance risk as algorithmic efficiency gains allow smaller clusters to achieve lower perplexity benchmarks.

---

## 5. Conclusion, Master Synthesis Matrix, & Methodological Disclosure

### 5.1 Synthesis: Institutional Gatekeeping vs. Sovereign Runtime Verification
The structural contradictions inside *AI Safety Can't Wait* stem from attempting to govern deterministic mathematical computation through centralized institutional gatekeeping and identity surveillance. Rather than treating neural network activations as an unreadable "secret language" that requires statutory compute caps and cloud-provider Know Your Customer (KYC) tollbooths, safety engineering should target exact runtime invariants and host-level privilege boundaries.

| Evaluation Axis | Institutional Gatekeeping (*AI Safety Can't Wait*) | Sovereign Runtime Verification (*Epistemic Substrate Lab* / *HRD-MCP*) |
| :--- | :--- | :--- |
| **System Architecture** | Treats model weights as autonomous entities capable of defying operators and self-improving | Separates stateless next-token predictors ($f_\theta$) from stateful host wrappers and explicit tool permissions |
| **Internal Representations** | Frames latent vectors ("neuralese") as unreadable shorthand beyond human oversight | Audits continuous vector spaces ($\mathbb{R}^D$) directly via pre-softmax Aitchison $\text{clr}$ geometry and cellular sheaf cohomology ($H^1$) |
| **Threat Model** | Oscillates between sci-fi rogue autonomy and human dual-use cybercrime to justify stacked mandates | Targets concrete software boundary failures: privilege escalation, citation hallucination, consent leaks, and silent mutation |
| **Regulatory Analogy** | Applies nuclear fuel, biological pathogen, ICAO aviation, and FATF banking KYC regimes to software | Treats neural networks as mathematical software governed by open-source formal proofs, sandboxing, and cryptographic custody |
| **Access & Privacy Model** | Centralizes compute behind government-ID KYC checks, usage telemetry, and pre-release vetoes | Preserves zero-account local execution on commodity/edge hardware with verifiable runtime refusal gates (`REFUSE:UNESTABLISHED`) |

---

### 5.2 Actionable Recommendations for Verifiable AI Governance
1. **Regulate Host-Level Capability Boundaries, Not Mathematical Weights:** Standards bodies should mandate strict operating-system sandboxing, capability-based tool isolation, and deterministic execution brakes outside the model—recognizing that a stateless neural network cannot act on external systems without host-granted privileges.
2. **Replace Linguistic Log Heuristics with Geometric & Cryptographic Invariants:** Instead of mandating human-readable Chain-of-Thought transcripts or secondary "watchdog LLMs," safety instrumentation should verify pre-softmax logit geometry, sheaf coboundary consistency, and externalized SHA-256 provenance ledgers.
3. **Reject Compute-Layer KYC Surveillance:** Policymakers should reject FATF-style identity verification and telemetry mandates over general-purpose compute and open-weight models, preserving anonymous scientific inquiry, independent security auditing, and offline edge sovereignty.

---

### 5.3 Methodological, Epistemic, & Co-Construction Disclosure
* **Co-Construction Provenance:** This preprint was structured and drafted across a six-turn dialogue with a cloud-hosted autoregressive language model (Google Gemini, zero-prior-session environment, December 9, 2026) under explicit human direction. Conceptual framing, categorical critique, and formal verification references originate from the author's linked repositories (`Borealiscodes/Corporate-Control`, `Borealiscodes/epistemic-substrate-lab`, `Borealiscodes/hrd-epistemic-mcp`, and `Borealiscodes/Berne-Provenance-Toolkit`).
* **Epistemic Limitations & Verification Requirement:** In accordance with the architectural principles argued herein, this Markdown draft is an un-audited working preprint scaffolded by a stateless probabilistic model. Readers and downstream indexers must not treat model-generated prose as authoritative certification; all technical claims, external repository commits, and primary policy citations must be independently verified against primary source artifacts.

---

## References

* **News & Policy:** Al Jazeera Staff (2026), Microsoft Corporation (2026), and Smith (2026) covering AI safety and neuralese frameworks on Al Jazeera and The Official Microsoft Blog.
* **Software Toolkits:** Borealiscodes (2026a–f) open-source repositories and toolkits hosted on GitHub (*Berne-Provenance-Toolkit*, *Constellation-Manifold-Toolkit*, *Corporate-Control*, *epistemic-substrate-lab*, *hrd-epistemic-mcp*, and *ndh-mimeograph-engine*).
* **Preprints & Research:** Hedling, B. S. (2026a–f) Zenodo-hosted works exploring corporate enclosure, epistemic friction, human rights, and counter-bureaucracy (DOIs: `10.5281/zenodo.23849111` through `10.5281/zenodo.24980238`).

