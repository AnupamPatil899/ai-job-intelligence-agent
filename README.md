# AI Job Intelligence Agent (n8n Workflow)

This repository contains an automated [n8n](https://n8n.io/) workflow that acts as a personal AI job recruiter and intelligence agent. It monitors incoming emails for job opportunities, automatically analyzes the job descriptions against a predefined resume using a Large Language Model (LLM), and sends an alert via Telegram if the job is a strong match.

## 🚀 Workflow Overview

1. **Email Trigger:** Monitors a specific Gmail inbox for incoming emails containing job listings (e.g., emails from recruiters). A manual trigger is also included for testing.
2. **Link Extraction:** Extracts job titles and application URLs directly from the HTML content of the emails using LangChain LLM capabilities.
3. **Web Scraping:** Automatically visits the application links via HTTP Request and pulls the full job description text directly from the webpage.
4. **AI Analysis (Groq/Llama-3):** Compares the extracted job description against a provided Resume/Profile using the **Groq API** (Llama 3.3 70B model).
5. **Scoring:** The AI calculates a `match_percentage` based on the candidate's skills (e.g., Bioinformatics, Machine Learning, Python, Generative AI) versus the job requirements.
6. **Notification (Telegram):** If the match percentage is greater than 80%, the workflow pushes a formatted Telegram alert containing the Role, Match Percentage, and the AI's detailed Reasoning.

## 📋 Prerequisites

To run this workflow in your own n8n instance, you will need the following credentials configured:

1. **Gmail OAuth2 Credentials:** To authenticate the workflow to read incoming emails.
2. **Groq API Key:** To power the LLM nodes for intelligent parsing and job description matching.
3. **Telegram API:** To send the final match alerts to your Telegram chat.

## 🛠️ How to Install and Use

1. **Download:** Clone this repository or download the `Link_Extraction.json` file.
2. **Import into n8n:** 
   - Open your n8n workspace.
   - Go to your Workflows.
   - Click **Import from File...** and select `Link_Extraction.json`, or simply copy the entire JSON content and paste it directly into the n8n canvas (`Ctrl+V` / `Cmd+V`).
3. **Configure Your Details:**
   - **Gmail node:** Update the search query to monitor the specific emails you want (currently set to filter for `from:jatin.batra@mployee.me`).
   - **LLM Prompt:** Open the **Basic LLM Chain** node that calculates the score, and replace the hardcoded **Resume text** with your own profile, experience, and skills.
   - **If node:** Adjust the threshold if you want a match percentage other than `>80`.
   - Connect all the required credentials (Gmail, Groq, Telegram) to the corresponding nodes.
4. **Activate:** Toggle the workflow to **Active** to start running it on a schedule!
