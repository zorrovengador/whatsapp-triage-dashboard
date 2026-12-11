---
name: whatsapp-triage-dashboard
description: "Use when triaging WhatsApp Web. Reads chats, builds report."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [whatsapp, triage, browser, google-docs, google-drive, dashboard, html]
    related_skills: [google-workspace, claude-design]
---

# WhatsApp Web Full Triage & Interactive Dashboard

## When to Use

Use when the user wants a full unread WhatsApp Web triage (opening threads or reading list previews), a Google Docs report saved to a Drive folder, and/or a reusable interactive HTML dashboard. Do not use for sending messages or replying to chats.

## Prerequisites

- `browser_exec` enabled (`local=True` uses a Hermes-managed copy of the local Chromium profile).
- **Stale profile lock (real-profile fallback):** if `browser_exec(local=True)` returns `real_profile_unavailable` ("profile … is in use by a Chromium in another environment"), no Chrome is actually running there — the `SingletonLock`/`SingletonCookie`/`SingletonSocket` symlinks in `~/.hermes/browser-profile/chrome/` are leftovers. Verify with `ps aux | grep -F "browser-profile/chrome"` (no process → safe), delete those three symlinks, and retry with a **fresh named session** (`session=...`). Without this you get the fallback headless browser, whose `HeadlessChrome` UA makes WhatsApp Web show the "actualiza Chrome" wall instead of the chat list.
- **Tab buildup kills the renderer:** long-lived sessions accumulate dozens of `web.whatsapp.com` tabs; the page then hangs and every `js()` call times out after 5 s. Before triaging, run `cdp('Target.getTargets')`, close all but one WhatsApp target (`Target.closeTarget`) plus stale `about:blank`/other-site tabs, `Target.activateTarget` the survivor, then navigate. The same cleanup belongs at the end of a run.
- **Full target IDs:** `Target.closeTarget` needs the complete 32-char `targetId` from `Target.getTargets` — an 8-char prefix fails with «No target with given id found». `js()` always evaluates on the harness's tracked tab, so after opening a `file://` dashboard tab, close it (full id) or activate the WhatsApp tab before trusting `js()` results aimed at WhatsApp.
- **Unread counts:** WhatsApp renders `[data-pre-plain-text]` only on the first message of a same-sender run, and drops it for messages scrolled out of the render window — so counting messages by `ppt` undercounts badly (a badge of 28 can yield only ~10 `ppt` hits). Trust the row badge/pill for the number of unread chats and messages; use `ppt` plus each message's own innerText timestamp for content, and sweep slowly (~300–450 px, ~1 s per step) from the bottom when the recent window matters.
- Google Docs / Google Drive access via either **Composio CLI** (`composio execute`) or `google-workspace`.
- Ask the user (or read from their preferences) which Google Drive folder should store the reports.

## Step 1: Open WhatsApp Web via `browser_exec(local=True)`

1. Open `https://web.whatsapp.com/` with `browser_exec(local=True)` and wait for either `#pane-side` (chat list) or a QR `<canvas>`.
2. **If a QR code appears** (normal the first time — WhatsApp Web sessions do not transfer when cloning a live Chrome profile):
   - Wait until the `<canvas>` renders, call `capture_screenshot()`, and send the image to the user via `MEDIA:/path/to/shot.png`.
   - Ask them to scan it from WhatsApp (**Linked Devices → Link a Device**) and reply when done.
   - Once linked, the session persists in the `browser_exec` local profile for future periodic runs.
3. **Preview-only fallback (Linux Wayland):** If the user refuses QR linking and only wants list previews without marking chats read, read the already-open Chrome chat list via system Python AT-SPI (`/usr/bin/python3` + `gi.repository.Atspi`). Note: AT-SPI cannot open individual threads on GNOME Wayland.

## Step 2: Dismiss Modals & Capture Unread List

Before clicking any chat, check for and dismiss WhatsApp's `"Novedades en WhatsApp Web"` / `"What's new"` overlay modal (click `Continuar` / `Cerrar` / `Continue` / `Close`). Until dismissed, clicks on chat rows do nothing. Always wrap `js(...)` snippets that declare `const`/`let` in an IIFE `(() => { ... })()` — top-level declarations persist across calls on the same page and throw `Identifier has already been declared` on reuse.

1. Wait a few seconds after reconnect/wake for the **`No leídos` / `Unread`** pill count to stabilize — WhatsApp Web syncs overnight messages incrementally and initially displays a partial unread count.
2. Click the **`No leídos` / `Unread`** filter button (`button` matching `/no leídos|unread/i`).
3. Read all visible `[role="row"]` entries inside `#pane-side` (scroll `#pane-side` if there are more than ~5 rows so off-screen rows are captured; match chat names via `span[title]` as well as `innerText`).
4. **Consent check:** Opening threads marks chats as read. Confirm the user wants full thread reading (or stop at list previews if they want chats left unread).

## Step 3: Open & Extract Each Unread Thread

JS `.click()` on chat rows does not reliably trigger React navigation in WhatsApp Web. Use real pointer clicks:

1. Ensure the target row is inside the visible viewport (`#pane-side` scrollTop = 0 or `scrollIntoView({block: 'nearest'})`), compute its bounding box center `(x, y)`, and call `click_at_xy(x, y)`. **Pitfall:** a row below the viewport (e.g. y > viewport height after filtering) makes `click_at_xy` a silent no-op — the thread never opens and its unread badge persists through reloads. Always `scrollIntoView({block:'center'})` first, then re-read the bounding box in the same JS call before clicking, and confirm `#main header` changed.
2. Verify navigation succeeded by checking `#main header` matches the expected chat name and a `[contenteditable="true"]` composer is present. Never summarize a chat if `#main header` still shows the previous chat.
3. Target the real message scroller `[data-scrolltracepolicy="wa.web.conversation.messages"]`. Opening a chat with unread messages can land at the unread divider instead of the bottom — jump to bottom (`scrollTop = scrollHeight`) before sweeping upward in `-650px` steps, deduplicating by `data-id` and reading `[data-pre-plain-text]` + `innerText`. **Pitfall:** after a few page reloads the scroller may render only the *last* message (`scrollHeight` ≈ 430) and refuse JS `scrollTop`/wheel/PageUp loading; older messages return after opening the group-info drawer (`#main header` title click) and closing it, or via CDP `Input.dispatchMouseEvent` mouseWheel (which can time out — retry once). Keep polling `[data-id]` count until it stops growing before concluding history is unavailable; if a "Usa WhatsApp en tu teléfono para ver mensajes anteriores al …" banner covers the range, say so instead of guessing.
4. **Phone-sync banner in high-volume/disappearing-message groups:** if scrolling reaches `scrollTop === 0` with only 1–2 messages, look for the banner matching `/obtener mensajes anteriores|get older messages/i` inside `#main`, click it with `click_at_xy`, wait ~3–4 seconds for phone sync, and continue sweeping upward.
5. **Chats that refuse to clear:** opening a chat does not always drop its badge (muted/high-volume chats especially). Right-click the row (`Input.dispatchMouseEvent` button='right') and click the `Marcar como leído` menu item — if the menu instead shows `Marcar como no leído`, the chat is already read. Verify at the end: the «No leídos» pill has **no count** and 0 rows carry a `aria-label` matching `/no leídos/` (row badge text can lag a few seconds behind the read event, so re-read after a pause).
6. **Messages arriving mid-run:** new messages can land while the chat is already open (the row re-gains its unread badge). The chat then does *not* stay marked read — re-open it at the end of the run (click the row, wait for `#main header`, jump to the bottom) and confirm the «No leídos»/«Unread» pill has **no count** before reporting «quedó marcado como leído». Extract the mid-run arrivals too; they belong to this run's window.
7. Save raw batches to `$BH_AGENT_WORKSPACE` JSON files for reliable synthesis. For large runs (6+ chats), process in batches of 3–4 chats per `browser_exec` call so progress survives timeouts.

## Step 4: Synthesize Triage (Zero Hallucination)

Classify every unread chat using only verified extracted text:
- **Lead verdict:** total unread chats, total unread messages, how many were muted, and whether anything requires a reply tonight.
- **Actionable / Follow-up:** logistics (dates, addresses, links), decisions/polls, direct personal messages. State what was actually said and the concrete next step.
- **Informative / Low-priority:** broadcast groups, forwarded links/memes, commercial listings. One-line summary per chat.
- Explicitly note whether chats were opened (marked read) or read from list previews only.

## Step 5: Save or Update Report in Google Docs

Using Composio CLI (when `google-workspace` OAuth is not configured):
0. **Payload size:** for long Markdown, write the JSON payload to a file and pass `-d @/path/payload.json` (avoids shell-escaping breakage). The plaintext reader uses snake_case: `GOOGLEDOCS_GET_DOCUMENT_PLAINTEXT -d '{"document_id": "…", "include_tables": true}'` — read the doc back after every update to verify the new title/content landed and the old one is gone.
1. **First run:** create a new doc with `composio execute GOOGLEDOCS_CREATE_DOCUMENT_MARKDOWN -d -` (keep at most one Markdown table per call to avoid Docs API multi-table errors), then move it into the target Drive folder with `composio execute GOOGLEDRIVE_MOVE_FILE --account <drive_account_id> -d '{"file_id": "<doc_id>", "add_parents": "<folder_id>"}'` and verify `parents`.
2. **Recurring/synced updates:** update the **same** Doc in place with `composio execute GOOGLEDOCS_UPDATE_DOCUMENT_MARKDOWN -d '{"id": "<doc_id>", "markdown": "..."}'` — never rename or create duplicate Docs, so mobile/Drive-synced copies stay valid.
3. **Secondary high-volume group breakdowns** (e.g. commercial or real-estate offers/requirements): append as a separated **Annex** at the bottom after `---` using bullet lists (not extra Markdown tables) so it never clutters the main inbox scan or hits the Docs single-table limit.

## Step 6: Generate / Update Interactive HTML Dashboard

1. Copy `templates/dashboard.html` (included with this skill) to a persistent local path (e.g., `~/whatsapp-triaje-dashboard.html`).
2. Replace only the `TRIAGE_DATA` JSON object at the top of `<script>` with the current run's chats, counts, timestamps, bullets, actions, and links.
   - Zero external chart libraries (pure responsive SVG charts: volume bar chart, signal-vs-noise bar, hourly timeline) so it works offline.
   - Includes light/dark toggle, live search, filter pills, and `localStorage` action checklist keyed by `runId`.
   - When integrating a high-volume specialized group report (e.g. commercial listings/requirements), place it in a **second top-level tab** (keeping the main triage tab clean by default) with a jump button inside that group's chat card and its own JSON data block (preserved unchanged when that group has no new messages).
3. Open the local HTML file in `browser_exec` and capture a screenshot to verify rendering, zero horizontal overflow, and dynamically populated KPIs/charts (never hardcode message counts or timeline hour bounds in static HTML).
   - **Pitfall:** long runs leave several `file://` dashboard tabs open; `capture_screenshot()` may render a *different* tab than the `js()` evaluates (stale view, wrong KPIs). Before trusting a screenshot, list targets with `cdp('Target.getTargets')`, close extra dashboard tabs, `Target.activateTarget` the one you loaded, then re-capture and cross-check `#footer-note` text against the screenshot. If it *still* returns a stale frame (one dashboard tab, activated, yet the image shows the other tab), `capture_screenshot()` itself is stale: capture with `cdp('Page.captureScreenshot', format='png')`, base64-decode it to a workspace path, and read back the DOM state (`getComputedStyle(...).display` of `#view-triage`/`#view-realestate`, `.view-tab.active`) **in the same call** as the capture so the image and the asserted state are one frame. That can *still* return a cached frame (byte-identical sha256 across captures, showing the wrong tab): clicking `#btn-theme` once invalidates the whole surface and forces a **fresh** frame — capture immediately after that click, then click again to restore the theme. If frames stay stale anyway, the same-call DOM assertions are the verification of record; report that screenshots were stale rather than pretending the image matched.
4. In the Hermes desktop app, open (or re-open after updates) the local HTML file in the side preview pane via `desktop_preview(action='open', url='<local_path>', label='...')` or render it inline with `::preview{file="<local_path>"}` when asked.
5. **Upload/update in Drive:**
   - **First run:** `composio execute GOOGLEDRIVE_CREATE_FILE --account <drive_account_id> -d '{"name": "<fixed_name>.html", "mimeType": "text/html", "parents": ["<folder_id>"], "file_to_upload": "<local_path>"}'`.
   - **Recurring/synced updates:** overwrite the **exact same** Drive file ID in place with `composio execute GOOGLEDRIVE_UPLOAD_UPDATE_FILE --account <drive_account_id> -d '{"fileId": "<html_file_id>", "file_to_upload": "<local_path>"}'` — never call `GOOGLEDRIVE_CREATE_FILE` or rename the file, or synced mobile copies break.
   - **Verify the upload:** the update call only returns `{id, name, mimeType}`. Confirm content landed by running `GOOGLEDRIVE_DOWNLOAD_FILE` for that `fileId`, fetching the returned `data.downloaded_file_content.s3url` (plain HTTP GET), and comparing sha256/length against the local file; also assert the new run markers (`runId`, new chat/price strings) are present in the downloaded bytes.

## Step 7: Recurring / Scheduled Runs (No-Activity Guard)

When scheduling periodic runs (e.g. hourly cron):
- **Never overwrite valid reports with empty ones:** if there are 0 new unread chats (or no real new activity), stop immediately without touching the local HTML, Google Doc, or Drive HTML.
- Lock fixed local path, Google Doc ID, and Drive HTML `fileId` in the cron prompt so filenames and links never drift.

### Mobile Viewing Caveat

Always inform the user that the **Google Drive mobile app does not execute interactive HTML/JS** (it displays raw source or a broken preview). Give them the two working paths:
1. Download the `.html` from Drive and open it in a mobile browser (Android Chrome directly; iOS via an HTML viewer app), or
2. Publish the file to a static HTTPS URL (e.g., GitHub Pages or Cloudflare Pages) updated automatically on each run for 1-tap mobile viewing.
