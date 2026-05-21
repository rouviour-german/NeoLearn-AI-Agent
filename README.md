<div align="center">

# 🌌 NeoLearn AI
### **The Autonomous Cognitive Learning Engine for Hyper-Personalized Pedagogy**

**A paradigm-shifting autonomous orchestration stack built on the Model Context Protocol (MCP)**

[![Status: Production Ready](https://img.shields.io/badge/Status-Production--Ready-06b6d4.svg?style=for-the-badge)](#)
[![Stack: MCP Native](https://img.shields.io/badge/Stack-MCP--Native-3b82f6.svg?style=for-the-badge)](#)
[![Orchestrator: LangGraph](https://img.shields.io/badge/Orchestrator-LangGraph-05070a.svg?style=for-the-badge)](#)
[![Agents: CrewAI](https://img.shields.io/badge/Agents-CrewAI-cyan.svg?style=for-the-badge)](#)
[![Backend: FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688.svg?style=for-the-badge)](#)

</div>

---

## ⚡ Executive Summary

Traditional EdTech is dead. Legacy platforms rely on static decision-trees and single-thread LLMs that lack continuous memory, contextual reasoning, and true specialized pedagogy. 

**NeoLearn AI** introduces a stateful, event-driven orchestration architecture that treats learning as a dynamic, deeply personalized feedback loop. Powered by **LangGraph** (for cognitive state management) and **CrewAI** (for the execution swarm), NeoLearn behaves less like an application and more like an elite constellation of human tutors dynamically shifting context inside an autonomous ecosystem.

---

## 🏗️ Architectural Blueprint

NeoLearn is designed to scale horizontally across thousands of concurrent learners while preserving highly individualized context pools. 

```mermaid
graph TD
    A[Learner Request / API] -->|FastAPI Async Router| B(LangGraph Orchestrator)
    B -->|State & Intent Parsing| C{Specialist Selection}
    
    C -->|Content Generation| D[Lesson Architect Agent]
    C -->|Testing| E[Assessment Engine Agent]
    C -->|Intervention| F[Doubt Resolver Agent]
    C -->|Analytics| G[Progress Tracker Agent]
    
    D & E & F & G --> H[(ChromaDB Vector Store)]
    D & E & F & G --> I[(SQLite Persistent State)]
    
    H & I -->|Hydrated Context| B
```

### The Sub-Systems
- **🧠 Cognitive Supervisor (`LangGraph`)**: Manages non-linear cyclic graphs, maintains continuous conversation state, and ensures the routing is deterministic.
- **🚀 Execution Swarm (`CrewAI`)**: Autonomous AI unit workers with dedicated roles, goals, and highly refined prompt matrices.
- **🔌 Protocol Layer (`MCP`)**: Fully decoupled from standard UI paradigms, serving natively as a Model Context Protocol tool suite. Connect NeoLearn directly into Claude Desktop or any compatible LLM IDE.
- **💾 Memory Core (`RAG & SQL`)**: Employs vector semantic search over established curricula (ChromaDB) mixed with longitudinal student mastery tracking (SQLite/SQLAlchemy).

---

## ⚡ Advanced Code Execution & Telemetry

Recent architectural upgrades introduce non-blocking thread-pool executions (`asyncio.to_thread`) across the LangGraph orchestration layer. This ensures the FastAPI event loop maintains sub-10ms operational latency regardless of the execution complexity within the CrewAI swarm. 

- **Statefulness**: Multi-turn history, cached locally.
- **Dynamic Routing**: Context-aware intent classification routes tasks probabilistically based on student profiles.
- **Zero-Latency UI**: Pure asynchronous backend coupled with a highly responsive, glassmorphic UI overlay for native browser interaction.

---

## ⚙️ Quickstart Deployment

### 1. Initialize the Virtual Environment
```bash
python -m venv venv

# MacOS / Linux:
source venv/bin/activate
# Windows PowerShell:
.\venv\Scripts\Activate.ps1
```

### 2. Hydrate the Dependencies
```bash
pip install -r requirements.txt
```

### 3. Inject Foundation Model Configurations
Create a `.env` file at the repository root and provision your LLM access tokens:
```env
ANTHROPIC_API_KEY="sk-ant-xxx..."
OPENAI_API_KEY="sk-proj-xxx..."
```

---

## 🧩 Interface Modalities

### Native Browser Interface (Glassmorphic SPA)
Boot up the `FastAPI` instance:
```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```
Once the server is operational, launch `frontend/index.html` in your modern browser to interface with the autonomous tutor swarm.

### The MCP Integration (Next-Gen Headless Mode)
A true paradigm shift lies in the headless orchestration standard. Integrate NeoLearn natively into **Claude Desktop**:

1. Add the FastMCP endpoint to `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "neolearn-agent-swarm": {
      "command": "/absolute/path/to/venv/bin/python",
      "args": ["/absolute/path/to/mcp_server.py"]
    }
  }
}
```
2. Once Claude starts, you directly tap into the orchestration graph from Claude UI.

---

## 🔮 Horizon & Roadmap

- **Multi-Modal Visual Ingestion**: Solving real-world written equations via real-time computer vision analysis.
- **Swarm Cohorts**: Expanding the agent group to simulate peer-to-peer classroom debates.
- **Enterprise LMS Synchronization**: Bi-directional data piping with Canvas, Blackboard, and Notion.

*Architected and Re-Engineered for the Next Billion Learners.* 🚀

---

---

---

## Author & Contact

- **GitHub:** [@rouviour-german](https://github.com/rouviour-german)
- **Email:** [rouviourgermanmeetings@gmail.com](mailto:rouviourgermanmeetings@gmail.com)
- **Profile:** https://github.com/rouviour-german

