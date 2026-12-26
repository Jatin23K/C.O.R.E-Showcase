# C.O.R.E.
### Cognitive Operation and Routing Engine

> *C.O.R.E. is maintained as a private sovereign system because it runs on personal hardware and concerns real-world credentials, private notes, and personal data. This repository is a public architectural representation of C.O.R.E.; it is not the private implementation and does not expose operational code, credentials, personal memory databases, or private network configuration.*

> **Project boundary:** Project 6 is the private implementation and field-testing environment. Project 6.1, C.O.R.E. Showcase, documents the public system concept, architecture, design decisions, interface representation, and future roadmap because the complete C.O.R.E. system is not prototype-ready.

---

## Executive Problem & Engineering Solution

* **The Problem It Targets:** Cloud AI Surveillance, Vendor Lock-in & Token Inefficiency.
  * **The Reality:** Sending 100% of personal queries to cloud frontier LLMs leaks private context to third-party servers, racks up recurring API costs, and breaks whenever a device loses internet access.
  * **How Naive Architectures Fail:** They either route every trivial command through expensive cloud APIs or try to run massive models directly on phones that OOM, overheat, and drain batteries.
  * **The Architectural Direction (3-Tier Execution Waterfall):**
    * **Tier 0:** Deterministic Regex Reflex (`< 15ms` target, 0 tokens, $0 API cost).
    * **Tier 1:** Local Quantized Edge / Central-Node Model (local-first offloading on personal hardware, zero API cost).
    * **Tier 2:** Bounded Cloud Foundation LLM (invoked only when reasoning depth exceeds local capacity).
  * **Design Goal:** **Sovereignty-first AI** across 3 progressive phases — reducing cloud API dependency in Phase 1 via reflex/local routing, shifting routine workloads to an always-on local Central Node in Phase 2, and scaling to multi-user isolated household infrastructure in Phase 3.

---

## What is C.O.R.E.?

C.O.R.E. is a **sovereign cross-device operating ecosystem** that originated as a digital companion and has evolved into an orchestration layer for multi-agent workflows, personal memory, and hardware tasks.

Two client concepts. One encrypted device-to-device mesh design. No third-party relay is intended for the device bridge; external model APIs remain an explicit Phase 1 dependency.

- **JAMES** — Mobile client (Flutter · Android). Mobile-first interactions, voice interface, and local offline GGUF inference.
- **DAVID** — Desktop workstation client (React + Python · Windows). Heavy compute, multi-agent swarms, and system orchestration.
- **Bridge** — Proposed encrypted Tailscale mesh with store-and-forward offline queuing.
- **Memory Engine** — Proposed two-tier architecture: local behavioral memory ($S(t) = S_0 \cdot e^{-\lambda t}$) and shared multimodal RAG (`A.X.I.O.M.`). The Memory Intelligence Engine is documented separately as an Applied Data Science project.
- **Execution Depth Engine** — Designed dual-gear processing: `STANDARD` and `MAX_DEPTH` Swarm Overdrive. The latency figures are design budgets, not public production benchmarks.

---

## 🏛️ The Umbrella Ecosystem (Target Phase 2–3 Architecture)

C.O.R.E. is designed as an extensible umbrella runtime where **conversational memory** and **shared factual knowledge** are intentionally separated, and standalone capabilities attach via **pluggable injection points** as the system matures across phases:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              THE PERSONAL AI ECOSYSTEM                                 │
├────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                        │
│                      ┌──────────────────────────────────────────────────────────────┐  │
│                      │ [ SEPARATED MEMORY & KNOWLEDGE PILLARS ]                     │  │
│                      │ ┌──────────────────────────┐  ┌───────────────────────────┐  │  │
│                      │ │   C.O.R.E. Memory Engine │  │         A.X.I.O.M.        │  │  │
│                      │ │  CONVERSATIONAL LIFECYCLE│  │  MULTI-USER RAG + RBAC    │  │  │
│                      │ │       (Phase 2)          │  │         (Phase 3)         │  │  │
│                      │ └──────────────────────────┘  └───────────────────────────┘  │  │
│        ( 00 )        │                                                              │  │
│       C.O.R.E.       ├──────────────────────────────────────────────────────────────┤  │
│   UMBRELLA RUNTIME   │ [ PLUGGABLE CAPABILITIES — VIA INJECTION POINTS (Phase 2+) ] │  │
│                      │ ┌──────────────────────────┐  ┌───────────────────────────┐  │  │
│                      │ │       TLDR Shield        │  │       LaunchMintAI        │  │  │
│                      │ │ GROUNDED LEGAL NLP & RISK │  │ STARTUP SURVIVAL & ML     │  │  │
│                      │ └──────────────────────────┘  └───────────────────────────┘  │  │
│                      │ ┌─────────────────────────────────────────────────────────┐  │  │
│                      │ │                    Future Expansion                     │  │  │
│                      │ │                 PLUGGABLE REGISTRATION                  │  │  │
│                      │ └─────────────────────────────────────────────────────────┘  │  │
│                      └──────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

1. **C.O.R.E. Memory Intelligence *(Phase 2 — Conversational Memory)*:** A separate Applied Data Science project exploring lifecycle classification (`KEEP/DECAY/BIN`) and storage optimization for conversational memory. Kept strictly separate from factual document RAG.
2. **[A.X.I.O.M.](https://github.com/Jatin23K/A.X.I.O.M) *(Phase 3 — Multi-User Omnimodal RAG & RBAC)*:** Enterprise omnimodal RAG architecture RFC. Intentionally deferred to Phase 3 because single-user Phase 1–2 deployments do not require multi-tenant RBAC isolation; A.X.I.O.M. activates once multiple household users share the Central Node.
3. **[TLDR Shield](https://github.com/Jatin23K/TLDR-Shield) *(Pluggable Capability — Phase 2+ Injection Point)*:** Standalone grounded legal NLP & privacy risk classifier designed to attach to C.O.R.E. as an extended capability.
4. **[LaunchMintAI](https://github.com/Jatin23K/LaunchMintAI) *(Pluggable Capability — Phase 2+ Injection Point)*:** Standalone startup survival & quantitative market intelligence engine designed to attach to C.O.R.E. as an extended capability.

---

## System Phases & Status

### Phase 1 — Current · Single-User 2-Node Field Testing (Incomplete / Hardware Constrained)
* **Topology:** **1 user · 2 nodes** — Android mobile (`JAMES`) + Windows desktop (`DAVID`) connected directly over an encrypted Tailscale P2P mesh.
* **Inference:** Reduces cloud API load via Tier 0 Regex Reflex + local edge fallback, while cloud APIs remain an explicit dependency for heavy reasoning.
* **Boundary:** Neither the Central Node, C.O.R.E. Memory Management, pluggable injection points, nor A.X.I.O.M. are active in Phase 1. Mobile inference, battery, thermals, and network reliability impose active hardware limits.

| Component | Status | Implementation Details |
|---|---|---|
| JAMES (Mobile Client) | ⚠️ Field testing | Flutter · Android · Persona concept · Local GGUF fallback; constrained by mobile hardware and Android lifecycle behavior |
| DAVID (Desktop Client) | ⚠️ Field testing | React + Python · Windows · Desktop compute and orchestration concept |
| Encrypted Mesh Bridge | ⚠️ Under test | Tailscale/WireGuard peer-to-peer design; reconnect and queue behavior remain field-testing concerns |
| Execution Depth Engine | ◇ Designed / evaluated | Dual-gear `STANDARD` and `MAX_DEPTH` behavior; latency values are target budgets |
| Model Adapter & Normalizer | ◇ Design specification | `ModelAdapter` + `SchemaNormalizer`; regression criteria are defined for future implementation validation |
| Ephemeral Vault Security | ◇ Security design | RAM-only key and heartbeat-zeroization model; requires implementation and adversarial validation |

### Phase 2 — Architecture Designed · Single-User Always-On Central Node & Umbrella Activation
* **Topology:** **1 user · >2 nodes** (Mobile + PC + Home Hub + peripherals) anchored by an **always-on headless Central Node** (e.g., 48–64 GB unified-memory Mac Mini / local server, horizontally scalable to 2+ nodes if workload demands) running a capable local open-source model 24/7.
* **Capabilities Activated:** Local-first offloading handles routine intelligence on the Central Node (reserving cloud APIs strictly for peak frontier reasoning). Activates **C.O.R.E. Memory Management** (conversational lifecycle) and **pluggable injection points** for standalone modules (`TLDR Shield`, `LaunchMintAI`). *No A.X.I.O.M./RBAC yet—single-user deployments do not require multi-tenant access control.*

### Phase 3 — Architecture Designed · Multi-User Household Mesh & A.X.I.O.M. Activation
* **Topology:** **3–4 users** (small family), **~12–15 total nodes** across multiple floors (not all active simultaneously) sharing the horizontally scalable Central Node cluster (1–2+ Mac Minis as compute/RAM requires).
* **Capabilities Activated:** **A.X.I.O.M.** activates here—once multiple users share the Central Node, 2-Checkpoint RBAC, clearance isolation, `PolicyEpoch` caching, and omnimodal RAG become mandatory. Expands ambient/biometric inputs via mobile-synced wearables (smart ring, Pavlok sleep/habit band).

---

## Screenshots & Interface Representation

The screenshots represent interface concepts and selected field-testing evidence. They do not prove that every documented backend capability, security property, or Phase 2 component is complete.

### JAMES vs JANIE — Mobile Client
One Flutter client. Two distinct cognitive profiles. UI color shifts reflect deep backend prompt, reasoning, and context reloads.

| JAMES (Analytical & Direct) | JANIE (Warm & Conversational) |
|---|---|
| ![JAMES Chat](./screenshots/james/james_chat.jpeg) | ![JANIE Chat](./screenshots/janie/janie_chat.jpeg) |
| ![JAMES Session](./screenshots/james/james_session.jpeg) | ![JANIE Session](./screenshots/janie/janie_session.jpeg) |
| ![JAMES Vault](./screenshots/james/james_vault.jpeg) | ![JANIE Vault](./screenshots/janie/janie_vault.jpeg) |

### DAVID vs DARA — Desktop Client
One React shell. One Python backend. Red → Green visual confirmation accompanies a full reasoning matrix context reload.

| DAVID (Analytical & Research) | DARA (Reflective Mentor) |
|---|---|
| ![DAVID Chat](./screenshots/david/david_chat.png) | ![DARA Chat](./screenshots/dara/dara_chat.png) |
| ![DAVID Cortex](./screenshots/david/david_cortex.png) | ![DARA Cortex](./screenshots/dara/dara_cortex.png) |
| ![DAVID Dashboard](./screenshots/david/david_dashboard.png) | ![DARA Dashboard](./screenshots/dara/dara_dashboard.png) |
| ![DAVID Tasks](./screenshots/david/david_tasks.png) | ![DARA Tasks](./screenshots/dara/dara_tasks.png) |

---

## Technical Architecture & Engineering Documents

| Document | What it covers |
|---|---|
| [ARCHITECTURE.md](./docs/ARCHITECTURE.md) | Topology, Execution Depth Engine, ModelAdapter abstraction, and trade-offs |
| [MEMORY_PIPELINE.md](./docs/MEMORY_PIPELINE.md) | Proposed separation of local behavioral memory and shared factual knowledge |
| [CORE_MEMORY_AT_SCALE.md](./docs/CORE_MEMORY_AT_SCALE.md) | Scaling conversational memory lifecycle across distributed nodes |
| [EPHEMERAL_VAULT_SECURITY.md](./docs/EPHEMERAL_VAULT_SECURITY.md) | Proposed Tailscale heartbeat, RAM-only key, and offline isolation model |
| [PERSONA_ENGINE.md](./docs/PERSONA_ENGINE.md) | Dual-persona backend engine — JAMES/JANIE and DAVID/DARA prompt matrices |
| [INFORMATION_SOVEREIGNTY.md](./docs/INFORMATION_SOVEREIGNTY.md) | Autonomous monitoring, noise filtering, and personalized synthesis digests |

---

## Tech Stack

* **Mobile Client (JAMES):** Flutter · Dart · Android · Local Termux GGUF Inference
* **Desktop Client (DAVID):** React 18 · TypeScript · Python · FastAPI · DirectML GPU Acceleration
* **Bridge & Network:** Tailscale VPN · WireGuard Mesh Protocol · WebSocket Telemetry
* **Memory & Storage:** SQLite (Local Node Storage) · Qdrant Vector DB (Phase 3 A.X.I.O.M. target) · Redis (Phase 3 PolicyEpoch cache target)
* **Model Layer:** Provider-Agnostic Abstraction (`ModelAdapter`) · Google Gemini API · Local Ollama / GGUF
* **Security Layer:** Ephemeral RAM Decryption Keys · Tailscale Heartbeat Verification · Zero-Knowledge Metadata Routing

---

## Trade-offs & Reality Check (The Price of Sovereignty)

Being sovereign-first is **both a strength and a constraint**—it is not a mass-market revolution:

* **The Price of Sovereignty Is User-Side Complexity:** Standard cloud AI apps win on zero friction (install, sign up, use; the vendor handles uptime, updates, and scaling). A sovereign system flips that burden onto the user—you provision the Central Node, configure the mesh, and troubleshoot when something breaks.
* **Shrinking Addressable Market:** Because most consumers will rightly choose managed convenience over self-hosting, sovereignty inherently shrinks the consumer market to privacy-first builders, homelab users, and regulated on-premise teams.
* **Market-Structure Reference (Not Equivalence):** Think of **Linux vs. Windows/macOS** strictly as a market-structure analogy (not a claim that C.O.R.E. equals Linux). Managed platforms dominate consumer share, and Big Tech has little economic incentive to cannibalize recurring cloud SaaS subscriptions for self-hosted hardware—yet a durable niche always remains for users and teams willing to pay the complexity tax in exchange for control.

---

## Status & Sovereignty

```
Phase 1: Field Testing (Incomplete; Hardware Constraints Active)
Network: Tailscale Encrypted Mesh
Execution Depth: Dual-Gear (STANDARD / MAX_DEPTH)
Public repository role: Architecture representation and design record; private implementation is not included
```

---

*Built by Jatin Kumar — A sovereign personal operating ecosystem.*
