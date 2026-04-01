# 🤖 AI-Powered Recruitment Workflow (n8n)

An end-to-end automated recruitment pipeline built with **n8n**, **OpenAI GPT-4.1**, and **Google Workspace** — eliminating manual recruiter intervention from application to interview scheduling.

---

## 🚀 What It Does

Candidates submit a job application via a web form. From that point, the entire screening, scoring, and communication process is handled automatically by AI agents.

### Full Pipeline:

```
Job Application Form
        ↓
Upload Resume → Google Drive
        ↓
Log Candidate Info → Google Sheets
        ↓
Extract Text from PDF Resume
        ↓
AI Agent: Score Resume vs Job Description (0–1)
        ↓
      ┌─────────────────────┐
   Score ≥ 0.5            Score < 0.5
      ↓                       ↓
Generate AI Interview    Send Rejection Email
Questions (tailored)     (personalized, automated)
      ↓
Send Interview Questions Form to Candidate
      ↓
Evaluate Candidate Responses (AI Agent)
      ↓
   ┌──────────────────────┐
Pass                    Fail
  ↓                       ↓
Schedule Phone         Send Rejection
Interview Email         Email
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **n8n** | Workflow orchestration |
| **OpenAI GPT-4.1-mini** | Resume scoring, question generation, response evaluation |
| **Google Drive** | Resume file storage |
| **Google Sheets** | Candidate tracking & status updates |
| **Gmail** | Automated candidate communication |

---

## ✨ Key Features

- **AI Resume Scoring** — GPT-4.1 compares each resume against the job description and returns a match score (0–1) with reasoning
- **Automated Decision Logic** — Candidates above threshold advance; others receive a personalized rejection email instantly
- **Dynamic Interview Questions** — AI generates tailored questions based on the JD and the specific candidate's background
- **Response Evaluation** — Candidate answers are automatically assessed by a second AI agent
- **Phone Interview Scheduling** — Successful candidates receive automated scheduling emails
- **Full Candidate Tracking** — Every stage and score is logged in Google Sheets in real time

---

## 📋 Workflow Nodes

1. `On form submission` — n8n Form Trigger (Job Application Form)
2. `Upload file` — Uploads resume PDF to Google Drive
3. `Edit Fields` — Extracts and stores Resume ID
4. `Append or update row in sheet` — Logs candidate info to Google Sheets
5. `Download file` — Retrieves resume from Google Drive
6. `Extract from File` — Parses text from PDF
7. `AI Agent` — GPT-4.1 scores resume vs JD (Structured Output Parser)
8. `If` — Routes based on score threshold (≥ 0.5 = advance)
9. `Message a model` — Generates AI interview questions for qualified candidates
10. `Form` — Sends interview question form to candidate
11. `Code in JavaScript` — Processes form responses
12. `AI Agent1` — Evaluates candidate interview answers
13. `If1` — Final pass/fail routing
14. `Send a message` / `Send a message1` / `Send a message2` — Gmail automated emails

---

## ⚙️ Setup Instructions

### Prerequisites
- n8n instance (cloud or self-hosted)
- OpenAI API key
- Google account (Drive + Sheets + Gmail OAuth2)

### Steps

1. **Import the workflow**
   - In n8n, go to **Workflows → Import from file**
   - Upload `recruitment-workflow.json`

2. **Configure credentials**
   - `OpenAI` — Add your OpenAI API key
   - `Google Drive` — Connect via OAuth2
   - `Google Sheets` — Connect via OAuth2
   - `Gmail` — Connect via OAuth2

3. **Set up Google Sheet**
   - Create a sheet with columns: `Name`, `Email Address`, `Phone`, `Applying For`, `Stage`, `JD CV score`, `CV Score Notes`, `Questionaries and notes`, `Phone Interview Screening Questions`
   - Update the Sheet ID in the workflow nodes

4. **Activate the workflow** and share the form URL with candidates

---

## 📊 Example Use Case

**Job:** Python Backend Engineer (Data & AI Systems) — Remote, 3–6 years experience

The workflow screens for Python, FastAPI/Flask/Django, REST APIs, SQL, cloud (AWS/GCP), and AI/ML experience — automatically filtering and advancing the best-matched candidates.

---

## 🧠 Skills Demonstrated

- AI/LLM integration in real-world automation
- Multi-step agentic workflow design
- REST API orchestration
- Event-driven automation
- Structured output parsing
- End-to-end pipeline engineering with no manual intervention

---

## 📁 Files

- `recruitment-workflow.json` — Full n8n workflow export (import directly into n8n)

---

## 👤 Author

Built as part of an AI Agents portfolio project to simulate real-world enterprise recruitment automation.
