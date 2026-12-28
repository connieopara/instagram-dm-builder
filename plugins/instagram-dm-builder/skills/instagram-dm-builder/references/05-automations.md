# 05: Phase 1, the automations

## Triggers

- **Comment to DM.** Keyword comment, then a public reply (random line from the owner's list) and the DM sent as a private reply. Scope: one post, all posts, or "next post".
  - "Next post" must cover **every** post published after switch-on whose caption contains the chosen word, not just the first. A trial reel and its feed version are separate posts.
  - When a matching comment arrives on a post the app hasn't seen, look the post up on the spot. Don't wait for a scheduled check; the first minutes after posting get the most comments. Keep a check every few minutes as a backup.
- **Keywords in DMs.** Match modes exact, phrase and "contains". Priority number, lower wins.
- **Story replies.** With or without keywords. Emoji reactions arrive as story replies with the emoji as text. Keyword matching strips emojis, so only a story automation with no keywords answers reactions. Tell the owner.
- **Story mentions.** Label Unavailable until a real test shows they arrive.
- **Default reply.** When nothing else matches a DM, at most once per person per **rolling 24 hours** (not per calendar day: time zones make that send two replies hours apart).

Matching: lowercase, collapse spaces, strip emojis and punctuation at word edges. "guide", "GUIDE" and "Guide 🙏" all match "guide".

Each automation records `activated_at` when switched on. Comments from before that are ignored.

## What a message can contain

Validate with a schema:
- text (up to 640 characters);
- an image from an https link;
- up to 3 link buttons (title up to 20 characters);
- a file, either as a link button or as an attachment from a direct https link;
- up to 13 quick replies (up to 20 characters each).

Turning it into Meta messages, in order:
1. With buttons: a button template (text + buttons). Without buttons: the text, with quick replies attached.
2. The image, then the file attachment, as separate messages.
3. **If the message has buttons and quick replies:** send the quick replies last in a short text message of their own (default "Pick one:", owner can change it). Instagram accepts quick replies on a button message but never shows them.

A comment's private reply can only be one message. The first part carries the text and buttons. The rest only goes if the person's 24-hour window is open (they have messaged before).

Encourage quick replies that are real next steps ("Course details", "Book a fitting"), not "Thanks". A tap comes back as a DM, which can set off a keyword automation and opens the 24-hour window.

## Instagram's rules (build them in, and paste this table into the brief)

| Rule | What it means |
|---|---|
| One private reply per comment | Each comment gets one DM, sent within 7 days of the comment. If another tool answers first, Meta refuses yours. |
| 24-hour messaging window | DMs can only be sent within 24 hours of the person messaging, replying to a story, mentioning the account, or tapping a quick reply or postback button |
| Link buttons don't count | Tapping a button that opens a website does not open or extend the window |
| Safety margin | Stop sending 10 minutes before the window closes |
| Hourly send limit | Meta doesn't publish the number. Cap sends per account per hour (180 worked as a default), queue the rest, and back off when Meta says too many requests |
| Each event once | Meta sometimes sends the same event twice |
| Ignore own comments | Otherwise the public replies set off the automation again |
| Leave old comments alone | Nothing for comments from before an automation was switched on |

## Opt-out

A DM that is exactly one of "stop", "unsubscribe", "opt out", "optout", "stop messages" or "stop messaging me" (after normalising) records an opt-out for that person on that account, gets no reply, and cancels anything queued for them. Every later send checks it. Opt-outs never cross accounts.

## End of Phase 1

Automated tests for every trigger, rule, message shape, the queue and isolation. Every feature is labelled **Simulated** in the report. Real testing comes next (reference 06).
