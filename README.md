# 🤖 Social Media Automation with n8n + OpenAI + Google Sheets

This project automates **LinkedIn content ideation and post generation** using **n8n**, **OpenAI GPT-4o-mini**, and **Google Sheets**.  
It helps you automatically generate high-quality LinkedIn post ideas with topics, references, and full captions — all saved directly into a Google Sheet for easy access and scheduling.

---

## 🧩 Workflow Overview

### 🔄 Flow Steps
1. **Manual Trigger**
   - The workflow starts when you click **“Execute workflow”** inside n8n.

2. **Get Many Tasks (Google Tasks)**
   - Fetches pending tasks or notes from your connected **Google Tasks** account.  
   - These act as “research inputs” for AI-based content generation.

3. **Generate Topic/Ideas (OpenAI)**
   - Uses **GPT-4o-mini** to create 3 LinkedIn post ideas and references for each topic.
   - Generates structured output:
     ```
     <Topic1>
     <Research1>

     <Topic2>
     <Research2>

     <Topic3>
     <Research3>
     ```

4. **AI Agent (LangChain Agent Node)**
   - Acts as a smart AI assistant that:
     - Takes the ideas from the previous step
     - Writes concise, engaging LinkedIn posts with hooks and hashtags
     - Passes the final output to Google Sheets

5. **Append Row in Google Sheets**
   - Automatically logs each post’s **Topic**, **Reference**, and **Post** content into your connected **Google Sheet**:
     ```
     | Topic | Reference | Post |
     |--------|------------|------|
     | AI for Marketing | Forbes Article | "How AI transforms..." |
     ```

---

## 🧠 Workflow Diagram

![Workflow Preview](images\workflow_img.png)
---

## ⚙️ Tech Stack

| Component | Description |
|------------|--------------|
| **n8n** | Visual workflow automation platform |
| **OpenAI GPT-4o-mini** | AI model used to generate LinkedIn post ideas |
| **LangChain Agent Node** | Automates prompt chaining & structured AI responses |
| **Google Sheets** | Stores the generated topics and post ideas |
| **Google Tasks API** | Provides input tasks for ideation |

---

## 📊 Output Example (Google Sheet Export)

The generated LinkedIn post ideas are automatically logged in a connected Google Sheet.  
Below is a PDF export showing a sample output of the automation:

📄 [View Sample Output (PDF)]
https://docs.google.com/spreadsheets/d/e/2PACX-1vTFUkyzhDq7k_PT_M2YJVL54WKYeAcqaZkxedEVpq1JHtjDbhgMVvuQHA2alMcI11AzuMpSqS7FFQ4g/pubhtml?gid=0&single=true

## 🧾 Setup Guide


2. Import Workflow into n8n

Go to your n8n dashboard

Click Import → From File

Select social media automation (3).json from the /workflows folder

3️⃣ Connect Credentials

You’ll need:

OpenAI API Key

Google Tasks OAuth2

Google Sheets OAuth2

Configure them in n8n’s Credentials section before running the workflow.

4️⃣ Customize the Google Sheet

Create a Google Sheet with columns:

Topic | Reference | Post


Then connect this sheet in your “Append row in Google Sheets” node.

5️⃣ Run the Workflow

Click Execute Workflow in n8n to generate 3 fresh, AI-powered post ideas instantly — saved automatically to Google Sheets 🚀

💡 Use Cases

Automate LinkedIn post ideation

Build daily AI content planners

Generate topic + reference pairs for social media calendars

Streamline content creation pipelines

🧑‍💻 Author

Tania D
Data Scientist & AI Engineer
💬 “Turning automation into intelligence.”

📜 License

This project is licensed under the MIT License — you’re free to use and modify it.

⭐ If this helped you, don’t forget to star the repo!






### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/social-media-automation.git
cd social-media-automation
