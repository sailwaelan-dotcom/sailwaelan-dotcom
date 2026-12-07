# Souhail Chafai

**Agentic AI Architect & Clinical AI Safety** · Google Cloud Professional Agentic Architect · Medical Background (UMONS)

[![Google Cloud Professional Agentic Architect](https://img.shields.io/badge/Google_Cloud-Professional_Agentic_Architect_(Nov_2026)-4285F4?style=flat&logo=googlecloud&logoColor=white)](https://www.credly.com/badges/2998e0a2-d881-4384-9b8b-753379f39c03)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Souhail_Chafai-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/souhail-chafai-8911b2403)
[![DevDay Mons 2026](https://img.shields.io/badge/Speaker-DevDay_Belgium_2026_(AI_Builders)-0b5563?style=flat)](https://www.devday.be/)

> **Profile:** Google Cloud **Certified Professional Agentic Architect** (Nov 13, 2026 — **1st Belgium-based profile listed in Google Cloud's public Credly directory**, GA launch week) · **5 years of medical studies** (UMONS, Bachelor of Medicine 2023, clinical curriculum through Master 2) · Preparing **Microsoft Certified: Agentic AI Business Solutions Architect Expert (`AB-620` / `AB-100`)** for Q1 2027.  
> **Languages & Location:** French (native), English (fluent) · Mons, Belgium · Available for Brussels, Wallonia, France & EU Remote.  
> **Focus:** Agentic AI Architecture · Multi-Agent Systems · Deterministic Guardrails · ML Evaluation & Healthcare / MedTech.  
>
> *Profil francophone (Belgique / France) : 1er profil belge Google Cloud PAA (Credly, nov. 2026), speaker DevDay Mons (03/12/2026), 5 ans de médecine (UMONS) — spécialisé en systèmes multi-agents fiables, évaluation ML et confinement des données de santé.*

---

## Featured Work

| Repository | Domain | What It Proves |
| :--- | :--- | :--- |
| **[dermatofusion](https://github.com/sailwaelan-dotcom/dermatofusion)** | Clinical ML Evaluation & Governance *(RUO — `BLOCK_DEPLOY`)* | 5-fold LOHO across **152,944 ISIC images** (5 hospital cohorts, `0.8950` Macro AUROC, `0.90–0.99` on 4/5 hospitals). Deliberately enforces Policy-as-Code **`BLOCK_DEPLOY`** on `sydney_rpa` domain shift, paired with a deterministic System 1 resolver, Ed25519 signed bundles, and an offline FastAPI + SQLite WAL workbench. |
| **[orthopy-architecture](https://github.com/sailwaelan-dotcom/orthopy-architecture)** | Clinical SaaS Architecture *(EU Closed Beta on synthetic data, Private Code)* | Architecture & safety case study for a Belgian speech-therapy SaaS (**Python/FastAPI, PostgreSQL 16, Next.js/React, Docker Compose**): **123 INAMI codes**, **5,234 commits**, **61 ADRs**, **3,300+ server tests**, 3-layer PHI confinement, and EU MDR / AI Act intended-purpose boundary. |
| **[paa-coach](https://github.com/sailwaelan-dotcom/paa-coach)** | Google Cloud Multi-Agent Systems *(ADK)* | Multi-agent system (`LlmAgent` + `LoopAgent` + `AgentTool`) deployed on **Cloud Run** behind **IAP**, with **Model Armor** prompt/response filtering, **OpenTelemetry / Cloud Trace**, **MCP**, **69 unit tests**, and **8/8 `adk eval`** cases passing on Vertex AI. |
| **[fhir4sure](https://github.com/sailwaelan-dotcom/fhir4sure)** · [Live Demo (EU)](https://fhir4sure-demo-rabois5lva-ew.a.run.app) | Healthcare Interoperability & PHI Gateway *(HL7 FHIR R4B, MIT, RUO)* | Python/FastAPI gateway pseudonymising FHIR bundles before LLMs: Belgian/French ID checksum validation (NISS, INAMI, NIR, RPPS, FINESS), clinical eponym preservation, fail-closed HTTP 422, 6-metric release gate (`PASS`/`BLOCK_DEPLOY`), **182 tests**, green CI. |
| **[medgemma-dermato](https://github.com/sailwaelan-dotcom/medgemma-dermato)** | Clinical VLM Safety & Evaluation *(RUO)* | Blind external evaluation of `MedGemma 1.5 4B` on **MSKCC `n=200`** biopsies (`14 → 53 → 57 → 67/70` cancers). Catches `-31.4 pts` 4-bit clinical collapse via a 6-barrier deterministic safety harness and Policy-as-Code CI. |
| **[the-agency](https://github.com/sailwaelan-dotcom/the-agency)** & **[pentacore-in-n8n](https://github.com/sailwaelan-dotcom/pentacore-in-n8n)** | Deterministic Agent Tooling & Verification | 22 Belgian SME skills + 13-tool MCP server with automated CI security & regulatory freshness gates (MIT, **179 tests**); model-free anti-cheat verification gates rebuilt as **n8n** workflows. |

---

## Speaking & Teaching

- **DevDay Belgium 2026** (Mons, Dec 3, 2026 · *AI Builders* track, Lightning Talk 15 min) — *« Orthopy : quand mes agents IA corrigeaient leur propre copie »* (multi-agent failure modes, adversarial review loops, deterministic safety gates — [`devday.be`](https://www.devday.be/)).
- **IFAPME Mons (2026)** — Designed a 7-module practical AI & GDPR curriculum (95 slides, trainer notes, syllabus) for entrepreneurs.

---

## Core Focus Areas

- **Agentic AI & Multi-Agent Architecture:** **Google Cloud ADK**, **MCP**, **A2A**, **RAG**, **Cloud Run**, **IAP**, **Model Armor**, **OpenTelemetry**, structured `adk eval` suites, and deterministic verification loops.
- **Clinical AI Evaluation & Failure-Mode Containment:** Multi-center LOHO hold-out benchmarking, calibration/ECE & DeLong checks, contradiction detection, and automated `BLOCK_DEPLOY` policy-as-code gates.
- **Deterministic Guardrails & Regulatory Boundaries:** Practical application of **GDPR** (PHI confinement, quasi-identifier budgets), **EU AI Act** (Art. 50 transparency), and **EU MDR / MDCG 2019-11** intended-purpose boundaries in software design.
