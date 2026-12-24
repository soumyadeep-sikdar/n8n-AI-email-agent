# n8n AI Email Agent (Automated Data Analysis & Reporting)

An AI-powered automation workflow built in **n8n** that accepts natural language chat prompts, analyzes data from **Google Sheets**, and automatically emails the generated report via **Gmail**.

## Workflow Overview
![Workflow](Workflow.png)

## How It Works
1. **Chat Trigger (`When chat message received`):** Starts the workflow when you ask a question or request a report.
2. **AI Agent (`OpenAI Chat Model` + `Simple Memory`):** Understands the prompt, analyzes the retrieved data, and retains conversation context.
3. **Google Sheets Tool (`Get row(s) in a sheet`):** Pulls the required spreadsheet records dynamically for analysis.
4. **Gmail (`Send a message`):** Formats and sends the final analysis report directly to the recipient's inbox.

## Tech Stack
- **Automation:** n8n
- **LLM:** OpenAI Chat Model
- **Data Source:** Google Sheets
- **Email Delivery:** Gmail

## How to Use
1. Download `AI-Sheet Analysis Agent.json` from this repository.
2. Open n8n, create a new workflow, click the **⋯** menu, and select **Import from File**.
3. Connect your **OpenAI**, **Google Sheets**, and **Gmail** credentials.
4. Select your target Google Sheet and recipient email, then run a test message in the chat panel.
