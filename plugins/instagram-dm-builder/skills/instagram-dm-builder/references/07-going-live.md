# 07: Going live

Only go live for an account when its test log shows every automation they need as Tested and they have approved the report.

1. **Deal with the old DM tool first.** Instagram sends every comment and message to every connected app, so two tools both reply, and on comments only the first DM gets through. For each automation you move over, have them switch off the matching automation in the old tool, including ones with similar keywords (some tools match loosely). Move one automation at a time.
2. **Production environment.** Create the production Worker and database with sending off and dry run on. Connect the account there and subscribe the webhooks to the production address (Meta allows one callback URL per app, so test and production need separate Meta apps or a switch of the callback; agree which with them).
3. **Dry run first.** Recreate one automation in production and let it run in dry run for a day. Check the outbox: what would have been sent, to whom, and why.
4. **Switch on one automation.** Turn on live sending for that account, with their explicit go-ahead. Watch the outbox for a day: sent, failed and cancelled messages with reasons.
5. **Add the rest** one at a time.
6. **Show them the emergency stop** and make sure they can find it on their phone.

Before relying on it long term, consider (only if their brief includes it, otherwise suggest it on the later list):
- a status page per account: last event received, sending on or off, failed and uncertain sends, token expiry;
- an email or alert if the account gets disconnected, because otherwise they only notice when replies stop.
