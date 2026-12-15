# AI Resume Builder Agent

A Python workflow that reads job opportunity emails over Gmail IMAP, uses Gemini to analyze the role and generate structured resume content, then builds a DOCX and delivers it through Telegram. Pydantic validates the model response before document generation, and SQLite tracks processing across restarts.

## How it works

```text
Gmail IMAP → job description extraction → Gemini analysis and tailoring
  → Pydantic and content checks → DOCX generation → Telegram delivery
```

| Component | Responsibility |
| --- | --- |
| [`main.py`](main.py) | Polls Gmail, extracts email and supported attachment text, records processing state, and sends Telegram messages and documents. |
| [`llm_tailor.py`](llm_tailor.py) | Analyzes role requirements, requests structured Gemini output, and checks summaries, skills, projects, and bullets. |
| [`document_builder.py`](document_builder.py) | Renders validated content to DOCX using python-docx. |
| `config.py` | Loads local settings and contains the fixed candidate profile used by the renderer. |

The default `PROJECT_MODE=IDEAS` allows proposed project ideas. Review each document for factual claims and label proposed work before using it in an application.

## Windows setup

```powershell
git clone https://github.com/Saksham956/AI-Resume-Builder-Agent.git
cd AI-Resume-Builder-Agent
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Create `.env` in the project root with credentials for accounts you control. Replace these placeholders with local values.

```dotenv
GOOGLE_API_KEY=
EMAIL_USERNAME=
EMAIL_PASSWORD=
ALLOWED_SENDERS=jobs@example.invalid
TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=
MAX_EMAILS_PER_CYCLE=1
POLL_INTERVAL_SECONDS=60
ENABLE_GOOGLE_SEARCH=false
PROJECT_MODE=IDEAS
```

`GEMINI_MODEL` optionally overrides the model in `config.py`. For a first run, replace `ALLOWED_SENDERS` with a test sender you control and use a dedicated Gmail inbox and Telegram chat. The renderer uses the fixed candidate profile in `config.py`. Substitute fictional profile data in your local copy before running a synthetic test.

```powershell
.\.venv\Scripts\python.exe main.py
```

Start the agent before sending a fresh, fictional job posting from the configured test sender. Check the generated DOCX in `generated_resumes/` and its delivery in the test chat. The script runs continuously in the foreground. Use Ctrl+C to stop it. The repository also includes a Windows batch launcher and a hidden VBS launcher.

## Data handling

Running the agent with live accounts reads email and supported attachments, sends job text to Gemini, writes local processing state and DOCX files, and sends the result through Telegram. Successful handling can mark a message as read. The code delivers resumes to the configured Telegram chat for review.

Keep real email, credentials, generated documents, databases, logs, and candidate data out of portfolio examples. [`.gitignore`](.gitignore) covers the default `.env`, database, logs, and generated documents. If you override the output or database paths, keep those paths outside source control as well.

## Future improvements

Cloud scheduling, human-approved application submission, monitoring, application history, resume versioning, PDF export, multiple inboxes, and role-specific templates.
