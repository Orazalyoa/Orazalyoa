<h1 align="center">Hi, I'm Orazaly 👋</h1>
<h3 align="center">AI Integrator — I turn manual business processes into working AI systems</h3>

<p align="center">
  <a href="https://sergek-ai.netlify.app/"><img src="https://img.shields.io/badge/SergekAI-website-111111?style=flat" alt="SergekAI"></a>
  <a href="https://t.me/orazalauki"><img src="https://img.shields.io/badge/Telegram-orazalauki-26A5E4?style=flat&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="https://almaty.hh.kz/resume/3a8ae199ff1179b26c0039ed1f345664715049"><img src="https://img.shields.io/badge/hh.kz-Resume-D6001C?style=flat" alt="hh.kz"></a>
  <a href="https://www.instagram.com/orazalau/"><img src="https://img.shields.io/badge/Instagram-orazalau-E4405F?style=flat&logo=instagram&logoColor=white" alt="Instagram"></a>
  <img src="https://img.shields.io/badge/Almaty-Kazakhstan-00AFCA?style=flat" alt="Almaty">
</p>

---

I help service businesses — clinics, beauty salons, sales teams — stop losing clients to slow replies and messy spreadsheets.
I find where a process breaks, design the system and ship it: **AI administrators that book clients 24/7, AI sales managers inside the CRM, and CRMs built around the real workflow.**

- 🚀 **Founder of [SergekAI](https://sergek-ai.netlify.app/)** — AI administrators and custom CRM for businesses in Almaty
- 💼 **AI Engineer at BP Contact** (Jun 2025 – May 2026)
- 🎓 Information Systems student at Almaty Technological University (graduating 2027)
- 🌐 Kazakh & Russian — native · English — B2

## ⭐ Featured projects

### 🤖 [AI Administrator for Telegram](https://github.com/Orazalyoa/sergek-ai-admin-bot)
A 24/7 business administrator: answers questions about services and prices, books calls into free slots and hands complex dialogs to a human manager.
- **LLM as an agent with guardrails** — Claude / OpenAI call only whitelisted tools; all booking rules live in one service the model can't bypass
- **Works without AI too** — menus, booking and FAQ run with no API key; a daily token budget falls back automatically
- **Production-minded** — prompt-injection protection, PII masking, rate limits, `/delete_me`, hardened non-root Docker
- **Quality** — 32 unit + end-to-end tests, mypy strict, ruff, gitleaks and pip-audit in CI

`Python` `aiogram 3` `SQLAlchemy` `SQLite` `Claude` `OpenAI` `Docker` `GitHub Actions`

### 📈 [AI Sales Manager for amoCRM](https://github.com/Orazalyoa/amo-ai-manager)
An AI agent that replies to leads in amoCRM chats (WhatsApp, Telegram, Instagram), qualifies them and moves deals through the pipeline.
- Asks about need, budget and timing, then sets the deal stage: qualified → meeting → handoff → lost
- Writes a short summary for the manager in the deal card and goes silent once a human takes over
- No custom chat channel needed — replies go through a deal field and the standard amoCRM Salesbot

`Python` `FastAPI` `amoCRM API v4` `OpenAI` `SQLite` `Docker`

### 🦷 [Sergek Dent — CRM for dental clinics](https://github.com/Orazalyoa/sergek-dent) · [live demo](https://orazalyoa.github.io/sergek-dent/)
Multi-tenant CRM: online booking, doctor schedules, FDI dental chart, appointment stages, cash desk and doctor payroll. Separate apps for patient, administrator, doctor and owner. RU/KZ interface.

`TypeScript` `Fastify` `PostgreSQL` `Vitest` `GitHub Actions`

## 🧩 Other projects

| Project | Description |
|---|---|
| 💸 [Denge](https://github.com/Orazalyoa/Denge---MoneyManager) | Expense tracker: paste Kaspi.kz transactions — get structured data in seconds · `Next.js` `Supabase` |
| 🔎 [n8n-workflows-ru](https://github.com/Orazalyoa/n8n-workflows-ru) | Russian localization of [zie619/n8n-workflows](https://github.com/zie619/n8n-workflows): 4 300+ n8n workflows with search · `Python` `FastAPI` |

## 🏢 SergekAI in production

Client code is private, but here is what's running today:

- **2 businesses in Almaty** — a medical clinic and a beauty salon — run on an AI administrator + custom CRM, with monthly support
- Both clients report **~5% revenue growth** after launch (based on their own statistics)

## ⚙️ How I work

```
1. Process audit   →  talk to the owner and staff, find where time and leads are lost
2. System design   →  data model, user roles, integrations, success metric
3. Build           →  AI-assisted development (Claude Code) under my architecture and review
4. Launch          →  staff onboarding, monitoring, ongoing support
```

## 🛠 Tech

**AI & LLM**
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=anthropic&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)

**Automation & CRM**
![amoCRM](https://img.shields.io/badge/amoCRM-1A73E8?style=flat)
![Bitrix24](https://img.shields.io/badge/Bitrix24-2FC6F6?style=flat)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white)
![Telegram Bot API](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=flat&logo=telegram&logoColor=white)

**Backend**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)

**DevOps & quality**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)

---

<details>
<summary><b>🇷🇺 Кратко на русском</b></summary>

<br>

**AI-интегратор.** Внедряю ИИ в бизнес-процессы: AI-администраторы, которые круглосуточно отвечают клиентам и записывают их; AI-менеджеры по продажам внутри amoCRM; CRM-системы под реальные процессы бизнеса.

- Основатель **[SergekAI](https://sergek-ai.netlify.app/)**: 2 бизнеса в Алматы (медицинская клиника и салон красоты) работают на моих системах
- AI-инженер в BP Contact (июнь 2025 – май 2026)
- Студент АТУ, «Информационные системы» (выпуск 2027)

Открыт к работе в Алматы: AI-интегратор, специалист по автоматизации бизнес-процессов.
Связь: [Telegram](https://t.me/orazalauki)

</details>
