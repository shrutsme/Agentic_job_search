# Setup: connect your own Google Docs

The skills and instructions refer to your documents by name, for example [Master_Resume](<YOUR_MASTER_RESUME_URL>). To use this project, create your own copies of these documents, then find-and-replace each placeholder below with your doc's link or ID across the repo.

## Documents to create

| Placeholder | What it is | Type | Used by |
|---|---|---|---|
| `YOUR_MASTER_RESUME_URL` / `YOUR_MASTER_RESUME_DOC_ID` | **Master_Resume.** Every verified fact about your career: titles, dates, metrics, projects. The single source of truth for facts. | Google Doc | builder skill, instructions, `profile.local.yaml`, run manifest |
| `YOUR_RESUME_FORMAT_TEMPLATE_URL` / `YOUR_RESUME_FORMAT_TEMPLATE_DOC_ID` | **Resume_Format_Template.** Your resume's look: margins, heading bands, fonts, bullet style. The builder copies it fresh for every job. | Google Doc | builder skill, instructions, `profile.local.yaml`, run manifest |
| `YOUR_SOURCE_RESUME_CHECKOUT_PRICING_URL` | Source resume angled at checkout, payments, pricing and conversion roles | Google Doc | builder skill, instructions |
| `YOUR_SOURCE_RESUME_API_PLATFORM_URL` | Source resume angled at technical, API and platform roles | Google Doc | builder skill, instructions |
| `YOUR_SOURCE_RESUME_0TO1_URL` | Source resume angled at new-product (0→1) roles | Google Doc | builder skill, instructions |
| `YOUR_TAILORING_PREFERENCES_URL` | **Tailoring_Preferences.** Dated writing rules you've approved (tone, phrasing, what to avoid) | Google Doc | builder skill, instructions |
| `YOUR_RESUME_LEARNING_LOG_URL` | **Resume_Learning_Log.** Running log of the edits you make to drafts | Google Doc | instructions |
| `YOUR_APPROVED_ANSWERS_URL` | **Application_Answers_Approved.** Your approved answers to common application-form questions (work authorization, compensation, availability, self-ID…) | Google Doc | auto-apply skill, instructions |
| `YOUR_JOB_SEARCH_TRACKER_URL` | **Job_Search_Tracker.** One row per job; tabs for jobs and Auto_Apply_Settings | Google Sheet | instructions, auto-apply skill |

The source resumes are optional. Use any angles that fit your career, or none, and rename them to match.

## Personal details

| Placeholder | Replace with |
|---|---|
| `YOUR_EMAIL`, `YOUR_LINKEDIN_URL` | Your contact line, as it appears on your resume |
| `YOUR_JOB_SEARCH_GMAIL` | The Gmail account that receives application confirmations |
| `SUPERSEDED_TEMPLATE_FILE_ID` | The ID of any old template the agents must **not** use, or delete that line |

## Run the gate locally

```bash
pip install -r requirements.txt
cp profile.example.yaml profile.local.yaml   # git-ignored: put your real values here
# export Master_Resume as plain text → master_resume.txt
python -m muse_evals your_resume.docx --master master_resume.txt --profile profile.local.yaml
```

In `profile.local.yaml`, set your name and contact details, the two doc IDs, your current role line, the figures that must never drift (`drift_rules`), and the colours and margins of your own template (`format`). The defaults match the template this project was built on.

> Never commit `profile.local.yaml`, real resumes or master-resume exports. `.gitignore` already excludes them.
