# 📩 AI Customer Support Email Triage System

<p align="center">

![n8n](https://img.shields.io/badge/n8n-Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-AI-8E75B2?style=for-the-badge)
![Gmail](https://img.shields.io/badge/Gmail-API-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</p>

An AI-powered **customer support automation workflow** built with **n8n** that automatically monitors Gmail, analyzes customer inquiries using AI, classifies support requests, determines ticket priority, performs sentiment analysis, logs support tickets, and sends notifications for urgent issues.

---

# 📖 Overview

## Problem

Customer support teams receive hundreds of emails every day. Manually reading, categorizing, prioritizing, and responding to every request is time-consuming and often leads to delayed responses, inconsistent handling, and missed urgent issues.

## Solution

This workflow automates the customer support triage process using **Google Gemini AI**. Incoming emails are analyzed, categorized, prioritized, summarized, logged into Google Sheets, and routed based on urgency. High-priority tickets immediately notify the support team through Telegram while customers receive acknowledgment emails automatically.

---

# ✨ Features

## 📥 Email Processing

- Monitor incoming Gmail messages
- Extract customer information
- Detect support-related emails
- Prepare structured email data

## 🤖 AI Support Analysis

- AI-powered issue classification
- Priority prediction
- Sentiment analysis
- Ticket summarization
- Professional reply generation

## ⚙️ Business Automation

- Priority-based routing
- High-priority escalation
- Automatic acknowledgment emails
- Support ticket logging
- End-to-end workflow automation

## 📊 Ticket Management

- Store tickets in Google Sheets
- Maintain support history
- Track ticket status
- Create searchable support records

---

# 🏗 Workflow Architecture

```text
                    📩 AI CUSTOMER SUPPORT EMAIL TRIAGE

┌─────────────────────────────────────────────────────────────┐
│                   EMAIL INGESTION                           │
└─────────────────────────────────────────────────────────────┘

        Gmail Trigger
              │
              ▼
      Extract Email Data
              │
              ▼
      Prepare Email Content

                      │
                      ▼

┌─────────────────────────────────────────────────────────────┐
│                    AI ANALYSIS                              │
└─────────────────────────────────────────────────────────────┘

      AI Support Analyzer
              │
              ▼
     Parse Structured Output
              │
              ▼
      Merge Email & AI Data

                      │
                      ▼

┌─────────────────────────────────────────────────────────────┐
│                  BUSINESS LOGIC                             │
└─────────────────────────────────────────────────────────────┘

      Priority Evaluation
              │
      ┌───────┴────────┐
      ▼                ▼
 High Priority     Normal Priority
      │                │
      ▼                ▼
Telegram Alert   Customer Acknowledgement

                      │
                      ▼

┌─────────────────────────────────────────────────────────────┐
│                  DATA MANAGEMENT                            │
└─────────────────────────────────────────────────────────────┘

      Log Ticket to Google Sheets
              │
              ▼
      Update Ticket Status

                      │
                      ▼

┌─────────────────────────────────────────────────────────────┐
│                 CUSTOMER RESPONSE                           │
└─────────────────────────────────────────────────────────────┘

      Generate AI Reply
              │
              ▼
      Send Customer Email
```

---

# 📸 Workflow Screenshot

<p align="center">
<img src="Screenshot/workflow.png" width="100%">
</p>

---

# 🛠 Tech Stack

## 🤖 Workflow Automation

- n8n

## 🧠 Artificial Intelligence

- Google Gemini AI

## 🔗 APIs & Integrations

- Gmail API
- Google Sheets API
- Telegram Bot API

## 💻 Programming

- JavaScript

---

# 📂 Repository Structure

```text
AI-Customer-Support-Email-Triage-System/

│
├── README.md
├── LICENSE
│
├── workflow/
│   └── workflow.json
│
└── images/
    └── workflow.png
```

---

# ⚙️ Setup Guide

## 1. Clone Repository

```bash
git clone https://github.com/belioautomation/AI-Customer-Support-Email-Triage-System.git
```

---

## 2. Import Workflow

Import the workflow into your n8n instance.

```text
workflow/workflow.json
```

---

## 3. Configure Credentials

Configure the following credentials inside n8n.

- Gmail OAuth2
- Google Gemini API
- Google Sheets OAuth2
- Telegram Bot API

---

## 4. Create Google Sheets Database

Create a spreadsheet for support tickets with the following columns.

| Column |
|---------|
| Timestamp |
| Sender |
| Subject |
| Category |
| Priority |
| Sentiment |
| Summary |
| Status |

---

## 5. Configure Workflow

Update the following settings.

- Gmail Labels (optional)
- Telegram Chat ID
- Google Sheet ID
- AI prompts (optional)

---

## 6. Activate Workflow

Enable the workflow and monitor the first execution.

---

# 📊 Workflow Output

```text
Incoming Customer Email
          │
          ▼
AI Classification
          │
          ▼
Priority Detection
          │
          ▼
Sentiment Analysis
          │
          ▼
Support Ticket
          │
          ▼
Google Sheets Log
          │
          ▼
Telegram Alert (High Priority)
          │
          ▼
Customer Acknowledgement Email
```

---

# 💡 Skills Demonstrated

- AI Workflow Automation
- Prompt Engineering
- Gmail Automation
- Customer Support Automation
- Ticket Routing Logic
- Sentiment Analysis
- Google Workspace Automation
- JavaScript Data Transformation
- API Integration
- Business Process Automation

---

# 🔮 Future Improvements

- Automatic Ticket ID Generation
- SLA Monitoring
- Duplicate Ticket Detection
- AI Reply Suggestions for Agents
- CRM Integration (Zendesk / Salesforce)
- Slack Notifications
- Attachment Analysis
- Multi-language Support
- Analytics Dashboard

---

# 👨‍💻 Author

**Belio C. Sinangote**

BS Information Technology Student  
Cebu Technological University

- GitHub: https://github.com/belioautomation
- LinkedIn: https://linkedin.com/in/belio-sinangote-180375402

---

# 📄 License

This project is licensed under the **MIT License**.

---
