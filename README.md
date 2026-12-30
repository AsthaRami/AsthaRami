<img src="./banner.svg" alt="Aastha Rami Banner" width="100%" />
# Hi, I'm Aastha Rami

Final-year **B.Tech Information Technology** student transitioning into **AI/ML & Generative AI Engineering**.  
I enjoy building end-to-end systems—from **Hybrid RAG and Multi-Agent workflows** to **full-stack web deployments** using Python and React.

<p>
  <a href="https://linkedin.com/in/astharami">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:ramiaastha80@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

## Live Projects

### 1. Multi-Agent Policy Operations System (`multi-agent-helpdesk`)
- **What it does:** A LangGraph-powered helpdesk that routes user queries across a **Policy RAG Agent**, a **Working-Day SLA Calculator**, and a **Support Ticket Drafter**.
- **Key highlights:** Grounded page-level citations, `No Direct Match` fallback handling, a live **Agent Execution Trace**, and optional session-isolated PDF uploads (up to 50 pages).
- **Links:** [Live App](https://multi-agent-appdesk-4zstaexhzgnnsadktsga9r.streamlit.app/) · [GitHub Repo](https://github.com/AsthaRami/multi-agent-helpdesk)
- **Stack:** `Python` `LangGraph` `Groq API` `Streamlit` `Hybrid RAG`

### 2. Tomato AI Platform (LLM Gateway & Refund Agent)
- **What it does:** Multi-provider AI routing gateway built for the **AccioJob India AI Open Contest (Scale track)** to power a customer-support and refund agent.
- **Key highlights:** Routes across **Gemini** and **Groq** with circuit-breaker failover, semantic caching, PII redaction, guardrails, and prompt v1/v2 evaluations.
- **Links:** [Live App](https://tomato-ai-platform-seven.vercel.app)
- **Stack:** `FastAPI` `Gemini API` `Groq API` `Redis` `PostgreSQL (pgvector)` `Vercel`

### 3. Hybrid Policy RAG Engine (`hybrid-policy-rag`)
- **What it does:** Reusable document retrieval pipeline combining **FAISS** dense vector search (`gemini-embedding-001`) and **BM25** lexical search.
- **Key highlights:** Returns traceable source-file and page-level citations via a clean `query_policy_rag()` interface used as a tool in `multi-agent-helpdesk`.
- **Links:** [GitHub Repo](https://github.com/AsthaRami/hybrid-policy-rag)
- **Stack:** `Python` `FAISS` `BM25` `Gemini Embeddings` `Streamlit`

### 4. AI-CROPSTRESS (Crop Stress & Pest Detection)
- **What it does:** Real-time crop disease and pest detection web app built with **YOLOv8**, **EfficientNet-B0**, and **MobileNetV3**, paired with **Grad-CAM heatmaps** and an **AI Kisan Bot** (Gemini API).
- **Key highlights:** Separate React frontend and Flask REST API with user authentication and an agronomist portal.
- **Links:** [Live App](https://astharami.github.io/AI-CROPSTRESS/) · [GitHub Repo](https://github.com/AsthaRami/AI-CROPSTRESS)
- **Stack:** `Python` `TensorFlow` `YOLOv8` `OpenCV` `Flask` `React.js` `SQLite`

---

## Tech Stack

- **Languages:** Python, JavaScript, SQL, PHP
- **AI / ML & GenAI:** LangGraph, LangChain, Hybrid RAG (FAISS, BM25), TensorFlow, YOLOv8, OpenCV, Google Gemini API, Groq API, Prompt Engineering
- **Backend & Databases:** FastAPI, Flask, Django, Node.js, PostgreSQL (`pgvector`), Redis, SQLite, MySQL
- **Frontend & UI:** React.js, HTML5, CSS3, Tailwind CSS, Streamlit
- **Tools & Deployment:** Git, GitHub, VS Code, Cursor, Streamlit Cloud, Vercel, Render, GitHub Pages

---

## Currently Exploring
- **RAG evaluation & grounding reliability**
- **Multi-agent orchestration & low-latency LLM routing**
- **SAP Analytics Cloud** alongside 8th-semester B.Tech IT coursework

<br />

*Always open to connecting on **AI/ML, Generative AI, and Full-Stack AI** roles or collaborations.*
