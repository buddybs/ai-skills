---
name: phone-calls
description: Outbound voice phone calls, post-call status polling, and inbound webhooks to the home cluster. Covers placing calls, dynamic variables, hooks.brettswift.com, HMAC, OpenClaw gateway, Brett direct restaurant/hotel/cabin/resort/accommodation booking, and troubleshooting. The current stack uses one voice provider; API paths in this skill are for that provider unless noted otherwise.
---

# Phone calls

## Overview

This is **one** workflow for **voice phone calls** in this repo:

1. **Outbound** - your service places a call (REST API, `from`/`to` in E.164,
   voice agent, and **`retell_llm_dynamic_variables` whose keys are defined per
   agent** in the provider dashboard / Response Engine - not a global list).
2. The call runs on the **provider**; when it ends, the provider can **POST a
   webhook** to your public URL, and you can also **poll** a **get-call** API for
   status, transcript, and recording.
3. **Home cluster** - webhooks hit `hooks.brettswift.com` → validated →
   OpenClaw **gateway** in the `openclaw` namespace.

**Implementation today:** the voice product is **Retell** (paths like
`/v2/create-phone-call`, `/v2/get-call/{call_id}`). If you add another
provider later, keep this skill as the **behavioral** source of truth and add a
short "Provider" subsection.

**Design (SQLite, retries, sample payloads, ingress, DNS, admin):**
`docs/webhook-receiver/DESIGN.md` in `buddy_workspace`.

**Official (Retell) references:**
[Create phone call](https://docs.retellai.com/api-references/create-phone-call)
[Get call](https://docs.retellai.com/api-references/get-call)
[List voice agents](https://docs.retellai.com/api-references/list-agents)
[llms.txt](https://docs.retellai.com/llms.txt)

## When to use

- Placing an **outbound** call, choosing a **voice agent**, and filling
  **dynamic variables** for the prompt.
- **Brett** asks directly for a **restaurant**, **hotel**, **cabin**, **resort**, or **accommodation** phone booking (not
  the **travel-planner / vacation** flow - use that for trip itineries;
  if unclear, ask once).
- **Webhooks** after a call: `call_ended`, HMAC, `hooks.brettswift.com`, or the
  **webhook-inbox** envelope to the gateway.
- **Poll** the get-call API every ~30s until the call is **ended** or **error**.
- **Admin** / hardening for `/admin/reload-keys` (see `DESIGN.md`).

## When not to use (Brett path)

- **Vacation** / **travel-planner**-owned bookings when that skill should own
  the work.

---

## Outbound: place a call

### Rule: no call without a mapped voice agent

1. Classify the task (e.g. `restaurant_reservation`, `hotel_reservation`,
   `brett_hotel_or_restaurant`, `misc_outbound`).
2. Look up the **agent map** below.
3. If there is **no row** or `agent_id` is still `*TBD*` - **do not** call the
   API. Ask for a **provider agent id** or add the row in this skill.
4. The **voice agent** must already exist in the **provider dashboard**; the
   create call API only **targets** it.

**Discovering agent ids (Retell):** `GET https://api.retellai.com/list-agents`,
`Authorization: Bearer <API_KEY>`. [Docs](https://docs.retellai.com/api-references/list-agents)

### Agent map (automation / generic flows)

Variable names in `retell_llm_dynamic_variables` are **not global** - they
follow each agent's dashboard / LLM. The **seven** Brett hotel/restaurant
keys in this file apply **only** to
`agent_c4274c6c29b529babb7bea33e5`. Other `agent_id` values need their own
contract. Document new agents when you add them.

- **`restaurant_reservation` / `hotel_reservation`:** `override_agent_id` =
  `agent_c4274c6c29b529babb7bea33e5`. The **seven** variables in **Brett
  direct** apply **only** to this id.
- **`misc_outbound` / `generic`:** `override_agent_id` =
  `agent_b2b4d6888b3c23e1275a17cfd6` ("Generic Empty Prompt"). This agent has
  an **empty prompt** - pass a single `call_context` variable describing the
  purpose of the call. Do **not** pass the Brett seven; this agent expects only
  `call_context`.

- **`ver`** = optional `override_agent_version` on the create request.

**Phone numbers:** E.164. **From** number must be **owned** on the provider.
(Retell: purchased or imported; check current product rules for **destination**
countries.)

### Create (Retell) - minimal contract

- `POST https://api.retellai.com/v2/create-phone-call`
- `Authorization: Bearer <RETELL_API_KEY>`
- **Body:** at minimum `from_number`, `to_number` (strings). Set
  `override_agent_id` from the map, then set **`retell_llm_dynamic_variables`**
  to the **key/value pairs that the chosen agent's prompt and dashboard expect**
  (see the agent-specific section below; **do not** reuse another agent's keys).
- **201** includes `call_id` - **persist for polling** (below). Polling does
  **not** need to store `agent_id`.

**SDK:** `client.call.createPhoneCall` (JS) / `client.call.create_phone_call`
(Python).

### Generic JSON template (then POST)

```json
{
  "from_number": "+1YOUR_TRUNK_NUMBER",
  "to_number": "+1DESTINATION",
  "override_agent_id": "FROM_AGENT_MAP",
  "metadata": {
    "call_type": "restaurant_reservation",
    "correlation_id": "uuid-or-internal-id"
  },
  "retell_llm_dynamic_variables": { }
}
```

- Fill **`retell_llm_dynamic_variables`** with keys **only** for the
  **`override_agent_id`** you selected. The **Brett** hotel/restaurant section
  below documents **one** such set (seven keys) tied to **one** agent id; any
  **other** agent you add must have its **own** variable names documented
  (here or in the Retell UI), or the call can misbehave.

**Secrets:** API keys and `from_number` from env or your `buddy_workspace`
service config - not committed to Git.

**Environment variable:** `RETELL_API_KEY` - stored in `~/.openclaw/.env`.
This key is used for both outbound call creation (`Authorization: Bearer
$RETELL_API_KEY`) and webhook signature verification.

### Brett direct: hotel / restaurant (agent-specific variables)

**Applies only to this voice agent** (and its prompt in the provider dashboard).
Do **not** assume the same keys work for any other `override_agent_id` — each
other agent can require a **different** set of `retell_llm_dynamic_variables`
(configure in the UI and, when you add a new flow, add a new subsection in this
skill or a short "variable contract" in your repo).

- **Brett** wants a **phone booking** (not travel-planner).
- **`override_agent_id`:** `agent_c4274c6c29b529babb7bea33e5` (optional
  `override_agent_version`).

**Only for `agent_c4274c6c29b529babb7bea33e5` — required
`retell_llm_dynamic_variables` (all seven, strings):**

| Key | Role |
| --- | --- |
| `call_context` | Purpose, special requests, seating (patio / indoor / booth) |
| `hotel_restaurant_name` | Real name — never use `"unset"` |
| `booking_time` | `earliest`, `right_away`, or a time like `5:30pm` |
| `booking_date` | e.g. `today`, `tomorrow`, or a calendar date |
| `time_zone` | e.g. `MDT` (ask if missing) |
| `booking_party_size` | e.g. `2` |
| `confirm_or_check_avail_only` | `confirm` or `check availability only` |

**`confirm_or_check_avail_only`:** `confirm` = place or firm the booking;  
`check availability only` = ask without committing. If ambiguous, **ask
Brett** first.

**MANDATORY — Confirm all variables before calling:**

**STOP.** Do not create the call until Brett has explicitly confirmed **all seven**
variables above. Present them in a clear list and ask: "Ready to call with these
settings?" Wait for explicit approval.

**Example confirmation message:**
```
About to place a call to [hotel_restaurant_name] at [to_number].

Settings:
- call_context: [value]
- hotel_restaurant_name: [value]
- booking_time: [value]
- booking_date: [value]
- time_zone: [value]
- booking_party_size: [value]
- confirm_or_check_avail_only: [value]

Confirm? (yes/no)
```

**Cost check:** Before confirming, warn Brett if the destination number is
long-distance or international. Domestic US/CA calls are ~$0.05-0.15 per
minute. The Retell API returns `call_cost.combined_cost` **in cents** (e.g.
`0.105` = $0.00105, about 0.1 cents). **Divide by 100** to get dollars.
If a test call costs significantly more than expected,
investigate before placing additional calls.

**Details:** If any field is not **100%** clear, **stop** and confirm; do not
guess numbers, venue, or times.

`call_context` and `booking_time` should follow how the voice agent is trained
(earliest vs ASAP vs wall-clock time).

### Generic outbound (agent_b2b4d6888b3c23e1275a17cfd6)

**Purpose:** One-off calls that don't fit the hotel/restaurant booking pattern —
asking hours, confirming availability, quick questions.

**Required `retell_llm_dynamic_variables` (exactly one key):**

| Key | Role |
| --- | --- |
| `call_context` | The full purpose of the call — what to ask, who it's for, any relevant details |

**Example:** `{"call_context": "Ask if they allow dogs on the patio, and what their lunch hours are on weekends"}`

No confirmation gate needed for generic calls (unlike hotel/restaurant), but
still confirm the `to_number` and high-level purpose if the call is unusual.

### Poll after create (30 second interval)

**Get call (Retell):**
[Get call](https://docs.retellai.com/api-references/get-call)

`GET https://api.retellai.com/v2/get-call/{call_id}` - same `Authorization` as
create. **Store only `call_id`** in the poll job (and timers / cap).

1. **Every 30s**, GET until `call_status` is **`ended`** or **`error`**.
2. **Cap** total wait (e.g. 60-120 minutes), then report failure to the user.
3. **SDK:** `client.call.retrieve(call_id)`.

**Fields useful when reporting (when present):** `recording_url`,
`transcript`, `call_analysis`, timestamps, `disconnection_reason` - and any
**callback** or **urgent** flags from analysis.

**Short report (Brett):** outcome; **confirm** vs **check availability only**;
booking details; callback / urgent; links to **recording** / **transcript**
(note signed URL expiry if applicable).

**Recording delivery:** If a `recording_url` is present in the get-call response,
**download it** and **send the WAV file to Brett on Telegram** as soon as the call
ends. Use `curl -L` to follow the signed CloudFront redirect, then use the
`message` tool with `filePath` pointing to the downloaded file.  Do **not** just
paste a URL — the signed links expire quickly (often within minutes).

Example flow after `call_status == "ended"`:
1. Extract `recording_url` from the JSON.
2. `curl -L "$recording_url" -o /tmp/call-recording.wav`
3. `message action=send filePath=/tmp/call-recording.wav`
4. Clean up `/tmp/call-recording.wav` after sending.

The get-call JSON also contains `public_log_url` (transcript) which can be
shared as a text link if still valid.

The **Get Call** result is the practical **source of truth** for a finished
call and media. The **webhook** (below) may also notify OpenClaw in parallel.

---

## Inbound: webhooks to the home cluster

After a call, the **provider** sends events (e.g. `call_ended`) to your
**public** webhook URL.

- **Path (this stack):** `https://hooks.brettswift.com/webhook/retell` (or the
  path you configure on the public Ingress; match **/webhook** and provider
  registration).
- **DNS:** public NAT / **external-dns** (same style as
  `vacation.brettswift.com` in `k8s_nas` / `DESIGN.md`) - not a LAN-only record
  for the hostname the **provider**'s cloud calls.
- **Ingress (Retell static outbound IP allowlist, today):** **`100.20.5.228`**
- **TLS:** cert-manager; host e.g. `hooks.brettswift.com`.
- **Validation (app):** `X-Forwarded-For`, **HMAC-SHA256** and timestamp replay
  per `DESIGN.md` / provider docs (`X-Retell-Signature`, etc.).

**Secrets** for webhook verification: k8s **secret** in `openclaw`, label
`webhook-receiver.io/source=retell` - not in code.

**Admin:** do **not** expose `/admin/reload-keys` on the public hooks Ingress;
use `DESIGN.md` (ClusterIP, LAN/tailnet Ingress, port-forward, optional bearer).

### Gateway handoff

The **webhook receiver** stores events and **POST**s to `GATEWAY_URL` (e.g.
`http://openclaw-gateway:8080/webhook-inbox`) with: `source`, `event_type`,
`payload`, `webhook_id`, `received_at` (see `DESIGN.md`).

### Operational notes

- **Health:** `GET /health` (probes may use the **Service** directly).
- **Edge allowlist** blocks random internet curl; use **signed** test requests
  or the provider's test tools.
- If webhooks **fail DNS**, re-check public **A** for `hooks` and external-dns
  **target** in GitOps.

## Open questions

See **Open Questions** in `docs/webhook-receiver/DESIGN.md`.
