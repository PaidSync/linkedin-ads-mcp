# LinkedIn Ads MCP server for Claude, ChatGPT, Cursor and Codex (hosted by PaidSync)

Put LinkedIn Campaign Manager in the chat where you already work. Ask which job titles and companies your budget reaches, size an audience, or draft the next campaign, from Claude, Codex, Cursor or another MCP client. ChatGPT reads the results.

- **Address:** `https://mcp.paidsync.ai/mcp/linkedin-ads`
- **Tools:** 38 for LinkedIn: 18 read, 17 change, 3 for the connection. [docs/tools.md](./docs/tools.md) has a line on every one.
- **Sign-in:** OAuth in the browser. You register no developer app at LinkedIn and host nothing.
- **Cost:** it starts with a free plan, no card ([pricing](https://paidsync.ai/pricing)).

LinkedIn is the only platform on this address. B2B teams that compare it with Google Ads or GA4 in the same chat should add the main address, `https://mcp.paidsync.ai/mcp`, in its place; it covers 14 platforms with 770+ tools and is documented in [paidsync-mcp](https://github.com/PaidSync/paidsync-mcp). Your PaidSync account works on either. PaidSync is a third party, independent of LinkedIn.

## Prompts to try

1. "Show LinkedIn spend, clicks, conversions and cost per lead by campaign for the last 30 days." (`get_linkedin_performance`)
2. "Break down last month's LinkedIn spend by job title and by company." (`get_linkedin_performance_by_dimension`)
3. "Which seniorities and industries convert cheapest? Rank them." (`get_linkedin_performance_by_dimension`)
4. "How big is an audience of VP Marketing titles at software companies in Germany?" (`search_linkedin_targeting_entities`, `get_linkedin_audience_size`)
5. "Draft a Sponsored Content campaign for our webinar with a $150 daily budget, for marketing directors in Germany. Keep it as a draft." (`search_linkedin_targeting_entities`, `create_linkedin_campaign_group`, `create_linkedin_campaign`)

Ten prompts to paste, these included: [examples/prompts.md](./examples/prompts.md).

## What it can do

- **Read.** Results of campaigns and ads, breakdowns by job title, company, seniority, industry, country and region, audience size, forecasts, targeting, conversion rules, matched audiences, company Page posts and statistics, and lead gen form setup.
- **Change.** Budgets, bids, targeting, dates and status on campaigns and campaign groups, and the intro text, button or status of ads.
- **Create.** Campaign groups, campaigns, single image, video and text ads, ads from an existing post, conversion rules and lead gen forms.
- **Accounts.** `list_linkedin_ad_accounts` shows the ad accounts your login can open and `set_linkedin_ad_account` picks one.

## Limits

- Your LinkedIn member needs a role on the ad account. Viewer gets reports; changes need Campaign Manager or Account Manager.
- It counts form leads in the results but cannot read the leads themselves (names and emails).
- New campaigns and ads start as drafts, which never serve and never spend, unless you ask for another status.
- Campaigns need targeting set when they are created. LinkedIn Audience Network and audience expansion are off on new campaigns unless you ask for them.
- New ads can be single image, video or text only.
- An ad's headline, image or video cannot be changed once the ad exists, and neither can the destination of a single image ad; that is LinkedIn's rule. Build a new ad instead.
- Company Page statistics need the Page role Administrator. Page posts need Administrator, Content Admin or Sponsored Content Poster.
- The uploads run without a preview.
- Campaigns and campaign groups can be archived (`update_linkedin_campaign`, `update_linkedin_campaign_group`), not deleted.

## Checks before changes

What happens on the server before LinkedIn receives a change. An explicit request for a live campaign is carried out.

- **First a preview.** `dry_run` is on by default in 14 of the 17 change tools: they show what LinkedIn would receive and stop. A call with `dry_run` set to false applies it. The three that work at once are the uploads (`upload_linkedin_image`, `upload_linkedin_video`, `create_linkedin_image_upload_url`).
- **Then a confirmation** for the switch: without `confirm_destructive` the server refuses to pause or enable a campaign.
- **Drafts.** What you create waits as a draft unless you name another status.
- **A second look in your client.** Set Claude, Cursor or Codex to ask before tools that write.
- **Stored access.** The LinkedIn token is encrypted, held in Google Cloud in the United States, and removed when you disconnect.

## Set up

```
https://mcp.paidsync.ai/mcp/linkedin-ads
```

Any client that speaks Streamable HTTP and OAuth can use the address as it is. You sign in to PaidSync once per client. No account yet? Continue with Google, or register with an email at [paidsync.ai/signup](https://paidsync.ai/signup).

**Claude on the web and in the desktop app.** Under Customize, Connectors, press `+` and pick Add custom connector. Paste the LinkedIn address, leave the method on OAuth, then connect and approve. In a company workspace an Owner adds the connector, and each member connects with their own login. A free Claude account is limited to one custom connector ([Claude's help page](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)). For every platform at once there is the [directory entry](https://claude.ai/directory/connectors/paidsync-mcpp), and for ready-made LinkedIn work the plugin [LinkedIn Ads Skills by PaidSync.ai](https://claude.com/marketplace/plugins/linkedin-ads-skills-by-paidsync-ai).

**ChatGPT.** For reports, add the address on the web as a [custom MCP server](https://developers.openai.com/api/docs/guides/custom-mcp-server): ChatGPT then has 21 LinkedIn tools, none of which changes anything. To edit campaigns there, install [PaidSync's app](https://chatgpt.com/plugins/plugin_asdk_app_6a2da571f8f88191a20309aa4d11fdfc) from the Plugins page instead (developer: Advanced Technology Labs LLC, PaidSync's operator). It has LinkedIn change tools.

**Claude Code.** Run this in your project folder, or with `--scope user` for every folder, and finish the sign-in under `/mcp`:

```bash
claude mcp add --transport http paidsync-linkedin-ads https://mcp.paidsync.ai/mcp/linkedin-ads
```

**Plugin for Claude Code.** `/plugin install paidsync-linkedin-ads --marketplace PaidSync/linkedin-ads-mcp` does the same in one step. Leave it if you use the LinkedIn Ads Skills plugin, which carries its own connection.

**Cursor.** The entry for `~/.cursor/mcp.json`, or for `.cursor/mcp.json` when only one project needs it. You sign in from Customize; older versions have Settings, MCP:

```json
{
  "mcpServers": {
    "paidsync-linkedin-ads": { "url": "https://mcp.paidsync.ai/mcp/linkedin-ads" }
  }
}
```

**Codex.** Save this in `~/.codex/config.toml`, then sign in with `codex mcp login paidsync-linkedin-ads`. `writes` means reports run freely and changes wait for your yes:

```toml
[mcp_servers.paidsync-linkedin-ads]
url = "https://mcp.paidsync.ai/mcp/linkedin-ads"
default_tools_approval_mode = "writes"
```

**Gemini CLI.** Run `gemini extensions install https://github.com/PaidSync/linkedin-ads-mcp`, and in a session `/mcp auth paidsync-linkedin-ads`.

**Then connect the ad account.** "Connect my LinkedIn Ads" returns a link to LinkedIn's sign-in page. Your LinkedIn member decides what is reachable: [the roles are explained here](https://github.com/PaidSync/paidsync-mcp/blob/main/docs/connect-platforms.md). Then try "List my LinkedIn ad accounts".

Config files for these apps, Devin and Windsurf: [examples](./examples). If an agent does the setup, give it [llms-install.md](./llms-install.md). For trouble with sign-in or roles there is [docs/troubleshooting.md](./docs/troubleshooting.md).

## Ask this repository

An assistant can use these pages as a tool before anybody has a LinkedIn login at hand. The [help server](./help-server/server.mjs) runs on your computer and tells it which tool breaks results down by seniority, which role an edit needs, or what LinkedIn does not allow. It is a reader of this repository and no more: it cannot open Campaign Manager. Clone the repository, have Node.js 20 or newer, and run:

```bash
claude mcp add linkedin-ads-help -- node "$PWD/help-server/server.mjs"
```

Prefer a container? Build the [Dockerfile](./Dockerfile).

## Does LinkedIn have its own ads MCP server?

We found none: not in LinkedIn's Marketing API documentation or change log when we checked in September 2026, and not in a web search on 1 January 2027. Check LinkedIn's developer documentation for anything newer. PaidSync's server uses the LinkedIn Marketing API.

## Questions

### Which LinkedIn Ads MCP server should I use?

Write down what you do in Campaign Manager in a normal week, then look for three things in a server's tool list: can it create campaigns or only report, does it preview a change, and does it reach your other channels.

### Do I need a LinkedIn developer app or Marketing API access?

Neither. You approve access on LinkedIn's page, and PaidSync uses its own app for the API.

## Sources and help

The 38 tools were counted on 1 January 2027 ([full list](./docs/tools.md)). When your client shows something else, trust the client.

Setup guides: [Cursor](https://paidsync.ai/connect/ads-to-cursor), [Codex](https://paidsync.ai/connect/ads-to-codex). Product page: [paidsync.ai/linkedin-ads-mcp](https://paidsync.ai/linkedin-ads-mcp).

Questions about a tool belong in [an issue](../../issues/new); [CONTRIBUTING.md](./CONTRIBUTING.md) says what helps us find the call. Leave out keys and lead data. Anything about your account: support@paidsync.ai.

The [MIT licence](./LICENSE) is for these files. The code of the hosted server stays with PaidSync.
