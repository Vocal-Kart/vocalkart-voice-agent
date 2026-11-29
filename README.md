# VocalKart — AI Voice Ordering for Kirana Stores

VocalKart is a voice-first wholesale ordering platform for kirana (grocery) stores. Store owners request access, verify their phone with an OTP, and start a call from the web app. The backend places an outbound SIP call to their phone and dispatches **Raj**, a Hindi/Hinglish voice agent, into the LiveKit room. Raj checks the live catalog, confirms the order, sends a WhatsApp summary, and deducts stock.

> Live demo: [https://vocal-kart-voice-agent.onrender.com](https://vocal-kart-voice-agent.onrender.com)

[![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-blue)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-green)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19-blue)](https://react.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Features

- **Approval-gated onboarding** — request access, admin approval via a one-time email link, OTP verification, then call. Each approval is single-use.
- **Phone-based AI agent** — the browser is the control surface; the actual conversation happens on the user's phone over LiveKit SIP.
- **Hindi/Hinglish voice agent "Raj"** — Sarvam AI STT/TTS (`saaras:v3` / `bulbul:v3`), Gemma 4 31B via LiveKit Inference, Silero VAD, and LiveKit turn detection.
- **Live inventory and schemes** — every product lookup goes through `catalog_lookup` to PostgreSQL. The seed catalog contains 100 kirana SKUs.
- **WhatsApp order summary** — Twilio sends the confirmed order, and stock is deducted transactionally.
- **Turnstile and rate limits** — Turnstile protects OTP and call creation; limits are 2 calls per phone per 24 hours and 5 calls per IP per hour.
- **Admin panel** — one-time approval links plus a secret-protected request list.
- **Single-service deployment** — the FastAPI backend serves the built frontend when `frontend/dist` exists.

---

## How It Works

1. The owner opens the landing page, enters a phone number, and clicks **Request Access**.
2. `POST /api/request-access` creates a pending request and emails the admin (Resend) with `/admin?request_id=<uuid>`. The page polls `/api/request-status/<id>` every 3 seconds.
3. The admin approves or rejects from the email link, or from the secret-protected `/admin` list.
4. Once approved, the owner clicks **Send OTP**. Twilio sends a 6-digit OTP valid for 30 seconds.
5. After OTP verification, the owner clicks **Call Agent**. `POST /api/create-session` checks the verified number and approved request, consumes the approval, creates a LiveKit room, adds a SIP participant (the owner's phone) through the outbound trunk, and dispatches the `agent`.
6. Raj joins the room and talks to the owner over the phone. `catalog_lookup` queries PostgreSQL; `send_order_summary_message` sends the WhatsApp summary and deducts stock.

```text
+------------------------------------+
| Landing page (phone + Turnstile)   |
+------------------------------------+
                  |
                  v
+------------------------------------+
| POST /api/request-access           |
+------------------------------------+
                  |
                  v
+------------------------------------+
| Resend email -> Admin approves     |
+------------------------------------+
                  |
                  v
+------------------------------------+
| Send OTP (Twilio SMS)              |
+------------------------------------+
                  |
                  v
+------------------------------------+
| Verify OTP                         |
+------------------------------------+
                  |
                  v
+------------------------------------+
| Call Agent                         |
+------------------------------------+
                  |
                  v
+------------------------------------+
| POST /api/create-session           |
+------------------------------------+
                  |
                  v
+------------------------------------+
| LiveKit SIP call + agent dispatch  |
+------------------------------------+
                  |
                  v
+------------------------------------+
| Agent "Raj" + catalog_lookup       |
+------------------------------------+
                  |
                  v
+------------------------------------+
| WhatsApp summary + stock deduction |
+------------------------------------+
```

> The web UI does not join the LiveKit room itself. The call is placed to the phone. `frontend/src/pages/CallPage.tsx` is an optional in-browser LiveKit UI that is not currently routed.

---

## Tech Stack

| Layer          | Technology                                                                       |
| -------------- | -------------------------------------------------------------------------------- |
| Backend        | Python 3.12+, FastAPI, SQLAlchemy 2 (async)                                      |
| Voice agent    | LiveKit Agents 1.6+, Sarvam STT/TTS, LiveKit Inference (Gemma 4 31B), Silero VAD |
| Frontend       | React 19, TypeScript, Vite 6, Tailwind 4, LiveKit Components, Turnstile          |
| Database       | PostgreSQL (Supabase)                                                            |
| Telephony      | LiveKit SIP outbound trunk (VoBiz)                                               |
| SMS / WhatsApp | Twilio                                                                           |
| Email          | Resend                                                                           |
| Hosting        | Render (backend + frontend), LiveKit Cloud                                       |

---

## Prerequisites

- Python **3.12+** with [uv](https://docs.astral.sh/uv/) (or pip)
- Node.js **20+** and npm
- Accounts: LiveKit Cloud, Sarvam AI, PostgreSQL/Supabase, Twilio, Cloudflare Turnstile, Resend, and VoBiz SIP (or an existing LiveKit outbound trunk)
- Optional: LiveKit CLI for agent deployment

---

## Getting Started

### 1. Install backend dependencies

```bash
uv sync
```

### 2. Configure environment

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Fill `.env` using the [Environment Variables](#environment-variables) table. For local frontend development, also create `frontend/.env`:

```dotenv
VITE_TURNSTILE_SITE_KEY=your_turnstile_site_key
```

### 3. Create the SIP outbound trunk

- If you already have a LiveKit outbound trunk ID, set `LIVEKIT_OUTBOUND_TRUNK_ID=ST_...`.
- Otherwise, set the `LIVEKIT_*` and `VOBIZ_*` values and run:

```bash
uv run call.py +91XXXXXXXXXX
```

This creates the trunk, prints `LIVEKIT_OUTBOUND_TRUNK_ID=ST_...`, and places a test call. Paste the printed ID into `.env`. Keep the key present even when empty: `token_server.py` reads it at startup. Have the agent running if you want the test call to reach Raj.

### 4. Initialize the database

```bash
uv run init_db.py
```

Creates the tables and seeds 100 kirana products. It is idempotent; existing products are skipped. The agent also seeds the catalog on the first session if the inventory table is empty.

### 5. Run the voice agent

```bash
uv run agent.py dev
```

For production, use `uv run agent.py start` (the Dockerfile does this). The agent registers as `agent`.

### 6. Run the backend

```bash
uv run uvicorn token_server:app --port 8080 --reload
```

### 7. Run the frontend

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). Vite proxies `/api` to `http://localhost:8080`.

### 8. Try it

- **Web flow:** Request Access → approve via email → Send OTP → Call Agent. Answer the call on your phone.
- **CLI call:** `uv run call.py +91XXXXXXXXXX` (the agent must be running).

**Local testing tips**

- No Resend? Leave `RESEND_API_KEY` empty and set `ADMIN_SECRET`; open `/admin`, log in, and approve pending requests manually.
- No Turnstile? Use Cloudflare's test keys: site key `1x00000000000000000000AA`, secret `1x0000000000000000000000000000000AA`. Server-side verification is skipped only when `TURNSTILE_SECRET_KEY` is empty.
- OTP and calls need real Twilio, LiveKit, Sarvam, and SIP credentials; there are no mocks in this repo.
- A second call needs a new approved request because each approval is consumed when a call starts.

---

## Environment Variables

The code reads exactly these variables. "Required" means required for the related feature, not necessarily to boot the process. See [`.env.example`](.env.example) for placeholders.

| Variable                  | Required           | Notes                                                |
| ------------------------- | ------------------ | ---------------------------------------------------- |
| LIVEKIT_URL               | Yes                | LiveKit Cloud WebSocket URL (`wss://...`)            |
| LIVEKIT_API_KEY           | Yes                | LiveKit API key (also used by LiveKit Inference)     |
| LIVEKIT_API_SECRET        | Yes                | LiveKit API secret (also used by LiveKit Inference)  |
| LIVEKIT_OUTBOUND_TRUNK_ID | For calls          | Keep key present; create with `call.py` or dashboard |
| SARVAM_API_KEY            | For agent          | Sarvam AI STT/TTS key                                |
| DATABASE_URL              | Yes                | Async PostgreSQL URL (`postgresql+asyncpg://...`)    |
| TWILIO_ACCOUNT_SID        | For OTP/WhatsApp   | Twilio account SID                                   |
| TWILIO_AUTH_TOKEN         | For OTP/WhatsApp   | Twilio auth token                                    |
| TWILIO_MOBILE_NUMBER      | For OTP            | SMS sender in E.164 format                           |
| TWILIO_WHATSAPP_FROM      | For WhatsApp       | Must include the `whatsapp:` prefix                  |
| VOBIZ_SIP_DOMAIN          | For trunk creation | Only when trunk ID is empty                          |
| VOBIZ_USERNAME            | For trunk creation | VoBiz SIP username                                   |
| VOBIZ_PASSWORD            | For trunk creation | VoBiz SIP password                                   |
| VOBIZ_OUTBOUND_NUMBER     | For trunk creation | Outbound caller ID                                   |
| TURNSTILE_SECRET_KEY      | Optional           | Empty value skips server-side verification           |
| VITE_TURNSTILE_SITE_KEY   | Optional           | Public site key; Vite reads `frontend/.env`          |
| RESEND_API_KEY            | Optional           | Empty value disables approval emails                 |
| RESEND_FROM_EMAIL         | Optional           | Verified Resend sender/domain in production          |
| ADMIN_EMAIL               | Optional           | Recipient for access-request emails                  |
| PUBLIC_URL                | Recommended        | Base URL for admin links (fallback: request host)    |
| ADMIN_SECRET              | Recommended        | Protects `/admin` login and the admin list API       |

Notes:

- `LIVEKIT_OUTBOUND_TRUNK_ID` must exist as a key in `.env`; keep it empty until `call.py` creates a trunk.
- `TURNSTILE_SECRET_KEY` empty means server-side Turnstile verification is skipped. Set it in production.
- `ADMIN_SECRET` protects the full admin panel and list endpoint. One-time `/admin?request_id=` links work without it.
- `VITE_TURNSTILE_SITE_KEY` is a public build-time variable. Vite reads `frontend/.env`, not the root `.env`.
- Legacy variables from older setups (`GROQ_API_KEY`, `SUPABASE_*`, `WHATOMATE_*`, `TWILIO_TwiML_*`, `TWILIO_INBOUND_*`, `TWILIO_WHATSAPP_SANDBOX_CODE`, `LIVEKIT_SIP_ENDPOINT`, `LIVEKIT_INBOUND_NNUMBER`, non-VITE `TURNSTILE_SITE_KEY`, `VOBIZ_TRUNK_ID`, `ADMIN_URL`, `REQUEST_ACCESS_URL`) are not read by the current code.

---

## API Reference

| Endpoint                             | Purpose                                      | Auth / notes                              |
| ------------------------------------ | -------------------------------------------- | ----------------------------------------- |
| POST /api/send-otp                   | Send 6-digit SMS OTP (30s expiry)            | Turnstile (when secret set)               |
| POST /api/verify-otp                 | Verify OTP; mark number verified             | OTP is single-use                         |
| POST /api/request-access             | Create/reuse request + email admin           | No Turnstile check                        |
| GET /api/request-status/{request_id} | Poll request status                          | Public                                    |
| POST /api/create-session             | Consume approval, call phone, dispatch agent | Verified phone + approval + Turnstile     |
| GET /api/admin/list-requests         | List all access requests                     | `X-Admin-Secret`; requires `ADMIN_SECRET` |
| POST /api/admin/respond-request      | Approve or reject a request                  | `secret` optional; link flow sends empty  |
| GET /api/health                      | Health check                                 | Public                                    |
| GET /admin                           | Admin HTML panel                             | `?request_id=` or secret login            |

---

## Admin Panel

- `/admin?request_id=<uuid>` — one-time link sent by email. It shows the request while it is pending and lets the admin approve or reject without a password. The UUID is the authorization token.
- `/admin` — full panel. Requires the `ADMIN_SECRET` login and lists all requests.
- `/api/admin/list-requests` — requires `X-Admin-Secret` (or `secret_query`).
- `/api/admin/respond-request` — accepts an optional `secret`; the one-time link flow sends an empty secret by design.

---

## Deployment

### Backend (Render)

- Build command: `uv sync --locked`
- Start command: `uv run uvicorn token_server:app --host 0.0.0.0 --port $PORT`
- Set all backend variables: LiveKit, `DATABASE_URL`, Twilio, Turnstile secret, Resend/admin, `PUBLIC_URL`, and `LIVEKIT_OUTBOUND_TRUNK_ID`.
- `token_server` serves `frontend/dist` at `/` if the directory exists, so one service can host both the API and the built frontend.

### Frontend (Render)

- Root directory: `frontend`
- Build command: `npm ci && npm run build`
- Publish directory: `dist`
- Set `VITE_TURNSTILE_SITE_KEY` at build time.

### Voice Agent

- Deploy the included Dockerfile (`uv run agent.py start`) to LiveKit Cloud or any container host.
- The agent needs `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`, `SARVAM_API_KEY`, `DATABASE_URL`, and Twilio credentials for WhatsApp.
- Make sure the agent is connected to the same LiveKit project as the backend.

### Telephony

- Create the outbound trunk once with `call.py` or in the LiveKit dashboard, then set `LIVEKIT_OUTBOUND_TRUNK_ID` on the backend.
- Inbound routing is not implemented in this repo; configure it in LiveKit SIP / Twilio if needed.

---

## Project Structure

```text
.
├── agent.py                     # LiveKit voice agent: Sarvam STT/TTS + LiveKit Inference LLM + tools
├── token_server.py              # FastAPI: OTP, access requests, call creation, admin API, static frontend
├── admin.py                     # Admin HTML panel + approval endpoints
├── email_service.py             # Resend admin-notification emails
├── whatsapp.py                  # Twilio WhatsApp order summary
├── otp.py                       # Twilio SMS OTP
├── call.py                      # CLI: create SIP trunk + place an outbound test call
├── database.py                  # Async SQLAlchemy engine/session
├── models.py                    # Inventory + AccessRequest tables
├── crud.py                      # DB operations
├── init_db.py                   # Create tables + seed 100 kirana products
├── prompt.py                    # System prompt for "Raj"
├── livekit.toml                 # LiveKit agent/project config
├── Dockerfile                   # Agent container (uv run agent.py start)
├── pyproject.toml / uv.lock     # Python dependencies
├── requirements.txt             # pip-compatible dependency list
├── .env.example                 # Environment variable template
└── frontend/                    # React + Vite frontend
    ├── src/
    │   ├── App.tsx              # Root component
    │   ├── main.tsx             # React entry point
    │   ├── pages/
    │   │   ├── LandingPage.tsx  # Access request, OTP, and call trigger
    │   │   └── CallPage.tsx     # Optional in-browser LiveKit UI (not routed)
    │   ├── components/          # UI components
    │   └── hooks/               # Custom hooks
    ├── vite.config.ts           # Dev proxy: /api -> localhost:8080
    └── package.json             # Frontend dependencies and scripts
```

---

## Troubleshooting

- **Backend fails with `KeyError: 'LIVEKIT_OUTBOUND_TRUNK_ID'`** — keep the key in `.env`; set a valid trunk ID before using the call flow.
- **`call.py` fails with missing `VOBIZ_*`** — fill the VoBiz credentials when creating a trunk.
- **OTP returns 503** — Twilio trial accounts can only message verified numbers. Check `TWILIO_MOBILE_NUMBER` and add the number under Twilio Verified Caller IDs.
- **OTP returns 401** — the OTP expires after 30 seconds or was already used; request a new one.
- **Turnstile returns 403** — site key and secret must match. Use Cloudflare's test keys for local development.
- **Approval email not received** — check `RESEND_API_KEY`, `RESEND_FROM_EMAIL` (verified domain), and `ADMIN_EMAIL`. Without Resend, approve via `/admin` with `ADMIN_SECRET`.
- **Admin link fails** — the request was already approved, rejected, or consumed. Submit a new request.
- **Admin list returns 503/403** — `ADMIN_SECRET` is unset or wrong.
- **WhatsApp message fails** — `TWILIO_WHATSAPP_FROM` must include the `whatsapp:` prefix; sandbox recipients must opt in.
- **Database errors** — use `postgresql+asyncpg://...` and append `?ssl=require` if your Supabase pooler requires SSL.
- **Agent never joins** — make sure the agent is running/deployed, connected to the same LiveKit project, and registered as `agent`.
- **Call connects but is silent** — the agent is not running or failed to start; check agent logs.
- **Second call is rejected** — each approval is single-use; request access again.
- **429 Too Many Requests** — limits are 2 calls per phone per 24 hours and 5 calls per IP per hour.

---

## Security Notes and Limitations

- `.env` is git-ignored; never commit real credentials.
- If `TURNSTILE_SECRET_KEY` is empty, server-side Turnstile verification is skipped.
- One-time approval links rely on unguessable UUIDs; `ADMIN_SECRET` protects the full list, not the one-time link.
- OTPs, verified numbers, and rate limits are stored in memory. Run a single backend process, or move this state to shared storage before scaling.
- Each approval is consumed when a call starts.
- Outbound calls are implemented; inbound routing is external to this repository.
- There are no mocks for Twilio, LiveKit, Sarvam, or SIP; a full end-to-end demo needs real credentials.

---

## License

This project is licensed under the [MIT License](LICENSE).

Copyright (c) 2026 MAHADEVAN-007
