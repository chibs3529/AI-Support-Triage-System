# AI Support Triage System

An automated customer support triage pipeline built with n8n, Groq AI, Airtable, and Gmail. When a customer submits a support ticket, the system classifies it, drafts a reply, logs it to Airtable, and sends the right email — all without any manual work.

---

## What it does

- Customer fills out an HTML support form
- n8n receives the submission via webhook
- Groq AI (Llama 3.3 70B) reads the ticket and returns a category, urgency level, and suggested reply
- The ticket is logged to Airtable with all details
- If urgency is High — the support team gets an immediate Gmail alert
- If urgency is Low or Medium — the customer gets an auto-acknowledgement with the suggested reply

---

## Flow

```
HTML Form → n8n Webhook → Groq AI → Airtable → IF (urgency)
                                                  ├── High → Gmail alert to support team
                                                  └── Low/Medium → Confirmation email to customer
```

---

## Tools used

- **n8n** — workflow automation
- **Groq API** — AI classification and reply drafting (Llama 3.3 70B)
- **Airtable** — ticket logging and management
- **Gmail** — automated email alerts and customer responses
- **HTML/CSS/JavaScript** — customer-facing support form

---

## Airtable setup

Create a base called `Support Triage` with a table called `Tickets` and these fields:

| Field | Type |
|-------|------|
| Ticket ID | Single line text |
| Customer Name | Single line text |
| Customer Email | Email |
| Subject | Single line text |
| Message | Long text |
| Category | Single select: Billing, Technical, Order Issue, General Inquiry |
| Urgency | Single select: Low, Medium, High |
| Suggested Reply | Long text |
| Status | Single select: New, Replied, Closed |
| Date Received | Single line text |

---

## How to run it

1. Import `workflow.json` into your n8n instance
2. Set up credentials: Airtable Personal Access Token, Gmail OAuth2, Groq API key
3. Update the webhook URL in `support_form.html`
4. Publish the workflow
5. Open `support_form.html` in a browser and submit a test ticket

---

## Files

- `workflow.json` — n8n workflow export
- `support_form.html` — customer-facing HTML support form

---

## Author

Built by Jay (@jayonflow) — AI Automation Specialist
