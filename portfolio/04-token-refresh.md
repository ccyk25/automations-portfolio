# Portfolio Summary: Token Refresh Worker

**Workflow role:** Background maintenance (OAuth token lifecycle management)  
**Node count:** 9  
**Triggers:** Schedule (every 30 minutes) + Webhook (on-demand manual trigger)  
**Stack:** n8n · Supabase · Cal.com OAuth v2

---

## What it does

Keeps Cal.com OAuth access tokens fresh for all tenants connected to the system. Runs every 30 minutes, checks which tokens are expiring within the next hour, refreshes them via Cal.com's token endpoint, and writes the new tokens back to Supabase. If a refresh fails (revoked, disconnected), it marks that connection as `disconnected` rather than silently leaving a broken token that will cause failures downstream.

---

## The trap most devs fall into

Storing the access token in n8n credentials or environment variables and refreshing it manually when something breaks.

The problem: access tokens expire. If you hardcode one and forget to rotate it, the booking workflow starts returning 401 errors at the Cal.com API. The AI agent gets no availability data, falls through to a generic response or handover, and neither the operator nor the user is told why. Debugging this is painful because the error appears in the AI routing layer, not where the token is stored.

The second trap: refreshing the token inside the booking workflow itself, at call time. This works but it means every booking attempt takes an extra network round-trip, and if two executions run simultaneously they may both try to refresh the same token and write conflicting results back.

**The correct approach:** one dedicated background workflow owns the token lifecycle. It runs on a schedule with a safety buffer (refresh before expiry, not after). Booking workflows read the current token from the database at call time without worrying about its validity — the background workflow ensures it is always valid.

---

## Architecture

```
[Every 30 Minutes — schedule trigger]
[Webhook — on-demand trigger]          ← both paths merge into same flow
         |
[Get All Cal.com Tokens]   ← Supabase: fetch all rows in oauth_connections where provider='calcom'
         |
[Filter Expired Tokens]    ← code: keep only rows expiring within 60 minutes
         |         (exits cleanly if none need refresh)
[Refresh Token]            ← POST https://api.cal.com/v2/auth/oauth2/token
                              body: { client_id, client_secret, grant_type: "refresh_token", refresh_token }
         |
[If — access_token present in response?]
    YES  |  NO
         |
[Compute New Expiry]         [Mark as Disconnected]
         |                       ← set access_token = 'disconnected'
[Save Refreshed Token]
         ← update oauth_connections: access_token, refresh_token, expires_at, updated_at
```

---

## Key implementation details

### 60-minute safety buffer

The filter code checks `(expires_at - now) < 3600000` (one hour in ms). This means tokens are refreshed well before they actually expire, not at expiry time.

Why this matters: Cal.com access tokens typically have a 1-hour lifetime. If the schedule runs at the same moment a token expires, you'd get a race condition — the token is expired by the time the refresh request is made. The 1-hour buffer means any token will be refreshed at least once before it expires, assuming the scheduler runs reliably.

### Refresh token rotation

Cal.com's OAuth2 flow issues a new `refresh_token` alongside the new `access_token` on each refresh. The workflow stores the new refresh token:

```javascript
new_refresh_token: resp.refresh_token || prev.refresh_token
```

The fallback to `prev.refresh_token` handles API responses that omit the refresh token (some providers do this when the refresh token doesn't change). Without this fallback, a missing field would null out the stored refresh token, permanently breaking future refreshes for that connection.

### Expiry timestamp handling

The response from Cal.com may return either `expires_at` (an absolute timestamp) or `expires_in` (seconds from now) depending on the API version. The compute node handles both:

```javascript
if (resp.expires_at) {
  newExpiresAt = new Date(resp.expires_at).toISOString();
} else if (resp.expires_in) {
  newExpiresAt = new Date(Date.now() + (resp.expires_in * 1000)).toISOString();
} else {
  newExpiresAt = new Date(Date.now() + 3600 * 1000).toISOString(); // 1-hour fallback
}
```

Storing a concrete timestamp in the database (rather than `expires_in`) means the filter logic works correctly across time zones and restarts.

### Disconnected state

If the Cal.com API returns a response with no `access_token` (which happens when the refresh token has been revoked — e.g., the user disconnected the OAuth app from their Cal.com account), the workflow writes `access_token = 'disconnected'` to the row rather than leaving the old expired token in place.

This is a sentinel value. The token fetch sub-workflow (called by the master router before each booking attempt) checks for this value and can return an appropriate error rather than passing a broken token to the Cal.com slots API. Without this, the booking workflow would receive an invalid token, the availability request would 401, and the AI agent would see an empty slots response with no explanation.

### On-demand webhook trigger

In addition to the schedule, the workflow has a webhook trigger (unauthenticated path, for internal network use). This allows other workflows to trigger a token refresh on demand — for example, immediately after an OAuth connection is first created, rather than waiting up to 30 minutes for the next schedule cycle.

### Multi-tenant scope

The workflow fetches *all* rows in `oauth_connections` where `provider = 'calcom'`, regardless of tenant. A single background job handles token refresh for every connected tenant simultaneously. Adding a new tenant's Cal.com connection to the table automatically includes it in future refresh cycles with no workflow change.

---

## Schema dependency

**`oauth_connections` table:**

| Column | Type | Notes |
|--------|------|-------|
| `id` | uuid | primary key |
| `provider` | text | `'calcom'` for this workflow |
| `access_token` | text | current valid token (or `'disconnected'`) |
| `refresh_token` | text | used to obtain new access token |
| `expires_at` | timestamptz | when the access token expires |
| `updated_at` | timestamptz | last refresh timestamp |
| `tenant_id` | uuid | which tenant this connection belongs to |

---

## What breaks if you skip this

- Without this workflow: access tokens expire after ~1 hour. Every live booking attempt after expiry fails silently at the Cal.com API call inside the AI router
- Without the safety buffer: a token that expires at 14:00 and a schedule that runs at 14:01 causes a 30-minute outage for that tenant's booking capability
- Without the disconnected sentinel: a revoked token looks identical to a valid token from the database perspective — the booking workflow blindly passes it to Cal.com and gets 401 with no clear indication of why
- Without refresh token rotation: some Cal.com OAuth implementations rotate the refresh token on each use — failing to store the new one means the next refresh attempt uses an invalid token and permanently breaks the connection
