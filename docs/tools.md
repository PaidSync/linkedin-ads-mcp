# LinkedIn Ads tools

Address: `https://mcp.paidsync.ai/mcp/linkedin-ads`

38 tools: 18 read, 17 change something in LinkedIn Ads, 3 handle the connection to PaidSync. 14 of the 17 change tools show a preview first.

These are the tools of the live server on 1 January 2027. In ChatGPT you see 21 of them: the ones that read and the connection. If your client shows a different list, go with the client.

How to read the tables. A `read` tool leaves LinkedIn as it is. A `change` tool writes to Campaign Manager. A `connection` tool looks after the sign-in, the chosen ad account and problem reports to PaidSync. `yes` under Preview first: you see the planned change by default, and LinkedIn gets it only from a call that asks to apply.

## Connection and accounts

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `connect_platform` | connection |  | Gives you the link that connects LinkedIn Ads to PaidSync. |
| `linkedin_auth_status` | read |  | Shows whether LinkedIn is connected, with which login, and when the sign-in expires. |
| `set_linkedin_ad_account` | connection |  | Switches to one of your ad accounts. |
| `list_linkedin_ad_accounts` | read |  | Lists the ad accounts open to the LinkedIn logins you connected. |
| `paidsync_report_issue` | connection |  | Tells PaidSync about a problem in a few words. LinkedIn is not touched. |

## Reports

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `get_linkedin_performance` | read |  | Campaign results: spend, impressions, clicks, CTR, CPC and conversions, with website conversions and form leads apart. |
| `get_linkedin_performance_by_dimension` | read |  | Results by creative, campaign, company, job title, industry, seniority, country or region. |
| `get_linkedin_page_statistics` | read |  | A company Page's followers, page views and organic post totals. |
| `list_linkedin_page_posts` | read |  | A company Page's recent posts with their organic results. |

## Campaigns

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_linkedin_campaigns` | read |  | Lists campaigns with status, objective, budget and cost type. |
| `create_linkedin_campaign` | change | yes | Creates a campaign, as a draft by default. |
| `update_linkedin_campaign` | change | yes | Changes a campaign's name, status (archived and canceled included), dates, budget, bid or ad rotation. |
| `pause_linkedin_campaign` | change | yes | Pauses a campaign. |
| `enable_linkedin_campaign` | change | yes | Turns a campaign on. |
| `list_linkedin_campaign_groups` | read |  | Lists campaign groups. |
| `create_linkedin_campaign_group` | change | yes | Creates a campaign group. |
| `update_linkedin_campaign_group` | change | yes | Changes a campaign group's name, status, dates or total budget. |
| `get_linkedin_campaign_forecast` | read |  | LinkedIn's estimate of reach, clicks and spend for a campaign before it is made, with bid limits. |

## Ads and media

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_linkedin_creatives` | read |  | Lists ads with status, campaign, review status and the post behind each. |
| `list_linkedin_creatives_with_media` | read |  | Lists ads with links to their image or video thumbnail. |
| `get_linkedin_ad` | read |  | Reads one ad: text, headline, destination, button and review status. |
| `create_linkedin_ad` | change | yes | Creates a single image, video or text-only ad, as a draft by default. |
| `create_linkedin_creative` | change | yes | Turns an existing post into an ad, as a draft by default. |
| `update_linkedin_ad` | change | yes | Changes an ad's intro text, button, destination or internal name, where LinkedIn allows it. |
| `update_linkedin_creative` | change | yes | Changes an ad's status. |
| `upload_linkedin_image` | change | no | Uploads an image from a public link. |
| `upload_linkedin_video` | change | no | Uploads a video from a public link, up to 200 MB. |
| `create_linkedin_image_upload_url` | change | no | Returns a one-time link for uploading an image file that is not on a public address. |

## Targeting and audiences

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `get_linkedin_campaign_targeting` | read |  | Shows a campaign's targeting. |
| `update_linkedin_campaign_targeting` | change | yes | Changes a campaign's targeting. |
| `search_linkedin_targeting_entities` | read |  | Finds LinkedIn's ids for places, titles, industries and other targeting. |
| `get_linkedin_audience_size` | read |  | Counts how many members a set of targeting reaches. |
| `list_linkedin_audiences` | read |  | Lists the account's matched audiences with size and status. |

## Conversions

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_linkedin_conversions` | read |  | Lists conversion tracking rules. |
| `create_linkedin_conversion` | change | yes | Creates a conversion tracking rule. |
| `add_linkedin_campaign_conversions` | change | yes | Selects the conversions a campaign tracks. |

## Lead forms

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_linkedin_lead_forms` | read |  | Lists lead gen forms with status and question count; the leads cannot be read. |
| `create_linkedin_lead_form` | change | yes | Creates a lead gen form. |
