# Outbound SDR Agent

An autonomous, human-in-the-loop outbound SDR pipeline built on n8n, the Anthropic Claude API, and Salesforce. It takes a raw inbound lead, resolves and validates a contact email, scores ICP fit, writes a personalised cold email, and runs a monitored multi-touch sequence — with every decision written back to Salesforce as the single system of record.

This repository contains the workflow definition, setup documentation, and the standard operating procedure (SOP) for running it in production.

> **Note on scope:** This is a portfolio/reference implementation. It ships with credential placeholders and mock-friendly enrichment endpoints so it can be inspected and adapted without exposing any secrets. See [Security](#security) below.

---

## What it does

```
Webhook (new lead)
   → Normalize lead data
   → Salesforce dedup check  ──(exists)──►  skip
   → Create Lead
   → Email enrichment:
        Hunter.io  ──(miss / error)──►  Claude email-pattern fallback
   → Merge sources
   → NeverBounce validation  ──(undeliverable)──►  stop
   → Claude: ICP score + personalised email (single call)
   → Parse (try/catch → safe fallback)
   → Salesforce write-back (score, rationale, enrichment, status)
   → Quality gate (medium/high only)
   → Send initial email  +  Slack alert
   → Wait 2d → Follow-up 1 → Wait 2d → Follow-up 2
   (sequence step tracked on the Lead at every stage)
```

A companion workflow, `reply-classifier-agent`, watches for replies, classifies them with Claude (interested / not interested / not now), and updates the Lead's sequence status — escalating positive replies to a human via Slack. It is documented separately.

---

## Design principles

A few deliberate choices distinguish this from a quick prototype:

- **Salesforce is the single source of truth.** Sequence status and step live on the Lead record (`Outreach_Sequence_Status__c`, `Sequence_Step__c`), not implied by a node's position in the flow or scattered across a spreadsheet. Anyone can read a lead's exact state natively in the CRM.
- **Dedup before create.** A Salesforce lookup (Company + Last Name) runs before any write, so re-submitting the same lead doesn't create a duplicate record.
- **Graceful enrichment fallthrough.** The Hunter.io node is set to continue on error; a miss or an API failure falls through to a Claude email-pattern guess rather than halting the run. The confidence score is carried forward so downstream validation can weight it.
- **One AI call, not two.** ICP scoring and email drafting are combined into a single Claude request with a constrained JSON schema, reducing cost and latency versus separate calls.
- **Hardened parsing.** The model's output is parsed inside a try/catch; malformed output degrades to a safe, low-tier record flagged for manual review instead of crashing the pipeline or writing garbage.
- **Human-in-the-loop by design.** Low-quality leads are never emailed. Positive replies escalate to a human via Slack. The agent acts; a person closes.
- **No secrets in the workflow.** All credentials are referenced by n8n credential ID. Nothing sensitive is committed. See [Security](#security).

---

## Repository structure

```
.
├── workflows/
│   └── outbound-sdr-agent.json     # Importable n8n workflow
├── docs/
│   ├── SETUP.md                    # Step-by-step setup & credentials
│   └── SOP.md                      # Operating procedure, monitoring, failure modes
├── .gitignore
└── README.md
```

---

## Quick start

1. **Import the workflow.** In n8n: top-right menu → *Import from File* → `workflows/outbound-sdr-agent.json`.
2. **Create the Salesforce custom fields** (see [SETUP.md](docs/SETUP.md#salesforce-custom-fields)).
3. **Create the credentials** in n8n and attach them to the placeholder-referenced nodes (see [SETUP.md](docs/SETUP.md#credentials)).
4. **Set your Slack channel** on the two Slack nodes (default: `#sdr-alerts`).
5. **Test** with the sample payload in [SETUP.md](docs/SETUP.md#test-payload) before activating.

Full detail is in [docs/SETUP.md](docs/SETUP.md). Day-to-day running, monitoring, and troubleshooting are in [docs/SOP.md](docs/SOP.md).

---

## Stack

| Layer | Tool |
|---|---|
| Orchestration | n8n |
| AI / LLM | Anthropic Claude API (Messages API, via HTTP Request — provider-portable) |
| CRM / system of record | Salesforce |
| Email enrichment | Hunter.io (with Claude pattern-guess fallback) |
| Email validation | NeverBounce |
| Sending | Gmail |
| Human escalation | Slack |

The Claude calls use the raw HTTP Request node against the documented Messages API rather than a pre-built node — this keeps the orchestration provider-portable and makes the request/response contract explicit.

---

## Security

This repository is safe to make public:

- **No API keys, tokens, or secrets are committed.** Every credential is referenced by an n8n credential ID placeholder (`REPLACE_..._CRED_ID`) that resolves only inside your own n8n instance.
- **`.gitignore`** excludes any local `.env`, exported credential files, and n8n's own credential store.
- API keys belong in **n8n Credentials**, never inline in a node. For the Anthropic call, the key is passed as an `x-api-key` **header** (via a Header Auth credential) — never in the URL or query string, where it would be logged in plaintext.
- Before committing any re-export of this workflow, re-run the scrub check in [SETUP.md](docs/SETUP.md#before-you-commit).

---

## License

MIT — see `LICENSE`. Provided as a reference implementation; adapt freely.
