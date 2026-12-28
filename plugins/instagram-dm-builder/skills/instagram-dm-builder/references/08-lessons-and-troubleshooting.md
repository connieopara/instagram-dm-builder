# 08: Lessons, troubleshooting and glossary

## Lessons from real testing

Every one of these looked fine in simulation and only showed up with real Instagram events.

1. **Quick replies vanish on button messages.** Instagram accepts the message and returns a message id, but never shows the quick replies. Send them in a short second message ("Pick one:").
2. **One private reply per comment, and the first tool wins.** If another connected DM tool answers a comment first, Meta refuses your DM: "The comment you are trying to reply to, already has a reply." Your public reply still posts. Log it as failed and never retry.
3. **Other tools match loosely.** In the original build, an old tool's "cookbook" automation answered a "LOOKBOOK" comment and took the only private reply. Pick keywords that look nothing like the old tool's, or switch the old ones off.
4. **Every connected app gets every event.** Before testing and before going live, find out what else is connected and what it answers.
5. **Google Drive links fail as attachments.** The share link fails with "This attachment format is not supported"; the direct download link fails with "Upload failed". A direct link to a .pdf on a website or file host works. Drive links work fine as link buttons.
6. **Story emoji reactions are story replies** with the emoji as the text. Keyword story automations miss them.
7. **Trial reels are separate posts.** A "next post" automation that attaches to one post can pick the trial reel and miss the feed version people comment on.
8. **The first minutes after posting matter.** Look up a new post when its first comment arrives instead of waiting for a scheduled check.
9. **"Once a day" means a rolling 24 hours.**
10. **Person ids differ per business account.** The same tester has a different id on each account; allowlist each one.
11. **Story mentions are unreliable.** They didn't arrive at first, then did from a tester who had an open conversation. Retest before promising them.

## When something doesn't work

| What they see | Likely cause | What to do |
|---|---|---|
| Nothing reaches the app | Webhook fields not subscribed, or the Page isn't subscribed to the app | Check the webhook subscription and `subscribed_apps`; check the event log |
| Event arrives, nothing sent | Sending off, emergency stop on, tester not on the allowlist, opted out, window closed, or no automation matched | Read the outbox reason; check the allowlist id for this account |
| Part of the reply is missing | Instagram dropped part of the message (e.g. quick replies on buttons) | Compare what was sent with what arrived |
| "already has a reply" | Another tool sent the private reply first | Lesson 2 and 3 |
| "This attachment format is not supported" or "Upload failed" | The link is a web page or redirect, not the file | Use a direct file link |
| Two replies to one message | Another DM tool is also connected | Switch off the matching automation in the other tool |
| Locked out of the dashboard | Forgotten password | They run the hashing command again in their own terminal and update the secret |

## Glossary (for explaining to the owner)

- **Webhook:** the address Instagram calls every time something happens on the account, like a new comment or DM.
- **Token:** a long password-like code that lets the app act for the account. Treat it like a password.
- **Private reply:** a DM sent in response to a comment. Instagram allows one per comment.
- **Messaging window:** the 24 hours after someone messages the account, during which the app can DM them.
- **Person ID:** the number Instagram uses for someone instead of their username. Different for each business account.
- **Allowlist:** the people who may receive live messages while testing.
- **Dry run:** the app writes down what it would have sent, without sending.
- **Outbox:** the app's list of every message it sent or tried to send, with the result.
- **Worker:** the small program that runs the app on Cloudflare.
- **D1:** Cloudflare's database, where automations and logs live.
