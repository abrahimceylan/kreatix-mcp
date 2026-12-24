<p align="center"><img src="assets/logo.png" width="96" height="96" alt="Kreatix"></p>

# Kreatix MCP server

[![Kreatix MCP connector](https://glama.ai/mcp/connectors/cc.kreatix/kreatix/badges/score.svg)](https://glama.ai/mcp/connectors/cc.kreatix/kreatix) [![Listed in Awesome MCP Servers](https://sagargupta.online/awesome-mcp-servers/badge.svg)](https://github.com/Sagargupta16/awesome-mcp-servers) [![Listed on HookMCP](https://hookmcp.com/badge.svg)](https://hookmcp.com)

[Kreatix](https://kreatix.cc) is a social media scheduler for people who run many accounts and want to run them like one. Its MCP server lets your AI agent schedule posts to your accounts on 16 networks (Instagram, TikTok, YouTube, Facebook, X, LinkedIn, Pinterest, Bluesky, Threads, Telegram, Discord, Mastodon, Slack, Dev.to, Hashnode and WordPress), move or cancel them, and read your numbers. You can [try it without an account](#try-it-without-an-account) first.

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=kreatix&config=eyJ1cmwiOiJodHRwczovL2FwaS5rcmVhdGl4LmNjL21jcCJ9) [![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Kreatix-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522kreatix%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fapi.kreatix.cc%252Fmcp%2522%257D)

[Kreatix](https://kreatix.cc) is a social media scheduler for people who run many pages: one video goes to every connected page at once, each with its own platform settings. This repository documents its hosted MCP server. There is nothing to install or run.

<p align="center"><img src="assets/demo.gif" width="800" alt="An agent asks Kreatix to post a TikTok link to a brand's Instagram, TikTok, Facebook and YouTube pages tomorrow at 18:00; Kreatix shows the plan, schedules four posts and they go out."></p>
<p align="center"><sub>Live version: <a href="https://kreatix.cc/ai-agents/">kreatix.cc/ai-agents</a></sub></p>

| | |
|---|---|
| Address | `https://api.kreatix.cc/mcp` |
| Transport | Streamable HTTP, stateless |
| Auth | Sign in with Kreatix (OAuth 2.1 with PKCE; client ID metadata documents and dynamic registration), or your Kreatix agent key as `Authorization: Bearer kx_live_...` or inside the address: `https://api.kreatix.cc/mcp/kx_live_...` |
| MCP Registry | [`cc.kreatix/kreatix`](https://registry.modelcontextprotocol.io/v0/servers?search=cc.kreatix) |
| Glama | [`cc.kreatix/kreatix`](https://glama.ai/mcp/connectors/cc.kreatix/kreatix) |

## Try it without an account

`https://api.kreatix.cc/mcp/demo` is the same server on demo data: the same 13 tools and a set of demo pages, and nothing is ever posted. No key and no sign-in.

- **Claude Code**: `claude mcp add --transport http kreatix-demo https://api.kreatix.cc/mcp/demo`
- **Codex**: `codex mcp add kreatix-demo --url https://api.kreatix.cc/mcp/demo`
- **Cursor**: one click, [Add the demo to Cursor](https://cursor.com/install-mcp?name=kreatix-demo&config=eyJ1cmwiOiJodHRwczovL2FwaS5rcmVhdGl4LmNjL21jcC9kZW1vIn0=).
- **VS Code**: one click, [Install the demo in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522kreatix-demo%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fapi.kreatix.cc%252Fmcp%252Fdemo%2522%257D).
- **Any client**: `curl -s https://api.kreatix.cc/mcp/demo -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'`

Then ask it "Which of my pages are on TikTok?" or "Post this video to my brand group tomorrow at 18:00." When it does what you want, connect the real server below and your own pages.

## Sign in, no key

Most agents connect with the bare address and a sign-in: add `https://api.kreatix.cc/mcp`, the agent opens Kreatix, you sign in and press Allow.

- **Claude** (web, desktop, mobile and Claude Code): open [Kreatix in the Claude directory](https://claude.ai/directory/connectors/kreatix), press Connect and sign in to Kreatix.
- **ChatGPT**: chatgpt.com/plugins > + > Add custom MCP server. Paste the address, choose OAuth, create the plugin and install it.
- **Grok**: grok.com/connectors > New Connector > Custom. Paste the address.
- **Claude Code**: `claude mcp add --transport http --scope user kreatix https://api.kreatix.cc/mcp`, then `/mcp` in claude.
- **Codex**: `codex mcp add kreatix --url https://api.kreatix.cc/mcp`, then `codex mcp login kreatix`.
- **Cursor**: one click, [Add to Cursor](https://cursor.com/install-mcp?name=kreatix&config=eyJ1cmwiOiJodHRwczovL2FwaS5rcmVhdGl4LmNjL21jcCJ9). Or `{"mcpServers": {"kreatix": {"url": "https://api.kreatix.cc/mcp"}}}` in `~/.cursor/mcp.json`, then sign in when Cursor asks.
- **VS Code**: one click, [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522kreatix%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fapi.kreatix.cc%252Fmcp%2522%257D), then sign in when VS Code asks.
- **Gemini CLI**: `gemini extensions install https://github.com/abrahimceylan/kreatix-mcp`, then `/mcp auth kreatix` in gemini. The extension adds the server and a short GEMINI.md with the posting rules.
- **GitHub Copilot CLI**: `copilot plugin install abrahimceylan/kreatix-mcp:agent-plugins/kreatix`. The [plugin](agent-plugins/kreatix/) adds the server and three skills (cross-post one video, plan a week, report on a period); sign in when the browser opens, or run `/mcp auth kreatix`.
- **Grok Build**: `grok plugin marketplace add abrahimceylan/kreatix-mcp`, then `grok plugin install kreatix`. The plugin adds the server (sign in on first use) and the three skills.
- **Cursor plugin**: the same plugin is in [.cursor-plugin](.cursor-plugin/plugin.json): the server plus the three skills.
- **OpenClaw**: `openclaw mcp add kreatix --url https://api.kreatix.cc/mcp --transport streamable-http --auth oauth`.

Each connected app gets a key named after it in Settings > AI agent; delete it there to cut the app off.

Step-by-step guides for each agent and platform: [kreatix.cc/ai-agents](https://kreatix.cc/ai-agents/), for example [Claude](https://kreatix.cc/ai-agents/claude/), [ChatGPT](https://kreatix.cc/ai-agents/chatgpt/), [Claude Code](https://kreatix.cc/ai-agents/claude-code/), [Cursor](https://kreatix.cc/ai-agents/cursor/), [Codex](https://kreatix.cc/ai-agents/codex/), [Grok](https://kreatix.cc/ai-agents/grok/) and [OpenClaw](https://kreatix.cc/ai-agents/openclaw/). In Turkish: [Claude](https://kreatix.cc/tr/yapay-zeka-ajani/claude/), [ChatGPT](https://kreatix.cc/tr/yapay-zeka-ajani/chatgpt/).

## Get a key

For apps without sign-in, or when you would rather paste a key:

1. Sign up at [kreatix.cc](https://kreatix.cc) and connect your pages.
2. Open Settings, then AI agent ([kreatix.cc/settings/agent](https://kreatix.cc/settings/agent)) and create a key. It is shown once.
3. Delete the key there at any time and it stops working at once.

Scheduling through an agent needs a paid plan or a running trial, the same as scheduling in the app. It costs nothing extra.

## Connect with a key

**Claude** (claude.ai and Claude Desktop): Customize > Connectors > Add > Add custom connector. Paste the address with your key, press Continue, choose No sign-in under Authentication, then Add:

```
https://api.kreatix.cc/mcp/YOUR_KEY
```

**ChatGPT**: open chatgpt.com/plugins, press + and choose Add custom MCP server. Paste the same address with your key, choose No authentication, then create and install the plugin.

**Grok**: open grok.com/connectors and choose New Connector, Custom. Paste the same address with your key.

**Claude Code**:

```bash
claude mcp add --transport http --scope user kreatix https://api.kreatix.cc/mcp --header "Authorization: Bearer YOUR_KEY"
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "kreatix": {
      "url": "https://api.kreatix.cc/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "inputs": [
    { "type": "promptString", "id": "kreatix-key", "description": "Kreatix agent key", "password": true }
  ],
  "servers": {
    "kreatix": {
      "type": "http",
      "url": "https://api.kreatix.cc/mcp",
      "headers": { "Authorization": "Bearer ${input:kreatix-key}" }
    }
  }
}
```

**Codex** (`~/.codex/config.toml`):

```toml
[mcp_servers.kreatix]
url = "https://api.kreatix.cc/mcp"
http_headers = { "Authorization" = "Bearer YOUR_KEY" }
```

**Cline**: see [llms-install.md](llms-install.md).

Other apps that speak MCP over HTTP can use the same address, with the key in a Bearer header or inside the address.

## Tools

| Tool | What it does |
|---|---|
| `list_channels` | Your connected pages, with followers and groups. |
| `list_groups` | Your page groups: one request reaches a whole brand. |
| `create_upload_link` | A page where you add a video or picture that is only in the chat or on your phone, with no sign-in. |
| `list_media` | The files in your Kreatix, with the pages that already have each video. |
| `schedule_post` | A video, a picture, a carousel or a text post on the pages you name, now or later. |
| `list_posts` | What is planned and what went out. |
| `reschedule_post` | Move a planned post to another time. |
| `cancel_post` | Cancel a planned post. |
| `get_stats` | Views, followers and follower change for a period. |
| `get_post` | One post in full: its status, link and latest numbers, or why it failed and what to do. |
| `get_best_times` | The hours a page's own posts got the most likes and comments, with the next such time. |
| `list_automations` | Your comment-to-DM automations and what each one sent. |
| `set_automation` | Switch a comment-to-DM automation on or off. |

The file is a video or picture already in Kreatix (a `media_url` from `list_media` or `list_posts`, a file you add on the page `create_upload_link` gives, or an upload through `POST /api/v1/media/presign`), a public direct link to a file (.mp4, .mov, .m4v, .webm, .jpg, .png or .webp, up to 200 MB; a Google Drive or Dropbox share link of one file works), or a link to one of your own TikTok videos. YouTube, Instagram and Facebook post links are not imported. A text post needs no file, on every network but Instagram, TikTok, YouTube and Pinterest.

## REST API

The same tools over plain HTTPS, for scripts and for the HTTP step in n8n, Make or Zapier. The base address is `https://api.kreatix.cc/api/v1`, with your agent key as `Authorization: Bearer kx_live_...`.

| Method and path | What it does |
|---|---|
| `GET /me` | Who the key acts as. |
| `GET /channels` | Your connected accounts and channels. |
| `GET /groups` | Your groups. |
| `GET /posts` | Planned and published posts. |
| `POST /posts` | Schedule a post, or publish it now. |
| `PATCH /posts/{id}` | Move a planned post. |
| `DELETE /posts/{id}` | Cancel a planned post. |
| `GET /stats` | Views and followers for a period. |
| `POST /media/presign`, `POST /media/confirm` | Upload your own video file (up to 500 MB), then use its `media_url` in `POST /posts`. |

Add `?dry_run=1` to `POST /posts` and Kreatix checks the request and answers what it would do, without posting anything:

```bash
curl -s -X POST "https://api.kreatix.cc/api/v1/posts?dry_run=1" \
  -H "Authorization: Bearer $KREATIX_KEY" \
  -H "Content-Type: application/json" \
  -d '{"group_id": 12, "caption": "New episode is out", "media_url": "https://www.tiktok.com/@yourname/video/7431000000000000000", "publish_at": "2026-12-10T18:00:00+00:00"}'
```

The full schema is in [openapi.json](https://api.kreatix.cc/api/v1/openapi.json) (OpenAPI 3.1) and the reference is on [kreatix.cc/docs](https://kreatix.cc/docs#rest). An unknown field is named back in the error, so a typo never passes silently.

## Ask in plain words

- "Post this TikTok link to all my Instagram pages tomorrow at 18:00."
- "Which page got the most views this week?"
- "Move tonight's posts on my brand group to 21:00."

## What keeps your pages safe

- Kreatix tells the agent to confirm the pages, the caption and the time with you before it schedules.
- A key can post only so many times an hour, so an agent stuck in a loop cannot flood your pages.
- The agent has the 13 tools above and nothing more. It cannot delete pages, read messages or change your account.

## Skill file

[`skills/kreatix/SKILL.md`](skills/kreatix/SKILL.md) is a skill for OpenClaw and other agents that read SKILL.md files. It calls the same server with curl. It is on ClawHub: `openclaw skills install @abrahimceylan/kreatix`.

## Links

- Setup page and guides: [kreatix.cc/ai-agents](https://kreatix.cc/ai-agents/)
- REST API reference: [kreatix.cc/docs](https://kreatix.cc/docs#rest)
- Compared with other schedulers: [Postiz](https://kreatix.cc/vs/postiz/), [Buffer](https://kreatix.cc/vs/buffer/), [Later](https://kreatix.cc/vs/later/), [Hootsuite](https://kreatix.cc/vs/hootsuite/), [Sprout Social](https://kreatix.cc/vs/sprout/)
- Website: [kreatix.cc](https://kreatix.cc)
- Support: support@kreatix.cc
