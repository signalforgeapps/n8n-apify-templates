# SignalForge n8n Workflow Templates for Apify

Free, open-source, import-ready **n8n** workflow templates that connect directly to [SignalForge's public Apify Actors](https://apify.com/signalforge_io) over the official Apify API.

## Included Workflows

| Workflow | File | Apify Actor(s) Used | Schedule |
|---|---|---|---|
| **Weekly 3-in-1 Client Site Audit** (llms.txt + Email + WCAG 2.2 -> Slack / Sheets) | [`workflows/apify-weekly-client-audit-n8n.json`](workflows/apify-weekly-client-audit-n8n.json) | [llms.txt & GEO Auditor](https://apify.com/signalforge_io/llms-txt-geo-auditor-generator), [Email Deliverability Grader](https://apify.com/signalforge_io/email-deliverability-grader), [WCAG 2.2 Accessibility Auditor](https://apify.com/signalforge_io/wcag-ada-accessibility-auditor) | Weekly (Monday 08:00) |
| **Daily EU TED Public Tenders Monitor** (CPV/Country alerts -> Slack) | [`workflows/eu-ted-tenders-monitor-n8n.json`](workflows/eu-ted-tenders-monitor-n8n.json) | [EU TED Public Tenders API](https://apify.com/signalforge_io/eu-ted-public-tenders-api) | Daily (07:30) |
| **Daily Multi-ATS Job Monitor** (Greenhouse, Lever, Ashby & Comeet -> Slack) | [`workflows/multi-ats-jobs-monitor-n8n.json`](workflows/multi-ats-jobs-monitor-n8n.json) | [Career Site Jobs API](https://apify.com/signalforge_io/comeet-tech-jobs-api) | Daily (08:00) |

## Quick Start (2 Minutes)

1. Download any `.json` file from `workflows/` (or directly from [signalforgeapps.com/templates/](https://signalforgeapps.com/templates/)).
2. In n8n, open **Workflows → Import from File** and select the JSON file.
3. Set two environment variables in your n8n instance:
   - `APIFY_API_TOKEN` — from [Apify Console → Settings → Integrations](https://console.apify.com/settings/integrations)
   - `SLACK_WEBHOOK_URL` — any Slack Incoming Webhook (or swap the final node for Google Sheets, Email, or HubSpot)
4. Edit the input list (client domains, CPV codes, or target career pages) and click **Test workflow**.

## Links

- Live interactive audit tools (free): https://signalforgeapps.com/tools/
- Agency bulk audits & monitoring: https://signalforgeapps.com/agencies/
- Developer APIs & documentation: https://signalforgeapps.com/apis/
- Apify Store profile: https://apify.com/signalforge_io
- Support: support@signalforgeapps.com

## License

MIT — see [LICENSE](LICENSE).
