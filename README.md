# Hamisi Abdalla Mtityo

**Founder & Chief Solution Architect at [Diani DataLink](https://www.dianidatalink.co.ke/portfolio) | Head of AI & Enterprise AI Architect | MSc IT Researcher (Mount Kenya University)**

[![Portfolio](https://img.shields.io/badge/Portfolio-dianidatalink.co.ke-f43f5e?style=for-the-badge)](https://www.dianidatalink.co.ke/portfolio)
[![GitHub](https://img.shields.io/badge/GitHub-mtityox-181717?style=for-the-badge&logo=github)](https://github.com/mtityox)
[![Email](https://img.shields.io/badge/Email-Mtechn06%40gmail.com-0ea5e9?style=for-the-badge&logo=gmail)](mailto:Mtechn06@gmail.com)

Architecting air-gapped, local-first **Edge-AI systems** engineered for constrained hardware (`<8 GB` RAM), **zero-network encrypted native Android vaults**, deterministic **Human-in-the-Loop (HITL)** governance, hybrid **SQLite FTS5/BM25 + ChromaDB** vector retrieval, and **Kenya ODPC / Data Protection Act (2019)** privacy-by-design compliance.

---

## Ecosystem & System Boundaries

```mermaid
flowchart LR
    subgraph Mobile["Zero-Network Mobile & Productivity Suite"]
        M1["DianiDatalink-Aurora-Diary-Android (Kotlin / Compose / SQLCipher 4.19.1 / AES-256-GCM)"]
        M2["DianiDatalink-Aurora-Diary-Planning-App (Companion Planning & Productivity Suite)"]
        M2 -. "Workflow Alignment" .-> M1
    end

    subgraph Cortex["3-Layer Diani Cortex Edge Ecosystem"]
        C1["Layer 1: diani-cortex-engine (Local-First HITL AI Operations Control Plane)"]
        C2["Layer 2: OmniRoute-Gateway v2.0 (OpenAI-Compatible English / Sheng Edge Proxy)"]
        C3["Layer 3: Edge-AI-LoRA-Pipeline (Qwen 2.5 464M Sheng LoRA & Q8_0 GGUF)"]
        C1 --> C2 --> C3
    end

    subgraph Independent["Independent AI & Research Systems"]
        I1["kibibi-second-brain (Air-Gapped WAL SQLite FTS5/BM25 & D3.js Neural Matrix)"]
        I2["DianiDataScholarOS (Multi-Agent Academic Research OS: SQLite FSM + ChromaDB RAG)"]
        I3["diani-lead-gen (4-Layer Autonomous Enterprise Operations & HITL Agent Swarm)"]
        I4["hiv-youth-counselor-edge-ai (Flask SSE + llama.cpp + Llama-3.2-1B-Instruct Q4_K_M GGUF)"]
    end
```

---

## Flagship Engineering Repositories (1 to 9)

Repositories **#1 to #6** represent primary pinned flagships; **#7 to #9** complete the full 9-system engineering portfolio:

| # | Tier | Repository | Architecture & Scope | Showcase & Publications |
| :-: | :--- | :--- | :--- | :--- |
| **1** | Pinned Flagship | [**`DianiDatalink-Aurora-Diary-Android`**](https://github.com/mtityox/DianiDatalink-Aurora-Diary-Android) | Zero-network native Android productivity & diary vault engineered with Kotlin, Jetpack Compose, Android 16 (API 36), SQLCipher 4.19.1, Android Keystore AES-256-GCM, and PBKDF2 `.abak` encrypted backups. | [Showcase](https://www.dianidatalink.co.ke/products/aurora-diary) · [Repository](https://github.com/mtityox/DianiDatalink-Aurora-Diary-Android) |
| **2** | Pinned Flagship | [**`diani-cortex-engine`**](https://github.com/mtityox/diani-cortex-engine) | Local-first Human-in-the-Loop (HITL) AI Operations Control Plane enforcing explicit operator approval before external side effects. | [Showcase](https://www.dianidatalink.co.ke/products/diani-cortex) · [Whitepaper](https://www.linkedin.com/pulse/building-local-first-human-in-the-loop-ai-operations-system-mtityo-4jkwf/) |
| **3** | Pinned Flagship | [**`OmniRoute-Gateway`**](https://github.com/mtityox/OmniRoute-Gateway) | OpenAI-compatible bilingual English/Kenyan Sheng Edge Reverse Proxy (`v2.0`) routing deterministic local GGUF inference under `<1.8 GB` RAM. | [Showcase](https://www.dianidatalink.co.ke/products/diani-cortex) · [Whitepaper](https://www.linkedin.com/pulse/building-local-first-human-in-the-loop-ai-operations-system-mtityo-4jkwf/) |
| **4** | Pinned Flagship | [**`Edge-AI-LoRA-Pipeline`**](https://github.com/mtityox/Edge-AI-LoRA-Pipeline) | Qwen 2.5 (`464M`) Kenyan Sheng PEFT/LoRA fine-tuning and `Q8_0` GGUF quantization pipeline (`476.17 MiB` edge footprint). | [Showcase](https://www.dianidatalink.co.ke/products/lora-pipeline) · [Whitepaper](https://www.linkedin.com/pulse/adapting-qwen-25-kenyan-sheng-practical-lora-4-bit-gguf-hamisi-mtityo-xwhcf/) |
| **5** | Pinned Flagship | [**`kibibi-second-brain`**](https://github.com/mtityox/kibibi-second-brain) | Air-gapped enterprise Second Brain combining WAL-mode SQLite FTS5/BM25 lexical retrieval with an interactive D3.js Neural Matrix. | [Showcase](https://www.dianidatalink.co.ke/products/kibibi) · [Whitepaper](https://www.linkedin.com/pulse/kibibi-building-queryable-second-brain-enterprise-technical-mtityo-8hscf/) · [DOI Preprint](https://doi.org/10.13140/RG.2.2.23632.26886) |
| **6** | Pinned Flagship | [**`DianiDataScholarOS`**](https://github.com/mtityox/DianiDataScholarOS) | Independent Multi-Agent Academic Research Operating System driven by a deterministic SQLite Finite State Machine (FSM), ChromaDB RAG, and RBAC. | [Showcase](https://www.dianidatalink.co.ke/products/scholaros) · [Whitepaper](https://www.linkedin.com/pulse/dianidatascholaros-local-first-multi-agent-framework-academic-mtityo-zef9f/) |
| **7** | Additional Flagship | [**`diani-lead-gen`**](https://github.com/mtityox/diani-lead-gen) | 4-Layer Autonomous Multi-Agent Swarm integrating Firecrawl IT auditing, automated HTML prototype synthesis, AgentMail outreach, MoviePy/PIL video repurposing, and 24/7 Hermes HITL governance. | [Showcase](https://www.dianidatalink.co.ke/products/agent-swarm) · [LinkedIn Overview](https://lnkd.in/p/dQEEPxVD) |
| **8** | Additional Flagship | [**`DianiDatalink-Aurora-Diary-Planning-App`**](https://github.com/mtityox/DianiDatalink-Aurora-Diary-Planning-App) | Aurora Diary planning and structured productivity companion application. | [Showcase](https://www.dianidatalink.co.ke/products/aurora-diary) · [Repository](https://github.com/mtityox/DianiDatalink-Aurora-Diary-Planning-App) |
| **9** | Additional Flagship | [**`hiv-youth-counselor-edge-ai`**](https://github.com/mtityox/hiv-youth-counselor-edge-ai) | Offline-first Edge-AI HIV Youth Counselor conversational assistant using Flask (`app.py`) SSE streaming, `run.py` / `start_hivchat.bat` runners, `templates/chat.html`, `Modelfile`, `llama.cpp` server/CLI inference, and quantized `Llama-3.2-1B-Instruct.Q4_K_M.gguf` weights for low-resource (`<8 GB` RAM) environments. | [Repository](https://github.com/mtityox/hiv-youth-counselor-edge-ai) |

---

## Core Engineering & Security Tech Stack

- **Native Android & Mobile Security (`DianiDatalink-Aurora-Diary-Android`):** Kotlin, Jetpack Compose, Android 16 (API 36), SQLCipher 4.19.1 full-database encryption, Android Keystore hardware-backed AES-256-GCM key wrapping, PBKDF2-HMAC encrypted `.abak` vault backups, Zero-Network Offline Architecture.
- **Edge-AI & Multi-Agent Orchestration:** Python, `llama.cpp`, GGUF (`Q8_0`), PEFT/LoRA (Qwen 2.5), ChromaDB, SQLite FTS5/BM25, Deterministic Finite State Machines (FSM), Model Context Protocol (MCP).
- **Full-Stack Web & Enterprise Systems:** Next.js 15, TypeScript, React, FastAPI, D3.js, PostgreSQL / Supabase (Row-Level Security), Microsoft Dynamics NAV/ERP, M-Pesa Daraja & Pochi transactional reconciliation, KRA eTIMS integration, ISO 9001:2015 & Kenya ODPC governance.

---

## Verified Edge Hardware & Validation Benchmarks

- **`Edge-AI-LoRA-Pipeline` (Quantization Footprint):** `Qwen 2.5 464M` `Q8_0` GGUF (`290` tensors, `476.17 MiB` storage / `476.2 MB` RSS via `mmap`), consuming `5.9%` of `7.9 GB` DDR3 system RAM with `0 MB` disk swap on Dual-Core Intel Ivy Bridge hardware.
- **`OmniRoute-Gateway` (Dialect Routing Latency):** `2071.5 ms` corporate English (`hermes`) and `2036.5 ms` Kenyan Sheng (`sheng_qwen`) end-to-end inference under a strict `<1.8 GB` gateway RAM ceiling.
- **`DianiDataScholarOS` (Academic Validation):** Deterministic SQLite FSM transitions gated at `logic_score >= 0.80`, validated with an Oral Defense Panel pass recommendation.

---

## Contact & Architecture Inquiries

- **Enterprise Portfolio:** [https://www.dianidatalink.co.ke/portfolio](https://www.dianidatalink.co.ke/portfolio)
- **GitHub:** [https://github.com/mtityox](https://github.com/mtityox)
- **Email:** [Mtechn06@gmail.com](mailto:Mtechn06@gmail.com)

