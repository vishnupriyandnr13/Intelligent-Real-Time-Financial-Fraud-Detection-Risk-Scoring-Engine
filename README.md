# Intelligent Real-Time Financial Fraud Detection & Risk Scoring Engine

An AI-powered real-time fraud detection and intelligent risk scoring workflow built using n8n Cloud, Google Gemini AI, Slack, SMTP Email, and Google Sheets.

This system analyzes incoming financial transactions in real time, detects suspicious fraud patterns using Generative AI, calculates fraud risk scores, triggers automated fraud escalation workflows, and logs incidents for compliance and monitoring.

---

# Project Overview

This workflow simulates a real-world banking and fintech fraud detection pipeline where incoming transactions are evaluated using AI-driven behavioral analysis and automated decision-making.

The system:
- Receives transaction events through cloud-hosted webhooks
- Uses Google Gemini AI for fraud intelligence
- Generates explainable fraud risk scores
- Automatically escalates suspicious transactions
- Sends Slack and Email alerts
- Logs incidents into Google Sheets
- Supports automated transaction hold workflows

---

# Deployment

This workflow is deployed using cloud-hosted n8n infrastructure.

Deployment Type:
- SaaS Workflow Automation Platform
- Cloud-hosted Webhook Infrastructure
- Real-Time Event Processing

Production Endpoint:

```text
https://nvpriya.app.n8n.cloud
```

---

# Key Features

- Real-time transaction monitoring
- AI-powered fraud detection
- Intelligent risk scoring (0–100)
- Explainable AI reasoning
- Fraud indicator analysis
- Automated high-risk transaction holds
- Slack fraud alerts
- Email fraud escalation
- Incident logging & audit trail
- Low-code workflow orchestration using n8n Cloud

---

# Workflow Architecture

```text
Transaction Webhook
        ↓
Workflow Configuration
        ↓
Google Gemini Fraud Analysis
        ↓
Structured Risk Scoring
        ↓
Decision Engine
   ┌───────────────┐
   │               │
High Risk      Low Risk
   │               │
Hold Transaction   Auto Log
   │
Slack Alert
   │
Email Escalation
   │
Incident Logging
```

---

# Workflow Explanation

## 1. Transaction Webhook

The workflow begins with a webhook endpoint that receives incoming financial transaction data in real time.

The transaction payload contains:
- Transaction ID
- Amount
- Currency
- Merchant
- Customer information
- Device details
- Location
- Historical transaction behavior

---

## 2. Workflow Configuration

A centralized configuration node stores:
- Risk thresholds
- Slack channels
- Fraud escalation emails
- Incident logging details
- Transaction hold API endpoints

This improves maintainability and scalability.

---

## 3. AI Fraud Detection Agent

Google Gemini AI analyzes transaction behavior and detects suspicious fraud patterns.

The AI evaluates:
- Amount anomalies
- Geographic mismatches
- Device inconsistencies
- Velocity fraud patterns
- Merchant risk
- Historical behavior deviation

---

## 4. Structured Risk Scoring

The AI returns:
- Risk score
- Risk level
- Fraud indicators
- Recommended action
- Explainable reasoning

Example:

```json
{
  "riskScore": 89,
  "riskLevel": "high",
  "recommendation": "block"
}
```

---

## 5. Decision Engine

The workflow routes transactions based on fraud risk score.

| Risk Score | Classification | Action |
|---|---|---|
| 0–30 | Low Risk | Approve |
| 31–69 | Medium Risk | Monitor |
| 70–100 | High Risk | Hold & Escalate |

---

## 6. High-Risk Escalation

For high-risk transactions:
- Transaction is temporarily held
- Slack fraud alerts are triggered
- Fraud escalation emails are sent
- Incidents are logged into Google Sheets

---

## 7. Low-Risk Processing

Low-risk transactions are:
- Approved automatically
- Logged for analytics
- Stored for future fraud analysis

---

# Technologies Used

| Technology | Purpose |
|---|---|
| n8n Cloud | Workflow orchestration |
| Google Gemini AI | Fraud intelligence |
| Slack API | Fraud alert notifications |
| SMTP Email | Fraud escalation |
| Google Sheets | Incident logging |
| Webhooks | Real-time ingestion |
| JSON Schema | Structured AI output |

---

# Example Input Payload

```json
{
  "transactionId": "TX-1001",
  "amount": 12000,
  "currency": "USD",
  "merchant": "Unknown Merchant",
  "customerId": "CUST-4521",
  "creditScore": 540,
  "location": "Unknown Country",
  "timestamp": "2026-05-25T11:45:00Z",
  "transactionHistory": "Unusual purchasing activity detected",
  "accountAge": "3 months",
  "deviceInfo": "New Android Device"
}
```

---

# Example AI Output

```json
{
  "riskScore": 89,
  "riskLevel": "high",
  "fraudIndicators": [
    "High amount anomaly",
    "New device detected",
    "Location mismatch"
  ],
  "recommendation": "block",
  "reasoning": "Transaction significantly deviates from normal customer behavior."
}
```

---

# API Endpoint

```http
POST https://nvpriya.app.n8n.cloud/webhook/transaction-risk-gemini
```

---

# Example CURL Request

```bash
curl -X POST https://nvpriya.app.n8n.cloud/webhook/transaction-risk-gemini \
-H "Content-Type: application/json" \
-d '{
  "transactionId": "TX-1001",
  "amount": 12000,
  "currency": "USD",
  "merchant": "Unknown Merchant",
  "customerId": "CUST-4521",
  "creditScore": 540,
  "location": "Unknown Country",
  "timestamp": "2026-05-25T11:45:00Z",
  "transactionHistory": "Unusual purchasing activity detected",
  "accountAge": "3 months",
  "deviceInfo": "New Android Device"
}'
```

---

# Repository Structure

```text
intelligent-fraud-risk-engine/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── workflow/
│   └── fraud-detection-workflow.json
│
├── screenshots/
│   ├── workflow-full.png
│   ├── slack-alert.png
│   └── incident-log.png
│
├── sample-data/
│   ├── low-risk.json
│   ├── medium-risk.json
│   └── high-risk.json
│
└── assets/
    └── architecture-diagram.png
```

---

# Setup Instructions

## 1. Create n8n Cloud Account

https://n8n.io/

---

## 2. Import Workflow

1. Open n8n Cloud
2. Click:
```text
Import from File
```

3. Upload:
```text
workflow/fraud-detection-workflow.json
```

---

## 3. Configure Google Gemini API

Create Gemini API Key:
https://ai.google.dev/

Add the API key inside the Gemini node credentials.

---

## 4. Configure Slack Integration

Create Slack App:
https://api.slack.com/apps

Generate OAuth token and connect Slack node.

---

## 5. Configure SMTP Email

Add SMTP credentials inside Email nodes.

Example:
- SMTP Host
- Email
- App Password

---

## 6. Configure Google Sheets

Enable:
- Google Sheets API
- Google Drive API

Authenticate Google account inside Google Sheets nodes.

---

## 7. Activate Workflow

Activate workflow and start sending transactions to the webhook endpoint.

---

# Security Notes

Before GitHub publication:

Remove:
- API keys
- OAuth tokens
- Webhook credentials
- Email passwords
- Google Sheet IDs

Use environment variables instead.

Example:

```env
GEMINI_API_KEY=
SLACK_TOKEN=
SMTP_USER=
SMTP_PASSWORD=
GOOGLE_SHEET_ID=
```

---

# Screenshots

Add workflow screenshots inside:

```text
screenshots/
```

Example:

```md
![Workflow](screenshots/workflow-full.png)
```

---

# Future Enhancements

- Kafka streaming integration
- PostgreSQL incident storage
- Fraud analytics dashboard
- Multi-agent AI architecture
- Vector database integration
- Real-time monitoring UI
- RAG-powered fraud intelligence
- Redis velocity fraud detection
- Behavioral profiling engine

---

# Real-World Use Cases

- Banking fraud detection
- Credit card transaction monitoring
- UPI fraud prevention
- Insurance fraud intelligence
- FinTech risk analysis
- Payment gateway monitoring
- E-commerce fraud prevention

---

# Skills Demonstrated

- AI Workflow Automation
- Generative AI Integration
- Prompt Engineering
- Real-Time Event Processing
- Fraud Intelligence
- Risk Analytics
- Banking Automation
- API Integration
- Explainable AI
- Workflow Orchestration

---

# Author

VISHNU PRIYA NEDUNOORI

---

# License

This project is licensed under the MIT License.
