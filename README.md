# radar-vagas

A job-search agent that runs in the cloud every morning. It reads the job alerts that LinkedIn, Indeed and Gupy send to my Gmail, scores each job against my real experience, and sends me a daily digest with the best matches.

**Status:** in progress. Weekend 1 builds the scored daily digest.

## Why

Job alerts arrive by the dozen and most of them are noise: wrong city, wrong seniority, internships, unrelated roles. Reading them by hand eats the time I should spend applying. This agent does the triage so I spend my time only on jobs where I have a real chance.

## Design principles

- **A human presses "submit".** The agent prepares; I review and send. No automated applications or messages on LinkedIn or Indeed: that breaks their terms of service and puts the account at risk.
- **No invented experience.** Tailored résumés and answers come only from a fixed fact base of things I actually did.
- **Job descriptions are untrusted input.** A posting can contain prompt-injection text, so it is treated as data, never as instructions.
- **Least privilege.** Gmail access is read-only plus send-to-self. Secrets live in GitHub Secrets, never in the repository.

## How it works (planned)

```
GitHub Actions (daily, 06:00 BRT)
  -> read job-alert emails from Gmail (read-only)
  -> extract jobs (title, company, location, link)
  -> drop duplicates and obvious mismatches
  -> LLM scores fit 0-100 against my fact base, with reasons
  -> send me the top 10 as an email digest
```

## Stack

Python 3.12 · Gmail API · Gemini API · GitHub Actions · (later) Supabase/PostgreSQL

## Roadmap

- [ ] Weekend 1: Gmail -> extraction -> scoring -> daily digest
- [ ] Weekend 2: tailored résumé and recruiter message per job
- [ ] Weekend 3: application tracker, follow-up reminders, security tests
