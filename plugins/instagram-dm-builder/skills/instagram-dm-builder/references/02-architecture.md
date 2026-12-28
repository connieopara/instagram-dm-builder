# 02: Architecture (for you, Claude, not the owner)

This design was built and tested on real accounts. Follow it unless the brief says otherwise. Explain decisions to the owner in plain words; they don't need the details below.

## Stack

- Cloudflare Workers running a Hono app: webhook receiver, dashboard pages, login.
- Cloudflare D1 (SQLite): separate `test` and `production` databases, each in its own Wrangler environment.
- Cron Trigger every minute for the send queue and scheduled checks.
- TypeScript strict, zod for validation, Vitest with `@cloudflare/vitest-pool-workers`, pnpm.
- No R2 or other storage: files are sent as links to where the owner already hosts them.
- On Windows PowerShell, `pnpm` may be blocked by script policy; use `pnpm.cmd`.

Why not a typical web stack (Next.js on Vercel, Supabase)? The app must run 24/7 with the laptop off at $0. Write that reason in the project's `CLAUDE.md` if the workspace has a different default stack.

## Public routes

Only `/webhook` (GET for Meta's verify challenge, POST for events), `/privacy` and `/data-deletion`. Everything else needs the login. Login: hashed password (the owner runs the hashing script themselves), lockout after repeated failures, signed session cookie, cross-site form posts refused.

## Data (every table has `account_id`)

| Table | Purpose |
|---|---|
| `accounts` | handle, Instagram account id, Page id, encrypted Page token, `sending_enabled` (off by default), `emergency_stop`, hourly cap |
| `processed_events` | every incoming event once, keyed by `(account_id, event_id)` with a stable id, plus kind, sender id and payload |
| `messaging_windows` | last time each person opened the 24-hour window |
| `opt_outs` | people who sent STOP or unsubscribe, per account |
| `automations` | trigger, post scope, keywords, match mode, priority, public reply lines, message JSON, `activated_at` |
| `automation_runs` | at most one automation run per event |
| `default_reply_log` | last default reply time per person (rolling 24 hours) |
| `automation_posts` | posts a "next post" automation has attached to |
| `test_recipients` | test allowlist per account (test environment only) |
| `outbox` | every send: kind (`dm`, `private_reply`, `public_reply`), recipient, payload, status, reason, Meta message id, attempts, `send_after` |

Outbox statuses: `queued`, `sending`, `dry_run`, `sent`, `failed`, `delivery_uncertain`, `cancelled`.

**Isolation.** Route every query through one scope object built from a single account id, so no query can touch another account by accident. Encrypt each Page token with AES-GCM using the account id as additional data, so a token can't be decrypted as the wrong account. Write automated tests that prove both.

## Meta API (Instagram API with Facebook login, graph.facebook.com)

- Connect: Facebook Login, exchange for a long-lived user token (`oauth/access_token`, `grant_type=fb_exchange_token`), list Pages with `me/accounts` including `instagram_business_account`, store the long-lived Page token encrypted.
- Subscribe the Page: `POST {page-id}/subscribed_apps` with `subscribed_fields=messages,messaging_postbacks,message_reactions`. Comment webhooks come from the app's Instagram webhook subscription (`comments` field).
- Send a DM or private reply: `POST {page-id}/messages` with `recipient: {id}` or `recipient: {comment_id}`.
- Public reply to a comment: `POST {comment-id}/replies` with `message`.
- Posts for "next post": `GET {ig-user-id}/media?fields=id,caption,timestamp`.
- Rate-limit errors: HTTP 429 or error codes 4, 17, 32, 613, 80002, 80006.

## Webhook handling

1. Verify `X-Hub-Signature-256` (HMAC-SHA256 of the raw body with the app secret) before anything else.
2. Route by the Instagram account id in the entry. Unknown ids get a minimal log (no payload).
3. Normalise each item to a kind: `comment`, `own_comment` (from the account itself), `dm`, `echo` (the account's own message, `is_echo`), `story_reply` (`reply_to.story`), `story_mention` (attachment type `story_mention`), `quick_reply`, `postback`, `reaction`.
4. Insert into `processed_events`; if it already exists, stop (Meta sends duplicates).
5. Kinds `dm`, `story_reply`, `story_mention`, `quick_reply` and `postback` open the 24-hour window.
6. Match automations and queue sends; return 200 fast. The cron sends.

## Sending pipeline

Before every attempt, recheck: emergency stop, sending switch, environment mode (dry run or live), test allowlist (test environment), opt-out, 24-hour window with a 10-minute margin (DMs), 7-day limit and one private reply per comment (comment DMs), hourly cap.

- Rate limited: requeue with growing gaps (1, 5, 15, 60 minutes).
- Network error or timeout after the request was sent: `delivery_uncertain`, never retried.
- Any other error: `failed`, with Meta's message in `reason`, never retried.
