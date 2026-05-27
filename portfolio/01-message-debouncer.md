# Portfolio Summary: WhatsApp Message Debouncer

**Workflow role:** Worker (called by the ingestion layer; calls the AI router)  
**Node count:** 20  
**Triggers:** Schedule (every 3 seconds) + Schedule (every 1 minute, cleanup)  
**Stack:** n8n · Supabase (PostgreSQL)

---

## What it does

Prevents a WhatsApp user's rapid multi-message burst from spawning multiple AI responses. When someone types "hi" then "I need a booking" then "for next tuesday" in quick succession, this workflow waits until they stop typing, combines the messages into one, and forwards a single combined payload to the AI router.

---

## The trap most devs fall into

The naive approach: trigger the AI on every incoming webhook. A user who sends 3 messages in 4 seconds gets 3 separate AI responses — often contradicting each other, sometimes before the user has finished their thought. It looks broken.

The slightly smarter approach: debounce in the webhook receiver itself using a sleep/wait node. This blocks the receiver process, serialises all incoming traffic through one execution thread, and causes dropped webhooks under any real load.

**The correct approach:** decouple receiving from processing entirely. The receiver only writes to a queue table. A separate poller reads the queue, applies the debounce window, and only then calls the AI. No blocking, no dropped messages, retry-safe.

---

## Architecture

```
[Supabase: pending_messages table]
         ↑ written by the receiver workflow
         |
[Queue Timer — every 3s]
         |
[Fetch Pending Messages]  ← status = 'pending'
         |
[Mark as Processing]      ← optimistic lock: set status = 'processing'
         |
[Merge + Sort by created_at]
         |
[Has Pending Messages?]   ← exits cleanly if queue empty
         |
[Debounce & Combine Logic] (JavaScript)
         |
[Is Still Typing?]
    YES  |  NO
         |
  [Revert to Pending]   [Split In Batches]
                               |
                   [Call Master Router sub-workflow]
                          /           \
                    success           error
                       |                |
               [Mark Processed]  [Revert (AI Error)]
                       |                |
                   [loop back]      [loop back]

[Cleanup Timer — every 1 min]
         |
[Reset Stuck to Pending]  ← SQL: set status='pending' where stuck in 'processing'
```

---

## Key implementation details

### Debounce logic (JavaScript code node)

Groups all `pending` rows by `wa_id` (the sender's WhatsApp ID). For each group:

1. Checks `latest_time` — the timestamp of the most recent message in the group
2. Computes `is_still_typing = (now - latest_time) < 3000` (3-second silence window)
3. If still typing → reverts all messages in the group back to `pending`, skips AI call
4. If silent → joins all message texts with a `[MSG_BREAK]` separator and emits one combined payload

The `[MSG_BREAK]` separator is later replaced with `\n` inside the AI router's prompt, so the agent sees multi-message input as a natural multiline message.

### Optimistic locking

Before doing any work on a batch, the workflow marks each row `processing`. This means:
- If the workflow crashes mid-execution, rows are left as `processing`
- The cleanup cron (every 1 minute) resets any `processing` row that has been stuck too long back to `pending`
- On the success path, rows are marked `processed` (terminal)
- On the AI-error path, rows are explicitly reverted to `pending` for retry

This gives at-least-once delivery semantics without any external queue infrastructure — just a Supabase table with a status enum column.

### Error path

The `executeWorkflow` call to the AI router uses `onError: continueErrorOutput`. The error branch runs the same "split IDs → revert to pending" logic as the still-typing branch, ensuring no message is silently dropped on an AI failure.

### Split In Batches loop

After debouncing, ready-to-process groups are fed one at a time into `Split In Batches`. After each AI call completes (success or error), the code node returns `{ loop: "next" }` which feeds back into `Split In Batches` to advance to the next group. This serialises AI calls per-batch while allowing multiple groups to be processed within a single 3-second poll cycle.

---

## Schema dependency

Requires a `pending_messages` table in Supabase with at minimum:

| Column | Type | Notes |
|--------|------|-------|
| `id` | uuid | primary key |
| `wa_id` | text | sender's WhatsApp number |
| `phone_number_id` | text | which WhatsApp Business number received it |
| `message_text` | text | extracted plain text |
| `raw_payload` | jsonb | full Meta webhook payload |
| `processed` | text | enum: `pending` / `processing` / `processed` |
| `created_at` | timestamptz | default now() |

---

## What breaks if you skip this

- Without debounce: users who type in bursts get multiple AI replies mid-sentence
- Without the optimistic lock: concurrent poller executions double-process the same message
- Without the cleanup cron: any n8n execution crash leaves messages stuck in `processing` indefinitely and they silently disappear from the queue
- Without error-path revert: a flaky AI call permanently drops the message

---

## Reusability

The debounce pattern is message-source agnostic. Swap the WhatsApp-specific `wa_id` field for any user identifier (Telegram chat ID, email address, Slack user ID) and the core debounce + combine + lock logic applies unchanged. The only coupling to WhatsApp is in how the receiver (WF-02) writes to the queue.
