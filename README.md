# Building Agents

> **Beginner AI course — 4 modules, ~2.5h, zero prior agent experience needed.**  
> Part of [AI Courses](https://rajeevraibhatia.com/ai-courses) by [Rajeev Rai Bhatia](https://rajeevraibhatia.com)

[![Course](https://img.shields.io/badge/Full%20Course-rajeevraibhatia.com-7c3aed?style=for-the-badge)](https://rajeevraibhatia.com/ai-courses/building-agents)
[![Stars](https://img.shields.io/github/stars/rajeevraibhatia/building-agents?style=for-the-badge&color=yellow)](https://github.com/rajeevraibhatia/building-agents/stargazers)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

Go from **zero to a working AI agent** in four short modules. Each module has a reading section on the course site and a runnable Google Colab notebook.

---

## Modules

| # | Module | Key Concepts | Time | Notebook |
|---|--------|-------------|------|----------|
| 1 | **Your First Agent** | LLM API basics, the agent loop, tool calling | ~30 min | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rajeevraibhatia/building-agents/blob/main/notebooks/m1_first_agent.ipynb) |
| 2 | **Tools & Memory** | Tool schemas, function calling, conversation history | ~45 min | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rajeevraibhatia/building-agents/blob/main/notebooks/m2_tools_memory.ipynb) |
| 3 | **Loops & Reliability** | Multi-step loops, error handling, stopping conditions | ~45 min | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rajeevraibhatia/building-agents/blob/main/notebooks/m3_loops_reliability.ipynb) |
| 4 | **Mini-Project: Research Bot** | End-to-end agent: search + extract + synthesize | ~1h | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rajeevraibhatia/building-agents/blob/main/notebooks/m4_research_bot.ipynb) |

---

## Quick Start

Open any notebook in Colab — no local setup needed. Each notebook installs its own dependencies.

To run locally:

```bash
pip install openai
export OPENAI_API_KEY="sk-..."
```

Or use **Ollama** (no API key, no cost):

```bash
ollama pull llama3.2
# set base_url="http://localhost:11434/v1" in the notebook
```

---

## What You'll Build

By Module 4 you'll have a working **Research Bot** that:
- Accepts a research question
- Searches the web and extracts relevant passages
- Synthesizes findings into a structured answer with citations

Finished? Level up with the advanced course: [Agent Harness & Evals](https://github.com/rajeevraibhatia/agent-harness-evals) — production patterns, eval suites, and multi-agent orchestration.

---

## Repo Structure

```
building-agents/
├── notebooks/          # Colab notebooks — one per module
│   ├── m1_first_agent.ipynb
│   ├── m2_tools_memory.ipynb
│   ├── m3_loops_reliability.ipynb
│   └── m4_research_bot.ipynb
├── solutions/          # Reference implementations
└── generate_notebooks.py
```

---

Built by [Rajeev Rai Bhatia](https://rajeevraibhatia.com) · [AI Courses](https://rajeevraibhatia.com/ai-courses) · [LinkedIn](https://www.linkedin.com/in/rajeevraibhatia/)

⭐ **Star this repo** to help other engineers find it
