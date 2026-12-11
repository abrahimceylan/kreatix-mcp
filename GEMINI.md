# Kreatix

The `kreatix` MCP server schedules videos and text posts on the user's connected Instagram, TikTok, YouTube, Facebook, X, LinkedIn, Pinterest, Bluesky, Telegram, Discord, Mastodon, Slack, Dev.to, Hashnode and WordPress pages, moves or cancels them and reads their stats. Use its tools (`list_channels`, `list_groups`, `schedule_post`, `list_posts`, `reschedule_post`, `cancel_post`, `get_stats`) directly. The `kreatix` skill's curl calls are for agents without MCP.

## Sign in

- If the kreatix tools are missing, or a call says sign-in is needed, tell the user to type `/mcp auth kreatix`. The browser opens: they sign in to Kreatix, or create an account there, and press Allow.
- If `list_channels` shows no page they can post to, pages are connected at https://kreatix.cc/pages, not in this chat.

## Before you schedule

- Show the user the pages, the caption and the time, and wait for a yes. The same before moving or cancelling a post.
- Times are ISO 8601 with a UTC offset, for example `2026-12-03T18:00:00+03:00`, or `now`. Never a bare `18:00`.
- TikTok needs `tiktok_privacy` and `tiktok_music_confirmed` from the user. There is no default, so ask.
- Spread many posts out over time instead of sending them all `now`.
