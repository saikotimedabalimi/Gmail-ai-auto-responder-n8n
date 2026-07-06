# Gmail-ai-auto-responder-n8n

> AI-powered Gmail Auto Responder built with n8n, OpenRouter LLM, and Gmail API. Automatically detects emails requiring a response, generates professional AI-powered draft replies, and saves them as Gmail drafts for user review.



This project is an intelligent email automation workflow built using **n8n**, **OpenRouter AI**, and the **Gmail API**.

The workflow automatically monitors incoming Gmail messages, determines whether they require a reply using AI, generates a professional response, and saves it as a Gmail draft for manual review before sending.

This approach keeps the user in control while significantly reducing the time spent replying to emails.

---

## Features

* Gmail Trigger integration
* AI-powered email classification
* Detects whether an email needs a response
* Generates professional email replies
* Creates Gmail Drafts automatically
* Supports multi-language responses
* Uses OpenRouter LLM
* Business-friendly reply generation
* No manual copy-paste required
* Fully automated using n8n

---

## Workflow

```text
Incoming Gmail
       │
       ▼
Gmail Trigger
       │
       ▼
AI checks if reply is needed
       │
       ▼
Need Reply?
     │
Yes ▼
Generate AI Reply
     │
     ▼
Create Gmail Draft
```

---

## Technologies Used

* n8n
* Gmail API
* OpenRouter AI
* Large Language Models (LLMs)
* JSON
* OAuth 2.0
* Gmail Draft API

---

## Nodes Used

* Gmail Trigger
* AI Language Model
* JSON Output Parser
* IF Node
* Gmail Draft Node

---

## Installation

1. Clone repository

```bash
git clone https://github.com/yourusername/gmail-ai-auto-responder.git
```

2. Install n8n

```bash
npm install -g n8n
```

3. Import the workflow JSON

4. Configure

* Gmail OAuth
* OpenRouter API Key

5. Activate the workflow

---

## Use Cases

* Customer Support
* Business Emails
* Recruiters
* Freelancers
* Startup Founders
* Sales Teams
* Personal Productivity

---

## Future Improvements

* Outlook Support
* Slack Notifications
* Gmail Labels
* AI Memory
* RAG Integration
* CRM Integration
* Calendar Scheduling
* Sentiment Analysis

---

## License

MIT License





This README and project description are appropriate to the workflow you've built: it monitors Gmail, uses AI to decide whether a reply is needed, generates a reply with an LLM, and creates a Gmail draft rather than sending the email automatically.
