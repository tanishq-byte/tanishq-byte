<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=auto&height=200&section=header&text=Hey%20I'm%20Tanishq&fontSize=70&animation=fadeIn" width="100%" alt="Hey, I'm Tanishq" />
  <h3>AI/ML Engineer | Computer Science Student | Distributed Systems & AI Security</h3>
  <a href="https://www.linkedin.com/in/tanishq-khetwal-8563a2330">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:tanishqkhetwall@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://discordapp.com/users/766851041312112671">
    <img src="https://img.shields.io/badge/Discord-7289DA?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
  </a>
</div>

———

### 👨‍💻 About Me

I'm a Computer Science student based in Bangalore building production-minded systems across **Generative AI, Computer Vision, AI Security, and Distributed ML**. My work spans local RAG pipelines, agent guardrails, parameter-efficient fine-tuning, Kubernetes-backed ML services, and smart contracts.

- 🎓 Pursuing a **B.E. in Computer Science — IoT, Blockchain and Cyber Security** at Dayananda Sagar College of Engineering (2024–2028), CGPA **8.8/10**.
- 🔬 Former **Computer Vision Intern at E-refresh**, fine-tuning Vision Transformers (`93%` accuracy) and building RGB-D depth upsampling pipelines for robotic fruit picking.
- 🛡️ Built **rag-guard**, a 100% local two-way security firewall for AI agents and RAG pipelines with 1-line setup via Python SDK, MCP, and Claude Code hooks.
- ✈️ Built an **Aircraft Maintenance RAG Assistant** evaluated on FAA maintenance records (`98.99%` Recall@5, `100%` Recall@10, `0.963` MRR@5).
- 📜 Co-inventor on a filed **Indian patent application** (`202641027095 A`) for decentralized carbon asset lifecycle governance.

———

### 💼 Experience

**Computer Vision Intern (Remote) · E-refresh**
*May 2025 – October 2025*

- Fine-tuned **ViT-Base with LoRA** (PyTorch, Hugging Face) for blueberry growth-stage classification, achieving **93% accuracy** on 1,105 images across 4 stages (up from a 78% baseline).
- Built classification and segmentation models on strawberry and blueberry datasets.
- Engineered a depth-image upsampling pipeline (**Joint Bilateral Upsampling + lightweight CNN**) for Orbbec 335 RGB-D data, producing 3D `(X, Y, Z)` coordinates for a robotic fruit-picking arm.
- Researched and compared 2.5D RGB-D vs. 3D point-cloud pipelines for robotic plant pick-and-place, selecting 2.5D depth processing for lower computational and memory overhead.

———

### 🛠️ Technical Skills

<table align="center" width="100%">
  <tr>
    <td align="center" width="50%">
      <h4>Languages</h4>
      <img src="https://skillicons.dev/icons?i=python,c,cpp,java,solidity,ts" alt="Languages" />
      <p>Python · SQL · Solidity · C · C++ · Java · TypeScript</p>
    </td>
    <td align="center" width="50%">
      <h4>Machine Learning & Data</h4>
      <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv" alt="Machine Learning" />
      <p>PyTorch · TensorFlow · scikit-learn · OpenCV<br />Hugging Face · Pandas · NumPy</p>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <h4>Generative AI & LLMs</h4>
      <img src="https://img.shields.io/badge/🤗_Hugging_Face-FFD21E?style=for-the-badge" alt="Hugging Face" />
      <br />
      <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
      <p>RAG · LlamaIndex · LangChain · Qdrant<br />Transformers · LoRA · QLoRA · Ollama</p>
    </td>
    <td align="center" width="50%">
      <h4>AI Agents & Security</h4>
      <img src="https://img.shields.io/badge/CrewAI-FF5A50?style=for-the-badge&logo=crewai&logoColor=white" alt="CrewAI" />
      <br />
      <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code" />
      <p>CrewAI · Hermes Agent · Claude Code<br />MCP · Microsoft Presidio · Prompt Guardrails</p>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <h4>Backend & Deployment</h4>
      <img src="https://skillicons.dev/icons?i=fastapi,kafka,postgres,docker,kubernetes,git" alt="Backend and Deployment" />
      <p>FastAPI · Kafka · PostgreSQL · SQLite<br />Docker · Kubernetes · Prometheus · Grafana · Git</p>
    </td>
    <td align="center" width="50%">
      <h4>Cloud & Web / Blockchain</h4>
      <img src="https://skillicons.dev/icons?i=aws,react,express,mongodb" alt="Cloud and Web" />
      <p>AWS (EC2, S3, IAM) · IBM Cloud<br />React · Express · MongoDB · Solidity Smart Contracts</p>
    </td>
  </tr>
</table>

———

### 📂 Featured Projects

#### 🛡️ rag-guard: Bidirectional AI Agent & RAG Firewall

A lightweight, 100% local two-way security firewall that protects AI agents and RAG pipelines from prompt injections going in and data leaks coming out.

- Supports 1-line integration via a **Python SDK**, a 3-tool **MCP** stdio server, and deterministic **Claude Code** lifecycle hooks (`UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`).
- Combines Unicode/Base64 normalization, sliding-window prompt-injection scoring, Spotlighting context isolation, outbound PII/secret redaction (Presidio + regex fallback), canary tokens, and SQLite audit logging (**74/74** passing tests).
- Benchmarked on CPU (`n=200` per dataset) at **39.4 ms P50 / 52.4 ms P95** full-pipeline latency, achieving **100% indirect RAG injection recall**, **100% outbound catch rate**, and **0.0% benign FPR** at `th=0.7`.

**Stack:** Python · Transformers · Presidio · MCP · Claude Code Hooks · SQLite

#### ✈️ Aircraft Maintenance Troubleshooting Assistant (RAG)

A local dense-retrieval RAG assistant built over FAA maintenance records with citation auditing.

- Built a dense-retrieval pipeline using `BAAI/bge-small-en-v1.5` embeddings, **Qdrant** vector search, and **Qwen2.5:3B** via Ollama over 100 FAA maintenance records.
- Evaluated retrieval on 45 answerable questions, achieving **98.99% Recall@5**, **100% Recall@10**, and **0.963 MRR@5** at **87.48 ms P95** retrieval latency.
- Audited generation across 60 queries (including 15 unanswerable cases), measuring **100% validity and context support** among emitted citations and **75.6% citation coverage**.

**Stack:** Python · BGE · Qdrant · Ollama · Qwen2.5:3B

#### 🧩 Cluster Flow: Distributed Image Deduplication & Clustering

A distributed pipeline for grouping near-duplicate images at scale with Kubernetes deployment.

- Combined **MobileNetV3/CLIP** embeddings, pHash, SHA-256, and **DBSCAN** behind a FastAPI REST API and Streamlit UI, orchestrated with **Kafka**, **Qdrant**, and **Kubernetes**.
- Achieved **0.925 F1** on a 24-image synthetic benchmark (6 scenes × 4 variants), extracting **54.8 img/s** with MobileNetV3 (`11.6 img/s` with CLIP).
- Diagnosed Kubernetes throughput degradation across a 1–8 replica scaling benchmark (8-partition Kafka topic) from `9.56 img/s` at 1 worker to `0.74 img/s` at 8 replicas due to CPU saturation and thread oversubscription.

**Stack:** Python · FastAPI · Kafka · Qdrant · Kubernetes · Streamlit

#### 📝 void 1.0: AI Automated Exam Grading Platform

A full-stack multi-agent platform that converts question papers, answer keys, and handwritten sheets into AI-generated scores, feedback, and per-student PDF reports.

- Architected a multi-service pipeline with an **Express/MongoDB** backend (JWT auth, Cloudinary storage) calling a stateless **FastAPI** service powered by **CrewAI** evaluation agents, paired with a **React** tracking dashboard.

**Stack:** React · TypeScript · Express · MongoDB · FastAPI · CrewAI

———

### 📜 Patent Application

**Decentralized System and Method for Lifecycle Governance of Carbon Assets via Smart Contracts**

- **Indian Patent Application No.:** `202641027095 A` · **Filed:** March 2026
- Co-inventor on a 6-person team at Dayananda Sagar College of Engineering.
- Architected a hybrid DApp combining Solidity smart contracts, off-chain storage, and cryptographic verification to automate carbon credit trading without centralized intermediaries.

———

### 🏆 Achievements & Certifications

- 🏅 **Competitive Hackathons:** Participated in **7+ hackathons**, placing **Top 5 in 4+ events** for building functional, rapid-prototyped solutions under tight deadlines.
- ☁️ **Leadership:** Core Member, **AWS Builder Club, DSCE** — hosted **Altaria** (national-level 24-hour hackathon with 60+ teams across 3 tracks) and a 6-hour **CTF** with 40+ teams.
- 🎓 **Certifications:** *AI Fundamentals* — Google (Coursera, Dec 2026) · *Cloud Computing Fundamentals* — IBM SkillsBuild (Nov 2026)
