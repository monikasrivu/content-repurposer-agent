# 🤖 Content Repurposer Agent

An AI-powered automation workflow built on [n8n Cloud](https://n8n.io) that transforms long-form content into short-form social and email content across multiple platforms.

This agent takes a single input — such as a blog post or YouTube transcript — and repurposes it into:
- 🧠 A **LinkedIn** post (professional tone)
- 🐦 A **Twitter** post (short and catchy)
- 📬 A **Newsletter** snippet (email-friendly format)

All outputs are then automatically emailed to the user.

---

## 🧩 How It Works

1. **User Input via Google Form**
   - The user submits:
     - ✏️ Their content (blog/transcript)
     - 📧 Their email address

2. **Data Capture in Google Sheets**
   - Responses are recorded in a Google Sheet

3. **Trigger in n8n Cloud**
   - Google Sheets "Watch Rows" detects new entries
   - Starts the automation

4. **Set Node**
   - Extracts and cleans up the input fields: `content` and `email`

5. **AI Agent (OpenAI GPT-4o)**
   - A single AI Agent takes the content and returns a structured JSON output with 3 versions

6. **Code Node**
   - Parses the stringified JSON from the AI Agent into usable fields

7. **Email Node**
   - Sends a personalized email to the user with all 3 repurposed formats

---

## 🔧 Tech Stack

| Tool             | Purpose                          |
|------------------|----------------------------------|
| **n8n Cloud**    | Workflow orchestration           |
| **Google Sheets**| Trigger & input data             |
| **OpenAI GPT-4o**| AI content repurposing           |
| **Gmail (n8n)**  | Email delivery to user           |

---

## 📁 Files Included

| File            | Description                               |
|-----------------|-------------------------------------------|
| `README.md`     | Project description                        |
| `workflow.json` | Exported n8n workflow                      |
