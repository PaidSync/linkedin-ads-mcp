# LinkedIn Ads MCP server for Claude, ChatGPT, Cursor and Codex (hosted by PaidSync)

Connect LinkedIn Campaign Manager to Claude, ChatGPT, Cursor, Codex or any MCP client, and let the assistant read your results and make the changes you approve.
This repo documents PaidSync's hosted LinkedIn Ads MCP server: 34 LinkedIn tools (15 read, 17 write) on one address, `https://mcp.paidsync.ai/mcp`, with no LinkedIn developer app and nothing to host. Free for 100 tasks a month with no card. This repo holds the setup, configs and examples; the server source is not published here.

## Quickstart

The server address is the same for every client.

```
https://mcp.paidsync.ai/mcp
```

There is no API key in the address and nothing to install or host. Each client signs you in to PaidSync with OAuth the first time it calls the server. New to PaidSync? Signing in with Google creates the account; for email and password, sign up at [paidsync.ai/signup](https://paidsync.ai/signup) first.

### Claude (claude.ai and Claude Desktop)

1. Open [PaidSync in the Claude connector directory](https://claude.ai/directory/connectors/paidsync-mcpp) and click Connect. Or open Customize, then Connectors, click `+`, search `PaidSync` and click Connect.
2. Sign in to PaidSync and press Approve.
3. On a client with no directory, add a custom connector with the server address above instead. On a Team or Enterprise plan, an Owner adds it first under Organization settings, then Connectors.

### ChatGPT

1. The PaidSync app is listed in ChatGPT's directory. Open the [PaidSync listing in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a2da571f8f88191a20309aa4d11fdfc), or open Plugins in the ChatGPT sidebar and search `PaidSync`. The developer is Advanced Technology Labs LLC, the company that operates PaidSync.
2. Click Install plugin and sign in with your PaidSync login.
3. To add it as a custom MCP server instead, use ChatGPT on the web ([OpenAI's guide](https://developers.openai.com/api/docs/guides/custom-mcp-server)): open Plugins, select `+`, then Add custom MCP server. Enter a name and the server address above, choose OAuth, review the risk warning, select Create as a plugin, then install the plugin and start a new chat. Workspace permissions can restrict this.

In ChatGPT, PaidSync reports on LinkedIn. LinkedIn changes run from Claude and the other MCP clients.

### Claude Code

```bash
claude mcp add --transport http paidsync https://mcp.paidsync.ai/mcp
```

Then type `/mcp` inside a session, pick `paidsync` and sign in. Add `--scope user` to make it available in every project. To share it with a team, commit a `.mcp.json` at the repo root:

```json
{
  "mcpServers": {
    "paidsync": { "type": "http", "url": "https://mcp.paidsync.ai/mcp" }
  }
}
```

### Cursor

Add this to `.cursor/mcp.json` in your project, or `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "paidsync": { "url": "https://mcp.paidsync.ai/mcp" }
  }
}
```

Open Cursor Settings, then MCP, and sign in when Cursor asks. Windsurf takes the same entry with `serverUrl` in `~/.codeium/windsurf/mcp_config.json`.

### Codex

```bash
codex mcp add paidsync --url https://mcp.paidsync.ai/mcp
codex mcp login paidsync
```

The login opens a browser window for your PaidSync sign-in. The entry lands in `~/.codex/config.toml`, which the Codex CLI, the IDE extension and Codex in the ChatGPT desktop app all read. To have Codex ask before any PaidSync tool that is not read-only, add the last line below to the entry:

```toml
[mcp_servers.paidsync]
url = "https://mcp.paidsync.ai/mcp"
default_tools_approval_mode = "writes"
```

### Then connect your ad account

In any chat, ask "Connect my LinkedIn Ads". The assistant replies with a link to the platform's own sign-in screen, so PaidSync never sees that password. You can also connect from the PaidSync dashboard; both routes use the same PaidSync login.

Ready-made config files are in [`examples/`](./examples).

Setup trouble (sign-in loops, a missing account, 0 tools)? See [TROUBLESHOOTING.md](https://github.com/PaidSync/paidsync-mcp/blob/main/TROUBLESHOOTING.md). What each platform needs on its side (Google Ads, Meta, LinkedIn, GA4): [docs/connect-platforms.md](https://github.com/PaidSync/paidsync-mcp/blob/main/docs/connect-platforms.md).

## Five prompts to try

1. "Show LinkedIn spend, clicks, conversions and cost per lead by campaign for the last 30 days." (`get_linkedin_performance`)
2. "Break down last month's LinkedIn spend by job title and by company." (`get_linkedin_performance_by_dimension`)
3. "How big is an audience of VP Marketing titles at software companies in Germany?" (`search_linkedin_targeting_entities`, `get_linkedin_audience_size`)
4. "Draft a Sponsored Content campaign for our webinar with a $150 daily budget. Keep it as a draft." (`create_linkedin_campaign_group`, `create_linkedin_campaign`)
5. "Preview pausing the campaign with the highest cost per lead this month." (`pause_linkedin_campaign`)

More in [`examples/prompts.md`](./examples/prompts.md).

## What it can do

- **Read.** Campaign, creative and campaign group results, breakdowns by job title, company, seniority, industry, country and region, audience size, forecasts, targeting, conversions and lead gen form setup.
- **Change.** Budgets, bids, targeting and status on campaigns, campaign groups, ads and creatives.
- **Create.** Campaign groups, campaigns, Sponsored Content ads and creatives (image and video uploads), conversion rules and lead gen forms.
- **Other platforms.** The same connection reaches 14 platforms and 630+ tools, including Google Ads, Meta, TikTok and GA4. See [PaidSync/paidsync-mcp](https://github.com/PaidSync/paidsync-mcp).

## What it cannot do, or does differently

- It counts leads and cost per lead but does not read the leads themselves (names and emails) from lead gen forms.
- A new campaign starts as a draft, which never serves and never spends, until you choose paused or active.
- LinkedIn Audience Network and audience expansion are off on new campaigns unless you ask for them.
- In ChatGPT it reports on LinkedIn. Changes run from Claude and the other MCP clients.

## Checks before changes

These run on the PaidSync server, whatever client you use.

Checks vary by tool. Most campaign creates and updates preview first; some configuration and upload tools apply on the first call.

- **Dry run first.** Most campaign create and update tools return a preview by default (`dry_run`) and change nothing until a second, explicit call. Some Google Analytics, Tag Manager and upload tools have no dry run.
- **Confirmation for hard-to-undo moves.** On the campaign tools, pauses, enables, removals and budget changes refuse to run without `confirm_destructive`.
- **Safe starting state.** New Google Ads and Meta campaigns start paused, and new LinkedIn campaigns start as drafts, unless you ask for them live.
- **Your client's approval.** Claude, ChatGPT, Cursor and Codex can each ask before a tool call. Keep that on for tools that change your account. The server checks above are defaults, not locks, and the assistant can make a live change when you ask it to.
- **Approval cards and Undo** live in the PaidSync web workspace. Over MCP, the approval step is your client's own prompt.
- **Tokens.** Platform tokens are stored encrypted (AES-256-GCM) in Google Cloud in the United States and deleted when you disconnect.

## Is there an official LinkedIn Ads MCP server?

PaidSync found no LinkedIn-published ads MCP server in the Marketing API documentation or change log when it checked in September 2026, and a web search on 11 December 2026 found none either. PaidSync's server uses the Marketing API. Check LinkedIn's developer documentation for anything newer.

## FAQ

### How do I connect LinkedIn Ads to Claude?

Add PaidSync from the [Claude connector directory](https://claude.ai/directory/connectors/paidsync-mcpp) (or as a custom connector at `https://mcp.paidsync.ai/mcp`), sign in and press Approve. Then ask "Connect my LinkedIn Ads" and sign in on LinkedIn's own screen. Ask "List my LinkedIn ad accounts" to check it.

### Can ChatGPT manage my LinkedIn Ads?

ChatGPT can read LinkedIn results through PaidSync. To create or change LinkedIn campaigns, use Claude, Claude Code, Cursor or Codex with the same PaidSync login.

### What is the best MCP server for LinkedIn Ads?

It depends on the job. Check whether a server can only report or can also create campaigns, whether it previews changes, and whether it covers your other channels. Compare the tool lists against the tasks you actually run.

### Do I need a LinkedIn developer app or Marketing API access?

No. You sign in on LinkedIn's own screen. There is no app to create and no token to paste.

### Is it safe to let an AI change my ads?

You decide how much it can do. Your client (Claude, ChatGPT, Cursor, Codex) can ask before a tool call. On PaidSync, checks vary by tool: most campaign creates and updates preview as a dry run first, campaign pauses and removals need an explicit confirmation, and new Google Ads and Meta campaigns start paused (LinkedIn as drafts). Some configuration and upload tools apply on the first call. Sign-in to the ad platform happens on the platform's own screen, so PaidSync never sees that password, and you can disconnect at any time. PaidSync is a third party that stores the platform's access tokens (encrypted, United States), so weigh that the way you would any hosted ads tool.

## Where the numbers come from

- LinkedIn tools, 34 (15 read, 17 write): [paidsync.ai/linkedin-ads-mcp](https://paidsync.ai/linkedin-ads-mcp) and [paidsync.ai/capability-matrix.json](https://paidsync.ai/capability-matrix.json).
- 630+ tools across 14 platforms: tools that call an ad or analytics platform's API, from [paidsync.ai/capability-matrix.json](https://paidsync.ai/capability-matrix.json) (636 on 11 December 2026). The server's own catalog also holds account, helper and cross-platform tools, so `paidsync_context` lists more.

Checked on 11 December 2026. The catalog changes as tools ship. `paidsync_context` returns the live list, and it wins if this file disagrees.

More setup guides: [Claude Code](https://paidsync.ai/connect/google-ads-to-claude-code), [Cursor](https://paidsync.ai/connect/ads-to-cursor), [Codex](https://paidsync.ai/connect/ads-to-codex). Product page: [paidsync.ai/linkedin-ads-mcp](https://paidsync.ai/linkedin-ads-mcp).

## Get help

- Report a tool bug or ask for a tool: [open an issue](../../issues/new) (see [`CONTRIBUTING.md`](./CONTRIBUTING.md)). Never paste a token or customer data into an issue.
- Account questions: support@paidsync.ai
- Plans: [paidsync.ai/pricing](https://paidsync.ai/pricing)

This repository holds docs and client configs. The server itself is hosted by PaidSync, and its source is not published here.

## License

MIT for the contents of this repository. See [LICENSE](./LICENSE).
