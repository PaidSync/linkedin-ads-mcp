# LinkedIn Ads MCP troubleshooting

## My ad account does not come up

LinkedIn shows an account only to members with a role on it. Ask an Account Manager of that account to add you in Campaign Manager, then ask the assistant to "List my LinkedIn ad accounts" again.

## Reports work, edits do not

Viewer is a reporting role. To create or change campaigns you need Campaign Manager or Account Manager on the ad account. In ChatGPT this address has no change tools for anybody.

## The campaign I created does not spend

It is a draft, which is how campaigns and ads start here. A draft never serves. Ask for a preview of turning it on, check budget and dates, and confirm.

## It wants targeting before it creates a campaign

LinkedIn campaigns need an audience from the start. Name at least a location, and add titles, industries or seniorities. "How big is this audience?" runs `get_linkedin_audience_size` first.

## Where are the names and emails of my leads?

Not here. The reports count form leads, and `list_linkedin_lead_forms` lists the forms. Download the leads in Campaign Manager.

## The ad's headline or picture stays the same

LinkedIn does not allow changing the headline, image or video of an existing ad, or the destination of a single image ad. Create a new ad and pause the old one. Intro text and button can be edited where LinkedIn allows it.

## The image or video does not upload

`upload_linkedin_image` and `upload_linkedin_video` need a public link, and a video may have up to 200 MB. For an image on your computer, `create_linkedin_image_upload_url` gives a one-time upload link.

## Company Page numbers are refused

Page statistics need the role Administrator on the Page. To list its posts, Content Admin or Sponsored Content Poster is enough too.

## The app lists nothing, or asks me to sign in again

- Claude Code: `/mcp`, choose `paidsync-linkedin-ads`.
- Codex: `codex mcp login paidsync-linkedin-ads`.
- Gemini CLI: `/mcp auth paidsync-linkedin-ads`.
- Claude: the connector's page under Customize. Cursor: Customize.

Still a loop? The browser may hold another PaidSync login; leave it at [paidsync.ai](https://paidsync.ai) and try once more. Company firewalls need `mcp.paidsync.ai` and `api.paidsync.ai` open for HTTPS.

## Anything else

Describe it in an issue, without lead data ([how](../CONTRIBUTING.md)), or write to support@paidsync.ai.
