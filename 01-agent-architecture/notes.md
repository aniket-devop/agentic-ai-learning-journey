# 📝 Notes: AI Agent Architecture

## 1. Big Picture (Sir ki baat)

- **LLM models banane ki zaroorat nahi.** Badi companies (OpenAI, Anthropic, Google) already bana rahi hain.
- Hume seekhna hai:
  - AI Agents banana
  - Multi-Agent Orchestrators
  - AI Governance
  - AI Gateway
- **Job aur paisa yahin hai**, kyunki companies ko LLM nahi, LLM ko apne systems se jodne wale log chahiye.

---

## 2. LLM ki limitation

> **LLM utna hi bol paega jitna usko gyan hai.**

LLM ke saath ye problems hain:

| Problem | Example |
|---------|---------|
| Live data nahi pata | "Abhi kitne pods chal rahe hain?" |
| Private data nahi pata | "Hamari company ki leave policy kya hai?" |
| Action nahi le sakta | "Ye pipeline run kar do" |
| Knowledge cutoff hota hai | Training ke baad ki cheezein nahi pata |

**Solution:** LLM ko **Tools** aur **Knowledge (RAG)** do. Isi ko milake **Agent** banta hai.

---

## 3. Agent kya hota hai?

```
Agent = LLM (dimaag) + Tools (haath) + Knowledge/Memory (yaadasht) + Loop (soch → kaam → check)
```

- **Chatbot:** sirf jawab deta hai
- **Agent:** jawab ke saath **kaam bhi karta hai** aur decide karta hai ki kaunsa tool kab use karna hai

---

## 4. Architecture ke parts

### 4.1 Chatbot Interface
User ka input/output yahin hota hai (web UI, Slack, Teams, etc.).

### 4.2 AI Agent
- User ka message receive karta hai
- LLM ko call karta hai
- LLM ke decision ke hisaab se tools call karta hai
- Result LLM ko wapas deta hai
- Final answer user ko bhejta hai

### 4.3 LLM Model
GPT, Claude Opus, Fable jaise models. Ye **reasoning** karta hai: "Is sawal ka jawab dene ke liye mujhe kaunsa tool chahiye?"

### 4.4 Tools (Haath1, Haath2)
Diagram me sir ne tools ko "Haath" kaha hai, yaani agent ke haath jo kaam karte hain.
- **Haath1 → Kubernetes MCP**
- **Haath2 → ADO MCP**

### 4.5 MCP Servers (Model Context Protocol)
Tools ko expose karne ka **standard tareeka**. Har MCP server ke andar kai tools hote hain.

| MCP Server | Tools |
|------------|-------|
| **Kubernetes MCP** | Get pods, Get pod logs, Get deployments |
| **ADO MCP** (Azure DevOps) | Get work items, Get pipelines, ... |

**Fayda:** ek baar MCP server ban gaya to koi bhi agent usko use kar sakta hai, har baar naya integration likhne ki zaroorat nahi.

### 4.6 RAG + Vector DB + Embeddings
Private documents ko LLM tak pahunchane ka tareeka:

1. Documents ko chhote **chunks** me todo
2. Har chunk ka **embedding** (numbers ka vector) banao
3. Embeddings ko **Vector DB** me store karo
4. User ka sawal aaye to similar chunks dhundo
5. Wo chunks LLM ko context ke roop me do

---

## 5. Step-by-step Flow

```mermaid
sequenceDiagram
    participant U as User
    participant A as AI Agent
    participant L as LLM
    participant M as K8s MCP

    U->>A: How many pods are running?
    A->>L: Question + available tools
    L-->>A: Call tool: get_pods
    A->>M: get_pods()
    M-->>A: [pod1, pod2, ... pod12]
    A->>L: Tool result
    L-->>A: 12 pods are running
    A-->>U: 12 pods are running
```

---

## 6. Ye yaad rakhna (Quick Revision)

- ✅ LLM = dimaag, Tools = haath
- ✅ Agent LLM ko tools ke saath jodta hai
- ✅ MCP = tools ka standard interface
- ✅ RAG = private knowledge dene ka tareeka
- ✅ LLM banane se zyada zaroori hai **LLM ke upar systems banana**

---

## 7. Interview Questions (practice)

1. LLM aur AI Agent me kya farak hai?
2. MCP kya hai aur kyun zaroori hai?
3. RAG kab use karte hain aur fine-tuning kab?
4. Agent ko tool call karna kaise pata chalta hai?
5. AI Gateway aur AI Governance kyun chahiye?

---

## 8. Next Steps

- [ ] Ek simple Python agent banana jo fake `get_pods()` tool call kare
- [ ] Ek chhota MCP server banana
- [ ] RAG ka mini demo banana
