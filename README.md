# n8n Lead Qualifier Workflow

An n8n workflow that qualifies inbound leads from a contact form, drafts a personalised reply in your voice, and logs everything to Google Sheets for review.

Built originally for a sole-practitioner architect's lead pipeline.

---

## What it does

1. Receives a webhook POST from your contact form
2. Optionally enriches the lead with a SerpAPI web search
3. Sends the lead to an LLM (Claude or DeepSeek) to assign a tier: `high`, `mid`, or `low`
4. Drafts a personalised reply email in your voice (skipped for low-tier leads to save API credits)
5. Appends a row to Google Sheets with all lead data, the qualifying analysis, and the draft reply
6. Returns a 200 JSON response to the form

---

## Prerequisites

- [n8n](https://n8n.io/) (self-hosted or cloud)
- An Anthropic API key (for Claude) **or** a DeepSeek API key
- A Google Sheets spreadsheet with a tab named `Leads`
- Google Sheets credentials configured in n8n (OAuth2 or Service Account)
- Optional: a SerpAPI key for lead enrichment

---

## Setup

### 1. Import the workflow

In n8n: **Workflows → Import from file** → select `Lead Qualifier - Generic.json`

### 2. Configure credentials

Create the following credentials in n8n (**Settings → Credentials**):

| Credential name | Type | Value |
|---|---|---|
| `Claude API` | Header Auth | Header: `x-api-key` = your Anthropic key |
| `DeepSeek API` *(optional)* | Header Auth | Header: `Authorization` = `Bearer your-key` |
| `Google Sheets account` | Google Sheets OAuth2 | Follow n8n OAuth2 setup |

Then open the two **LLM nodes** (`LLM: Qualify Lead` and `LLM: Draft Reply`) and select your credential.

### 3. Set your Google Sheet ID

Open the **Google Sheets: Append Lead** node. Replace `REPLACE_WITH_YOUR_SHEET_ID` with the ID from your sheet URL:

```
https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID_IS_HERE/edit
```

Your sheet must have a tab named `Leads` with these column headers in Row 1:

```
timestamp | lead_name | lead_email | lead_phone | project_type | location | budget_range | original_message | source | tier | urgency | budget_signal | qualifying_notes | red_flags | draft_reply | status | reviewer_decision | sent_at | notes
```

### 4. Customise the qualifying prompt

Open **Code: Build Qualifying Payload** and edit `QUALIFYING_SYSTEM_PROMPT`. Replace all `[PLACEHOLDER]` values with your business specifics:

- `[YOUR_BUSINESS_NAME]` — your practice or company name
- Tier HIGH/MID/LOW criteria — define what a good, average, and poor-fit lead looks like for you
- Red flags — add signals that indicate a low-quality or time-wasting enquiry

### 5. Customise the reply prompt

Open **Code: Parse Qualifying + Prep Draft** and edit `RESPONSE_SYSTEM_PROMPT`. Replace all `[PLACEHOLDER]` values:

- `[YOUR_NAME]`, `[YOUR_CREDENTIALS]`, `[YOUR_CITY]`, `[YOUR_FIRST_NAME]`
- `[YOUR_TITLE]` — how you sign off
- `[X]-minute discovery call` — your preferred call length
- `[RELEVANT_PROFESSIONAL_DIRECTORY]` — where to redirect low-tier leads
- Tone and voice instructions — describe how you write

### 6. Optional: enable SerpAPI enrichment

Open **Code: Setup** and paste your SerpAPI key into `SERPAPI_KEY`. Also update the search query in **Enrich: SerpAPI Lookup** to append your business type (e.g. `architect`, `consultant`, `designer`).

Leave `SERPAPI_KEY` empty to skip enrichment entirely — the workflow handles this gracefully.

### 7. Activate

Toggle the workflow to **Active**. Your webhook URL will be:

```
https://your-n8n-instance.com/webhook/lead-qualifier
```

Point your contact form's POST action at this URL.

---

## Switching to DeepSeek

1. In **Code: Setup**, change `LLM_PROVIDER`, `LLM_URL`, and `LLM_MODEL`
2. In both LLM HTTP Request nodes, change the credential to `DeepSeek API`
3. Remove the `anthropic-version` header from both LLM nodes (optional — DeepSeek ignores it)

---

## Tier logic

| Tier | Draft generated | Sheet row written |
|---|---|---|
| `high` | Yes | Yes |
| `mid` | Yes | Yes |
| `low` | No (skipped) | Yes |
| `needs_review` | No | Yes |

Low-tier and spam leads are still logged to Sheets — no lead is ever silently dropped.

---

## License

MIT
