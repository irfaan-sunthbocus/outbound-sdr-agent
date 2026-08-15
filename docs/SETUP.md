# Setup Guide — Outbound SDR Agent

This walks through everything needed to take the imported workflow from placeholder state to a live, running pipeline.

---

## Prerequisites

- An n8n instance (Cloud or self-hosted, v1.60+ recommended for current node versions)
- A Salesforce org with API access (a free Developer Edition org is sufficient)
- Accounts / API keys for: Anthropic, Hunter.io, NeverBounce
- A Gmail account (for sending) and a Slack workspace (for alerts)

---

## Salesforce custom fields

Build these on the **Lead** object (Setup → Object Manager → Lead → Fields & Relationships → New). Two of them (`AI_Score__c`, `AI_Rationale__c`) may already exist from a prior build; the other four are new.

| Field API name | Type | Notes |
|---|---|---|
| `AI_Score__c` | Number (3, 0) | ICP fit, 0–100 |
| `AI_Rationale__c` | Text Area (Long) | Claude's reasoning — Long, not plain Text (plain caps at 255 chars) |
| `Enrichment_Source__c` | Text (50) | `hunter` or `ai_generated` |
| `Email_Confidence__c` | Number (3, 0) | Enrichment/validation confidence, 0–100 |
| `Outreach_Sequence_Status__c` | Picklist | Values: `Pending`, `Active`, `Replied - Interested`, `Replied - Not Interested`, `Snoozed`, `Stopped` |
| `Sequence_Step__c` | Number (1, 0) | Which touch the lead is on: 0–3 |

For each field: add it to the **Lead Layout**, and confirm **Field-Level Security** is *Visible* and *not Read-Only* on the profile your n8n integration user runs as. A field that is on the layout but blocked by FLS produces a write failure that looks identical to a bad API call.

---

## Credentials

Create each of these in n8n (*Credentials → Add credential*), then open each placeholder node in the workflow and select the matching credential. The nodes reference `REPLACE_..._CRED_ID` until you attach a real one.

| Credential (n8n type) | Used by | Notes |
|---|---|---|
| **Salesforce OAuth2 API** | all `SF - *` nodes | Requires a Salesforce Connected App. Environment = *production* even for a Dev Edition org (it uses the standard `login.salesforce.com` endpoint, not `test.salesforce.com`). |
| **Header Auth** (name it "Anthropic API") | `Claude - Guess Email`, `Claude - Score + Write Email` | Header name: `x-api-key`. Header value: your Anthropic API key. **Not** in the URL or body. |
| **Query Auth** (name it "Hunter Query Auth") | `Hunter - Find Email` | Hunter's API key passed as the `api_key` query parameter. |
| **Query Auth** (name it "NeverBounce Query Auth") | `NeverBounce - Validate` | NeverBounce's key passed as the `key` query parameter. |
| **Gmail OAuth2** | `Send Initial Email`, `Follow-Up 1`, `Follow-Up 2` | Standard Google OAuth consent. |
| **Slack API** | `Notify Team - Started` | OAuth or bot token with `chat:write`. |

### Salesforce Connected App (for the OAuth2 credential)

1. Salesforce: Setup → App Manager → New Connected App.
2. Enable OAuth Settings. Set the Callback URL to match your n8n redirect exactly:
   - n8n Cloud: `https://oauth.n8n.cloud/oauth2/callback`
   - Self-hosted: `https://YOUR-N8N-DOMAIN/rest/oauth2-credential/callback`
3. Add OAuth scopes: `api`, `refresh_token offline_access`, `id profile email`.
4. Save. Changes can take up to ~10 minutes to propagate — if the n8n connection fails immediately, wait and retry before troubleshooting.
5. Copy the Consumer Key / Secret into the n8n Salesforce credential.

---

## Configuration to review before activating

| Node | What to check |
|---|---|
| `Notify Team - Started` | Change `#sdr-alerts` to your real Slack channel |
| `Claude - Score + Write Email` | The `system` prompt describes the ICP — edit it to match your actual product/ICP |
| `Follow-Up 1 / 2` | The follow-up copy is generic placeholder text — rewrite in your voice |
| `Wait` nodes | Currently 2 days between touches — adjust cadence as needed |

---

## Test payload

Activate *Listen for test event* on the webhook, then send (single-line form for Windows `cmd`; use the multi-line version on macOS/Linux):

```
curl -X POST "YOUR_TEST_WEBHOOK_URL" -H "Content-Type: application/json" -d "{\"first_name\": \"Jamie\", \"last_name\": \"Okafor\", \"company\": \"Northwind Retail\", \"domain\": \"northwindretail.com\", \"title\": \"VP Marketing\", \"linkedin_url\": \"linkedin.com/in/jamieokafor\"}"
```

Expected: a new Lead is created in Salesforce, enrichment + score fields populate, and — if scored medium/high — an initial email sends and a Slack alert fires. Trace the execution in n8n to confirm each stage.

---

## Before you commit

If you ever re-export the workflow from n8n and commit it, scrub it first. n8n exports do **not** include credential secrets, but they can include a workspace `instanceId` and any values you hardcoded during testing. Quick check:

```bash
grep -Eo '(sk-[A-Za-z0-9]+|AQ\.[A-Za-z0-9_-]+|[?&]key=[A-Za-z0-9]+)' workflows/*.json   # should return nothing
grep -o 'instanceId' workflows/*.json                                                     # should return nothing
```

If either returns a match, remove it before committing.
