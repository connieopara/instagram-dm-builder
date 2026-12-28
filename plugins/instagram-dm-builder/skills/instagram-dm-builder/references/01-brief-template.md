# 01: Checklist and brief

## Checklist (go through it with them before building)

- An Instagram professional account (business or creator), set to public.
- A Facebook Page they are an admin of, linked to that Instagram account.
- A second Instagram account they control, to play the customer while testing. A personal account is fine. It must have no role on the Meta app.
- A free Meta for Developers account (developers.facebook.com), logged in with the Facebook profile that manages the Page.
- A free Cloudflare account.
- A free GitHub account, so the code is backed up.
- Claude Code installed, with a paid Claude plan.
- A password manager, for the secrets they'll create.

Set expectations: several sessions over a week or two, not one afternoon. Most of the time goes into Meta's screens and testing. Running cost: Cloudflare's free plan and Meta's API cost nothing for a personal or small business account.

Ask which DM tool (if any) is connected to their Instagram today. Note it in the brief. It matters for testing and going live.

## Writing the brief

The brief is the contract. Fill in the template with them, in their words, and save it as `spec/BRIEF.md`. Ask about each bracketed part. Keep the ground rules as they are unless they have a reason to change one.

```txt
Build me my own Instagram DM automation app for my Instagram professional
account(s): @[account] ([what the business does]).
[If more than one account: each account is fully separate. Nothing from one
account may ever be used or sent from the other.]

Other DM tools connected today: [name, or "none"].

This is a deliberately small build. Do only what's in this brief. If something
seems worth adding, list it as a suggestion at the end of the phase report
instead of building it.

Ground rules:
- Cloudflare free plan only: Workers for the app, D1 for the data,
  Cron Triggers for anything scheduled. Never turn on anything paid without
  asking me and telling me the price.
- Official Meta Instagram API only. No scraping, no unofficial tools.
- Every feature carries an honest label: Unavailable, Simulated (only works
  against fake test events), Tested (confirmed with real Instagram events),
  or Production-ready (tested, approved by me, switched on).
- All live sending is off by default. While testing, live messages only go
  to my test account. I switch real sending on per account after approving
  the test results.
- An emergency stop per account that halts all sending at once.
- Check right before every send that the person is still allowed to receive
  it. Never retry a send whose result is unclear.
- STOP or unsubscribe ends all automated messages to that person.
- The dashboard sits behind a password login. Only the webhook, privacy and
  data-deletion pages are public. Check Meta's signature on every webhook.
- Tokens and keys never appear in code, logs, error messages or the chat.
- Separate test and production environments.
- Build in phases. After each phase, stop and give me a report: what was
  built, test results with labels, open issues, and what I need to do.
  Wait for my approval before continuing.
- Walk me through every manual step on Meta, Cloudflare and GitHub one
  screen at a time.

Phase 0: project setup, login, webhook receiver, Meta app, connect my
account, and a real test with an ordinary Instagram user who has no role on
the Meta app. Report what Meta actually lets the app do.

Phase 1: the automations.
Triggers:
- Comment to DM: a keyword comment on one post, all posts, or my next post
  whose caption contains a word I choose. Reply publicly with a random line
  from my list and send the DM as a private reply.
- Keywords in DMs: exact word, phrase or "contains", with a priority order.
- Story replies and reactions, with or without a keyword.
- Story mentions (label Unavailable if Meta doesn't deliver them).
- Default reply when nothing matches, at most once per person per 24 hours.
Keyword matching ignores capitals, extra spaces and emojis.
Messages can contain: text, an image from a link, a file (as a link button,
or as an attachment from a direct link), link buttons and quick replies.
Instagram's rules, built in: [paste the rules table from reference 05].

[Later phases, only if they want them: a step-by-step automation builder,
templates, email capture with consent, tags, tracked links, a contacts page,
a status page.]

Out of scope: [what they don't want, e.g. broadcasts, other channels].
```

Two lines in the template save the most trouble: "Do only what's in this brief" stops the build from growing out of control, and the honest labels stop anyone from calling something finished when it has only worked in a simulation.
