# AI Customer Support Email Triage System

<p align="center">
  <img src="https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/Google%20Gemini-AI%20Analysis-4285F4?style=for-the-badge" alt="Google Gemini">
  <img src="https://img.shields.io/badge/Gmail-Email%20Integration-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  <img src="https://img.shields.io/badge/Google%20Sheets-Ticket%20Logging-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets">
  <img src="https://img.shields.io/badge/Telegram-Urgent%20Alerts-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  <img src="https://img.shields.io/badge/License-MIT-success?style=for-the-badge" alt="MIT License">
</p>

An AI-assisted email triage workflow built with n8n and Google Gemini. It monitors an inbox, classifies incoming support messages, evaluates urgency and sentiment, logs ticket details in Google Sheets, and routes urgent messages to a Telegram alert.

The workflow also sends automated acknowledgement replies based on the priority branch. It is designed as a practical demonstration of AI-assisted support operations and conditional workflow routing.

## At a glance

| Area | Implementation |
|---|---|
| Workflow engine | n8n |
| Email ingestion and replies | Gmail |
| AI analysis | Google Gemini 2.5 Flash |
| Ticket log | Google Sheets |
| Urgent notifications | Telegram |
| Classification output | Category, priority, sentiment, summary, reply |

## The problem

Support inboxes can become difficult to manage when every message must be read, categorized, prioritized, acknowledged, and recorded manually. Urgent requests can be overlooked, and inconsistent logging makes follow-up harder.

## The solution

This workflow uses Gemini to analyze each incoming email and return structured triage data. n8n then evaluates the priority, routes high-priority messages to Telegram, sends a branch-specific email reply, and appends the ticket information to a Google Sheets tracker.

## Workflow architecture

<p align="center">
  <img src="Screenshot/workflow.png" alt="AI Customer Support Email Triage workflow" width="100%">
</p>

```text
Gmail Trigger
     |
     +----------------------+
     |                      |
     v                      v
Gemini Email Analysis   Original Email Data
     |                      |
     v                      |
Parse Structured JSON       |
     |                      |
     +----------+-----------+
                |
                v
        Priority Evaluation
           /         \
          /           \
         v             v
   High Priority     Normal Priority
         |             |
         v             v
   Telegram Alert   Acknowledgement Reply
         |             |
         v             |
   Urgent Reply        |
         |             |
         +------ + ----+
                |
                v
       Google Sheets Ticket Log
```

## Key capabilities

- **Inbox monitoring** — watches the Gmail inbox for incoming messages.
- **AI classification** — assigns one of the configured categories: Billing, Technical, Refund, Complaint, Feedback, Account, General, or Other.
- **Priority evaluation** — classifies messages as High, Medium, or Low.
- **Sentiment analysis** — labels the message Positive, Neutral, or Negative.
- **Structured summaries and replies** — generates a concise summary and acknowledgement text.
- **Priority-based routing** — sends a Telegram alert for High-priority messages.
- **Ticket logging** — records timestamp, sender, subject, category, priority, sentiment, summary, and status in Google Sheets.
- **Automated email response** — sends a priority-specific reply to the original sender.

## Screenshots

| Workflow stage | Preview |
|---|---|
| Gmail trigger | [View screenshot](Screenshot/Gmail-Trigger.png) |
| Gemini analysis | [View screenshot](Screenshot/Gemini%20output.png) |
| Priority routing | [View screenshot](Screenshot/If%20Node.png) |
| Ticket logging | [View screenshot](Screenshot/Google-Sheets.png) |
| Urgent Telegram alert | [View screenshot](Screenshot/Telegram%20Alert.png) |
| Email reply | [View screenshot](Screenshot/Gmail%20Reply.png) |

## Repository structure

```text
AI-Customer-Support-Email-Triage-System/
├── README.md
├── LICENSE
├── AI Customer Support Email Triage System.json
└── Screenshot/
    ├── workflow.png
    ├── Gmail-Trigger.png
    ├── Gemini output.png
    ├── Code Node.png
    ├── Merge Node.png
    ├── If Node.png
    ├── Google-Sheets.png
    ├── Telegram Alert.png
    └── Gmail Reply.png
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/belioautomation/AI-Customer-Support-Email-Triage-System.git
cd AI-Customer-Support-Email-Triage-System
```

### 2. Import the workflow

Import this file into your n8n instance:

```text
AI Customer Support Email Triage System.json
```

### 3. Configure credentials

Set up your own credentials for:

- Gmail OAuth2
- Google Gemini API
- Google Sheets OAuth2
- Telegram Bot API

### 4. Prepare the Google Sheets tracker

Create a spreadsheet with these columns, matching the workflow mapping:

| Column | Purpose |
|---|---|
| Timestamp | Time the email was processed |
| Sender | Original sender |
| Subject | Email subject |
| Category | AI-assigned support category |
| Priority | High, Medium, or Low |
| Sentiment | Positive, Neutral, or Negative |
| Summary | Short issue summary |
| Status | Initial ticket status |

Update the spreadsheet selection in the Google Sheets nodes.

### 5. Configure Telegram

Replace `YOUR_TELEGRAM_CHAT_ID` in the Telegram node with your own destination chat ID.

### 6. Test with a dedicated inbox

Send test emails covering High, Medium, and Low priority cases. Verify the classification, branch selection, Telegram notification, reply destination, and spreadsheet row before activating the workflow.

## Important operational note

The exported workflow includes **automatic outgoing email replies**; it does not currently include a human approval step. Test with a dedicated mailbox and controlled test messages before enabling it on a real customer-support inbox. Review the reply prompt and escalation rules for your organization's policies.

The workflow is exported as **inactive**. Live behavior has not been verified by this repository update.

## Security and privacy

- Store credentials in n8n's credential manager.
- Use a test mailbox until the routing and reply behavior are validated.
- Avoid sending sensitive customer data to AI services unless your data-handling policy permits it.
- Restrict access to the Google Sheets ticket log and Telegram alert channel.
- Do not commit API keys, bot tokens, or customer email data.

## Current limitations

- The workflow uses a fixed classification schema and prompt-based priority rules.
- No SLA timer, ticket ownership assignment, or duplicate detection is included.
- No CRM or dedicated help-desk integration is included.
- The workflow requires external Gmail, Gemini, Google Sheets, and Telegram credentials.

## Skills demonstrated

AI workflow automation · Email processing · Structured AI output · Prompt engineering · Conditional routing · Gmail integration · Google Sheets automation · Telegram notifications · JavaScript data parsing · Business process automation

## Author

**Belio Sinangote**  
GitHub: [belioautomation](https://github.com/belioautomation) · LinkedIn: [Belio Sinangote](https://www.linkedin.com/in/belio-sinangote-180375402/)

## License

This project is licensed under the [MIT License](LICENSE).
