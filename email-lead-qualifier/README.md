# AI Lead Qualifier — n8n Template

This workflow receives a lead via webhook POST, analyzes it with Claude Haiku (AI) and routes it automatically: HOT leads trigger an immediate email alert, WARM leads are added to a Google Sheet for follow-up, COLD leads are silently ignored.

**Nodes:** Webhook → Set (fields) → Basic LLM Chain (Claude Haiku) → Switch (HOT/WARM/COLD) → Gmail (HOT) or Google Sheets (WARM) → Respond to Webhook

---

## Requirements

- n8n (self-hosted or cloud)
- Anthropic account with API key (Claude Haiku)
- Google account with Gmail and Google Sheets enabled
- **Anthropic** credential created in n8n
- **Gmail OAuth2** credential created in n8n
- **Google Sheets OAuth2** credential created in n8n

---

## Setup

### 1. Create credentials in n8n

Go to n8n > Credentials:
- Create an **Anthropic** credential — name it exactly `Anthropic account`
- Create a **Gmail OAuth2** credential — name it exactly `Gmail OAuth2`
- Create a **Google Sheets OAuth2** credential — name it exactly `Google Sheets OAuth2`

### 2. Create your Google Sheet (WARM leads)

Create a Google Sheet with these columns in row 1:

| Column | Description |
|--------|-------------|
| `nom` | Prospect name |
| `email` | Prospect email |
| `entreprise` | Company name |
| `message` | Original message |
| `score` | WARM |
| `justification` | AI analysis |
| `date` | Reception date (ISO) |

### 3. Configure the workflow after import

- **"Anthropic Chat Model" node** → assign your Anthropic credential
- **"Gmail HOT Lead" node** → replace `VOTRE_EMAIL@example.com` with your email and assign your Gmail credential
- **"Google Sheets WARM Lead" node** → replace `VOTRE_SHEET_ID` with your Google Sheet ID and assign your Google Sheets credential

### 4. Webhook payload format

Send a POST request to the webhook URL with this JSON body:

```json
{
  "nom": "First Last",
  "email": "contact@company.com",
  "entreprise": "Company Name",
  "message": "The prospect's message"
}
```

### 5. Activate the workflow

Enable the workflow using the toggle in the top right.

---

## Qualification logic

- **HOT**: urgent need, budget confirmed, direct decision-maker, precise message → immediate email alert
- **WARM**: genuine interest but vague, no confirmed budget, non-decision-maker → added to Google Sheet
- **COLD**: vague message, no identifiable need → silently ignored

---

## Customization

- **Qualification criteria**: edit the prompt in the "Basic LLM Chain" node
- **HOT email**: edit the subject and body in the "Gmail HOT Lead" node (HTML)
- **Sheet columns**: adapt the mapping in the "Google Sheets WARM Lead" node
- **AI model**: replace `claude-haiku-4-5-20251001` with another Anthropic model in the "Anthropic Chat Model" node
