<div align="center">

# 🎙️ BharatBiz AI

### **Voice-First Digital Business Manager for India's Small Businesses & Kirana Stores**

*Speak naturally in **Hindi**, **Gujarati**, or **English** — record sales, track Khata & udhaar, manage inventory, generate GST invoices, and get AI business advice hands-free.*

<br />

[![Scaler x Wispr Hackathon](https://img.shields.io/badge/Scaler_%C3%97_Wispr-India_Runs_on_Voice_2026-FF6B35?style=for-the-badge)](https://hackos.scaler.com/wispr/)
[![Track](https://img.shields.io/badge/Track_04-Small_Business-0D9488?style=for-the-badge)](https://hackos.scaler.com/wispr/#theme)
[![Builder](https://img.shields.io/badge/Builder-%231433_%C2%B7_Manthan_Jain-1E293B?style=for-the-badge)](#about-the-builder)

![React 19](https://img.shields.io/badge/React-19.3-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite 8](https://img.shields.io/badge/Vite-8.4-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=flat-square&logo=fastapi&logoColor=white)
![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?style=flat-square)
![Whisper](https://img.shields.io/badge/STT-Faster--Whisper-412991?style=flat-square)
![Gemini & Ollama](https://img.shields.io/badge/LLM-Gemini_%7C_Ollama-4285F4?style=flat-square)
![Edge TTS](https://img.shields.io/badge/TTS-Edge_Neural_Voices-0078D4?style=flat-square)

<br />

### **[🎬 Watch the Full 2-Minute Demo Video](./bharatbiz_ai_2min_final.mp4)** · **[⚡ Quick Start](#-getting-started)** · **[🏗️ Architecture](#%EF%B8%8F-architecture)** · **[📡 API Docs](#-api-reference)**

</div>

---

## 🏆 Built for Scaler × Wispr — *India Runs on Voice* Hackathon 2026

> **"India has a billion voices. Build for them."**

**BharatBiz AI** was built for the **Scaler × Wispr "India Runs on Voice" Nationwide Hackathon (5 Nov – 13 Dec 2026)** — a voice-first AI hackathon challenging builders to create tools where **voice is the primary interface**, crafted hands-free with **Wispr Flow**.

| Hackathon Detail | Info |
| :--- | :--- |
| **Event** | Scaler × Wispr — *India Runs on Voice* Hackathon 2026 |
| **Theme Track** | **04 · Small Business** — *Voice bookkeeping & digital tools for India's kirana stores* |
| **Format** | 3-Round Hackathon (Round 1: Warm-up → Round 2: The Build → Round 3: On-Campus Finale) |
| **Builder** | **Manthan Jain** · Prompt Whisperer · **Admit Pass `#1433`** |
| **Workflow** | Built voice-first, hands-free with **Wispr Flow** |

---

## 🎬 Full Project Demo Video

See **BharatBiz AI** in action end-to-end — from multilingual voice capture and AI intent parsing to draft confirmation, Khata tracking, analytics, and spoken replies:

<div align="center">

[![Watch BharatBiz AI 2-Minute Demo](https://img.shields.io/badge/▶_WATCH_DEMO_VIDEO-bharatbiz__ai__2min__final.mp4_(7.3_MB)-E11D48?style=for-the-badge)](./bharatbiz_ai_2min_final.mp4)

*Click the button above to open [`bharatbiz_ai_2min_final.mp4`](./bharatbiz_ai_2min_final.mp4) directly in GitHub.*

</div>

---

## 🚨 The Problem

Millions of Indian shopkeepers, kirana store owners, and small MSMEs still rely on paper registers (*bahi-khata*) or mental math to run their businesses every day:

- **Typing is a barrier.** Busy store owners serving customers don't have time to navigate complex forms, dropdowns, and accounting software.
- **English-first tools exclude Bharat.** Most business apps assume fluency in English and accounting jargon rather than how owners naturally speak — *Hindi, Gujarati, Hinglish, or code-mixed phrases*.
- **Fragmented daily operations.** Sales, credit (*udhaar*), supplier payables, expenses, low-stock checks, invoicing, and government schemes live in disconnected places (or nowhere at all).
- **Blind AI writes are risky.** Directly letting an LLM mutate financial records causes silent bookkeeping errors that destroy trust.

---

## 💡 Our Solution — BharatBiz AI

**BharatBiz AI** turns a shopkeeper's voice into a **multilingual, safety-first AI Digital Business Manager**:

> *"रमेश को ₹1,200 का उधार बेचा"* · *"રમેશ પાસેથી ₹500 મળ્યા"* · *"What is my profit this month and which items are low in stock?"*

Speak naturally in **Hindi (`हिन्दी`)**, **Gujarati (`ગુજરાતી`)**, or **English**. BharatBiz AI:
1. **Transcribes** speech accurately using **Faster-Whisper** (with **Gemini multimodal audio fallback** when local Whisper isn't available).
2. **Understands intent & entities** across **90+ structured business intents** using a dual-engine AI layer (**Google Gemini** or **local Ollama**).
3. **Normalizes** multilingual numbers, units, parties, and products against your real database.
4. **Creates a safe pending draft** for every state-changing action (sales, credit, payments, expenses, stock updates, invoices) so the user **reviews & confirms** before anything hits the ledger.
5. **Replies back by voice** using natural Indian neural voices via **Edge TTS** (`hi-IN-SwaraNeural`, `gu-IN-DhwaniNeural`, `en-IN-NeerjaNeural`, plus male voice variants).

---

## ✨ Key Features

| Module | What It Does |
| :--- | :--- |
| **🎙️ Voice-First Assistant** | Record audio right in the browser (`MediaRecorder`) in **Hindi, Gujarati, or English**; auto-transcribe, parse, review drafts, and listen to spoken replies via **Edge TTS**. |
| **🛡️ Human-in-the-Loop Drafts** | Every write action (cash/credit sale, purchase, expense, payment, party/product creation, stock change, invoice) creates a **reviewable `VoiceDraft`** supporting multi-turn correction, confirm, or cancel. |
| **🧠 90+ Intent Orchestrator** | Structured NLU routing across Khata, sales, purchases, expenses, inventory, invoices, GST calculations, analytics, daily briefings, recommendations, MSME schemes, and UI navigation. |
| **📒 Smart Khata (Customers & Suppliers)** | Track receivables (*udhaar*), payables, running party ledgers, partial payments, inactive/overdue customers, and party comparisons. |
| **💰 Transactions & Expenses** | Cash sales, credit sales, cash/credit purchases, returns, and categorized expenses with full filtering and payment recording. |
| **📦 Products & Inventory** | Product catalog, stock-in/stock-out adjustments, stock movement audit history, low-stock alerts, out-of-stock tracking, and inventory valuation. |
| **🧾 Invoices & Billing (PDF)** | Create itemized invoices, update payment status, and download formatted **PDF invoices** powered by `fpdf2`. |
| **📊 Live Dashboard & Reports** | Real-time sales, expenses, profit summary, Recharts visualizations, and downloadable **CSV / PDF business reports**. |
| **💡 AI Advisor & Follow-ups** | Grounded Q&A backed by actual DB aggregates, persistent multi-turn chat history, and dynamic context-aware follow-up suggestions. |
| **🏛️ MSME Insights & Gov. Schemes** | Deterministic growth recommendations and searchable verified Indian MSME government schemes with official links in `en`, `hi`, and `gu`. |
| **🏢 Multi-Business & Guest Mode** | Per-business isolation via `X-Business-Id`, phone OTP auth (JWT), and instant **Guest Mode** so anyone can try the assistant immediately. |
| **🌐 Full Multilingual UI** | Seamless runtime switching across **English**, **हिन्दी (Hindi)**, and **ગુજરાતી (Gujarati)**. |

---

## 🏗️ Architecture

```text
┌────────────────────────────────────────────────────────────────────────────┐
│                     Frontend — React 19 + Vite 8 + Tailwind v4             │
│   Voice Recorder · Assistant Chat · Dashboard · Khata · Products · Bills   │
│   Zustand State · React Router 7 · Recharts · EN / HI / GU Localization    │
└───────────────────────────────┬────────────────────────────────────────────┘
                                │ REST / JSON + Multipart Audio + JWT
                                ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                         Backend — FastAPI (14 Routers)                     │
│  ┌──────────────────────┐  ┌─────────────────────────┐  ┌───────────────┐  │
│  │  Speech-to-Text      │  │  AI Intent & Advisor    │  │ Text-to-Speech│  │
│  │  • Faster-Whisper    │─▶│  • Gemini Flash-Lite    │─▶│ • Edge TTS    │  │
│  │    (local CPU int8)  │  │  • Local Ollama fallback│  │   (HI/GU/EN)  │  │
│  │  • Gemini audio      │  │  • 90+ structured tools │  │   MP3 stream  │  │
│  │    fallback          │  │  • Follow-up generator  │  └───────────────┘  │
│  └──────────────────────┘  └────────────┬────────────┘                     │
│                                         ▼                                  │
│             ┌───────────────────────────────────────────────┐              │
│             │  Human-in-the-Loop VoiceDraft Confirmation    │              │
│             │  Deterministic BI Retrieval & fpdf2 Exporter  │              │
│             └───────────────────────┬───────────────────────┘              │
│                                     ▼                                      │
│             ┌───────────────────────────────────────────────┐              │
│             │  SQLAlchemy 2.0 ORM (14 Models) · SQLite DB   │              │
│             └───────────────────────────────────────────────┘              │
└────────────────────────────────────────────────────────────────────────────┘
```

### How a Voice Command Flows End-to-End

```mermaid
sequenceDiagram
    actor User as Shopkeeper
    participant UI as React Frontend
    participant API as FastAPI Backend
    participant STT as Whisper / Gemini STT
    participant AI as Gemini / Ollama NLU
    participant DB as SQLite (SQLAlchemy)
    participant TTS as Edge TTS

    User->>UI: Speaks in Hindi / Gujarati / English
    UI->>API: POST /api/voice/transcribe (audio + language)
    API->>STT: Transcribe speech
    STT-->>API: Transcript + detected language
    API-->>UI: Return transcript
    UI->>API: POST /api/voice/parse (or /api/chat/conversations/:id/messages)
    API->>AI: Extract intent, entities & normalized amounts
    AI-->>API: Structured JSON plan
    API->>DB: Read context / Create pending VoiceDraft
    API-->>UI: Draft preview card + follow-up suggestions
    User->>UI: Reviews & taps Confirm
    UI->>API: POST /api/voice/drafts/:id/confirm
    API->>DB: Commit Transaction / Khata / Stock / Invoice
    API-->>UI: Confirmation message
    UI->>API: POST /api/voice/tts (optional voice reply)
    API->>TTS: Synthesize natural HI/GU/EN voice
    TTS-->>UI: Audio MP3 response
```

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 8, Tailwind CSS v4, Zustand 5, React Router 7, Recharts 3, Axios, Lucide React |
| **Backend** | Python 3.11, FastAPI, Uvicorn, SQLAlchemy 2.0, Pydantic Settings, Python-JOSE (JWT), Passlib (bcrypt), `httpx`, `fpdf2` |
| **Speech-to-Text** | `faster-whisper` (local CPU `int8` singleton) + Google Gemini multimodal audio fallback |
| **LLM & NLU** | Google Gemini API (`gemini-flash-lite-latest` with fallback chain) **or** local Ollama (`llama3.2:3b`) |
| **Text-to-Speech** | `edge-tts` neural Indian voices (Hindi, Gujarati, English — male & female) |
| **Database** | SQLite (default, zero-setup) via SQLAlchemy 2.0 (14 relational models) |
| **Deployment** | Docker (`docker-compose.yml`), Render (`render.yaml`), Vercel (`frontend/vercel.json`) |

---

## 📁 Project Structure

```text
BharatBizAi/
├── bharatbiz_ai_2min_final.mp4      # Full 2-minute project demo video
├── docker-compose.yml               # Optional backend container setup
├── render.yaml                      # Render deployment blueprint (backend)
├── backend/
│   ├── app/
│   │   ├── main.py                  # FastAPI app, CORS, business context middleware
│   │   ├── core.py                  # Pydantic environment settings
│   │   ├── db.py                    # SQLAlchemy engine & safe migrations
│   │   ├── models.py                # 14 ORM models (User, Business, Party, Transaction, etc.)
│   │   ├── security.py              # JWT, bcrypt hashing, multi-business scoping
│   │   ├── ai.py                    # Dual Gemini / Ollama client helpers
│   │   ├── routers/                 # 14 REST routers (auth, voice, advisor, chat, khata, etc.)
│   │   └── services/                # Whisper STT, Edge TTS, Intent Router, BI Retrieval,
│   │                                # Business Tools, NLU Helpers, Follow-ups, i18n
│   ├── scripts/
│   │   └── seed_demo_data.py        # Idempotent demo seed (Shreeji General Store)
│   ├── tests/                       # 5 automated test modules
│   ├── Dockerfile
│   ├── requirements.txt             # Lightweight core dependencies
│   ├── requirements-ai.txt          # Core + faster-whisper + edge-tts
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── components/              # assistant, auth, common, dashboard, invoices, khata, etc.
    │   ├── hooks/                   # useVoiceRecorder, useParties, useToast
    │   ├── i18n/                    # English, Hindi & Gujarati translation dictionary
    │   ├── pages/                   # Landing, Login, Assistant, Dashboard, Khata, Products, etc.
    │   ├── services/                # Typed Axios API adapters & feature flags
    │   ├── store/                   # Zustand stores (app, assistant, auth, profile)
    │   └── utils/                   # Constants, routes, validation
    ├── vercel.json                  # Vercel SPA rewrite configuration
    ├── package.json
    └── .env.example
```

---

## ⚡ Getting Started

### Prerequisites

- **Python 3.11** (recommended)
- **Node.js 20.19+** or **22.12+** (required for Vite 8)
- **AI Engine** *(choose either or both)*:
  - **Option A — Google Gemini API** *(fastest cloud setup, low RAM)*: Add `GEMINI_API_KEY` to `backend/.env`
  - **Option B — Local Ollama** *(100% private & offline)*: Install [Ollama](https://ollama.com/download) and run:
    ```bash
    ollama pull llama3.2:3b
    ollama serve
    ```
- A browser with **microphone permission** on `localhost` or HTTPS

---

### 1️⃣ Run the Backend (FastAPI)

**Windows (PowerShell):**
```powershell
cd backend
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip

# Full AI stack (includes local Faster-Whisper STT + Edge TTS)
pip install -r requirements-ai.txt
# OR lightweight install (uses Gemini API for STT/LLM):
# pip install -r requirements.txt

Copy-Item .env.example .env
# (Optional) Edit .env to add GEMINI_API_KEY or tweak WHISPER_MODEL=base/tiny

# (Optional) Seed rich demo data — Shreeji General Store
python scripts/seed_demo_data.py

# Start FastAPI server
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

**macOS / Linux (Bash):**
```bash
cd backend
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements-ai.txt
cp .env.example .env
python scripts/seed_demo_data.py
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

> **Tip:** If PowerShell blocks script activation, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` first.
> Once running, open interactive **Swagger API docs** at **http://127.0.0.1:8000/docs** and check health at **http://127.0.0.1:8000/health**.

> **Optional — Docker (backend only):**
> ```bash
> docker compose up --build
> ```

---

### 2️⃣ Run the Frontend (React + Vite)

Open a **second terminal**:

```powershell
cd frontend
npm install
Copy-Item .env.example .env   # On macOS/Linux: cp .env.example .env
npm run dev
```

Open the app at **http://localhost:5173** 🚀

---

### 3️⃣ Try the Pre-Seeded Demo Account (Optional)

Running `python scripts/seed_demo_data.py` creates an idempotent, isolated demo store:

- **Business:** Shreeji General Store `[DEMO]` (Ahmedabad, Gujarat)
- **Owner:** Amit Patel
- **Mobile Number:** `9900112233` (`+919900112233`)
- **OTP:** Development mode returns the 6-digit `demo_otp` directly in the API response/UI (no SMS needed).
- **Reset / Cleanup:**
  ```bash
  python backend/scripts/seed_demo_data.py --reset
  python backend/scripts/seed_demo_data.py --cleanup
  ```

---

## ⚙️ Environment Variables

### `backend/.env`

| Variable | Default | Description |
| :--- | :--- | :--- |
| `DATABASE_URL` | `sqlite:///./bharatbiz.db` | SQLAlchemy database connection string |
| `SECRET_KEY` | *(change before deploy)* | JWT signing secret key |
| `CORS_ORIGINS` | `http://localhost:5173` | Comma-separated allowed frontend origins |
| `GEMINI_API_KEY` | `""` | Google Gemini API key (enables fast cloud LLM & STT fallback) |
| `GEMINI_MODEL` | `gemini-flash-lite-latest` | Primary Gemini model |
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Local Ollama server URL (used if no `GEMINI_API_KEY`) |
| `OLLAMA_MODEL` | `llama3.2:3b` | Local Ollama model name |
| `OLLAMA_TIMEOUT` | `90` | Request timeout in seconds |
| `WHISPER_MODEL` | `small` | Faster-Whisper model size (`tiny` / `base` / `small`) |
| `WHISPER_DEVICE` | `cpu` | Inference device (`cpu` or `cuda`) |
| `WHISPER_COMPUTE_TYPE` | `int8` | Compute precision (`int8` recommended for CPU) |

### `frontend/.env`

```env
VITE_API_BASE_URL=http://localhost:8000/api
VITE_ENABLE_BACKEND_AUTH=true
VITE_ENABLE_BACKEND_PROFILE=true
VITE_ENABLE_BACKEND_VOICE=true
VITE_ENABLE_BACKEND_AI=true
VITE_ENABLE_BACKEND_TRANSACTIONS=true
VITE_ENABLE_BACKEND_KHATA=true
VITE_ENABLE_BACKEND_DASHBOARD=true

# Optional toggles (set to true to connect directly to live backend routers):
VITE_ENABLE_BACKEND_INSIGHTS=false
VITE_ENABLE_BACKEND_IMPORTS=false
VITE_ENABLE_BACKEND_INVOICES=false
VITE_ENABLE_BACKEND_SCHEMES=false
```

---

## 📡 API Reference

<details>
<summary><b>Click to expand all backend endpoint groups (14 routers)</b></summary>

| Category | Method & Endpoint | Purpose |
| :--- | :--- | :--- |
| **Health** | `GET /health` | Server health check |
| **Auth** | `POST /api/auth/request-otp` · `POST /api/auth/verify-otp` | Development OTP flow & JWT issuance |
| | `POST /api/auth/register` · `POST /api/auth/login` | Email/password authentication |
| | `GET /api/auth/me` · `POST /api/auth/logout` | Current user profile & logout |
| **Business Profile** | `PATCH /api/user/profile` | Update user details |
| | `GET/PUT /api/business-profile` | Read/update active business profile |
| | `GET/POST /api/businesses` | List or create multiple businesses |
| **Voice AI** | `POST /api/voice/transcribe` | Audio → text via Faster-Whisper / Gemini |
| | `POST /api/voice/parse` | Transcript → structured `VoiceDraft` |
| | `POST /api/voice/drafts/{id}/confirm` · `/cancel` | Confirm or discard reviewed draft |
| | `POST /api/voice/tts` | Text → MP3 speech via Edge TTS (`hi`/`gu`/`en`) |
| **Advisor & Chat** | `POST /api/ai/query` | Grounded AI business Q&A + follow-ups |
| | `GET/POST /api/chat/conversations` | List or start persistent chat threads |
| | `GET/PATCH/DELETE /api/chat/conversations/{id}` | Manage conversation threads |
| | `GET/POST /api/chat/conversations/{id}/messages` | Read or send multi-turn chat messages |
| **Khata & Parties** | `GET/POST /api/parties` | List or add customers/suppliers |
| | `GET /api/parties/{id}/ledger` | Running balance & party ledger |
| **Transactions** | `GET/POST /api/transactions` | List or record sales, purchases, expenses |
| | `POST /api/transactions/{id}/payments` | Record partial or full payment |
| **Products & Stock** | `GET/POST /api/products` | List or add products |
| | `POST /api/products/{id}/adjust` | Adjust stock quantity & record movement |
| **Invoices** | `GET/POST /api/invoices` | List or create itemized invoices |
| | `PATCH /api/invoices/{id}/status` | Update invoice payment status |
| | `GET /api/invoices/{id}/pdf` | Export invoice as PDF (`fpdf2`) |
| **Dashboard & Reports** | `GET /api/dashboard/summary` | Live business metrics & summary |
| | `GET /api/reports/summary` | Period-based business report data |
| | `GET /api/reports/export?format=csv\|pdf` | Export transactions as CSV or PDF |
| **Insights & Schemes** | `GET /api/insights` | Deterministic growth recommendations |
| | `GET /api/schemes` | Verified Indian MSME government schemes |
| **CSV Imports** | `POST /api/uploads` · `POST /api/uploads/{id}/confirm` | Preview & confirm CSV bulk import |

</details>

---

## 🧪 Running Tests

The backend includes automated tests covering chat/follow-ups, multilingual intent routing, identity persistence, digital business manager tools, and demo validation:

```bash
cd backend
pytest
```

Test modules: `test_chat_and_followups.py` · `test_demo_validation.py` · `test_digital_business_manager.py` · `test_identity_persistence.py` · `test_multilingual_intent.py`

---

## 🚀 Deployment

- **Backend (Render):** Ready-to-use [`render.yaml`](./render.yaml) blueprint installs dependencies, seeds the demo store, and runs Uvicorn with `/health` check. Set `GEMINI_API_KEY` and `CORS_ORIGINS` in the Render dashboard.
- **Frontend (Vercel):** Includes [`frontend/vercel.json`](./frontend/vercel.json) SPA rewrite rules. Set `VITE_API_BASE_URL` to your deployed backend URL (e.g., `https://<your-backend>.onrender.com/api`).

---

## 🔒 Security & Prototype Disclaimer

- **Development OTP:** `/api/auth/request-otp` returns `demo_otp` directly in the response for frictionless hackathon demos — integrate an SMS provider and rate limiting before production use.
- **AI Safety:** LLM-extracted entries always land as **pending drafts** requiring explicit user confirmation before modifying records.
- **MVP Ledger & DB:** SQLite with `create_all` is used for development. For production scale, migrate to PostgreSQL with Alembic, audit trails, RBAC, and double-entry accounting.
- **Audio Privacy:** Uploaded audio files are stored only in temporary files during Faster-Whisper transcription and deleted immediately after processing.

---

## 👤 About the Builder

<div align="center">

**Manthan Jain**
*Prompt Whisperer · Builder `#1433` · Scaler × Wispr "India Runs on Voice" 2026*

Built with ❤️, caffeine, and **Wispr Flow** — because small businesses in India deserve tools that speak their language.

⭐ **If you found BharatBiz AI interesting, please give this repository a star!**

</div>