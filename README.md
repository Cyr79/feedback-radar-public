# Feedback Radar

Every morning, show a product team the **5 user problems that matter most today**, with evidence.

Part of the *Radar* family (Job Radar → Lead Radar → Feedback Radar): one agentic workflow, *collect → structure → score → learn*. Only the sources, the profile and the rubric change.

## The problem
- Feedback arrives in many channels: store reviews, Trustpilot, support tickets, NPS/CSAT surveys. Nobody reads all of it.
- Manual triage is slow and subjective. The loudest customer wins, not the worst problem.
- Known bugs come back in every triage. Time is lost twice.

## What it does
1. Collects reviews, tickets, PostHog survey answers and open Jira issues.
2. Groups them into themes (local embeddings + one LLM taxonomy call + batched tagging).
3. Links each theme to an open Jira ticket only when a strict second check agrees.
4. Scores each theme on volume, severity and rating pain. Known issues get a 0.3 factor.
5. Shows the top 5 new problems, NPS and CSAT on a static dashboard.
6. Exposes everything to colleagues through an MCP server. Jira tickets are created only with `confirm=True`.

## What's new in v17
- Seven themes (Light, Night, Glass, Green, Orange, Red, Spectrum) picked with round colour swatches. Low-score badge is now navy.

## What's new in v16
- Three themes: Light, Night and Glass. Pick one with the buttons in the sidebar. The page remembers your choice. With nothing saved, it follows your system setting.
- Every colour is now a CSS variable, so a new theme is one block of CSS.
- The four top numbers count up when you change project or period. Reduced-motion users see no animation.

## What's new in v15
- **Insights (hypothesis)** in the NPS and CSAT panels. Simple rules, no LLM. The panel picks the week where the score dropped most. Then it names the two themes unhappy users talked about most that week (NPS 0-6 or CSAT 1-3), with their Jira ticket and status. If there is no ticket, it says so.
- Next step: link drops to releases. Jira fix versions and resolution dates are not in the data yet, so the radar can't say "the score fell after release X" today.
- You can filter the NPS and CSAT charts by group: promoters, passives and detractors, or satisfied, neutral and unsatisfied.
- One side panel for everything. Click a row, a count, a title or a trend chart and the same panel opens, with the row, the chart and the title in yellow. Trends scroll one chart at a time. Inside an issue you can filter the chart by channel, and PostHog survey answers come first.
- Each section has an info bubble, and both tables say how they sort: Rising by growth, Ranking by score.
- The public demo is built from the same file as the dashboard, so it never falls behind.

## Demo environment
- **Facturo**: a fictional invoicing SaaS for French micro-entrepreneurs (inspired by real SaaS work, no real data).
- 423 generated feedback items with a hidden ground-truth theme, 30 Jira issues on Jira Cloud Free, NPS + CSAT surveys on PostHog EU (free).
- **DoggyCompass**: a live student app. The radar reads its in-app survey from Cloudflare D1, read-only, local model only.

## Results
See `docs/STATUS.md` (updated after each run) and `data/eval.json`.

## Stack (all free)
Python 3.12 · scikit-learn · LM Studio (nomic-embed, Qwen 3.5 9B) · OmniRoute → free Gemini · FastMCP · Jira Cloud REST v3 · PostHog HogQL API · Cloudflare D1 (wrangler) · SQLite.

## Start here
`AGENTS.md` → `docs/STATUS.md` → `docs/ARCHITECTURE.md` → `docs/RUNBOOK.md`.
