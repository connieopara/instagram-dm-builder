# 06: Testing with real Instagram events

This is where the problems a simulation can't show turn up. Keep a running log in `spec/PHASE1_TESTLOG.md`: one table per account with test, date, result and label.

## Set up safely, per account

1. **Get the tester's person ID for this account.** Ask them to DM the business account a unique phrase (for example "test hello"). Find the sender id in the event log. Instagram gives the same person a **different id on each business account**, so repeat this for every account.
2. **Add that id to the test allowlist** for that account. In test, live messages only go to allowlisted people, so real followers never get a half-tested message.
3. **Switch sending on** for that account in the test environment.
4. **Ask about other DM tools** connected to the account and which keywords they use. Pick test keywords that look nothing like those (see the LOOKBOOK lesson in reference 08).
5. Create the test automations.

## Test plan

Run one test at a time. After each, check the outbox (status and reason) and the event log before telling them it passed.

| Test | What they do | What should happen |
|---|---|---|
| Default reply | DM something unrelated, then a second unrelated DM | Only the first gets the default reply |
| DM keyword | DM the keyword with an emoji, e.g. "Guide 🙏" | The reply arrives; buttons open |
| Quick replies | Trigger a message with buttons and quick replies | Button message, then "Pick one:" with tappable options |
| Quick reply tap | Tap one of the options | It comes back as a DM and can trigger a keyword automation |
| Comment to DM | Comment the keyword on a post | A public reply under the comment and a DM |
| Repeat comment | Comment the keyword again | The new comment gets its own replies |
| Story reply | Reply to a story with text, then with an emoji | Both answered (if the story automation has no keywords) |
| Story mention | Mention the account in a story | The thank-you DM arrives |
| Image and file | Trigger a message with an image and a direct .pdf link | Both arrive |
| Next post | Publish a post with the caption word, comment within the first minute | Answered straight away |
| Isolation (2+ accounts) | Send account A's keyword to account B | Nothing from account A's automations |
| STOP (last) | Send STOP, then the keyword | Nothing comes back |
| STOP isolation | After STOP on account B, send a keyword to account A | Account A still replies |

Run STOP last: it cuts off the tester on that account. Clear the opt-out in the test database afterwards if testing continues.

If a test fails, fix it, redeploy to test, and rerun that test. Record both rows in the log ("Needs fix", then "Tested"). Let the owner choose between fix options when there's a real trade-off.

## Reporting

At the end, write `spec/PHASE1_REPORT.md`: what was built, a capability table per account with labels, fixes made during testing, outstanding issues, what they need to do, and a "later" list. Features you couldn't trigger for real (rate limits, the 7-day limit, the window closing) stay **Simulated**, with a note that automated tests cover them.
