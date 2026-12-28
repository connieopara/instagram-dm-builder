# Instagram DM Builder

Build your own Instagram DM automation with Claude Code, and stop renting one.

Someone comments "GUIDE" on your post. They get a reply under their comment and your guide in their DMs a few seconds later. Someone replies to your story and gets a thank-you. Someone sends STOP and never hears from your automation again. That's what paid DM tools do. This plugin helps you build the same thing as your own app, running on Cloudflare's free plan, with no contact limits, no monthly fee and no branding in your messages.

You don't write code. You tell Claude what you want, Claude builds it, and this plugin keeps Claude on a path that has already been tested on real Instagram business accounts.

Made by Connie Opara ([@learnwithconnie](https://www.instagram.com/learnwithconnie/)). Free to use. This is me giving back what I learned building my own.

## What your app will do

- Reply to a keyword comment with a public reply and a private DM, on one post, every post, or your next post
- Answer DMs that contain a keyword, ignoring capitals and emojis ("guide", "GUIDE" and "Guide 🙏" all match)
- Answer replies and emoji reactions to your stories
- Thank people who mention you in their story, where Meta delivers these
- Send a default reply when nothing else matches, at most once a day per person
- Send text, link buttons, quick replies, images and PDFs
- Stop messaging anyone who sends STOP
- Follow Instagram's messaging rules on every send, with an emergency stop button

It runs around the clock on Cloudflare, even when your laptop is off.

## Who this is for

Creators, coaches and small business owners on Instagram who:
- pay for a DM tool, or are about to, and would rather own theirs;
- have never written code, but can follow clear steps;
- want to understand what their automation is doing, not just hope it works.

If you'd rather someone build it for you, see "Want it done for you?" below.

## What it costs

- Cloudflare: free plan.
- Meta's Instagram API: free.
- GitHub: free.
- Claude Code: needs a paid Claude plan.

## What you need before you start

- An Instagram professional account (business or creator), public
- A Facebook Page you manage, linked to that Instagram account
- A second Instagram account to test with (a personal account is fine)
- Free accounts on [Meta for Developers](https://developers.facebook.com), [Cloudflare](https://cloudflare.com) and [GitHub](https://github.com)
- [Claude Code](https://claude.com/claude-code) installed

Plan for several sessions over a week or two. Most of the time goes into Meta's setup screens and testing, not the building.

## Install

**In Claude Code**, run these two commands:

```
/plugin marketplace add connieopara/instagram-dm-builder
/plugin install instagram-dm-builder@learnwithconnie
```

**In the Claude app (claude.ai)**, download `instagram-dm-builder.zip` from the [latest release](https://github.com/connieopara/instagram-dm-builder/releases/latest) and upload it in your plugin settings.

## How to start

Open an empty folder in Claude Code and say:

> I want to build my own Instagram DM automation for @youraccount.

Claude checks you have everything, writes a short brief with you, and then builds in phases. It stops after each phase to show you what works and wait for your go-ahead.

1. **Setup.** Your project, Cloudflare, a private dashboard with a login, your Meta app, connecting your account. Claude walks you through every screen.
2. **Reality check.** From your second account, you comment, DM and reply to a story, so you see what Meta actually lets your app do before anything is built on it.
3. **Automations.** Your triggers, messages and Instagram's rules.
4. **Real testing.** Every automation tested with your second account. Your real followers can't receive anything until you switch it on.
5. **Going live.** One automation at a time, after you've seen it work.

## Why this one is different

Every feature carries an honest label: **Unavailable**, **Simulated** (only tested against fake events), **Tested** (confirmed with real Instagram messages) or **Production-ready** (tested, approved by you, switched on). Nothing gets called finished because it worked in a simulation.

The plugin also carries the problems that only showed up with real Instagram messages, so you don't have to find them yourself. A few of them:

- Instagram silently hides quick replies on messages that have link buttons.
- A comment can only get one private DM, ever. If an old DM tool is still connected, it can take that one DM before your app does, sometimes on a keyword that merely looks similar.
- Google Drive links don't work as PDF attachments.
- A trial reel and its feed version are two different posts.

## Want it done for you?

If you'd like help setting this up for your business, or want to learn how to build tools like this with Claude, find me on Instagram at [@learnwithconnie](https://www.instagram.com/learnwithconnie/) or at [go.connieopara.com/links](https://go.connieopara.com/links).

## Use it responsibly

This uses Meta's official Instagram API only. It answers people who message or comment first, and it respects Instagram's 24-hour messaging window and STOP requests. Don't use it to send messages people didn't ask for.

## License

MIT. Use it, change it, share it. A mention of [@learnwithconnie](https://www.instagram.com/learnwithconnie/) is always appreciated.
