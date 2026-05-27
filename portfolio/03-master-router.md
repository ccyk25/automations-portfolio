# Portfolio Summary: Master Router — AI Receptionist

**Workflow role:** Sub-workflow (called by the debouncer; calls specialist sub-workflows)  
**Node count:** 48  
**Trigger:** Execute Workflow Trigger (called by the debouncer) + Webhook (direct entry, header-auth)  
**Stack:** n8n · Supabase · PostgreSQL · OpenAI (GPT-4.1-mini) · Cal.com v2 API

---

## What it does

Receives a fully-debounced, tenant-enriched message payload and routes it through an AI agent that classifies intent, handles the conversation, and dispatches to specialist sub-workflows. Covers six action types: conversational reply, live booking (Cal.com), manual booking capture, knowledge base lookup, media file delivery, appointment cancellation, and human handover. After every response, a second AI agent extracts CRM state from the conversation and writes it back to the contacts table.

---

## The trap most devs fall into

Building one monolithic AI agent that handles everything: conversation, booking, cancellation, knowledge lookup, and CRM updates — all in one long chain. When any step fails you have no idea where it broke. When you want to change the booking logic you risk breaking the conversation logic. When the workflow gets to 60+ nodes it becomes unmaintainable.

The correct approach: the master router is a *classifier and dispatcher only*. It decides what type of action is needed and calls a specialist sub-workflow to execute it. Each specialist can be tested, versioned, and replaced independently.

---

## Architecture (top-level flow)

```
[Start — ExecuteWorkflowTrigger]
         |
[Fetch Account Info]   ← Supabase: look up tenant config by phone_number_id + tenant_id
[Fetch User Configs]   ← Supabase: get full config row (system_prompt, calendar_enabled, etc.)
[Get files]            ← Supabase: load available media assets for this tenant
[Fetch Config]         ← code: merge config, compute formatted local time in tenant timezone
[clean data]           ← set: extract chat_id, user_name to clean references
         |
[Get Contact Info]     ← Supabase: contact row by phone number + tenant
         |
[Is Bot Turned ON?]    ← if bot_status=false → stop (operator has disabled bot)
[Is Human Handoff Active?] ← if handoff_active=true → stop (human has taken over)
[Is Text Message?]     ← if not text type → send fallback "please type your message"
         |
[Fetch Chat History]   ← Postgres: last 30 messages for this contact (excluding current)
[Format Chat History]  ← code: reverse chronological → format as "User: ...\nAssistant: ..."
[Fetch Upcoming Group Sessions] ← Postgres: active group sessions for this tenant
[Format Group Sessions]         ← code: format with local timezone
         |
[Is calendar enabled?]
    YES: [Set Tenant ID] → [Fetch OAuth Token (sub-workflow)] → [Master Routing Agent]
    NO:  [Master Routing Agent (Lead capture)]
         |
[Parse AI Output]      ← code: extract JSON from AI output, validate, map fields
[Log Subworkflow Tokens] ← Supabase: approximate token count for billing visibility
         |
[Route by Action Type]  ← switch on action_type field
    ├── media       → [Call 'Media Handler']       → log + send
    ├── rag_question → [Call 'Knowledge Base (RAG)'] → log + send
    ├── execute_booking → [Call 'Booking Engine']   → log + send
    ├── cancellation → [Call 'Cancellation']        → log + send
    ├── handover    → [Call 'Human Handover']       → log + send
    └── conversational_reply (fallback) → log + [Send AI Response]
         |
[Send AI Response]  ← HTTP POST to Supabase Edge Function → WhatsApp
         |
[Fetch History for Summary] ← Postgres: full history for CRM extraction
[Format Summary History]
[Conversation Summarizer]   ← GPT-4.1-mini: extract CRM fields from conversation
[Parse Summary JSON]        ← code: validate + sanitise extracted data
[Update CRM State]          ← Supabase: write summary, lead_score, urgency, pain_point, tags
[Log Summarizer Tokens]     ← Supabase: token accounting
```

---

## Key implementation details

### Two routing agents, not one

The workflow has two AI paths depending on `calendar_enabled`:

**Calendar-enabled path:** The agent has access to a `check_calendar_availability` HTTP tool that queries Cal.com's v2 API in real time. It checks availability, presents slots to the user, and when all booking details are gathered sets `action_type = "execute_booking"`. It requires a valid Cal.com OAuth access token, which is fetched fresh on every run via the token fetch sub-workflow.

**Lead capture path (calendar disabled):** The agent has no calendar tool. Instead it follows a "manual booking protocol" — collects the user's preferred date/time, name, and email, then sets `action_type = "execute_booking"` with a note in `booking_details.notes` flagging this as a manual request requiring human verification. Same output schema, different collection mechanism.

This means the same downstream routing and sub-workflow infrastructure handles both modes without branching.

### Token fetch before AI call

Before calling the Master Routing Agent (calendar path), the workflow calls the token fetch sub-workflow, which reads the current Cal.com OAuth access token from the `oauth_connections` table in Supabase. The access token is then passed as a Bearer header inside the `check_calendar_availability` tool definition via the sub-workflow's returned `access_token` field.

This is necessary because Cal.com OAuth tokens expire and are refreshed by a separate background worker (the token refresh worker). The router never holds the token itself — it fetches it fresh each time to avoid using a cached expired token.

### AI output parsing (code node)

The AI agent outputs a JSON object. The parse node:

1. Handles multiple output shapes (direct string, nested `output`, array with `content[0].text`)
2. Strips markdown code fences if the model wrapped the JSON
3. Uses bracket-counting to extract the first complete `{...}` block — handles cases where the model adds trailing text after the JSON
4. Maps the parsed fields onto the expected schema with explicit defaults

Parsing failures fall back to `action_type = "handover"` so the user always gets a response rather than silence.

### System prompt and tenant config injection

The `system_prompt`, `service_categories` (with Cal.com event type IDs per service), `timezone`, and `calendar_enabled` flag all come from the tenant's `user_configs` row, fetched at the start. They are interpolated into the agent's system message via n8n expressions at runtime.

This means one workflow instance serves every tenant. Changing a business's services, hours, or AI persona requires only a database update — no workflow edit.

### Group sessions vs 1:1 bookings

`service_categories` includes an `isGroup` boolean per service. The routing agent is instructed to behave differently for group services:
- Do not check calendar availability dynamically — instead present the pre-scheduled group session times from the `group_sessions` table (fetched and formatted at the start of each run)
- Do not offer flexible times — present the fixed scheduled slots only
- Flag the output with `is_group: true` so the Booking Engine sub-workflow can handle seat reservation rather than 1:1 slot creation

### CRM update after every message

Regardless of which action type was triggered, the workflow always runs the Conversation Summarizer after the response is sent. This agent reads the last 30 messages and extracts:

- `summary` — one sentence describing the user's intent
- `status` — `new / in_progress / booked / action_required / pending_manual_booking`
- `lead_score` — 1–10
- `urgency` — High / Medium / Low
- `pain_point` — free text
- `tags` — array of behavioural labels
- `contact_details` — extracted name, email, phone, company if mentioned

These are written back to the `contacts` row. The next message the user sends will have this enriched context available to the routing agent.

### Guardrails in the system prompt

Two guardrails embedded in the agent instructions are worth noting architecturally:

**Handoff guardrail:** If `handoff_active` is `true` in the contact record (meaning a human operator has taken over), the routing agent is instructed to classify as `conversational_reply` and not re-trigger handover — so the workflow stops but does not spam the human handover sub-workflow.

**Staff availability guardrail:** If a user asks for a specific staff member, the agent is instructed to say it manages bookings by service, not by staff. This prevents hallucinated schedules when the model doesn't have per-staff calendar data.

---

## Schema dependencies

All tables used by this workflow are also used by at least one other workflow in the system, making schema consistency the primary coordination point between workflows.

| Table | Used for |
|-------|----------|
| `user_configs` | Tenant AI config and WhatsApp account config |
| `contacts` | Contact profile and CRM state |
| `messages` | Conversation history (read) and AI response logging (write) |
| `media_assets` | Available files/images the AI can offer to send |
| `group_sessions` | Scheduled group class times |
| `oauth_connections` | Cal.com OAuth tokens (read only — written by the token refresh worker) |

---

## What breaks if you skip specific pieces

- Without token fetch before AI call: Cal.com availability requests fail silently with 401 after the first token expiry — the agent halts and falls through to the handover path
- Without the two-agent (calendar vs lead capture) split: every tenant requires calendar integration, eliminating a significant segment of potential clients who want AI reception without live booking
- Without the CRM summarizer: contacts accumulate conversation history but no structured metadata — the next session starts blind, re-asking for name and details the user already provided
- Without `onError: continueRegularOutput` on log nodes: a Supabase write failure (transient) kills the response delivery path
- Without the handoff guardrail: when a human operator is handling a conversation, any new message from the user re-triggers the handover sub-workflow repeatedly
