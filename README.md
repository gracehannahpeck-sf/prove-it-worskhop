# Prove It Workshop — SE Customisation Guide

## Live Template
👉 **[View the template](https://<YOUR_GITHUB_USERNAME>.github.io/prove-it-workshop/)**

## How SEs Create Their Own Version

### Option A: Fork & Edit (GitHub Pages)
1. Fork this repo
2. Edit `index.html` — search for `CUSTOMISE` to find all placeholder sections
3. Enable GitHub Pages (Settings > Pages > Source: main branch)
4. Share your URL: `https://<your-username>.github.io/prove-it-workshop/`

### Option B: Use Cortex Code to Generate a Customised Version
Copy the prompt below into Cortex Code (CoCo) and it will generate a fully customised workshop page for your customer.

---

## CoCo Prompt for SEs

```
Create a single-page HTML workshop agenda for a customer "Prove It" workshop. Use the Snowflake Prove It Workshop template style (dark hero with gradient text, sticky nav, collapsible phase details, value cards, agenda table with phase tags, preparation checklist, FAQ, and CTA section). Use Google Inter font, Snowflake brand colors (#29B5E8 blue, #11223B dark), and fade-in scroll animations.

Here are the details for MY workshop:

CUSTOMER NAME: [e.g., Acme Corp]
PROBLEM STATEMENT: [e.g., "Finance team spends 3 days reconciling revenue definitions across 5 systems"]
DELIVERABLE: [e.g., "A unified semantic model + natural language analytics interface"]
SPONSOR: [e.g., "CFO / Head of Analytics"]
PRACTITIONERS IN THE ROOM: [e.g., "2 financial analysts, 1 data engineer"]
VALIDATORS: [e.g., "FP&A business partners"]
DATE: [e.g., "Thursday 15 May 2026, 09:00–13:00"]
LOCATION: [e.g., "Customer HQ, London / Virtual via Teams"]
ENVIRONMENT: [e.g., "Customer's existing Snowflake account" or "Provisioned trial"]

BUILD JOURNEY (what we'll actually build, step by step):
- Phase 1: [e.g., "Discover all revenue-related tables across systems"]
- Phase 2: [e.g., "Build a semantic view with measures, dimensions, and business logic"]
- Phase 3: [e.g., "Test with natural language questions: 'What was revenue by region last quarter?'"]
- Phase 4: [e.g., "Deploy via Cortex Agents for self-service access"]

Use this agenda structure:
- 09:00–09:20: Align — Introductions & confirm problem statement
- 09:20–09:45: Getting Started — Quick overview of Cortex Code (how it works, key tips, guidelines)
- 09:45–10:00: Break
- 10:00–11:15: Build — Hands-on prototyping (75 min)
- 11:15–11:30: Break
- 11:30–12:00: Deliver — Demo & validate with real scenarios
- 12:00–12:30: Expand — Adjacent use cases & next steps
- 12:30–12:45: Close — Agree actions and timeline

Include these sections:
1. Hero with customer name and problem statement
2. Value proposition cards (Zero to Solution, Build Together, Your Problem, Take It Home)
3. Workshop flow diagram (Align → Get Started → Build → Deliver → Expand)
4. Agenda table with colored phase tags
5. Collapsible phase details with bullet points
6. "Your Workshop" details table (problem, deliverable, sponsor, practitioners, date, location, environment)
7. "What You'll Build" section with the phased build journey
8. Preparation checklists (for participants, for sponsor, what Snowflake provides)
9. FAQ section (7 common questions about coding requirements, getting stuck, commitment, data ownership, production data, group size, format flexibility)
10. CTA section with SE contact details

Remove all "CUSTOMISE" placeholder blocks — this should be ready to send to the customer as-is.
Make it a single self-contained HTML file with no external dependencies except Google Fonts.
Output ONLY the HTML file, nothing else.
```

---

## Customisation Checklist

Before sending to a customer, make sure you've updated:

- [ ] Customer name in the hero
- [ ] Problem statement (specific to their pain point)
- [ ] Deliverable (what they'll walk away with)
- [ ] Workshop details table (sponsor, practitioners, date, location)
- [ ] Build journey phases (what you'll actually build together)
- [ ] CTA section (your name and contact details)
- [ ] Remove any remaining placeholder text

## Tips

- **Keep it short** — customers scan, they don't read. One sentence per activity.
- **Be specific** — "Build a semantic view" beats "Explore possibilities."
- **Name the deliverable** — What do they take home? Make it tangible.
- **Host it** — A live URL is more impressive than an attachment. Fork this repo and deploy via Pages.
