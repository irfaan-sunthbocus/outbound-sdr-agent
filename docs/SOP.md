# Standard Operating Procedure — Outbound SDR Agent

This document is written for whoever operates the pipeline day to day — including someone who has never seen it before and needs to fix it without the original author. It covers what the system does, how to know it's healthy, what breaks, and how to fix it.

---

## 1. Purpose

Automatically enrich, qualify, and run first-touch outbound on inbound leads — reducing manual SDR triage and ensuring qualified leads receive a personalised, sequenced outreach without a human doing it by hand. Low-quality leads are filtered out before send; positive replies are escalated to a human.

## 2. Scope & trigger

Triggered by a `POST` to the n8n production webhook (`/new-lead`) whenever a new lead is captured (form, list import, or upstream system). One run = one lead.

## 3. Pipeline map

**Workflow 1 — `outbound-sdr-agent`:**
`Webhook → Normalize → SF dedup check → Create Lead → Hunter (→ Claude email fallback) → Merge → NeverBounce → deliverability gate → Claude score+email → parse → SF write-back → quality gate → send + Slack → Wait → status check → Follow-up 1 → Wait → status check → Follow-up 2`

**Workflow 2 — `reply-classifier-agent`** (independent, watches the inbox):
`Gmail trigger → Claude classify (interested / not_interested / not_now) → parse → route → SF status update (+ Slack alert if interested)`

Sequence state is written to the Lead at each stage via `Outreach_Sequence_Status__c` and `Sequence_Step__c`. **These two workflows are linked only through this shared Lead state** — workflow 1 reads the status before every follow-up; workflow 2 is the only thing that writes a non-`Active` status. This is what stops the cadence firing after someone has already replied.

## 4. Field reference

| Field | Written by | Meaning |
|---|---|---|
| `AI_Score__c` | `SF - Update Enrichment` | ICP fit 0–100 |
| `AI_Rationale__c` | `SF - Update Enrichment` | Claude's scoring reasoning |
| `Enrichment_Source__c` | `SF - Update Enrichment` | `hunter` or `ai_generated` |
| `Email_Confidence__c` | `SF - Update Enrichment` | Confidence in the resolved email |
| `Outreach_Sequence_Status__c` | multiple SF nodes | Pending → Active → (Replied-*/Snoozed/Stopped) |
| `Sequence_Step__c` | SF step nodes | 0 (pending) → 1 (initial sent) → 2 → 3 (complete) |

## 5. Quality logic & thresholds

Defined inside the `Claude - Score + Write Email` system prompt, not as a separate config value:

- `high` = ICP score ≥ 80
- `medium` = 60–79
- `low` = below 60

**Only `high` and `medium` leads are emailed.** `low` leads are marked `Stopped` and never contacted. To change the bar, edit the prompt's schema instructions and re-test before redeploying.

Email deliverability gate: a lead proceeds only if NeverBounce returns `valid`, or `catchall` **and** the enrichment confidence was ≥ 85.

## 6. Human escalation

- **On send:** a Slack alert fires to the review channel noting the lead, score, and resolved email.
- **On positive reply** (handled by the companion `reply-classifier-agent`): a Slack alert escalates the lead for a human to take over, and the Lead status is set to `Replied - Interested`.

Owning rep should action positive replies within one business day.

## 7. Monitoring — what to check

There is no separate dashboard by default; the Lead record itself is the state. To assess health, run these as Salesforce reports on the Lead object:

| Question | How |
|---|---|
| Volume | Count of Leads created per day with `Enrichment_Source__c` set |
| Enrichment mix | Group by `Enrichment_Source__c` — a rising share of `ai_generated` means Hunter is missing more often (check the Hunter key/quota) |
| Quality distribution | Group by `AI_Score__c` band, or by whether a send happened |
| Stuck leads | `Outreach_Sequence_Status__c = Active` with an old `Sequence_Step__c` that hasn't advanced |
| Reply outcomes | Group by the `Replied - *` / `Snoozed` statuses |

**Recommended addition for production:** an append-only run log (e.g. a Google Sheets or database node at the end of each branch) capturing timestamp, lead ID, score, source, and outcome — including the low-quality and error paths, not just clean sends. A log that only shows successes hides failures and makes the system look more reliable than it is.

## 8. Known failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| Lead created but no email/score | Hunter and the Claude fallback both failed, or NeverBounce marked it undeliverable | Check the execution log; a genuinely unreachable email correctly stops before send |
| `AI_Rationale__c` shows "Parse error - flagged for manual review" | Claude returned unparseable output | The try/catch fallback fired as designed; review the raw response in the execution log and the lead manually |
| No lead written at all | Salesforce credential/token expired, or FLS blocking the write | Re-authenticate the Salesforce credential; confirm the field is Visible + not Read-Only for the integration user's profile |
| Emails not sending | Gmail credential expired, or all leads scoring `low` | Re-auth Gmail; check the score distribution — a sudden all-`low` run points to a prompt/model issue, not a sending issue |
| Rising `ai_generated` share | Hunter quota exhausted or key invalid | Check Hunter dashboard/quota; the pipeline keeps running on the fallback but with lower email confidence |
| Duplicate leads created | Dedup check missed (e.g. company name spelled differently) | Dedup is on Company + Last Name; inconsistent company naming upstream is the usual cause |
| Follow-up sent to someone who already replied | Should not happen — each follow-up gates on a fresh `Outreach_Sequence_Status__c` lookup. If it does, check that `reply-classifier-agent` is active and its Gmail trigger is polling; a stalled reply-classifier is the likely cause, not the cadence workflow itself |

## 9. Ownership & review cadence

- Review the enrichment mix and quality distribution weekly.
- If the `ai_generated` share climbs sharply, treat it as a Hunter quota/key issue, not a model issue.
- If email confidence or reply quality drops, pull the specific leads, read `AI_Rationale__c` for a pattern, adjust the prompt or threshold, and re-test before redeploying — treat it as a model-quality issue, not a plumbing one.

## 10. Change safety

- The scoring/email logic (`Claude - Score + Write Email`) and the routing/sending logic are separate nodes on purpose — change cadence, copy, or thresholds without touching the scoring prompt, and vice versa.
- After any prompt or threshold change, re-run a small set of known test leads and confirm the tier split and email quality before reactivating on live traffic.
