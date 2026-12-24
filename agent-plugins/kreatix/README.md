# Kreatix plugin for GitHub Copilot CLI

This plugin connects GitHub Copilot CLI to the hosted [Kreatix](https://kreatix.cc) MCP server, so Copilot can schedule, move and cancel posts on your Instagram, TikTok, YouTube, Facebook, X, LinkedIn, Pinterest, Bluesky, Telegram, Discord, Mastodon, Slack, Dev.to, Hashnode and WordPress accounts and read their numbers. It also adds three skills for common jobs.

It is maintained by Kreatix. The plugin itself is MIT licensed; the Kreatix service is paid.

## What it adds

**MCP server** `kreatix` at `https://api.kreatix.cc/mcp` (Streamable HTTP). You sign in with your Kreatix account (OAuth 2.1 with PKCE). There is no key to create or paste.

| Tool | What it does |
|---|---|
| `list_channels` | Your connected accounts: id, platform, name, groups, and whether Kreatix can post there |
| `list_groups` | Account groups, for example one brand's Instagram, TikTok and YouTube |
| `schedule_post` | Plans a post on chosen accounts or a whole group, at a time or now |
| `list_posts` | Upcoming, recent, published or failed posts |
| `reschedule_post` | Moves a waiting post to another time or to now |
| `cancel_post` | Deletes a waiting post so it never goes out |
| `get_stats` | Views, likes, comments and follower change for a period, with the period before |

**Skills**

| Skill | What Copilot does with it |
|---|---|
| [`schedule-everywhere`](skills/schedule-everywhere/SKILL.md) | Takes one video link and a goal, writes a caption for each platform within its limits, and schedules the video on the accounts you pick |
| [`weekly-plan`](skills/weekly-plan/SKILL.md) | Plans a week of short videos from your topics, picks days and times, and schedules the ones that already have a video |
| [`post-report`](skills/post-report/SKILL.md) | Pulls the numbers of a period and writes a short report from them |

In all three, Copilot shows its plan and waits for your yes before anything is scheduled, and reports only numbers that Kreatix returned.

## Requirements

- A Kreatix account with your social accounts connected at [kreatix.cc](https://kreatix.cc). Kreatix has no free plan; a new account starts with a 7-day trial that asks for a card.
- Network access to `api.kreatix.cc`.

## Install

From this repository:

```bash
copilot plugin install abrahimceylan/kreatix-mcp:agent-plugins/kreatix
```

The first time Copilot connects to the server it opens the Kreatix sign-in in your browser. Sign in and press Allow. If the browser does not open, run `/mcp auth kreatix` in Copilot CLI.

Copilot then has a key named after it in Kreatix under Settings > AI agent. Delete that key to cut Copilot off at any time.

## Limits

- Kreatix publishes and reports. It has no shared inbox for comments and messages and no social listening.
- One connection schedules up to 500 posts an hour, and one call takes up to 50 accounts.
- The same video goes to at most 3 TikTok accounts, and to one X account in 30 days. Kreatix leaves the others out and says why.
- Posts go out through each platform's official API, so each platform's own rules and limits apply.

## Links

- Setup guides for each agent: https://kreatix.cc/ai-agents/
- MCP server documentation: https://github.com/abrahimceylan/kreatix-mcp
- Privacy: https://kreatix.cc/privacy/ and terms: https://kreatix.cc/terms/
- Support: support@kreatix.cc
