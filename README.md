# 🤖 Agentic AI Learning Journey

This repo is my learning journey through an **Agentic AI course**. Whatever is taught in class, I document here in my own words with notes, diagrams and code.

> **Goal:** Not to build LLMs, but to learn how to build **AI Agents, Multi-Agent Orchestrators, AI Governance and AI Gateways** on top of them.

---

## 📚 Topics Covered

| # | Topic | Status |
|---|-------|--------|
| 01 | [AI Agent Architecture](./01-agent-architecture) | ✅ Done |
| 02 | [IoT Ingestion Use Case (Axion Systems)](./02-iot-ingestion-usecase) | ✅ Done |
| 03 | MCP Servers (Kubernetes, ADO) | 🔜 Upcoming |
| 04 | RAG + Vector DB + Embeddings | 🔜 Upcoming |
| 05 | Multi-Agent Orchestration | 🔜 Upcoming |
| 06 | AI Governance & AI Gateway | 🔜 Upcoming |
| 07 | Final Project | 🔜 Upcoming |

---

## 🗂️ Repo Structure

```
agentic-ai-learning-journey/
├── README.md
├── .gitignore
├── 01-agent-architecture/
│   ├── README.md
│   ├── notes.md
│   └── agent-architecture.png
├── 02-iot-ingestion-usecase/
│   ├── README.md
│   └── iot-ingestion-architecture.png
├── 03-mcp-servers/
├── 04-rag-basics/
└── projects/
```

---

## 🧠 Key Takeaways (So Far)

1. **An LLM's knowledge is limited.** It can only answer based on what it learned during training. For live data and real actions, it needs tools.
2. **Agent = LLM + Tools + Memory/Knowledge.** The agent decides what to do, the LLM does the reasoning, and the tools do the work.
3. **MCP (Model Context Protocol)** is a standard way to expose tools to agents.
4. **RAG** is how an LLM gets access to your private data.
5. The real opportunity is in **agents, orchestration, governance and gateways**, not in building LLMs from scratch.

---

## ▶️ How to Use

```bash
git clone https://github.com/aniket-devop/agentic-ai-learning-journey.git
cd agentic-ai-learning-journey
```

Read the `README.md` inside each folder for a summary of that topic and instructions to run the code.

---

## ⚠️ Notes

- Never commit API keys. Use a `.env` file (already listed in `.gitignore`).
- These are personal learning notes, not official documentation.

---

## 👤 Author

**Aniket Kumar** · [GitHub](https://github.com/aniket-devop)
