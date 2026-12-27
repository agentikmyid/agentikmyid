# Hi there, we are Agentik 👋 🇮🇩

**Bahasa:** **Indonesia** · [English](README.en.md)

<p align="center">
  <img src="https://raw.githubusercontent.com/agentikmyid/agentikmyid/main/assets/agentik_emblem.jpg" alt="Agentik — AI API Gateway Indonesia dengan Pembayaran QRIS" width="280px" style="border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.5);"/>
</p>

<p align="center">
  <a href="https://agentik.my.id?utm_source=github&utm_medium=profile&utm_campaign=agentikmyid"><img src="https://img.shields.io/badge/Website-agentik.my.id-0070f3?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Website Agentik.my.id"/></a>
  <a href="https://agentik.my.id/models?utm_source=github&utm_medium=profile&utm_campaign=agentikmyid"><img src="https://img.shields.io/badge/Models-8%20Verified%20AI%20Models-00A67E?style=for-the-badge" alt="Katalog 8 Model AI"/></a>
  <a href="https://agentik.my.id/dashboard?utm_source=github&utm_medium=profile&utm_campaign=agentikmyid"><img src="https://img.shields.io/badge/Payment-QRIS%20Mulai%20Rp5K-E31E24?style=for-the-badge" alt="Pembayaran QRIS Instan"/></a>
  <a href="https://agentik.my.id/status?utm_source=github&utm_medium=profile&utm_campaign=agentikmyid"><img src="https://img.shields.io/badge/Status-Edge%20Gateway%20Live-brightgreen?style=for-the-badge" alt="Status Uptime Agentik"/></a>
</p>

---

### 🚀 Tentang Agentik

**[Agentik.my.id](https://agentik.my.id?utm_source=github&utm_medium=profile&utm_campaign=agentikmyid)** adalah infrastruktur **AI API Gateway & Multi-Model Proxy Indonesia** yang dirancang untuk developer, researcher, dan tech builder agar bisa mengakses model AI mutakhir tanpa kartu kredit luar negeri.

Satu universal API Key (`agtk_live_...`) membuka akses ke **[8 model AI terverifikasi](https://agentik.my.id/models?utm_source=github&utm_medium=profile&utm_campaign=agentikmyid)** (**Gemini 4 Hydrogen/Neon, DeepSeek V4.1 Flash, dan GLM 5.3 Series**) dengan tiga protokol standar sekaligus:

- **OpenAI Chat Completions** (`https://api.agentik.my.id/v1/chat/completions`)
- **OpenAI Responses API** (`https://api.agentik.my.id/v1/responses`) — langsung jalan untuk Codex CLI
- **Anthropic Messages API** (`https://api.agentik.my.id/v1/messages`) — langsung jalan untuk Claude Code CLI

Semua paket bersifat **prabayar murni via QRIS mulai Rp 5.000** tanpa auto-charge atau langganan USD.

---

### 🌟 Repositori Unggulan & Open-Source Ekosistem Agentik

| Repositori | Kategori | Deskripsi | Tautan |
| :--- | :--- | :--- | :--- |
| 🤖 **Agentik Code (`agentik-code`)** | *AI Coding Agent CLI* | Autonomous AI coding agent berbasis terminal (alternatif ringan Claude Code / OpenCode) dengan tool calling, diff preview, & switch 8 model QRIS. | [Lihat Repo ➔](https://github.com/agentikmyid/agentik-code) |
| 🛠️ **Agentik CLI (`agentik-cli`)** | *Developer CLI* | CLI zero-dependency untuk cek koneksi gateway, benchmark latency/TTFT model, dan auto-generate config Cursor, Claude Code, Codex, & OpenCode. | [Lihat Repo ➔](https://github.com/agentikmyid/agentik-cli) |
| ⚡ **Panduan & Config AI Coding Tools (QRIS)** | *IDE & Agent Guides* | Panduan lengkap & file config siap pakai untuk Cursor, Claude Code CLI, Cline, Roo Code, Codex CLI, OpenCode, dan n8n tanpa kartu kredit. | [Lihat Repo ➔](https://github.com/agentikmyid/cara-pakai-claude-cursor-tanpa-kartu-kredit) |
| 🏛️ **Financial AI Agent Architectures** | *Quantitative & Finance* | Cetak biru 12 bab arsitektur AI agent keuangan, simulasi debat trading Bull vs Bear, dan Agentic RAG laporan keuangan lengkap dengan kode Python. | [Lihat Repo ➔](https://github.com/agentikmyid/financial-ai-agent-architectures) |

---

### ✨ Kenapa Builder Indonesia Memilih Agentik?

| Fitur | Provider AI Luar Negeri | Agentik.my.id |
| :--- | :--- | :--- |
| **Metode Pembayaran** | Kartu Kredit USD (sering ditolak 3D-Secure) | **QRIS Otomatis (GoPay, DANA, OVO, ShopeePay, Mobile Banking)** |
| **Katalog Model** | Terkunci 1 vendor | **[8 Model Terverifikasi](https://agentik.my.id/models): Gemini 4, DeepSeek V4.1, GLM 5.3** |
| **Skema Biaya** | Langganan flat USD / risiko tagihan pascabayar | **Prabayar Murni Mulai Rp 5.000 (Tanpa Auto-Charge)** |
| **Protokol API** | Format terpisah per vendor | **OpenAI Chat, OpenAI Responses, & Anthropic Messages dalam 1 Key** |
| **Kontrol Kunci** | Satu master key berisiko bocor | **[Virtual Child Key & Spend Limit](https://agentik.my.id/artikel/kontrol-api-key-mandiri-roll-key-spend-limit)** per proyek |

---

### 🛠️ Didukung Penuh di Berbagai AI Tools & IDE

Agentik kompatibel langsung tanpa ubah workflow kerja:
- **AI Coding Agents & CLI:** Claude Code CLI, Codex CLI, OpenCode, Aider, Hermes Agent.
- **Coding IDEs & Extensions:** Cursor, Windsurf, VS Code (Cline, Roo Code, Continue.dev).
- **Workflow & Framework AI:** n8n, LangChain, LlamaIndex, AutoGen, CrewAI.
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
        {"role": "system", "content": "Kamu adalah asisten engineering yang ringkas dan akurat."},
        {"role": "user", "content": "Jelaskan pola ReAct pada AI agent dalam 3 poin."},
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

### 🌐 Jelajahi Ekosistem Agentik.my.id

- 🔗 **Website & Paket QRIS:** [agentik.my.id](https://agentik.my.id)
- 🧠 **Katalog 8 Model AI:** [agentik.my.id/models](https://agentik.my.id/models)
- 📚 **Tutorial Setting Cursor, Claude Code & Codex:** [agentik.my.id/artikel/setting-cursor-claude-code-gemini](https://agentik.my.id/artikel/setting-cursor-claude-code-gemini)
- 🔍 **Bedah Repo AI Populer:** [agentik.my.id/repos](https://agentik.my.id/repos)
- 📡 **On-Chain DeepScan Radar:** [agentik.my.id/deepscan](https://agentik.my.id/deepscan)
- 🟢 **Status Uptime Edge Gateway:** [agentik.my.id/status](https://agentik.my.id/status)
- 💬 **Komunitas & Support Telegram:** [@agentikmyid](https://t.me/agentikmyid)

<p align="center">
  <i>Dibuat di Indonesia untuk ekosistem AI builder, developer, dan researcher Tanah Air.</i>
</p>
