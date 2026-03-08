<div align="center">

# 🛡️ HITL Checkpoint

### Human-in-the-Loop Framework for Medical LLMs

**Insert human review checkpoints into LLM pipelines at configurable confidence thresholds.**

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![LangChain](https://img.shields.io/badge/LangChain-Compatible-orange.svg)](#)
[![Agentic AI](https://img.shields.io/badge/Agentic_AI-Framework-darkblue.svg)](#)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## 🧠 Why I Built This

> **Insert human review checkpoints into LLM pipelines at configurable confidence thresholds.**

In clinical AI, a hallucinated medication name isn't a funny demo failure — it's a patient safety incident.

HITL Checkpoint is a reusable Python framework for inserting human review checkpoints into LLM pipelines at configurable confidence thresholds. When the model isn't sure enough, a human gets asked.

The framework includes:
- **Checkpoint UI** — A review interface for clinicians to approve, reject, or modify LLM outputs
- **Audit Log** — Every decision, human or machine, is logged with timestamps and confidence scores
- **Escalation Routing** — Low-confidence outputs route to senior reviewers automatically
- **Configurable Thresholds** — Set different confidence requirements for different risk levels

Built for contexts where getting it wrong has real consequences.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🛡️ **Configurable Checkpoints** | Set confidence thresholds per output type — medication, diagnosis, procedure |
| 👤 **Review Interface** | Clean UI for human reviewers to approve/reject/modify outputs |
| 📋 **Audit Logging** | Every decision logged with confidence score, reviewer, and timestamp |
| 🔀 **Escalation Routing** | Auto-routes low-confidence items to senior reviewers |
| 🎮 **Demo Mode** | Full simulation without API keys |
| 🔌 **LangChain Compatible** | Drop-in middleware for existing LangChain pipelines |

---

## 🚀 Quick Start

```bash
git clone https://github.com/tekigowtham2204/hitl-checkpoint.git
cd hitl-checkpoint
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

---

## 🎮 How It Works

1. **Configure confidence thresholds for each output category**
2. **LLM generates output with confidence metadata**
3. **Checkpoint intercepts outputs below threshold**
4. **Human reviewer approves, rejects, or modifies via UI**
5. **All decisions logged to audit trail for compliance**

---

## 📁 Project Structure

```
hitl-checkpoint/
├── app.py                          # Streamlit entry point with review dashboard
├── src/
│   ├── core/
│   │   ├── checkpoint.py          # Checkpoint engine with configurable thresholds
│   │   └── audit.py               # Audit logging and escalation routing
│   └── llm/
│       └── base.py                 # LLM abstraction layer
├── requirements.txt
├── .env.example
├── .gitignore
└── LICENSE
```

---

## 🛠️ Stack

Agentic AI · LangChain · Python · HITL Design

---

## 👤 Author

**Gowtham Bhaskar Teki**
- GitHub: [@tekigowtham2204](https://github.com/tekigowtham2204)
- LinkedIn: [gowthambhaskar](https://linkedin.com/in/gowthambhaskar)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
