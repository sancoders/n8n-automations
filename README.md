# n8n Automations

Production [n8n](https://n8n.io) workflows I've built and run on a self-hosted instance (Contabo VPS behind Coolify, US East for LATAM latency). This repo collects the automations powering **Gercio** (my restaurant-ordering SaaS) plus a personal **job-search** pipeline.

All workflows are exported as JSON and **sanitized** — API keys, tokens, chat IDs and credentials are redacted (`REDACTED_*` / `YOUR_*`). Import any `.json` into your own n8n and wire your own credentials.

> Built with: n8n · Supabase (PostgreSQL) · OpenAI / Claude · Mercado Pago · Telegram · Google Sheets · REST/Webhooks

---

## 🍽️ Gercio — Restaurant ordering SaaS

End-to-end ordering system: a customer scans a QR, orders from a web app, pays with Mercado Pago, and the kitchen + waiters get notified in real time. These workflows are the automation layer.

| Workflow | What it does |
|----------|--------------|
| [`recibir-pedido-telegram`](gercio/recibir-pedido-telegram.json) | Webhook receives a new order, writes it to Supabase and notifies staff on Telegram. |
| [`create-payment-mercadopago`](gercio/create-payment-mercadopago.json) | Creates a Mercado Pago payment preference for an order and returns the checkout link. |
| [`payment-notification-mercadopago`](gercio/payment-notification-mercadopago.json) | Listens to Mercado Pago webhooks and updates the order's payment status. |
| [`update-order-status`](gercio/update-order-status.json) | Updates an order's status (received → preparing → ready) in Supabase. |
| [`pedir-cuenta-webhook`](gercio/pedir-cuenta-webhook.json) | "Ask for the bill" flow — flags a table and notifies staff. |
| [`llamar-mozo-webhook`](gercio/llamar-mozo-webhook.json) | "Call the waiter" flow — instant Telegram notification to staff. |
| [`send-order-ticket-email`](gercio/send-order-ticket-email.json) | Emails an order ticket / receipt. |
| [`sync-menu-to-supabase`](gercio/sync-menu-to-supabase.json) | Scheduled sync of the menu from Google Sheets (CMS) into Supabase. |
| [`chat-ia-webhook-openai`](gercio/chat-ia-webhook-openai.json) | AI conversational assistant (OpenAI) that answers menu questions and helps order. |
| [`landing-contact-form`](gercio/landing-contact-form.json) | Handles the marketing landing's contact form. |

**What it removes:** no order is relayed by hand, the Mercado Pago webhook reconciles payments without anyone checking them, and the restaurant owner edits prices in Google Sheets without a developer.

---

## 🎯 Job Search Automation

| Workflow | What it does |
|----------|--------------|
| [`job-search-automation`](job-search/job-search-automation.json) | Pulls remote job listings (JSearch API), filters by keywords/seniority, scores each 0–100 against my profile with an LLM, stores them in Supabase and pushes matches to Telegram. |

A companion project — an AI cover-letter + screening-answer generator triggered from a Chrome extension — lives in its own repo: **[job-assistant](https://github.com/sancoders/job-assistant)**.

---

## How to use

1. Open your n8n instance → **Workflows → Import from File**.
2. Pick any `.json` here.
3. Replace the `REDACTED_*` / `YOUR_*` placeholders with your own credentials and IDs.
4. Activate.

---

*Built by [Santiago Cione](https://github.com/sancoders) — AI Automation Specialist.*
