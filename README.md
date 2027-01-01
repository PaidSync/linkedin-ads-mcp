# LinkedIn Ads MCP server for Claude, ChatGPT, Cursor and Codex (hosted by PaidSync)

Connect LinkedIn Campaign Manager to Claude, ChatGPT, Cursor, Codex or any MCP client. The assistant reads your results and makes the changes you ask for.

- **Address:** `https://mcp.paidsync.ai/mcp/linkedin-ads`
- **Tools:** 38 LinkedIn tools (18 read, 17 change, 3 for the connection). Each one is described in [docs/tools.md](./docs/tools.md).
- **Setup:** sign in with OAuth, no LinkedIn developer app and nothing to host.
- **Plans:** a free plan, no card ([pricing](https://paidsync.ai/pricing)).

LinkedIn is the only platform on this address. B2B teams that compare it with Google Ads or GA4 in the same chat should add the main address, `https://mcp.paidsync.ai/mcp`, in its place; it covers 14 platforms with 770+ tools and is documented in [paidsync-mcp](https://github.com/PaidSync/paidsync-mcp). Your PaidSync account works on either. PaidSync is a third party, independent of LinkedIn.

## Prompts to try

1. "Show LinkedIn spend, clicks, conversions and cost per lead by campaign for the last 30 days." (`get_linkedin_performance`)
2. "Break down last month's LinkedIn spend by job title and by company." (`get_linkedin_performance_by_dimension`)
3. "Which seniorities and industries convert cheapest? Rank them." (`get_linkedin_performance_by_dimension`)
4. "How big is an audience of VP Marketing titles at software companies in Germany?" (`search_linkedin_targeting_entities`, `get_linkedin_audience_size`)
5. "Draft a Sponsored Content campaign for our webinar with a $150 daily budget, for marketing directors in Germany. Keep it as a draft." (`search_linkedin_targeting_entities`, `create_linkedin_campaign_group`, `create_linkedin_campaign`)

More in [examples/prompts.md](./examples/prompts.md).

## What it can do

- **Read.** Campaign and ad results, breakdowns by job title, company, seniority, industry, country and region, audience size, forecasts, targeting, conversion rules, matched audiences, company Page posts and statistics, and lead gen form setup.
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
- Uploading an image or video has no preview.
- Campaigns and campaign groups can be archived (`update_linkedin_campaign`, `update_linkedin_campaign_group`), not deleted.

## Checks before changes

What happens on the server before LinkedIn receives a change. An explicit request for a live campaign is carried out.

- **Preview first.** 14 of the 17 change tools return a preview by default (`dry_run`) and change nothing until a second, explicit call. The three upload tools (`upload_linkedin_image`, `upload_linkedin_video`, `create_linkedin_image_upload_url`) have none.
- **Confirmation.** Pausing and enabling a campaign also refuse to run without `confirm_destructive`.
- **Safe starting state.** New campaigns and ads start as drafts unless you ask for another status.
- **A second look in your client.** Set Claude, Cursor or Codex to ask before tools that write.
- **Stored access.** The LinkedIn token is encrypted, held in Google Cloud in the United States, and removed when you disconnect.

## Set up

```
https://mcp.paidsync.ai/mcp/linkedin-ads
```

Any client that speaks Streamable HTTP and OAuth can use the address as it is. You sign in to PaidSync once per client. No account yet? Continue with Google, or register with an email at [paidsync.ai/signup](https://paidsync.ai/signup).

**Claude (claude.ai and Claude Desktop).** Open Customize, then Connectors, click `+`, choose Add custom connector and paste the address. Keep OAuth as the sign-in method, click Connect and press Approve. Company workspaces: an Owner adds the connector, then each member connects with their own login. A free Claude account is limited to one custom connector ([Claude's help page](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)). Prefer everything in one place? Use the [directory entry](https://claude.ai/directory/connectors/paidsync-mcpp). Ready-made LinkedIn skills: [LinkedIn Ads Skills by PaidSync.ai](https://claude.com/marketplace/plugins/linkedin-ads-skills-by-paidsync-ai).

**ChatGPT.** In ChatGPT this address lists 21 tools, and none of them changes anything in the account. The listed app has LinkedIn change tools, so use it if you want to edit campaigns from ChatGPT. Get [the app](https://chatgpt.com/plugins/plugin_asdk_app_6a2da571f8f88191a20309aa4d11fdfc) from ChatGPT's Plugins page (developer: Advanced Technology Labs LLC, PaidSync's operator). For reports only, this address can be added as a [custom MCP server](https://developers.openai.com/api/docs/guides/custom-mcp-server) on the web.

**Claude Code.** Run this in your project folder, or with `--scope user` for every folder, and finish the sign-in under `/mcp`:

```bash
claude mcp add --transport http paidsync-linkedin-ads https://mcp.paidsync.ai/mcp/linkedin-ads
```

**Cursor.** Put this in `.cursor/mcp.json` (one project) or `~/.cursor/mcp.json` (all projects), then sign in from Customize, or from Settings, MCP in older versions:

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

**Then connect the ad account.** "Connect my LinkedIn Ads" returns a link to LinkedIn's sign-in page. Your LinkedIn member decides what is reachable: [the roles are explained here](https://github.com/PaidSync/paidsync-mcp/blob/main/docs/connect-platforms.md). Then try "List my LinkedIn ad accounts".

Ready-made files, Devin and Windsurf included, are in [examples](./examples). An AI agent can follow [llms-install.md](./llms-install.md). Common sign-in and role problems are covered in [TROUBLESHOOTING.md](https://github.com/PaidSync/paidsync-mcp/blob/main/TROUBLESHOOTING.md).

## Does LinkedIn have its own ads MCP server?

We found none: not in LinkedIn's Marketing API documentation or change log when we checked in September 2026, and not in a web search on 1 January 2027. Check LinkedIn's developer documentation for anything newer. PaidSync's server uses the LinkedIn Marketing API.

## Questions

### Which LinkedIn Ads MCP server should I use?

It depends on the job. Check whether a server can only report or can also create campaigns, whether it previews changes, and whether it covers your other channels. Compare the tool lists against the tasks you run.

### Do I need a LinkedIn developer app or Marketing API access?

No. You sign in on LinkedIn's own screen. There is no app to create and no token to paste.

## Sources and help

The 38 tools were counted on 1 January 2027 ([full list](./docs/tools.md)). When your client shows something else, trust the client.

Setup guides: [Cursor](https://paidsync.ai/connect/ads-to-cursor), [Codex](https://paidsync.ai/connect/ads-to-codex). Product page: [paidsync.ai/linkedin-ads-mcp](https://paidsync.ai/linkedin-ads-mcp).

Questions about a tool belong in [an issue](../../issues/new); [CONTRIBUTING.md](./CONTRIBUTING.md) says what helps us find the call. Leave out keys and lead data. Anything about your account: support@paidsync.ai.

Contents of this repository: MIT, see [LICENSE](./LICENSE). The server is hosted by PaidSync and its source is not published here.
