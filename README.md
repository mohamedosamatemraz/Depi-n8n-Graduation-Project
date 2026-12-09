# Rahhal Travel — Customer Support Triage & Auto-Reply Agent

An AI-powered, bilingual (English & Arabic) customer support triage, RAG-based auto-reply, and human-in-the-loop escalation system built with **n8n**, **Groq**, **Google Gemini**, **Google Sheets**, **Gmail**, and **Slack**, paired with a custom web portal (`index.html`).

> **Live Demo:** [https://mohamedosamatemraz.github.io/Depi-n8n-Graduation-Project/](https://mohamedosamatemraz.github.io/Depi-n8n-Graduation-Project/)

---

## Key Features

- **Multi-Channel Intake:**
  - **Live Chat (`web_chat`)** & **Ticket Form (`web_form`)** via a single n8n Webhook (`POST /webhook/support-ticket`).
  - **Email (`email`)** via Gmail Trigger (filtered by subject tag `depi-gp-ticket`).
- **PII Masking & Prompt-Injection Guard:**
  - Automatically masks credit card numbers, phone numbers, and street addresses before AI processing.
  - Detects English and Arabic prompt-injection attempts and flags sensitive topics (refunds/compensation, insurance/medical) for mandatory human review.
- **AI Ticket Classification (with Backup & Fallback):**
  - Primary model: **Groq** (`qwen/qwen3.8-27b`)
  - Backup model: **Google Gemini** (`gemini-3.1-flash-lite`)
  - Deterministic keyword fallback if both AI models are unavailable.
  - Extracts `category`, `urgency` (`low` / `medium` / `high`), `sentiment` (`positive` / `neutral` / `negative` / `angry`), and `language` (`en` / `ar`).
- **RAG Support Agent:**
  - Answers customer questions strictly from the **FAQ Knowledge Base** (loaded from Google Sheets `FAQ-RAG` + uploaded `.pdf`/`.docx`/`.txt` policy documents) using Google Gemini Embeddings and session-scoped `Chat Memory`.
- **Smart Routing & Human-in-the-Loop (Slack):**
  - **`auto`:** Low-risk, low-urgency, exact FAQ match with confidence ≥ 0.85 → replies immediately.
  - **`review`:** Uncertain, partial/no FAQ match, or sensitive topics → sends draft to Slack (`#support-drafts`) for human approval/editing.
  - **`senior`:** Angry customers → escalates to Slack (`#senior-support`) for senior handling.
- **Google Sheets Logging & SLA Tracking:**
  - Logs every ticket to `tickets_log` with SLA deadlines (1h high, 4h medium, 24h low) and powers the live KPIs & tickets table on the web portal.
- **Daily FAQ Gap Analysis:**
  - Runs daily at 8:00 AM to group human-answered questions that were missing from the FAQ and appends suggestions to the `FAQ Suggestions` sheet.
- **Error Workflow:**
  - Dedicated error workflow (`Project error work flow.json`) to log failures and notify Slack.

---

## Repository Structure

| File | Description |
| :--- | :--- |
| `index.html` | Bilingual (EN/AR, RTL/LTR) support portal with Live Chat, Ticket Form, live n8n execution log, KPIs, and tickets table. |
| `Graduation Project-Customer Support Triage & Auto-Reply Agent v5.json` | Main n8n workflow (intake, AI classification, RAG agent, Slack approvals, Gmail replies, Google Sheets logging, and daily FAQ gap report). |
| `Project error work flow.json` | n8n error-handling workflow for logging and Slack alerts. |

---

## Setup & Configuration

### 1. Import Workflows into n8n
1. Import `Graduation Project-Customer Support Triage & Auto-Reply Agent v5.json` and `Project error work flow.json` into your n8n instance.
2. Connect your credentials in n8n for:
   - **Google Sheets** (`googleSheetsOAuth2Api`)
   - **Gmail** (`gmailOAuth2`)
   - **Groq** (`groqApi`)
   - **Google Gemini** (`googlePalmApi`)
   - **Slack** (`slackOAuth2Api`)
3. Update the **Google Sheets** `documentId` if using your own spreadsheet (tabs: `tickets_log`, `FAQ-RAG`, `FAQ Suggestions`).
4. In the **`Config`** node, update `SITE_URL` and `SUPPORT_EMAIL` to match your deployment.
5. In the **`Web chat (Website form)`** webhook node, set **Options → Allowed Origins** to your site origin (e.g., `https://mohamedosamatemraz.github.io,null`).
6. Run **`Manual Trigger FAQ`** once to load the FAQ into the in-memory vector store, then **Activate** the workflow.

### 2. Configure `index.html`
In `index.html`, update `CONFIG` (around line 464):
```javascript
const CONFIG = {
  WEBHOOK_URL: 'https://YOUR-N8N-DOMAIN/webhook/support-ticket',
  TIMEOUT_MS: 90000,
  SUPPORT_EMAIL: 'YOUR-SUPPORT-EMAIL@gmail.com',
  EMAIL_SUBJECT_TAG: 'depi-gp-ticket',
  INACTIVITY_MS: 120000
};
```
Then host `index.html` on **GitHub Pages** (or any static host).
