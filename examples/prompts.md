# LinkedIn Ads prompts

Paste these into Claude, ChatGPT, Cursor, Codex or any MCP client once PaidSync is connected.

Most prompts below that change something preview first and wait for your confirmation. Checks vary by tool: some configuration and upload tools apply on the first call, so read the tool's notes before you approve.

## 1. Campaign results

```
Show LinkedIn spend, clicks, conversions and cost per lead by campaign for the last 30 days.
```

Tools: `get_linkedin_performance`

## 2. B2B breakdown

```
Break down last month's LinkedIn spend by job title and by company.
```

Tools: `get_linkedin_performance_by_dimension`

## 3. Who converts

```
Which seniorities and industries convert cheapest? Rank them.
```

Tools: `get_linkedin_performance_by_dimension`

## 4. Audience size

```
How big is an audience of VP Marketing titles at software companies in Germany?
```

Tools: `search_linkedin_targeting_entities`, `get_linkedin_audience_size`

## 5. Draft a campaign

```
Draft a Sponsored Content campaign for our webinar with a $150 daily budget. Keep it as a draft.
```

Tools: `create_linkedin_campaign_group`, `create_linkedin_campaign`

## 6. Forecast

```
Forecast results for that campaign at $150 and $300 a day.
```

Tools: `get_linkedin_campaign_forecast`

## 7. Pause, previewed

```
Preview pausing the campaign with the highest cost per lead this month. Do not apply yet.
```

Tools: `pause_linkedin_campaign`

## 8. Conversions

```
Which conversions are attached to my campaigns? Add the demo request conversion to the webinar campaign.
```

Tools: `list_linkedin_conversions`, `add_linkedin_campaign_conversions`

## 9. Lead gen forms

```
List my lead gen forms and which campaigns use them.
```

Tools: `list_linkedin_lead_forms`

## 10. Pick an account

```
List my LinkedIn ad accounts and switch to the agency client account.
```

Tools: `list_linkedin_ad_accounts`, `set_linkedin_ad_account`

Tool names come from the PaidSync tool pages on paidsync.ai. `paidsync_context` returns the live catalog.
