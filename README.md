# AI Resume Builder (MERN)

Build a resume with AI writing help, preview it live and share it.

**Site:** https://canadianresumebuilder.online

## Why

Writing a resume from a blank page is hard. This builder walks through it section by section and suggests wording for the job title.

## Features

- Guided forms for personal details, summary, experience, education and skills, with live preview
- AI text suggestions with Google Gemini
- Theme colours, shareable resume page
- Sign-in and a dashboard of saved resumes
- Contact form sent by email

## How it works

1. The user signs in with Clerk and creates a resume.
2. Each form step updates a live preview.
3. Gemini suggests text, such as summaries for junior, mid-level and senior experience.
4. The React client saves resumes through an Express API to MongoDB.

<!-- ## Screenshots
Add images to docs/screenshots/ and remove this comment.
![Main screen](docs/screenshots/main.png)
-->

## Tech stack

React · Vite · Tailwind CSS · Clerk · Express · MongoDB · Nodemailer · Google Gemini

## Project structure

```text
CanadianResumeBuilderOnline/   React client
Server/server.js               Express API and MongoDB model
```

## Getting started

```bash
git clone https://github.com/BMHDI/AI_ResumeBuilder_MERN.git
cd AI_ResumeBuilder_MERN
cd Server && npm install && node server.js   # API on port 3000
# in a second terminal, from the repo root
cd CanadianResumeBuilderOnline && npm install && npm run dev
```

### Environment variables

| Variable | Purpose |
| --- | --- |
| `MONGODB_URI (server)` | Database |
| `EMAIL_USER, EMAIL_PASS (server)` | Contact form |
| `VITE_BASE_URL (client)` | API address, e.g. http://localhost:3000 |
| `VITE_CLERK_PUBLISHABLE_KEY (client)` | Clerk publishable key |
| `VITE_GOOGLE_AI_API_KEY (client)` | Gemini |
