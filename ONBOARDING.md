# AI Market Research Tool — Project Onboarding

## What we're building

A consumer-facing web app where a user types a product idea (e.g. "sleep masks for travelers") and gets back a structured market research report with:

- Market demand
- Target audience
- Competitors & pricing
- Go / No-Go verdict

## Stack

| Tool | Role | Status |
|---|---|---|
| **Lovable** | Frontend / UI builder | Learning |
| **Claude API** | Structuring & report generation | Some experience |
| **Perplexity API** | Live web research | New |
| **Supabase** | Database + auth + Edge Functions | New |

## Architecture / Flow

1. User submits a product idea
2. **Perplexity API** does live web research on the topic
3. **Claude API** structures the research into a clean report
4. Report is displayed to the user and saved to **Supabase** per user account

## Monetization

- 3 free reports
- $9/month after that

## Learning Plan (started 2026-05-08)

- **Week 1** — Lovable: learn the prompt → UI loop, build the skeleton UI with mock data
- **Week 2** — Supabase: set up tables, read/write, connect to Lovable
- **Week 3** — Integrate Claude + Perplexity via Supabase Edge Functions
- **Week 4** — Ship something real

## Current Status

Week 1 — building the UI skeleton in Lovable. No API calls yet, using mock data.

**First Lovable prompt to use:**
```
Build a market research tool web app.

The main screen has:
- A centered input field with placeholder "Enter your product idea (e.g. sleep masks for travelers)"
- A "Generate Report" button below it
- A loading state while the report generates

The report section (shown after submitting) displays:
- Market Demand
- Target Audience
- Competitors
- Pricing
- Go / No-Go Verdict

Use a clean, minimal design. Dark sidebar on the left showing "Report History" with placeholder items. Top right has a "Sign In" button.

Use hardcoded mock data for the report output for now — no API calls yet.
```

## Collaborators

- **Eray** — Noord-Brabant, initiator
- **[Friend]** — Mac, collaborating via Claude Code

## Notes for Claude

- We are learning the stack as we go — explain things clearly, don't assume prior knowledge of Lovable or Supabase.
- Keep suggestions practical and scoped to the current week's goal.
- The app should feel clean and modern, targeting indie hackers / startup founders as users.
