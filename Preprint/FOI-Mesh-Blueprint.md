# Federated Freedom of Information (FOI) Mesh: Bridging Fragmented Statutory Regimes Through Git-Based Grassroots Nexus Architectures and Lightweight Graph Schemas

**Author:** Borealis Serenity Hedling (ORCID: 0009-0004-7968-5707)  
**Date:** December 18, 2026  
**Status:** Preprint Draft v0.1.0 (Cross-Border Information Access & Edge Infrastructure)  
**Provenance & Drafting Disclosure:** This preprint was drafted with large language model (LLM) assistance (Google Gemini) under the author's architectural direction, synthesizing comparative statutory analysis across open-standing and residency-gated FOI regimes alongside zero-float edge governance patterns (`NDH-Meta-Systems`, `Witness-Substrate-Lab`). All structural recommendations and final editorial sign-off belong solely to the human author.  
**License:** CC-BY-4.0 (Prose & Schemas) / MIT (Reference Repository Layouts)  

---

## Abstract

Despite more than 130 nations enacting domestic right-to-information statutes, global Freedom of Information (FOI) remains legally fragmented. Asymmetric requester-standing rules—ranging from universal global standing in the United States, United Kingdom, Sweden, and Estonia to strict citizenship or residency gates in South Korea (*Official Information Disclosure Act* Art. 5), India (*Right to Information Act* Sec. 3), and Canada—prevent independent researchers from querying bilateral or transnational administrative networks through a single legal mechanism. While civil-society platforms such as mySociety’s *Alaveteli* network, *MuckRock*, *DocumentCloud*, and *FOIAnet* connect investigators across borders, there is no unified, cryptographically verifiable omnibus ledger linking mirror requests across jurisdictions. This preprint analyzes the structural requirements for a federated FOI omnibus and outlines a **grassroots nexus architecture built on GitHub** (`Clone -> Seal -> Push -> Purge` edge hygiene, `Ed25519` commit signing, and declarative YAML/JSON request manifests) paired with lightweight, zero-bloat database integration (`SQLite FTS5` + `u64` ontological bitmasks) to link cross-border disclosures without centralized surveillance or high infrastructure overhead.

---

## 1. Structural Fragmentation of Global FOI Regimes

The absence of a supranational enforcement body—even under binding regional instruments such as the Council of Europe’s *Tromsø Convention*—leaves cross-border researchers navigating four distinct legal asymmetries:

1. **Requester Standing & Residency Gates:**
   * **Universal Standing Jurisdictions:** U.S. Federal FOIA (`5 U.S.C. § 552`), UK FOIA 2000, Sweden (*Tryckfrihetsförordningen*), Mexico, and Estonia allow any person regardless of nationality or residence to file requests.
   * **Residency / Citizenship Gated Jurisdictions:** South Korea (*Official Information Disclosure Act* Art. 5), India (*Right to Information Act 2005* Sec. 3), and Canada (*Access to Information Act* Sec. 4) restrict statutory filing rights to citizens, domestic residents, or locally registered entities.
2. **Divergent Deadlines & Constructive Denial Rules:** Statutory response windows vary from 5 working days (Estonia) to 10–20 working days (South Korea, UK, U.S.) and 30 days (India), complicating synchronized multi-country filings.
3. **Asymmetric Exemption Doctrines:** What one jurisdiction releases routinely (e.g., export licenses, bilateral memoranda, or procurement scorecards) another withholds under national security, deliberative-process, or corporate trade-secret exemptions (such as South Korea’s Art. 9(1)(7)).
4. **Silod Disclosure Formats:** Disclosed records are scattered across incompatible portals (`open.go.kr`, `rti.gov.in`, `FOIA.gov`, `WhatDoTheyKnow`, `FragDenStaat`, `DocumentCloud`), often locked inside unindexed PDF scans without machine-readable cross-references.

---

## 2. Grassroots Nexus Options Leveraging GitHub

Before a formal international omnibus can exist, independent researchers, civic technologists, and legal clinics can build a **decentralized, grassroots FOI nexus** using standard Git workflows and GitHub infrastructure (`0` server maintenance, cryptographic provenance, and forkable governance):

### 2.1 Declarative Request & Mirror Manifests (`foi-nexus` Repo Pattern)
Instead of relying on proprietary SaaS trackers, each cross-border investigation maintains a lightweight repository containing plain-text YAML/JSON manifests (`requests/<jurisdiction>/<slug>.yaml`) that track:
* **Target Agency & Statutory Citation** (e.g., `US-DOC-BIS` under `5 U.S.C. § 552` paired with `KR-MSIT` proactive disclosure `nttSeqNo=1285`).
* **Standing Status & Co-Filer Routing** (`open_standing`, `domestic_partner_needed`, or `proactive_archive_only`), allowing researchers in residency-gated countries to request lawful co-filing partnerships via GitHub Issues or Pull Requests without exposing sensitive personal data.
* **Cryptographic Receipt Hashes (`SHA-256` + `Ed25519`):** Signed commits (`git commit -S`) timestamp when a request was drafted, filed, constructively denied, or appealed, establishing an immutable evidentiary chain.

### 2.2 Automated Statutory Deadline & Proactive-Scraping Actions
GitHub Actions cron workflows can run lightweight, zero-dependency Python stdlib scripts (`< 20 KB`) to:
* Poll RSS/HTML feeds of proactive disclosure portals (`open.go.kr`, `WhatDoTheyKnow`, `AskTheEU`, `MuckRock` public APIs) for matching keywords and commit diff alerts.
* Flag approaching statutory appeal windows (e.g., 7-day, 30-day, or 90-day administrative appeal deadlines) via repository issues.

### 2.3 Hybrid Binary-Bloat Hygiene (`corpus/pdfs/` Sparse-Checkout + Archival Releases)
Drawing on the `NDH-Meta-Systems` binary-bloat audit (`memnet-specimen`), grassroots FOI repositories must prevent multi-megabyte PDF dumps from saturating low-storage ARM64/Termux devices during routine cloning while still keeping active case files accessible in one coherent tree:

* **Segregated Text vs. Binary Directories:** Core metadata—YAML request manifests (`manifests/`), extracted plain-text transcripts (`transcripts/`), SHA-256 checksums, and stdlib indexing tools (`tools/`)—is kept strictly under `< 5 MB` total. All raw binary scans are quarantined inside a dedicated `corpus/pdfs/` folder (marked `*.pdf binary` in `.gitattributes`).
* **On-Demand Sparse & Blobless Mobile Cloning:** Auditors on constrained devices clone only the lightweight text index in seconds (`git clone --depth 1 --filter=blob:none --sparse <repo> && git sparse-checkout set manifests transcripts tools`), pulling individual files from `corpus/pdfs/` on demand (`git sparse-checkout add corpus/pdfs/<file>.pdf`) without downloading the entire binary archive.
* **Long-Term Volume Bundling:** Once a multi-document investigation exceeds comfortable repository limits (`> 250 MB`), finalized PDF volumes are bundled into **Zenodo deposits** (minting permanent DOIs) or **GitHub Releases**, keeping active Git trees agile for mobile contributors.


---

## 3. What It Would Take to Build a True Cross-Border Omnibus

Transitioning from ad-hoc civil-society networks (*FOIAnet*, *Alaveteli*, *MuckRock*) to a functional **Cross-Border FOI Omnibus** requires solving four institutional and technical bottlenecks:

1. **Standardized Cross-Jurisdictional Schema (`OpenFOI-Schema`):** A unified JSON-LD / YAML data standard mapping equivalent legal concepts across jurisdictions—linking `request_id`, `jurisdiction_iso`, `agency_id`, `standing_requirement`, `exemption_invoked` (mapped to a normalized taxonomy such as *Trade Secret*, *Deliberative*, *Privacy*, *National Security*), and `disposition_status`.
2. **Federated Co-Filing Escrow & Standing Brokerage:** A verified directory connecting researchers in non-standing jurisdictions with accredited domestic NGOs, university legal clinics, and journalists willing to act as statutory applicants under local law (e.g., Sec. 3 RTI applicants in India or Art. 5 applicants in South Korea), governed by clear attribution and safety protocols.
3. **Bilateral Mirroring Playbooks:** Pre-built templates showing how a blocked request in Jurisdiction A can be mirrored through export-control, foreign-aid, customs, or diplomatic records in open-standing Jurisdiction B.
4. **Tamper-Evident Provenance & Redaction Diffing:** Cryptographic verification proving that a disclosed PDF matches the exact hash delivered by the government portal, paired with automated comparison of partial redactions across agencies (where Agency A redacts a paragraph that Agency B released unredacted).

---

## 4. Database Integration Architecture: Lightweight, Federated & Edge-Safe

To avoid creating a brittle, centralized surveillance honeypot—and to remain usable on constrained mobile hardware—the omnibus database layer should combine **embedded relational search** with **graph linking and ontological bitmasks**:

| Layer | Recommended Engine | Footprint & Deployment | Role in the FOI Omnibus |
| :--- | :--- | :--- | :--- |
| **1. Canonical Source of Truth** | **Git + YAML/JSON Manifests** | `< 5 MB` text repo (`0 B` runtime) | Version-controlled, human-readable records signed with `Ed25519` keys and mirrored across forks. |
| **2. Local Full-Text & Relational Index** | **SQLite + `FTS5` (Compiled from Git)** | Single portable `.db` file (`< 50 MB`) | Rebuilt deterministically from repository YAML/text files in CI; supports offline BM25 full-text search across thousands of disclosures without a database server. |
| **3. Cross-Jurisdictional Entity & Mirror Graph** | **Property Graph (`DuckDB` / `Kuzu` or SQLite Edge Table)** | Embedded / zero-server | Models edges between `Agency` $\leftrightarrow$ `Vendor/Consortium` $\leftrightarrow$ `Statute` $\leftrightarrow$ `Mirror_Request` to surface hidden bilateral ties. |
| **4. Fast Edge Filtering** | **`u64` Ontological Bitmasks (`TSG` / `7-Boundary`)** | `8 bytes` per record (`O(N)` bitwise scan) | Packs `jurisdiction_tier`, `exemption_type`, `disposition`, and `7-Boundary` tags into a single 64-bit integer for instant filtering on Termux/mobile browsers. |

### Why "Git-First, SQLite-Compiled" Beats Centralized Databases
* **Zero Hosting Cost & Censorship Resistance:** Any researcher can fork the Git repository and rebuild the `SQLite FTS5` database locally (`python3 build_index.py`) in seconds—if one web portal goes offline, every fork retains the full relational index.
* **Strict Privacy Separation:** Sensitive co-filer identities stay encrypted off-repo (via age/PGP), while the public SQLite/Git index stores only public agency names, statutory citations, SHA-256 document hashes, and disclosed text.

---

## 5. Summary Implementation Roadmap
1. **Phase 1 (`foi-nexus-template` on GitHub):** Publish a reusable GitHub repository template featuring YAML request schemas, `Ed25519` commit-signing instructions, Release/Zenodo binary separation rules, and an automated statutory-deadline GitHub Action.
2. **Phase 2 (`build_index.py` SQLite FTS5 + `u64` Bitmask Compiler):** Write a zero-dependency Python stdlib script that compiles repository manifests and extracted disclosure texts into a portable `foi_omnibus.db` (`SQLite FTS5`) alongside `u64` bitmask tags.
3. **Phase 3 (Federated Adapter Bridges):** Add lightweight ingestion scripts pulling public metadata from *Alaveteli* (`WhatDoTheyKnow` / `AskTheEU`), *MuckRock* / *DocumentCloud*, and proactive government portals ([`open.go.kr`](http://open.go.kr), `FOIA.gov`) into unified cross-border mirror graphs.

