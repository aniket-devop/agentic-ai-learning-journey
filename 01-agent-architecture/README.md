# 01 – AI Agent Architecture

Is topic me seekha ki ek **AI Agent** andar se kaise kaam karta hai aur wo LLM, tools, MCP servers aur RAG ke saath kaise judta hai.

![AI Agent Architecture](./agent-architecture.png)

## 📌 Ek line me

> **AI Agent** user ka sawal leta hai → **LLM** se poochta hai kya karna hai → zaroorat pade to **Tools / MCP Servers** call karta hai → result wapas LLM ko deta hai → final jawab user ko.

## 🧩 Components

| Component | Kaam |
|-----------|------|
| **Chatbot Interface** | User yahan sawal likhta hai |
| **AI Agent** | Beech ka "manager", sab kuch coordinate karta hai |
| **LLM Model** | Dimaag (GPT, Claude Opus, Fable etc.), reasoning karta hai |
| **Tools** | Agent ke "haath" – actual kaam karte hain |
| **MCP Servers** | Tools ko standard tareeke se expose karte hain (Kubernetes MCP, ADO MCP) |
| **RAG + Vector DB + Embeddings** | Private/custom knowledge dene ke liye |

## 🔄 Example Flow

**User:** *"How many pods are running in Kubernetes?"*

1. Chatbot sawal Agent ko bhejta hai
2. Agent sawal LLM ko bhejta hai
3. LLM bolta hai: "Mere paas live data nahi hai, `Get pods` tool call karo"
4. Agent **Kubernetes MCP** ka `Get pods` call karta hai
5. Tool ka result Agent ko milta hai, wo LLM ko deta hai
6. LLM final jawab banata hai: *"12 pods running hain"*
7. Agent jawab user ko dikha deta hai

Detailed notes: [notes.md](./notes.md)
