# 03: Meta app, connection and webhooks

Meta changes these screens often. Describe one screen at a time, say what to click, and ask for a screenshot whenever their screen doesn't match. Never ask them to paste or screenshot a secret.

## Before Meta: the foundation

Do this first in Phase 0, so they have an address to give Meta:
1. Create the project, the test Worker and the test D1 database. They log in to Cloudflare from their terminal when you give them the command.
2. They create a private GitHub repository; you connect it and push.
3. They choose a dashboard password and run the hashing command in their own terminal. They store the hash as a Cloudflare secret.
4. Deploy. They now have an address like `https://<app>-test.<name>.workers.dev`.

## Create the Meta app

1. developers.facebook.com, My Apps, Create app.
2. Pick the Instagram messaging use case. Meta offers two versions of the Instagram API: with Instagram login and with Facebook login. In the original build (December 2026), a brand-new app could not use Instagram login, so **Facebook login** was used: it connects through the Facebook Page linked to the Instagram account. Check what Meta offers them today; if both work, Facebook login is the tested path.
3. Add these permissions. For the owner's own accounts they work at standard access, without App Review:
   `instagram_basic`, `instagram_manage_messages`, `instagram_manage_comments`, `pages_show_list`, `pages_read_engagement`, `pages_manage_metadata`, `pages_messaging`, `business_management`.
4. Ask them to paste the App ID into the chat (it's not secret) and to put the App Secret straight into Cloudflare as a secret with the command you give them. The App Secret must never appear in chat.
5. Leave the app unpublished.

**App Review.** In real testing, an unpublished app at standard access received comments and DMs from ordinary followers and replied to them, because the Instagram account belonged to someone with a role on the app. Meta doesn't spell this out; it's from real tests. App Review and Business Verification are only needed to connect other people's accounts (for example, building this for clients). Tell them this plainly, as a finding, not a guarantee.

**Two accounts in different business portfolios?** Facebook login handles this fine: each account connects through its own Page. They must be an admin of both Pages.

## Connect the account

1. Add the app's dashboard address as a valid OAuth redirect in the Facebook Login settings when you tell them the exact URL.
2. In the dashboard, they press connect, log in with Facebook and pick the Page (or Pages).
3. The app stores a long-lived Page token, encrypted. Confirm the connection by reading the Instagram profile through the API (diagnostics page).

## Webhooks

1. Generate a random verify token and have them store it as a Cloudflare secret. They also paste it into Meta's webhook form (this one token is fine to handle, but still keep it out of screenshots).
2. In the app's webhook settings, callback URL: `https://<test address>/webhook`. Meta checks it straight away.
3. Subscribe to `comments` and `messages`, plus `messaging_postbacks` and `message_reactions`. Story mentions arrive as messages with a `story_mention` attachment.
4. Subscribe the Page to the app (`POST {page-id}/subscribed_apps`). You can do this from a diagnostics button.
5. Have them comment on their own post from the test account and check that the event lands in the event log.
