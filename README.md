# Mwangaza Solar — Customer Enquiry AI Agent (n8n)

An end-to-end automated customer enquiry workflow built with **n8n**, **Tally**, **Google Gemini**, **Google Sheets**, and **Gmail**. When a customer submits an enquiry via Tally, the AI Agent verifies company facts against an approved knowledge base, logs the enquiry with a live `Africa/Nairobi` timestamp, drafts a grounded reply, and triggers human-in-the-loop escalation for custom quotes or unlisted locations.

---

## Architecture Overview

```text
                                              ┌─► [If: Email contains @] ──► (true) ──► [Gmail: Customer Reply]
[Tally Form] ─► [Webhook] ─► [Edit Fields] ─► [AI Agent]
                                              └─► [If: needs_human_follow_up] ─► (true) ──► [Gmail: Sales Team Alert]
                                                  ▲
                       ┌──────────────────────────┼──────────────────────────┐
            [Google Gemini Model]   [Save_Customer_Enquiry]   [Search_Company_Information]   [Structured Output Parser]
```

### Key Components
* **Trigger (`Webhook` + `Tally`):** Captures incoming `POST` form submissions (`Full Name`, `Email`, `Phone`, `Location`, `Service_Interest`, `Customer Message`).
* **Data Normalization (`Edit Fields`):** Standardizes fields and parses Tally multiple-choice option IDs into clean readable text.
* **AI Agent (`Google Gemini` + `Structured Output Parser`):**
  * **`Search_Company_Information` (`Get Row(s)`):** Retrieves approved facts from `Mwangaza Company Information` so the agent never invents coverage areas or pricing.
  * **`Save_Customer_Enquiry` (`Append Row`):** Logs every valid enquiry into `Mwangaza Customer Enquiries` (`Enquiries` tab) with an AI-generated summary, status, and live Nairobi timestamp.
  * **Structured JSON Output:** Enforces `email_subject`, `email_body`, `enquiry_saved`, `short_summary`, and `needs_human_follow_up`.
* **Parallel Routing & Guardrails (`If` Nodes + `Gmail`):**
  * **Email Guardrail (`contains @`):** Safely skips sending if an email address is missing or invalid while still preserving the lead in Google Sheets.
  * **Human-in-the-Loop Escalation (`needs_human_follow_up == true`):** Alerts the Mwangaza sales team immediately when a customer asks about an unlisted town or custom quotation.

---

## Repository Contents
* [`mwangaza-customer-enquiry-agent.json`](./mwangaza-customer-enquiry-agent.json) — Exported n8n workflow ready to import.
* `01-n8n-workflow-canvas.png` — Complete published n8n workflow canvas.
* `02-tally-form-live.png` — Live Tally customer enquiry form.
* `03-google-sheets-enquiries-log.png` — Logged customer enquiries with AI summaries and timestamps.
* `04-google-sheets-knowledge-base.png` — Approved company information knowledge base.
* `05-test-standard-nairobi-email.png` — Automated reply for a standard Nairobi enquiry.
* `07-test-unlisted-area-customer-reply.png` — Grounded reply for an unlisted location (Kisumu) and custom quote request.
* `8-test-unlisted-area-human-escalation-alert.png` — Internal sales team escalation email.

---

## Screenshots & Test Results

### 1. Published n8n Workflow Canvas
![n8n Workflow Canvas](./01-n8n-workflow-canvas.png)

### 2. Live Tally Enquiry Form
![Tally Form](./02-tally-form-live.png)

### 3. Google Sheets — Enquiries Log & Knowledge Base
![Enquiries Log](./03-google-sheets-enquiries-log.png)
![Company Knowledge Base](./04-google-sheets-knowledge-base.png)

### 4. Test Case — Standard Nairobi Service Enquiry
![Standard Nairobi Reply](./05-test-standard-nairobi-email.png)

### 5. Test Case — Unlisted Area (Kisumu) & Human Escalation Alert
![Unlisted Area Customer Reply](./07-test-unlisted-area-customer-reply.png)
![Human Escalation Alert](./8-test-unlisted-area-human-escalation-alert.png)

---

## How to Import & Run
1. Download [`mwangaza-customer-enquiry-agent.json`](./mwangaza-customer-enquiry-agent.json).
2. In **n8n**, create a new workflow, click the top-right menu (`•••`) → **Import from File**, and select the JSON file.
3. Reconnect your **Google Gemini**, **Google Sheets**, and **Gmail** credentials.
4. Replace `YOUR_GOOGLE_SHEET_ID` in both Google Sheets tool nodes with your own spreadsheet ID and select the correct tabs.
5. Replace `YOUR_TALLY_WEBHOOK_PATH` with a unique webhook path, then configure the matching production webhook URL in Tally.
6. Set `YOUR_TEAM_NOTIFICATION_EMAIL` in the internal escalation Gmail node.
7. Reconnect your own Gemini, Google Sheets, and Gmail credentials, test with fictional customer data, and only then publish the workflow.

## Security & Configuration Notes

This repository is a reusable portfolio template, not a ready-connected deployment. The exported workflow has been set inactive and sanitised: credential references, instance-specific workflow identifiers, webhook IDs, the original spreadsheet ID, and the personal escalation email have been removed or replaced with placeholders. Configure your own credentials, spreadsheet, webhook path, and notification address before testing. Do not commit live credentials, private customer records, or production webhook URLs.
