# 04: The reality check (end of Phase 0)

Before building any automations, find out what Meta actually lets this app do for this account. The test account must have no role on the Meta app, so it behaves like a real follower.

Have them do each test from the second account. After each one, check the event log yourself and record the result.

| Test | What they do from the test account | What you check |
|---|---|---|
| Comments | Comment on one of their posts | The comment reaches the app |
| DMs | Send the account a DM | The DM reaches the app |
| Story replies | Reply to one of their stories | It reaches the app |
| Story mentions | Mention the account in a story | It reaches the app |
| Private reply | You send a private reply to that comment (diagnostic send) | The DM arrives on the test account |
| DM reply | You send a reply to that DM (diagnostic send) | It arrives |

Put the results in a table in the Phase 0 report, one column per account, with labels. Anything that doesn't arrive is **Unavailable**: build around it and say so. Don't keep retrying silently.

What happened in the original build, so you can set expectations:
- Comments, DMs and story replies arrived for ordinary users. Private replies and DM replies were delivered.
- Story mentions did not arrive in Phase 0 on one account. In Phase 1 they did arrive, from a tester who had already messaged the account. Retest before relying on them, and ideally test with someone who has never messaged the account.
- An older DM tool was still connected and replied to some of the same events. Find out early.

Also decide intake mode in the report: webhooks if comments and DMs arrive (they did in the original build), polling only if they don't.
