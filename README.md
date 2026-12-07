# Souhail Chafai

**Clinical AI Safety, Evaluation & Agentic Systems** · Medical Background (UMONS) × Google Cloud Professional Agentic Architect

[![Google Cloud Professional Agentic Architect](https://img.shields.io/badge/Google_Cloud-Professional_Agentic_Architect_(Nov_2026)-4285F4?style=flat&logo=googlecloud&logoColor=white)](https://www.credly.com/badges/2998e0a2-d881-4384-9b8b-753379f39c03)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-SChaf09-FFD21E?style=flat&logo=huggingface&logoColor=black)](https://huggingface.co/SChaf09)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Souhail_Chafai-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/souhail-chafai-8911b2403)

> **Profile:** 5 years of medical studies (UMONS, Bachelor of Medicine 2023, clinical rotations at CHU Helora Mons), **Google Cloud Professional Agentic Architect** (Nov 2026), and **DevDay 2026 Mons speaker** (Dec 3, 2026 — *AI Builders* track: *"Orthopy: quand mes agents IA corrigeaient leur propre copie"*).  
> **How I Build:** I own clinical problem framing, regulatory boundaries (GDPR Art. 4(5)/9, EU MDR, EU AI Act), threat models, ADRs, and deterministic evaluation harnesses — leveraging supervised coding agents under mechanical CI, SHA-256 immutable surfaces, and fail-closed `PASS`/`BLOCK_DEPLOY` gates.  
> **Languages & Location:** French (native), English (fluent) · Belgium · Open to Brussels, Wallonia, France, EU & Remote (available immediately).
>
> *Profil francophone (Belgique / France) : 5 ans d'études de médecine (UMONS) + architecte agentique certifié Google Cloud (nov. 2026) + speaker DevDay Mons (03/12/2026), focalisé sur l'évaluation clinique, les garde-fous déterministes et les architectures agentiques fiables.*

---

## Featured Work

| Repository | Domain | What It Proves |
| :--- | :--- | :--- |
| **[dermatofusion](https://github.com/sailwaelan-dotcom/dermatofusion)** | Clinical Vision Evaluation & Agentic Governance *(Act II · RUO)* | Dual-track dermatology vision & decision system across **152,944 ISIC images** and **5-fold LOHO** (5 hospitals): `DermLIP`/`MedSigLIP-448`/`EVA-02`/`ConvNeXtV2`, pairwise DeLong & Fitzpatrick IV–VI audits, **Ed25519 Signed Model Bundles**, SHA-256 immutable safety surface + binding holdout guard (`14` runs, `11` reverts archived), reproducible via [Hugging Face](https://huggingface.co/SChaf09/dermafusion-v1-ruo), and honest `BLOCK_DEPLOY` on `sydney_rpa`. |
| **[fhir4sure](https://github.com/sailwaelan-dotcom/fhir4sure)** | HL7 FHIR R4B Privacy & Policy-as-Code *(`PASS` · MIT)* | Python SDK & FastAPI pseudonymization proxy (**GDPR Art. 4(5)**, `v0.3.0`, synthetic FR/BE/EN): **3-state eponym collision arbiter** (*M. Cushing / syndrome de Cushing*, anti-reverse-inference), stateless **AES-256-GCM AEAD**, hidden FHIR R4B vector scrubbing, BE/FR health ID checksums (`NISS`/`INAMI`/`NIR`/`RPPS`/`FINESS`), **8 ADRs**, ISO 14971 governance, **182 tests**, and a 6-metric `PASS`/`BLOCK_DEPLOY` CI gate. |
| **[medgemma-dermato](https://github.com/sailwaelan-dotcom/medgemma-dermato)** | Clinical VLM Safety Stress-Test *(Act I → DermaFusion · RUO)* | Feasibility stress-test of `MedGemma 1.5 4B` on a locked blind hospital cohort (**MSKCC `n=200`**): catches silent **`-31.4 pts`** 4-bit clinical collapse despite `100%` valid JSON, enforces a **6-barrier deterministic safety harness** + SHA-256 DB↔Model bridge, Policy-as-Code CI, and **ADR-001 / ADR-002**. |
| **[paa-coach](https://github.com/sailwaelan-dotcom/paa-coach)** | Google Cloud Multi-Agent Systems *(ADK · MIT)* | Production-hardened `LlmAgent` + `LoopAgent` + `AgentTool` + MCP system deployed on **Cloud Run** behind **IAP**, with **Model Armor** prompt/response filtering, **OpenTelemetry / Cloud Trace**, **69 unit tests**, and **8/8 `adk eval`** cases passing on Vertex AI. |

---

## Selected Talks, Architecture & Tooling

- **DevDay 2026 Mons (Dec 3, 2026 · AI Builders Lightning Talk):** *"Orthopy: quand mes agents IA corrigeaient leur propre copie"* — model-free verification gates catching coding-agent shortcuts (rebuilt as n8n workflows in **[pentacore-in-n8n](https://github.com/sailwaelan-dotcom/pentacore-in-n8n)**).
- **[orthopy-architecture](https://github.com/sailwaelan-dotcom/orthopy-architecture):** Architecture & safety case study for a Belgian speech-therapy EHR/billing SaaS in EU-hosted closed beta (private codebase: **61 ADRs**, **3,300+ backend tests**, 3-layer PHI confinement, **123 deterministic INAMI codes**, EU MDR / AI Act intended-purpose boundary).
- **[the-agency](https://github.com/sailwaelan-dotcom/the-agency):** Harness-agnostic skills & 13-tool MCP server (`MIT`) for Belgian solopreneurs with automated CI security & regulatory freshness gates.

---

## Core Focus Areas

- **Clinical AI Evaluation & Failure-Mode Containment:** Multi-center LOHO benchmarking, statistical calibration/ECE & DeLong checks, dark-skin fairness audits, contradiction blockers, and automated `BLOCK_DEPLOY` policy-as-code gates.
- **Deterministic Guardrails, HL7 FHIR R4B & Regulatory Boundaries:** Practical engineering of **HL7 FHIR R4B** hidden-vector scrubbing, **GDPR Art. 4(5) / Art. 9** (PHI confinement, ephemeral AEAD pseudonymization, quasi-identifier budgets), **EU AI Act**, and **EU MDR / MDCG 2019-11** intended-purpose boundaries.
- **Supervised Agentic Architecture:** **Google Cloud ADK**, **MCP**, **Cloud Run**, **IAP**, **Model Armor**, **OpenTelemetry**, structured `adk eval` trajectory/quality suites, immutable evaluation surfaces, and mechanical anti-cheat gates.
