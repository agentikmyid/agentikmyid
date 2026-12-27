# Hi there, we are Agentik 👋 🇮🇩

**Language:** [Bahasa Indonesia](README.md) · **English**

<p align="center">
  <img src="https://raw.githubusercontent.com/agentikmyid/agentikmyid/main/assets/agentik_emblem.jpg" alt="Agentik — Indonesian AI API Gateway with Prepaid QRIS" width="280px" style="border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.5);"/>
</p>

<p align="center">
  <a href="https://agentik.my.id?utm_source=github&utm_medium=profile_en&utm_campaign=agentikmyid"><img src="https://img.shields.io/badge/Website-agentik.my.id-0070f3?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Agentik.my.id Website"/></a>
  <a href="https://agentik.my.id/models?utm_source=github&utm_medium=profile_en&utm_campaign=agentikmyid"><img src="https://img.shields.io/badge/Models-8%20Verified%20AI%20Models-00A67E?style=for-the-badge" alt="8 Verified AI Models"/></a>
  <a href="https://agentik.my.id/dashboard?utm_source=github&utm_medium=profile_en&utm_campaign=agentikmyid"><img src="https://img.shields.io/badge/Payment-QRIS%20From%20Rp5K-E31E24?style=for-the-badge" alt="Instant QRIS Payment"/></a>
  <a href="https://agentik.my.id/status?utm_source=github&utm_medium=profile_en&utm_campaign=agentikmyid"><img src="https://img.shields.io/badge/Status-Edge%20Gateway%20Live-brightgreen?style=for-the-badge" alt="Agentik Uptime Status"/></a>
</p>

---

### 🚀 About Agentik

**[Agentik.my.id](https://agentik.my.id?utm_source=github&utm_medium=profile_en&utm_campaign=agentikmyid)** is an **Indonesian AI API Gateway & Multi-Model Proxy** built for developers, researchers, and AI builders to access frontier models without an international credit card.

A single API Key (`agtk_live_...`) unlocks **[8 verified AI models](https://agentik.my.id/models?utm_source=github&utm_medium=profile_en&utm_campaign=agentikmyid)** (**Gemini 4 Hydrogen/Neon, DeepSeek V4.1 Flash, and GLM 5.3 Series**) across three standard protocols:

- **OpenAI Chat Completions** (`https://api.agentik.my.id/v1/chat/completions`)
- **OpenAI Responses API** (`https://api.agentik.my.id/v1/responses`) — works out of the box with Codex CLI
- **Anthropic Messages API** (`https://api.agentik.my.id/v1/messages`) — works out of the box with Claude Code CLI

All plans are **pure prepaid via QRIS starting from Rp 5,000 (~$0.30)** with zero auto-charge and no USD subscription.

---

### 🌟 Featured Open-Source Repositories

| Repository | Category | Description | Link |
| :--- | :--- | :--- | :--- |
| 🤖 **Agentik Code (`agentik-code`)** | *AI Coding Agent CLI* | Lightweight autonomous terminal coding agent (Claude Code / OpenCode alternative) with tool calling, diff preview, 13 TUI themes, & instant model switching. | [View Repo ➔](https://github.com/agentikmyid/agentik-code/blob/main/README.en.md) |
| 🛠️ **Agentik CLI (`agentik-cli`)** | *Developer CLI* | Zero-dependency CLI for gateway health checks, latency/TTFT benchmarks, and auto-generating configs for Cursor, Claude Code, Codex, & OpenCode. | [View Repo ➔](https://github.com/agentikmyid/agentik-cli/blob/main/README.en.md) |
| ⚡ **AI Coding Tools Setup Guides (ID)** | *IDE & Agent Guides* | Ready-to-use configs & Indonesian guides for Cursor, Claude Code CLI, Cline, Roo Code, Codex CLI, OpenCode, and n8n via QRIS. | [View Repo ➔](https://github.com/agentikmyid/cara-pakai-claude-cursor-tanpa-kartu-kredit) |
| 🏛️ **Financial AI Agent Architectures** | *Quantitative & Finance* | 12-chapter production blueprints & Python code for Multi-Agent Trading Systems, Bull vs Bear debate, and Financial Agentic RAG. | [View Repo ➔](https://github.com/agentikmyid/financial-ai-agent-architectures/blob/main/README.en.md) |

---

### ✨ Why Builders Choose Agentik

| Feature | Overseas AI Providers | Agentik.my.id |
| :--- | :--- | :--- |
| **Payment Method** | USD Credit Card (frequent 3D-Secure declines) | **Instant QRIS (GoPay, DANA, OVO, ShopeePay, Mobile Banking)** |
| **Model Catalog** | Single-vendor lock-in | **[8 Verified Models](https://agentik.my.id/models?utm_source=github&utm_medium=profile_en&utm_campaign=agentikmyid): Gemini 4, DeepSeek V4.1, GLM 5.3** |
| **Billing Model** | Flat USD subscriptions / surprise postpaid bills | **Pure Prepaid from Rp 5,000 (No Auto-Charge)** |
| **API Protocols** | Separate schema per provider | **OpenAI Chat, OpenAI Responses, & Anthropic Messages in 1 Key** |
| **Key Control** | Single master key exposure risk | **[Virtual Child Keys & Spend Limits](https://agentik.my.id/artikel/kontrol-api-key-mandiri-roll-key-spend-limit?utm_source=github&utm_medium=profile_en&utm_campaign=agentikmyid)** per project |

---

### 🛠️ Works Out of the Box With

- **AI Coding Agents & CLIs:** Agentik Code (`acode`), Claude Code CLI, Codex CLI, OpenCode, Aider, Hermes Agent.
- **Coding IDEs & Extensions:** Cursor, Windsurf, VS Code (Cline, Roo Code, Continue.dev).
- **AI Workflows & Frameworks:** n8n, LangChain, LlamaIndex, AutoGen, CrewAI.
- **Official SDKs:** Python `openai` / `anthropic`, Node.js & TypeScript `openai`.

---

### ⚡ Quickstart

#### 1. Python (OpenAI SDK)
```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.agentik.my.id/v1",
    api_key="agtk_live_your_api_key_here",
)

response = client.chat.completions.create(
    model="gemini-4-hydrogen",
    messages=[
        {"role": "system", "content": "You are a concise, accurate engineering assistant."},
        {"role": "user", "content": "Explain the ReAct pattern in AI agents in 3 bullet points."},
    ],
)

print(response.choices[0].message.content)
```

#### 2. Claude Code CLI (Anthropic Mode)
```bash
export ANTHROPIC_BASE_URL="https://api.agentik.my.id"
export ANTHROPIC_API_KEY="agtk_live_your_api_key_here"
claude
```

---

### 🌐 Explore Agentik.my.id

- 🔗 **Website & QRIS Plans:** [agentik.my.id](https://agentik.my.id?utm_source=github&utm_medium=profile_en&utm_campaign=agentikmyid)
- 🧠 **8 Verified AI Models:** [agentik.my.id/models](https://agentik.my.id/models?utm_source=github&utm_medium=profile_en&utm_campaign=agentikmyid)
- 📚 **Cursor, Claude Code & Codex Setup Guide:** [agentik.my.id/artikel/setting-cursor-claude-code-gemini](https://agentik.my.id/artikel/setting-cursor-claude-code-gemini?utm_source=github&utm_medium=profile_en&utm_campaign=agentikmyid)
- 🔍 **Trending AI Repo Breakdowns:** [agentik.my.id/repos](https://agentik.my.id/repos?utm_source=github&utm_medium=profile_en&utm_campaign=agentikmyid)
- 📡 **On-Chain DeepScan Radar:** [agentik.my.id/deepscan](https://agentik.my.id/deepscan?utm_source=github&utm_medium=profile_en&utm_campaign=agentikmyid)
- 🟢 **Edge Gateway Status:** [agentik.my.id/status](https://agentik.my.id/status?utm_source=github&utm_medium=profile_en&utm_campaign=agentikmyid)
- 💬 **Community & Support Telegram:** [@agentikmyid](https://t.me/agentikmyid)

<p align="center">
  <i>Built in Indonesia for AI builders, developers, and researchers.</i>
</p>
