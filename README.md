# Awesome Production n8n AI Blueprints & Self-Hosted Security Tools

[![FlowForge AI](https://img.shields.io/badge/FlowForge%20AI-Production%20n8n%20Blueprints-ff6d5a?style=flat-square&logo=n8n&logoColor=white)](https://n8n-ai-automations-hub.web.app/)
[![n8n Security Audit](https://img.shields.io/badge/n8n%20Security%20Audit-Free%20Browser%20Scanner-10b981?style=flat-square&logo=n8n&logoColor=white)](https://n8n-ai-automations-hub.web.app/tools/n8n-auditor)
[![Self-Hosted Docker](https://img.shields.io/badge/Self--Hosted%20n8n-Docker%20Hardened-6366f1?style=flat-square&logo=docker&logoColor=white)](https://n8n-ai-automations-hub.web.app/tools/docker-generator)
[![License: MIT](https://img.shields.io/badge/License-MIT-06b6d4?style=flat-square)](./LICENSE)

Free, production-structured **n8n v1.x AI workflow `.json` templates**, hardened self-hosted Docker Compose configs, and zero-signup browser DevOps tools — engineered with **10+ years of Enterprise Network Engineering, Cybersecurity, and Python experience**.

> **Live Storefront & Interactive Demos:** [https://n8n-ai-automations-hub.web.app](https://n8n-ai-automations-hub.web.app)

---

## 3 Free Ready-to-Import n8n AI Workflows

Click **Workflows → Import from File** inside n8n Cloud or self-hosted Docker n8n:

| # | Workflow File | What It Does | Nodes | Setup |
|---|---|---|---|---|
| 01 | [`./flowforge-telegram-gemini-starter.json`](./flowforge-telegram-gemini-starter.json) | **Telegram + Google Gemini 2.5 Flash AI Smart Responder** with built-in setup Sticky Notes | 5 | 5 min |
| 02 | [`./flowforge-global-error-alert-telegram.json`](./flowforge-global-error-alert-telegram.json) | **Global n8n Error Alert Guardian** — attach to every production workflow for 2-second Telegram crash alerts | 3 | 3 min |
| 03 | [`./flowforge-secure-webhook-validator.json`](./flowforge-secure-webhook-validator.json) | **Secured Webhook Validator & AI Router** with header auth & structured JSON output | 6 | 6 min |

Also available with live JSON preview at **[FlowForge Free n8n Templates Hub](https://n8n-ai-automations-hub.web.app/free-n8n-templates)**.

---

## 5 Free 100% Browser-Based n8n Developer Tools

Every tool runs locally in your browser memory — your workflow JSON and secrets never leave your machine:

1. **[n8n Workflow Security & JSON Auditor](https://n8n-ai-automations-hub.web.app/tools/n8n-auditor)** — Scan exported `.json` files for hardcoded API keys, unauthenticated webhooks, plaintext HTTP calls, and missing Error Triggers (instant **A–F grade**).
2. **[Hardened Self-Hosted n8n Docker Compose Generator](https://n8n-ai-automations-hub.web.app/tools/docker-generator)** — Generate `docker-compose.yml`, `.env`, and automatic HTTPS `Caddyfile` with PostgreSQL 16 & Redis workers.
3. **[n8n AI Token & Monthly API Cost Calculator](https://n8n-ai-automations-hub.web.app/tools/ai-cost-calculator)** — Compare monthly OpenAI GPT-4o, GPT-4o-mini, Gemini 2.5 Flash, Claude 3.7 Sonnet, and Twilio Voice costs.
4. **[Structured Output JSON Schema & Prompt Guardrail Builder](https://n8n-ai-automations-hub.web.app/tools/json-schema-builder)** — Build strict Structured Output Parser schemas so AI Agent nodes never break downstream workflows.
5. **[n8n Webhook HMAC Signature Verification Code Generator](https://n8n-ai-automations-hub.web.app/tools/webhook-security-builder)** — Zero-dependency `crypto.timingSafeEqual` Code Nodes for **Twilio**, **Meta WhatsApp**, and **Stripe**.

Plus: **[Self-Hosted n8n vs. Zapier vs. Make.com 2026 Cost Comparison](https://n8n-ai-automations-hub.web.app/compare/n8n-vs-zapier-make)**

---

## Full Production Enterprise Blueprints (Payhip & Gumroad)

Skip 60+ hours of debugging TwiML, pgvector SQL thresholds, and WhatsApp state machines:

- **[AI Voice Receptionist — Smart After-Hours Call Handler (n8n + Twilio)](https://n8n-ai-automations-hub.web.app/workflows/twilio-ai-voice-receptionist)** · 34 nodes · Interactive Call Simulator
- **[AI Website Chatbot — OpenAI + Supabase pgvector RAG](https://n8n-ai-automations-hub.web.app/workflows/supabase-rag-website-chatbot)** · 28 nodes · Zero-hallucination similarity threshold gate
- **[Smart Restaurant Ordering System: WhatsApp & Telegram to Kitchen & Stock](https://n8n-ai-automations-hub.web.app/workflows/whatsapp-restaurant-ordering-system)** · Egyptian Arabic & English · [النسخة العربية](https://n8n-ai-automations-hub.web.app/ar/workflows/whatsapp-restaurant-ordering-system)
- **[AI Recruiting Pipeline — Resume Screening, Scoring & Interview Scheduling](https://n8n-ai-automations-hub.web.app/workflows/ai-recruiting-resume-screening)** · 0–100 AI CV scoring
- **[Automated Invoice Extraction & Weekly AI Financial Insights](https://n8n-ai-automations-hub.web.app/workflows/invoice-ocr-financial-insights)** · Vision AI OCR + CFO weekly digest

---

## Self-Hosted Docker Quick Start

See [`./docker-compose.hardened.yml`](./docker-compose.hardened.yml) or customize your own Postgres + Redis + Caddy SSL stack in 30 seconds at **[FlowForge Docker Generator](https://n8n-ai-automations-hub.web.app/tools/docker-generator)**.

## Star This Repo
If these free starter blueprints or security tools saved you hours, please **Star** this repository so more n8n builders can discover them!
