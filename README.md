# Automation Portfolio — n8n · Supabase · Claude AI

Based in Kuala Lumpur, Malaysia 🇲🇾. I build production automation systems — WhatsApp AI receptionists, multi-tenant booking engines, OAuth token lifecycle managers, webhook ingestion pipelines. The work in this portfolio runs in production: it handles race conditions, expired tokens, duplicate messages, and silent API failures. It is not demo-quality glue code.

---

## Case Studies

**WhatsApp Message Debouncer**  
Users who type in multiple short bursts get one coherent AI response, not three contradictory ones.
- Trap avoided: triggering AI on every webhook fires multiple responses mid-sentence; debouncing inside the receiver blocks and drops messages under load
- Pattern: queue-based poller (3-second silence window) with optimistic locking in Supabase — no external queue infrastructure required
- Handles crash recovery via a cleanup cron that resets stuck `processing` rows back to `pending`

[Read the full writeup →](portfolio/01-message-debouncer.md)

---

**WhatsApp Ingestion Receiver**  
Reliable entry point for inbound WhatsApp messages that survives Meta's 20-second webhook timeout without dropping or duplicating messages.
- Trap avoided: doing AI calls inside the webhook handler causes Meta to retry on timeout, sending duplicate replies
- Pattern: Supabase Edge Function absorbs Meta's webhook and injects tenant context before forwarding to n8n; the n8n workflow only validates, extracts, and enqueues
- Includes echo guard (bot ignores its own outbound messages), race-safe new-contact upsert, and immediate UI logging before AI processing begins

[Read the full writeup →](portfolio/02-whatsapp-receiver.md)

---

**Master Router — AI Receptionist**  
A 48-node n8n sub-workflow that routes WhatsApp messages to the right specialist (booking engine, knowledge base, cancellation, human handover) based on AI intent classification — and works for any tenant without touching the workflow.
- Trap avoided: one monolithic AI agent that handles booking, knowledge lookup, CRM updates, and replies; when any step breaks you can't isolate it
- Pattern: the router classifies intent and delegates to specialist sub-workflows; all business config (services, Cal.com event IDs, AI persona) is stored in Supabase and injected at runtime — one workflow instance serves every tenant
- Two routing modes: live Cal.com availability checking (calendar-enabled) and manual booking capture (calendar-disabled), sharing the same output schema and downstream infrastructure

[Read the full writeup →](portfolio/03-master-router.md)

---

**Cal.com OAuth Token Refresh Worker**  
Background worker that keeps Cal.com access tokens valid for all tenants, so the booking engine never hits a silent 401 mid-conversation.
- Trap avoided: hardcoding the access token in credentials and rotating it manually; or refreshing inside the booking workflow, causing race conditions when two executions run simultaneously
- Pattern: dedicated 30-minute schedule with a 1-hour safety buffer; writes a `disconnected` sentinel on failed refresh so the router surfaces a real error instead of blank availability
- Multi-tenant by default: one job covers all connected tenants — adding a new tenant's Cal.com connection to the database is the only required step

[Read the full writeup →](portfolio/04-token-refresh.md)

---

## Stack

n8n · Supabase (PostgreSQL + Edge Functions) · Meta WhatsApp Business API · Cal.com v2 API · OpenAI API · Claude API · TypeScript

---

## Available for

- **n8n workflow builds** — automation pipelines, webhook receivers, multi-step integrations, AI agent workflows with tool use and routing logic
- **Supabase backend setup** — schema design, Row Level Security, Edge Functions, Postgres functions and triggers for n8n-facing data layers
- **Claude / OpenAI integrations** — structured JSON output from LLMs, multi-agent routing, prompt engineering for production use (not demos), CRM-enrichment pipelines

---

## Contact

[Fiverr profile](https://www.fiverr.com/s/7YPyzpa) 