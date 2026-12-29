# Job Application Tracker

A scheduled Claude workflow that reads your job application emails and keeps a Google Sheet up to date.

When you apply for many jobs, it is easy to forget to log one or to miss a rejection. Every day at 10:00, Claude checks your inbox, adds new applications to your sheet and updates the status of old ones.

## How it works

```mermaid
flowchart TD
    A[Claude starts every day at 10:00] --> B[Read the Google Sheet]
    B --> C[Search Gmail for job emails]
    C --> D[Open and read each email]
    D --> E{What does the email mean?}
    E -->|Application received| K[Complete the 6 required columns]
    K --> F[Add a row: Applied]
    E -->|Interview invitation| G[Status: Interview]
    E -->|Rejection| H[Status: Rejected]
    E -->|Unclear| I[Add a note: Check]
    F --> J[Read the sheet back and report]
    G --> J
    H --> J
    I --> J
```

The task runs in Claude, through its Gmail and Google Sheets connectors. This repository stores the code: when it runs ([`schedule.yaml`](schedule.yaml)) and what it does ([`SKILL.md`](SKILL.md)). No API keys or passwords are needed.

## Example

You receive these two emails:

> **Thank you for applying!** We received your application for Data Analyst at Example Company.

> **Update on your application.** We have decided to move forward with other candidates.

Your sheet changes like this:

| When | Company | Location | Job title | LinkedIn | Status | Date applied | Last update |
|---|---|---|---|---|---|---|---|
| After the first email | Example Company | Amsterdam | Data Analyst | Job link | Applied | 2026-10-08 | |
| After the second email | Example Company | Amsterdam | Data Analyst | Job link | Rejected | 2026-10-08 | 2026-10-21 |

## Required columns

The sheet is based on your emails. Every row Claude adds must have these six columns filled in:

| Column | Where it comes from |
|---|---|
| Company | The email |
| Location | The email, or a LinkedIn email about the same job |
| Job title | The email |
| LinkedIn | A LinkedIn email about the same job |
| Status | What the email means: Applied, Interview or Rejected |
| Date applied | The date of the confirmation email |

Employer emails often leave out the location and the job link, so Claude also looks in LinkedIn's saved-job and job-alert emails. If a detail is in none of your emails, Claude writes `Not in email` instead of guessing or leaving the cell empty.

Last update and Notes are optional.

## The schedule

```yaml
schedule:
  cron: "0 10 * * *"          # every day at 10:00
  timezone: Europe/Amsterdam
```

To run it at 8:30 on weekdays instead, use `"30 8 * * 1-5"`. After you change a file here, ask Claude to update the scheduled task too. It does not follow this repository by itself.

## Set it up

1. **Connect your accounts.** Connect Gmail and Google Sheets in Claude.
2. **Create the sheet.** Import [`sheet-template.csv`](sheet-template.csv) into Google Sheets, delete the example rows and name the tab `Applications`. Give the Status column a dropdown with Applied, Interview, Rejected and Accepted.
3. **Fill in your settings.** Download `SKILL.md` and replace the values under "Settings". The sheet ID is the code in the sheet's web address, between `/d/` and `/edit`. Keep this copy private.
4. **Create the task.** Give Claude `schedule.yaml` and your copy of `SKILL.md`, and ask: "Create this scheduled task."
5. **Test it.** Ask Claude to run the task once, then check your sheet.

## Where you applied

| You applied through | What happens |
|---|---|
| LinkedIn | Found through LinkedIn's email, with the job link |
| A company website that sends a confirmation email | Found through the company's email. Location and job link come from LinkedIn emails about the same job, if there are any |
| A company website that sends no email | Not found. Tell Claude: "I applied for Data Analyst at Example Company today" |

## Design choices

- **It reads the full email.** "Thank you for your interest" is often a rejection.
- **It matches on company and role.** You may have several applications at one company.
- **It does not guess.** Unclear cases are marked "Check", so a person decides.
- **It looks back 7 days each time.** If one day is missed, the next run catches up.
- **It never marks a job as Accepted.** Only you can accept an offer.
- **It only reads email.** It does not send, delete or move anything.

## Limits

- Emails in spam or in another mailbox are not checked.
- The search words are in English and Dutch. You can add other languages in `SKILL.md`.

## Privacy

Your sheet ID, email address and application history are personal. The files here contain only placeholders and invented examples.

## Files

| File | Purpose |
|---|---|
| `schedule.yaml` | When Claude runs the workflow and what it is asked to do |
| `SKILL.md` | The steps Claude follows |
| `sheet-template.csv` | Column headers and example rows |
