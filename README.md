# whatsapp-triage-dashboard

Hermes skill that turns your unread **WhatsApp Web** messages into:

1. An executive **triage report** (actionable vs. informative, zero hallucination — only verified extracted text),
2. A **Google Docs** report saved to a Drive folder of your choice, and
3. An **interactive HTML dashboard** (pure SVG charts, light/dark mode, filters, action checklist) uploaded to Drive — updated *in place* so synced mobile copies never break.

Works with **your own** WhatsApp account, Google/Drive account and agent: nothing account-specific is baked into this skill.

## Install

Copy this folder into your Hermes skills directory:

```bash
git clone https://github.com/zorrovengador/whatsapp-triage-dashboard.git \
  ~/.hermes/skills/productivity/whatsapp-triage-dashboard
```

(or unzip the released archive into `~/.hermes/skills/productivity/`).

## Prerequisites

- `browser_exec` enabled (it uses a Hermes-managed copy of your local Chromium profile).
- Google Docs / Drive access via **Composio CLI** (`composio execute …`) or `google-workspace` OAuth.
- WhatsApp Web: the first run shows a QR code — scan it once from your phone (**Linked Devices → Link a Device**); the session then persists in the local profile.

## Use

Ask your agent:

> "Haz el triaje de mis WhatsApp no leídos y guarda el reporte en la carpeta X de mi Drive"

The skill walks the agent through: connect → dismiss modals → `No leídos` filter → open each unread thread (real pointer clicks) → classify → Google Doc → HTML dashboard → verification.

## Recurring runs (hourly)

The skill's **Step 7** documents the scheduling rules that matter:

- **No new activity → touch nothing** (never overwrite valid reports with empty ones).
- Lock **fixed** local path, Google Doc ID and Drive HTML `fileId` in your cron prompt — never rename or create duplicates, so your phone's synced copy stays valid.
- Deliver the summary to your Inbox.

Create your own job with `cronjob_manage(action='create', schedule='every hour', …)` using those rules and your own file IDs.

## Mobile viewing caveat

The Google Drive **mobile app does not execute HTML/JS**. Either download the `.html` and open it in a mobile browser, or publish it to a static HTTPS URL (GitHub Pages / Cloudflare Pages) for 1-tap viewing.

## Contents

- `SKILL.md` — the full procedure with all field-tested pitfalls (profile locks, tab buildup, unread-count undercounting, phone-sync banners, stale screenshots, …).
- `templates/dashboard.html` — the dashboard template; only the `TRIAGE_DATA` (and optional `REAL_ESTATE_DATA`) JSON blocks are replaced each run.

MIT License.
