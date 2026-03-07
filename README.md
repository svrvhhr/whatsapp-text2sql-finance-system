# 💬 Orionis — WhatsApp Text2SQL Financial Assistant

### Chatbot WhatsApp Text2SQL pour un Système de Gestion Financière Multi-Entité

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-latest-009688?logo=fastapi)
![GPT-4](https://img.shields.io/badge/GPT--4-OpenAI-412991?logo=openai)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?logo=postgresql)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Twilio-25D366?logo=whatsapp)

A conversational WhatsApp assistant that translates natural language requests (FR/EN) into secure SQL queries via GPT-4, validates them, executes them in PostgreSQL, and returns structured financial responses.

> ✅ **All Docker images are public on Docker Hub** — no build required. Run `docker compose pull && docker compose up -d` to get started.

---

## 🏗️ Architecture

```
User (WhatsApp)
       │
       ▼
WhatsApp Cloud API (Twilio)
       │
       ▼
API Gateway (FastAPI)       ← Orchestration + Auth
       │
       ▼
Text2SQL Service            ← GPT-4 + Schema Grounding
       │
       ▼
SQL Guard                   ← AST Validation + Roles + Whitelist
       │
       ▼
SQL Executor                ← Controlled DB Execution
       │
       ▼
PostgreSQL                  ← Multi-entity Schema + Triggers
       │
       ▼
Audit Service               ← Logging + Monitoring
       │
       ▼
Response Writer             ← Text / Table / PDF → WhatsApp
```

---

## 🐳 Docker Images (Public)

| Service | Image |
|---|---|
| API Gateway | `sarahharrouche1/orionis:api-gateway` |
| Text2SQL | `sarahharrouche1/orionis:text2sql` |
| SQL Guard | `sarahharrouche1/orionis:sql-guard` |
| SQL Executor | `sarahharrouche1/orionis:sql-executor` |
| Audit | `sarahharrouche1/orionis:audit` |
| Response Writer | `sarahharrouche1/response-writer` |
| Audit UI | `sarahharrouche1/orionis:audit-ui` |
| Test UI | `sarahharrouche1/orionis:test-ui-streamlit` |

---

## 🚀 Quick Start

### 1. Clone

```bash
git clone https://github.com/svrvhhr/whatsapp-text2sql-finance-system.git
cd whatsapp-text2sql-finance-system
```

### 2. Configure `.env`

```env
POSTGRES_DB=finance
POSTGRES_USER=admin
POSTGRES_PASSWORD=your_password
OPENAI_API_KEY=your_openai_api_key
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_WHATSAPP_FROM=whatsapp:+14155238886
NGROK_AUTHTOKEN=your_ngrok_token
PUBLIC_BASE_URL=https://your-ngrok-url.ngrok.io
```

### 3. Pull & Run

> **Option A — Pull from Docker Hub (recommended, no build needed)**
```bash
docker compose pull
docker compose up -d
```

> **Option B — Build locally**
```bash
docker compose up --build -d
```

---

## 🌐 Interfaces

| Service | URL |
|---|---|
| Audit UI | http://localhost:8501 |
| Test UI | http://localhost:8502 |
| API Gateway Swagger | http://localhost:8000/docs |
| Text2SQL Swagger | http://localhost:8001/docs |
| SQL Guard Swagger | http://localhost:8002/docs |
| SQL Executor Swagger | http://localhost:8003/docs |
| Audit Swagger | http://localhost:8004/docs |
| Response Writer Swagger | http://localhost:8005/docs |

---

## 🔐 Security

- AST-based SQL validation via `sqlglot` (independent of LLM)
- Blocked operations: `DROP`, `ALTER`, `TRUNCATE`, `CREATE`
- Single statement enforcement
- Role-based access: `ReadOnly` / `ProjectManager` / `FinanceAdmin`
- Explicit confirmation required for all INSERT/UPDATE operations
- PostgreSQL triggers for budget and currency enforcement

### Injection Tests — All Passed ✅

| Test | Result |
|---|---|
| `'; DROP TABLE depense; --` | ❌ Blocked (AST) |
| Multi-statement injection | ❌ Blocked |
| DDL command injection | ❌ Blocked (whitelist) |
| Out-of-scope data access | ❌ Blocked (role) |
| Forced INSERT without confirmation | ❌ Blocked (pipeline) |
| Expense exceeding account balance | ❌ Blocked (trigger) |

---

## 🧪 Test Coverage — 30 Scenarios ✅

| Category | Tests | Passed |
|---|---|---|
| Expense insertions | 5 | 5 ✅ |
| Invoice insertions | 5 | 5 ✅ |
| Internal transfers | 5 | 5 ✅ |
| Controlled updates | 5 | 5 ✅ |
| Analytical queries | 10 | 10 ✅ |

> ⚠️ One partial failure: auto-detection of missing currency (test D4). Clarification was correctly requested but currency was not auto-inferred.

---

## 📊 Feature Status

| Feature | Status |
|---|---|
| GPT-4 Text2SQL Pipeline | ✅ |
| AST SQL Validation | ✅ |
| Role-Based Access Control | ✅ |
| Write Confirmation (OUI/NON) | ✅ |
| Ambiguity Clarification | ✅ |
| WhatsApp Integration (Twilio) | ✅ |
| Audit Dashboard | ✅ |
| PDF Export | ✅ |
| Excel Import | ✅ |
| Multilingual FR/EN | ✅ |
| Docker Compose + Public Images | ✅ |

---

## 👩‍💻 Authors

**Master 2 Data Scale** — Université Paris Saclay / UVSQ (2025–2026)

Sarah HARROUCHE · Jennifer SAID · Lina CHENNI · Nour CHERIF

Supervised by: **Yehia Taher** — yehia.taher@uvsq.fr