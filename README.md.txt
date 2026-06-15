# 🤖 AI-Powered Email Triage & Automation Agent

An intelligent, low-code automation workflow built with **n8n** that uses **Google Gemini AI** to act as a virtual executive assistant. It automatically reads incoming emails, categorizes their intent, generates a concise summary, and logs the structured data directly into Google Sheets.

## 🚀 The Problem it Solves
Professionals and engineers receive hundreds of emails daily. Manually reviewing and categorizing job opportunities, meeting requests, and spam is extremely time-consuming. This AI agent automates the entire triage process, allowing users to focus only on high-priority, actionable emails.

## 🛠️ Tech Stack & Tools Used
* **n8n (Workflow Automation):** For visual workflow orchestration, data mapping, and logic routing.
* **Google Gemini API:** For Natural Language Processing (NLP), prompt engineering, and structured JSON extraction.
* **Gmail API:** To trigger the workflow automatically on new, unread emails.
* **Google Sheets API:** For database storage and logging.

## ⚙️ How It Works (The Architecture)

1. **Trigger (The Eyes):** The n8n Gmail node constantly listens for new, unread emails in the primary inbox.
2. **AI Processing (The Brain):** The raw email body is sent to the Google Gemini model. Through custom prompt engineering, the LLM is instructed to:
   * Classify the email (e.g., Internship, Job, Alert, Spam, General).
   * Generate a strict 1-line summary.
   * Determine if immediate action is required.
   * Output the result strictly in valid JSON format.
3. **Storage (The Hands):** The structured JSON output is parsed using custom expressions and automatically appended as a clean, new row in a designated Google Sheet.

## 📸 Workflow Preview

*(Yahan n8n canvas ka screenshot upload kar ke link daalna)*

*(Yahan apni Google Sheet ka screenshot upload kar ke link daalna)*

## 📥 How to Run This Workflow Locally

1. Install n8n locally using npm (`npx n8n`) or create a free workspace on n8n Cloud.
2. Create a new workflow and click on **Import from File**.
3. Select the `.json` workflow file included in this repository.
4. Add your own API credentials for:
   * Google Workspace (Gmail & Sheets via OAuth2)
   * Google Gemini (via Google AI Studio)
5. Map the Google Sheet columns and activate the workflow!

---
*Developed by Shahzaib Sajid — Computer Science undergraduate at UET Lahore, focusing on AI agents, automation workflows, and building real-world AI solutions.*