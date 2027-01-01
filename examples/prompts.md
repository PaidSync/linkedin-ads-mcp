# LinkedIn Ads prompts

Paste these into Claude, Claude Code, Cursor, Codex or any MCP client once the LinkedIn Ads address of PaidSync is connected. In ChatGPT this address lists reports and few or no change tools.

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
Draft a Sponsored Content campaign for our webinar with a $150 daily budget, for marketing directors in Germany. Keep it as a draft.
```

Tools: `search_linkedin_targeting_entities`, `create_linkedin_campaign_group`, `create_linkedin_campaign`

## 6. Forecast

```
Forecast results for that campaign at $150 and $300 a day.
```

Tools: `get_linkedin_campaign_forecast`

## 7. Pause, previewed

```
Preview pausing the campaign with the highest cost per lead this month. Do not apply yet.
```

Tools: `get_linkedin_performance`, `pause_linkedin_campaign`

## 8. Conversions

```
List my conversion rules, then preview adding the demo request conversion to the webinar campaign.
```

Tools: `list_linkedin_conversions`, `add_linkedin_campaign_conversions`

## 9. Lead gen forms

```
List my lead gen forms with their status and number of questions.
```

Tools: `list_linkedin_lead_forms`

## 10. Pick an account

```
List my LinkedIn ad accounts and switch to the agency client account.
```

Tools: `list_linkedin_ad_accounts`, `set_linkedin_ad_account`

Every tool named here is described in [docs/tools.md](../docs/tools.md).
