![Nicola Mastromarino — AI Engineer | Applied AI & Cloud Systems](docs/assets/cover.png)

# Nicola Mastromarino

**AI Engineer | Applied AI & Cloud Systems**

AI Engineer at **Machine Learning Reply**, previously Cloud Consultant at **Nimbus Reply**. I design and build applied AI systems and cloud-native architectures, combining retrieval-grounded generation, agentic tooling, and infrastructure security.

[Portfolio](https://nicolam99.github.io/) · [LinkedIn](https://www.linkedin.com/in/nicola-mastromarino-3a3b74189/) · [Email](mailto:nickmastromarino54@gmail.com)

---

## Core Areas

- **Retrieval-Augmented Generation & GraphRAG:** Hybrid lexical/dense retrieval, Reciprocal Rank Fusion, knowledge-graph subgraph grounding, and explicit abstention mechanisms.
- **Agentic AI & Model Context Protocol (MCP):** Deterministic tool contracts, schema-validated MCP servers, and multi-agent workflow orchestration (Google ADK, Python).
- **LLMOps & Evaluation:** Parameter-efficient fine-tuning (4-bit QLoRA), reproducible evaluation pipelines, and failure/hallucination analysis.
- **Cloud-Native Systems & AI Security:** Google Cloud, AWS, FastAPI microservices, Docker, Terraform policy enforcement, least-privilege IAM/RBAC, and secret redaction.

---

## Featured Repositories

| Repository | Domain | Technical Scope |
| :--- | :--- | :--- |
| [**Medical RAG QA**](https://github.com/NicolaM99/medical-rag-qa) | RAG · Biomedical NLP | Research prototype over ~100K MIMIC-III clinical notes combining BM25 + PubMedBERT/FAISS retrieval, RRF, and 4-bit QLoRA fine-tuning of BioMistral-7B (`Token F1 0.261` vs. `0.090` baseline; `No-Answer Accuracy 51.4%`). |
| [**FactKG — GraphRAG**](https://github.com/NicolaM99/factkg-graphrag) | GraphRAG · Fact Verification | Knowledge-graph-grounded claim verification over DBpedia 2015 (`9.9M` nodes) using 1-hop subgraph retrieval and 4-bit Llama-3 8B Instruct (`73.50%` accuracy across `9,041` FactKG claims). |
| [**TF Guard MCP**](https://github.com/NicolaM99/tf-guard-mcp) | Agentic AI · Cloud Security | Read-only Python MCP server (`v0.1.0`, Beta) providing deterministic Terraform drift inspection, static security policy auditing (`8` cloud rules), sensitive output redaction, and isolated sandbox patch validation. |
| [**Clinical Text Engine**](https://github.com/NicolaM99/clinical-text-de-identification-normalization-engine) | Cloud-Native NLP · FastAPI | Lightweight rule-based FastAPI service for pattern redaction, clinical shorthand expansion (`27` canonical terms), and boundary-aware text chunking with Docker and AWS Lambda (`Mangum`) packaging. |
| [**Facial Expression Recognition**](https://github.com/NicolaM99/Facial-Expression-Recognition-for-Social-Robot-Interaction) | Computer Vision · HRI | Undergraduate thesis archive evaluating Residual Masking Networks on AffectNet (`57.2%` 7-class accuracy, $\kappa = 0.501$) alongside a systematic PICO/SPIDER literature review for social robotics. |
| [**Engineering Portfolio**](https://github.com/NicolaM99/NicolaM99.github.io) | Web · GitHub Pages | Source repository for [nicolam99.github.io](https://nicolam99.github.io/), featuring interactive architecture blueprints, project documentation, and machine-readable metadata ([`llms.txt`](https://nicolam99.github.io/llms.txt)). |

---

## Experience & Education

- **AI Engineer** — *Machine Learning Reply* (`Sep 2026 – Present`): Enterprise GenAI platforms, LLM document agents, and deployment governance.
- **Cloud Consultant** — *Nimbus Reply* (`Apr 2025 – Sep 2026`): Multi-cloud Python automation (Morpheus API), cross-platform data reconciliation, RBAC/secret auditing, and DevSecOps CI/CD pipelines.
- **Education** — *University of Bari Aldo Moro*:
  - MSc in Computer Science — Artificial Intelligence curriculum *(in progress)*
  - Short Master in Generative AI *(2025–2026)*
  - BSc in Computer Science *(2021–2024)*

---

## Certifications

- **Google Cloud Partner Specialist** — Gemini Enterprise Agent Development *(2026–2027)*
- **Google Cloud Partner Specialist** — Gemini Enterprise Deployment *(2026–2027)*
- **Google Cloud Certified** — Cloud Digital Leader *(2025–2028)*
