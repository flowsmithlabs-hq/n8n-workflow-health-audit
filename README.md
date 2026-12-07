# Weekly n8n health audit with an AI fix plan

A free n8n workflow that checks **every workflow on your n8n instance** once a week, scores each one from 0 to 100, and emails you a short fix plan.

It catches the problems that usually surface too late:

- workflows that keep failing (with the likely cause of the latest error)
- webhooks anyone can call, with no authentication
- API keys typed straight into nodes instead of credentials
- temporary errors with Retry On Fail switched off
- no error workflow set, or failed runs that are not saved
- schedules that silently stopped running
- old, unused or undocumented workflows
- plus n8n's built-in security audit: unused credentials, risky and community nodes

Each week is compared with the last one, so you see what you fixed and what is new. An AI model turns the findings into at most five actions. Without AI, or if the AI call fails, a rules-based plan is sent instead.

The audit is **read-only**. Secrets are never sent to the AI or put in the email, only node names.

Example of the weekly email, in short:

```
n8n health audit · My n8n · grade B (78/100)
Fixed since last week: 2   New problems: 1

Plan
1. Add Header Auth to the "Orders webhook" (anyone can call it now).
2. Move the API key typed into "Call CRM" into a credential.
3. Turn on Retry On Fail in "Sync invoices" (3 of its 5 failures were timeouts).

Workflows that need attention
Orders webhook       45/100  open webhook, no error workflow
Sync invoices        62/100  failing 18% of runs, retry off
Old lead import      70/100  not run for 140 days
```

## Setup (10 minutes)

1. In n8n: **Create workflow → ⋯ → Import from File** and pick [`n8n-health-audit.json`](n8n-health-audit.json).
2. **Settings → n8n API → Create an API key** (read scopes are enough). Add it as an n8n API credential (base URL `https://<your-n8n>/api/v1`) to the four n8n nodes.
3. Add an OpenAI credential to **OpenAI chat model** and an SMTP credential to **Email the report**.
4. In the **Settings** node, set `editor_url`, `email_to` and `email_from`.
5. Run it once with **Run audit now**, then publish it for the weekly Monday run.

## Settings

| Setting | Default | What it does |
|---|---|---|
| `instance_name` | `My n8n` | Name shown in the report |
| `editor_url` | | Your n8n address, for links to each workflow |
| `email_to` / `email_from` | | Who gets the report, and the sender |
| `lookback_days` | `7` | How far back runs are read |
| `failure_rate_alert_percent` | `20` | Failure rate that counts as "keeps failing" |
| `stale_after_days` | `90` | When an unused workflow counts as stale |
| `max_runs_to_read` | `2500` | Cap on executions read per audit |
| `max_failed_runs_to_inspect` | `100` | Cap on failed runs opened for error details |
| `ignore_workflows` | `[]` | Workflow names to skip |
| `send_to_ai` | `true` | `false` gives a rules-only report, no AI |
| `email_only_when_something_changed` | `false` | Stay quiet in weeks where nothing changed |

## Requirements

- n8n 2.x, self-hosted or n8n Cloud (tested on n8n 2.49)
- An n8n API key, an SMTP account, and optionally an OpenAI API key

Don't have n8n yet? [Start with n8n Cloud](https://n8n.io/pricing/) or self-host it for free.

## More workflows

This is one of the free workflows from [Flowsmith Labs](https://flowsmithlabs.com/?utm_source=github&utm_medium=readme&utm_campaign=health-audit): tested n8n workflow packs for sales, marketing, finance, support, IT, ops, HR and legal.

- [Free Sampler Pack](https://flowsmithlabs.com/free-sampler?utm_source=github&utm_medium=readme&utm_campaign=health-audit): nine workflows, one from each department pack
- [AI error triage for n8n](https://github.com/flowsmithlabs-hq/n8n-ai-error-triage): tells you why a workflow failed and what to try first
- [All 100 workflows](https://flowsmithlabs.com/workflows?utm_source=github&utm_medium=readme&utm_campaign=health-audit)

## Licence

MIT. Use it, change it, share it.
