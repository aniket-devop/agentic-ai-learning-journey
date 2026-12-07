# 02 – IoT Data Ingestion Use Case (Axion Systems)

![IoT Ingestion Architecture](./iot-ingestion-architecture.png)

## 📌 Scenario

Ek industrial company ke **5 plants** hain:
- EAST Refinery
- WEST Refinery
- NORTH Refinery
- Central Plant
- SOUTH Plant

Har plant me **Pumps, Compressors aur Motors** lage hain, aur **har machine ke saath ek IoT device** hai jo sensor data (temperature, pressure, vibration, etc.) bhejta hai.

## 🔄 Data Flow

```
Machines (Pump / Compressor / Motor)
        ↓
   IoT Devices
        ↓
Axion Ingestion Service (ingest.axionsystems.de)
        ↓
     PostgreSQL
```

1. IoT devices machines ka data collect karte hain
2. Saara data **Axion Ingestion Service** ko jata hai
3. Ingestion service data ko **PostgreSQL** me store karti hai

## 🤖 Agentic AI se kya connection?

Ye diagram **data layer** hai. Iske upar ek AI Agent laga sakte hain:

| User ka sawal | Agent kya karega |
|---------------|------------------|
| "Pump1 ka latest temperature kya hai?" | PostgreSQL MCP tool se query chalayega |
| "Kaunsi compressor me anomaly hai?" | Data fetch karke LLM se analyse karayega |
| "East Refinery ki saari motors ka status batao" | Multiple tool calls karke summary dega |

Yaani **PostgreSQL = knowledge/data source**, aur **Agent + MCP = us data se baat karne ka tareeka**.

## 💡 Seekhne wali baatein

- Real-world me data pehle **ingestion layer** se hota hua DB me aata hai
- Agent seedha devices se nahi, **DB / API (tools)** ke through data uthata hai
- Is tarah ke use cases me agents se **predictive maintenance** aur **monitoring** kiya ja sakta hai

## 🛠️ Idea for Project

> Ek **"Plant Assistant" agent** banao jo PostgreSQL MCP se connect ho aur plant ki machines ke baare me sawalon ke jawab de.
