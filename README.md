# 5 GitHub Repos Every Serious AI Engineer Should Know

> Quote tweet on [@seelffff — Zero to AI Engineer: The Roadmap](https://x.com/seelffff/status/2054991798519656789)

---

## 1. stanfordnlp/dspy

**Link:** https://github.com/stanfordnlp/dspy  
**Stars:** 34K ⭐  
**What it is:** Framework for *programming* language models, not prompting them.

Instead of hand-writing prompts, you write Python code that DSPy compiles and optimizes automatically using ML — no manual tweaking. Developed at Stanford, used in production RAG pipelines, multi-hop QA, and agentic workflows.

**Best for:** Developers who want reproducible, optimizable LLM pipelines instead of fragile prompt strings.

---

## 2. jxnl/instructor

**Link:** https://github.com/567-labs/instructor  
**Stars:** 12K ⭐  
**Downloads:** 6M/month  
**What it is:** Structured outputs for every major LLM (OpenAI, Anthropic, Gemini, Mistral, Ollama).

Pydantic model in → validated, typed data out. Handles retries, validation errors, and partial responses automatically. 6 million monthly downloads but almost nobody talks about it publicly.

**Best for:** Any agent or pipeline that needs reliable structured data from an LLM — which is basically all of them.

---

## 3. eth-sri/lmql

**Link:** https://github.com/eth-sri/lmql  
**Stars:** 4K ⭐  
**What it is:** Query language for LLMs from ETH Zurich.

LMQL lets you constrain what a model can output *at generation time* — not by filtering after the fact, but by guiding the decoding process itself. Write SQL-like queries that enforce output format, length, and token constraints mid-generation.

**Best for:** Cases where post-processing and retries aren't good enough — you need the model to stay inside boundaries by construction.

---

## 4. walkinglabs/learn-harness-engineering

**Link:** https://walkinglabs.github.io/learn-harness-engineering/en  
**Stars:** —  
**What it is:** Free course on making AI agents actually reliable.

12 lectures, hands-on projects, copy-ready templates (AGENTS.md, feature_list.json, claude-progress.md). Built on official OpenAI + Anthropic harness engineering research. Available in 11 languages.

Covers the stuff no one teaches: state management across sessions, stopping agents from declaring victory too early, full-pipeline verification, observable runtime.

**Best for:** Anyone who has built an agent that works in demos but breaks in production.

---

## 5. walkinglabs/awesome-harness-engineering

**Link:** https://github.com/walkinglabs/awesome-harness-engineering  
**Stars:** —  
**What it is:** Curated collection of harness engineering patterns, tools, and guides.

Copy-paste patterns for: state management, agent memory, verification loops, observability, MCP integration, and orchestration. Think of it as the practical companion to the course above.

**Best for:** Developers who want to apply harness engineering patterns without reading through all 12 lectures first.

---

## Summary

| Repo | Stars | Best For |
|------|-------|----------|
| stanfordnlp/dspy | 34K ⭐ | Optimize prompts with code, not by hand |
| jxnl/instructor | 12K ⭐ · 6M dl/mo | Structured, validated LLM outputs |
| eth-sri/lmql | 4K ⭐ | Constrain model output at generation time |
| walkinglabs/learn-harness-engineering | — | Why agents fail and how to fix it |
| walkinglabs/awesome-harness-engineering | — | Copy-paste harness patterns |

All free. All open source.
