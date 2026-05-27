# Portfolio Summary: WhatsApp Ingestion — Receiver & Queue Writer

**Workflow role:** Ingestion (entry point for all inbound WhatsApp messages)  
**Node count:** 11  
**Trigger:** Webhook (POST, header-auth protected)  
**Stack:** n8n · Supabase (PostgreSQL) · Meta WhatsApp Business API (inbound only)

---

## What it does

Receives inbound WhatsApp messages forwarded by a Supabase Edge Function, extracts the relevant message data from Meta's deeply nested payload, performs multi-tenant account lookup, handles new vs returning contacts, logs the message to the UI immediately, and writes to a pending queue for the debouncer to process.

It does not call any AI. It does not reply to the user. Its only job is reliable ingestion and queueing.

---

## The trap most devs fall into

Connecting n8n directly to Meta's webhook and doing everything — account lookup, contact upsert, AI call, WhatsApp reply — inside one long webhook-triggered execution chain.

The problem: Meta's webhook has a strict 20-second timeout. Any slow AI call, any database round-trip that takes a few seconds, any retry logic, and Meta marks your endpoint as failed and starts retrying — which re-runs your workflow on the same message, potentially sending duplicate replies.

**The correct approach:** the webhook receiver does the minimum safe work (validate, extract, enqueue) and returns fast. A separate poller handles the slow work. The receiver never touches the AI layer.

---

## Architecture

```
[Supabase Edge Function]  ← receives Meta's webhook, injects tenant context
         |
[n8n Webhook — POST /webhook/<redacted>, Bearer auth]
         |
[Incoming WhatsApp Message]  ← code node: unwrap Meta's nested structure
         |
[Fetch Account Info]  ← Supabase: look up tenant config by phone_number_id
         |
[Is It From User?]  ← if sender == operator's own number → stop (echo guard)
         |
[Fetch Contact ID]  ← Supabase: look up contact by phone number + tenant_id
         |
[Is New Contact?]
    YES  |  NO
         |
[Create Contact Row]   [skip]
         |
     [Merge]
         |
[Instant Log to UI]   ← Supabase: write message to messages table immediately
         |
[Update Contact (SQL)]  ← raw SQL: update last_interaction, flip status new→active
         |
[Add to Pending Queue]  ← Supabase: write to pending_messages for the debouncer
```

---

## Key implementation details

### Why a Supabase Edge Function sits in front of n8n

Meta sends its webhook directly to the Edge Function, not to n8n. The Edge Function:

1. Verifies the Meta webhook signature
2. Looks up which tenant owns this `phone_number_id`
3. Injects `tenant_context` (`tenant_id`, `user_id`, `phone_number_id`) into the payload
4. Forwards the enriched payload to n8n via an internal webhook with a shared secret

This means n8n never has to handle Meta signature verification or tenant resolution from scratch. By the time a message arrives at n8n, the routing decision is already made. It also means the Meta webhook endpoint doesn't expose n8n's URL publicly.

### Payload unwrapping (code node)

Meta's webhook structure is: `entry[0].changes[0].value` — three levels of nesting before you get to `messaging_product`, `contacts`, `messages`, and `metadata`. The code node extracts `value` and merges it with `tenant_context` into a flat structure the rest of the workflow can reference cleanly with `$json.messages[0].text.body` instead of the full path.

### Multi-tenant account lookup

The first Supabase lookup uses `phone_number_id` (not the phone number itself) as the key to find the tenant's config row in `user_configs`. This is intentional: one n8n instance serves multiple tenants, each with their own WhatsApp Business number. `phone_number_id` is the unique identifier Meta assigns per number, stable across messages.

### Echo guard

Before doing any real work, the workflow checks: is the sender's number the same as the operator's own WhatsApp number (stored in `user_configs.whatsapp_phone_number`)? If yes, it stops. This prevents the bot from replying to its own outbound messages, which Meta routes back through the same webhook.

### New vs returning contact

`Fetch Contact ID` queries the `contacts` table by phone number + tenant_id. If no row is found (`id` is empty), the `Is New Contact?` branch creates a new contact row using the profile name from Meta's payload (`contacts[0].profile.name`). Both branches merge back before the log step.

The `Create a row` node uses `onError: continueRegularOutput` — if two messages arrive near-simultaneously from a new contact, the second attempt to insert the same phone+tenant combination will hit a unique constraint. Continuing rather than erroring means the second execution still logs and queues the message correctly using the contact row the first execution created.

### Instant log to UI

The message is written to the `messages` table (the UI-visible conversation history) *before* the AI processes it. This means the operator's dashboard shows incoming messages in real time without waiting for AI processing. The AI's reply is written to the same table later by the router workflow.

### Queue write is the last step

`Add to Pending Queue` is intentionally the final node. If anything before it fails (contact lookup, SQL update), the message is not queued and will not be processed — rather than being queued in a broken state. This is conservative: a message may be missed if the receiver errors, but the queue never contains records with missing `contact_id` or `tenant_id` that would crash the debouncer downstream.

---

## Schema dependencies

**`user_configs` table:** keyed by `whatsapp_phone_id` + `tenant_id`. Holds `bot_status`, `system_prompt`, `service_categories`, `calendar_enabled`, timezone, and other per-tenant AI configuration.

**`contacts` table:** keyed by `phone_number` + `tenant_id`. Stores contact profile, CRM state, and conversation metadata.

**`messages` table:** append-only log of all messages (user, AI, system). `sender_type` enum distinguishes them.

**`pending_messages` table:** queue table consumed by the debouncer. See the debouncer's schema section for full column list.

---

## What breaks if you skip this

- Without the Echo Guard: the bot replies to its own outbound messages, creating an infinite loop
- Without the Edge Function in front: n8n handles Meta signature verification and tenant resolution, making the workflow non-reusable across tenants without duplicating it
- Without Instant Log to UI: the operator's dashboard shows a blank conversation until after AI processing completes — which can take 3–10 seconds
- Without `onError: continueRegularOutput` on contact create: simultaneous messages from the same new contact cause the second execution to crash and the message to be lost
