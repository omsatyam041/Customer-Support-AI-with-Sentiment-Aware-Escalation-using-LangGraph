# 🤖 Customer Support AI with Escalation Logic (LangGraph)

This project is an end-to-end **Customer Support AI system** built using **LangGraph** and a **local LLM (Ollama)**.  
The system intelligently handles customer queries, remembers conversation history, and escalates complex issues to human support when required.

---

## 🚀 Key Features

- 🧠 Intelligent intent classification (billing / technical / general)
- 💬 Context-aware responses with memory
- 🚨 Automatic escalation for critical issues
- 🤝 Multi-agent architecture using LangGraph
- 💻 Fully local & free (no API, no billing)

---

## 🧩 Architecture Overview

The system is designed as a **multi-agent workflow** using LangGraph:

1. **Classifier Agent**
   - Understands the user's intent
   - Decides the next path (support or escalation)

2. **Support Agent**
   - Handles normal customer queries
   - Uses conversation history for better replies

3. **Escalation Agent**
   - Activated for billing, refunds, or repeated issues
   - Simulates human support handoff

4. **Memory**
   - Stores past interactions
   - Enables contextual conversations

---

## 🛠️ Tech Stack

- Python
- LangGraph
- LangChain
- Ollama (phi-3 / tiny models)
- Jupyter Notebook

---

## 📂 Project Structure

```text
├── support_ai.ipynb
├── README.md
└── requirements.txt


