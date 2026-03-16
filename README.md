# Enrich Emails

> A Claude Code skill for enriching missing emails in a Google Sheet using Tomba.io with a two-phase approach: domain search + individual email finder fallback

## What This Does

Scans a Google Sheet for leads with missing email addresses and enriches them using Tomba.io. Phase one performs a domain search to find publicly listed emails. Phase two falls back to individual email finder for any remaining gaps, maximizing coverage across both approaches.

## Installation

```bash
git clone https://github.com/bohdan-aif/cc-skill-enrich-emails.git ~/.claude/skills/enrich-emails
```

Then invoke with `/enrich-emails` in Claude Code.

## Prerequisites

- Python (requests, gspread, google-auth, python-dotenv)

## Required API Keys

| Variable | Purpose |
|----------|---------|
| `TOMBA_API_KEY` | Email finding |
| `TOMBA_API_SECRET` | Email finding |
| Google OAuth | Google Sheets access |

## Usage Examples

```
/enrich-emails "https://docs.google.com/spreadsheets/d/YOUR_ID"
```

## License

MIT
