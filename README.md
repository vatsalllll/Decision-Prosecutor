# Decision Prosecutor

An **AI-powered decision analysis system** built as an [n8n](https://n8n.io/) workflow that uses multiple specialized AI agents to evaluate decisions, identify risks, and generate comprehensive risk assessment reports.

---

## Overview

Decision Prosecutor is an automated decision intelligence tool that helps individuals and organizations make better-informed choices by subjecting them to rigorous multi-agent AI analysis. The system simulates a "prosecution" of your decision — challenging assumptions, identifying vulnerabilities, and scoring risks — before delivering a structured verdict.

**Use Cases:**
- Startup founders evaluating new ventures
- Investors analyzing potential investments
- Professionals making career moves
- Product managers prioritizing initiatives
- Educators and hiring managers assessing candidates

---

## Architecture

The system follows a **5-step sequential pipeline** with parallel AI agent execution:

```
Webhook Input → Validation → AI Agents Analysis → Report Generation → Delivery & Logging
```

### Workflow Nodes

| Step | Node | Purpose |
|------|------|---------|
| 1 | **Webhook** | Receives decision + email via HTTP POST at `/decision-prosecutor` |
| 2 | **Validate Input** | Validates required fields (decision, email) |
| 3 | **Agent 1 - Decision Extractor** | Uses OpenAI GPT-3.5 to extract structured metadata (goal, industry, timeline, assumptions, decision type) |
| 4 | **Agents 2-6 + Risk Scoring** | Runs 5 parallel AI agents + competitor search to analyze the decision |
| 5 | **Build HTML Report** | Generates a styled HTML email report with risk visualization |
| 6 | **Send Email** | Delivers the report via Gmail |
| 7 | **HIGH Risk Alert** | Conditionally alerts a reviewer for high-risk decisions |
| 8 | **Log to Sheets** | Records decision metadata to Google Sheets for tracking |
| 9 | **JSON Response** | Returns structured API response with verdict and scores |

---

## Multi-Agent System

The core intelligence comes from 5 specialized AI agents running in parallel:

### Agent 1: Decision Extractor
- **Purpose:** Converts raw decision text into structured metadata
- **Output:** Goal, industry, timeline, investment estimate, assumptions, decision type

### Agent 2: Assumption Hunter
- **Purpose:** Discovers hidden, unstated assumptions underlying the decision
- **Output:** List of 6+ implicit assumptions that could be wrong

### Agent 3: Skeptic VC
- **Purpose:** Plays the role of a brutal venture capitalist challenging the decision
- **Output:** Strong counter-arguments with severity ratings (low/medium/high)

### Agent 5: Failure Simulator
- **Purpose:** Simulates how the decision could fail
- **Output:** Primary failure causes, estimated failure probability, most vulnerable assumption

### Agent 6: Optimist
- **Purpose:** Provides balanced perspective with success factors and competitive advantages
- **Output:** Success factors, competitive advantages, strategic recommendation

### Competitor Search (Tavily)
- **Purpose:** Real-time web search for competitive landscape analysis
- **Output:** Competitor list with URLs and descriptions

---

## Risk Scoring Model

Decisions are scored across 4 dimensions (each 1-10, total out of 40):

| Dimension | Description |
|-----------|-------------|
| **Market** | Market size, timing, and demand validation |
| **Execution** | Feasibility of implementation given resources |
| **Assumptions** | Strength and validity of underlying assumptions |
| **Competition** | Competitive landscape and differentiation |

### Risk Levels
- **LOW (0-15):** Proceed with confidence
- **MEDIUM (16-27):** Address flagged issues before proceeding
- **HIGH (28-40):** Requires human review; major risks identified

---

## API Usage

### Endpoint
```
POST /decision-prosecutor
```

### Request Body
```json
{
  "decision": "I want to launch a B2B SaaS startup targeting the legal tech industry",
  "email": "user@example.com"
}
```

### Response
```json
{
  "status": "success",
  "verdict": "PROCEED WITH CAUTION",
  "risk_level": "MEDIUM",
  "risk_score": 22,
  "out_of": 40,
  "failure_probability": 35,
  "most_vulnerable_assumption": "Market demand is sufficient to support a new entrant",
  "competition_score": 6,
  "market_score": 5,
  "execution_score": 7,
  "assumption_score": 4,
  "human_review_required": false,
  "message": "Full HTML report sent to user@example.com"
}
```

---

## Setup & Configuration

### Prerequisites
- [n8n](https://n8n.io/) instance (cloud or self-hosted)
- OpenAI API key
- Tavily API key (for competitor search)
- Gmail account (for sending reports)
- Google Sheets (for logging)

### Configuration Steps

1. **Import the workflow:** Import `decision_prosecutor_FINAL.json` into your n8n instance

2. **Set API Keys:**
   - Replace `YOUR_OPENAI_KEY_HERE` in **Step 2** and **Step 3** with your actual OpenAI API key
   - Replace `YOUR_TAVILY_KEY_HERE` in **Step 3** with your Tavily API key

3. **Configure Gmail:**
   - Set up Gmail OAuth credentials in n8n
   - The workflow uses the Gmail node to send reports

4. **Configure Google Sheets:**
   - Create a Google Sheet for logging
   - Replace `REPLACE_WITH_YOUR_SHEET_ID` with your actual Sheet ID
   - Ensure the sheet has columns: Timestamp, Decision, Type, Industry, Risk Level, Total Risk Score, Failure Probability, Verdict, Most Vulnerable Assumption, Competitor Count

5. **Configure HIGH Risk Alerts:**
   - Replace `REPLACE_WITH_REVIEWER_EMAIL` with the email that should receive high-risk alerts

6. **Activate the webhook:** Enable the workflow and copy the webhook URL

---

## Decision Types Supported

The system automatically categorizes decisions into:
- `startup` — New business ventures
- `investment` — Financial investments
- `career` — Career moves and job changes
- `product` — Product launches and pivots
- `education` — Educational and training decisions
- `hiring` — Recruitment and team expansion
- `other` — General decisions

---

## File Structure

```
.
├── decision_prosecutor_FINAL.json    # n8n workflow export (this file)
└── README.md                          # Project documentation
```

---

## Example Report Output

The system generates a professional HTML email report including:
- **Executive Summary** with verdict and risk level badge
- **Risk Matrix** visual breakdown across 4 dimensions
- **Hidden Assumptions** identified by Agent 2
- **Skeptic Arguments** from Agent 3 with severity ratings
- **Failure Simulation** with probability and primary causes
- **Optimist Report** with success factors and advantages
- **Competitor Analysis** with real-time search results
- **Strategic Recommendation** with next steps

---

## Security & Privacy Notes

- **API Keys:** Never commit real API keys. Use n8n credentials management.
- **Data Handling:** Decision text and email addresses are processed by OpenAI and sent via Gmail. Ensure compliance with your data policies.
- **Reviewer Alerts:** HIGH-risk decisions trigger additional email notifications to a designated reviewer.

---

## License

This project is open for personal and commercial use. Attribution appreciated.

---

## Credits

Built with [n8n](https://n8n.io/) workflow automation and OpenAI GPT-3.5.
