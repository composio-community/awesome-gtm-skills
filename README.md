# Sales and GTM Skills

A curated collection of GTM skills for Claude Code. Each is a self-contained `SKILL.md` that Claude invokes on matching triggers — from cold email outbound to MEDDIC qualification to Stripe revenue reporting.

## Install

Each skill lives in its own directory at the repo root. Copy the ones you want into your project's `.claude/skills/` (or into `~/.claude/skills/` to enable globally):

```bash
git clone https://github.com/composio/awesome-gtm-skills.git
mkdir -p .claude/skills
cp -r awesome-gtm-skills/{icp-definition,cold-email-outreach,meddic-qualification} .claude/skills/
# …or grab all 25:
cp -r awesome-gtm-skills/*/  .claude/skills/
```

For the Composio-powered skills, install and authenticate the CLI once:

```bash
curl -fsSL https://composio.dev/install | bash
composio login
```

Each skill handles its own `composio link <toolkit>` as needed.

## Skills index

Grouped by GTM motion. Skills that integrate with external apps via the Composio CLI are marked with ⚡.

### Targeting & Positioning

Who you sell to, how you talk about it, why now.

| Skill | What it produces |
|---|---|
| [`icp-definition`](.claude/skills/icp-definition/SKILL.md) | Tight ICP with firmographics, triggers, and disqualifiers |
| [`persona-builder`](.claude/skills/persona-builder/SKILL.md) | Evidence-backed buyer personas from customer interviews |
| [`messaging-positioning`](.claude/skills/messaging-positioning/SKILL.md) | April-Dunford-style positioning + hero/subhead messaging |
| [`battlecard-creator`](.claude/skills/battlecard-creator/SKILL.md) | Competitor battlecard: wedges, landmines, objection handling |

### Prospecting & Lead Research

Find the right accounts and people, then walk in knowing something.

| Skill | What it produces |
|---|---|
| ⚡ [`apollo-lead-gen`](.claude/skills/apollo-lead-gen/SKILL.md) | Source a targeted prospect list by ICP filters (Apollo) |
| ⚡ [`linkedin-prospect-research`](.claude/skills/linkedin-prospect-research/SKILL.md) | One-page pre-outreach briefs (LinkedIn + web) |
| ⚡ [`hubspot-lead-enrichment`](.claude/skills/hubspot-lead-enrichment/SKILL.md) | Fill missing CRM fields on contacts & companies (HubSpot) |
| [`company-source-review`](company-source-review/SKILL.md) | Flag partner and ambiguous organization records before CRM enrichment |

### Outbound & Outreach

Get the first conversation. Then keep it alive.

| Skill | What it produces |
|---|---|
| [`cold-email-copywriter`](.claude/skills/cold-email-copywriter/SKILL.md) | 3 variants of a < 90-word cold email with rationale |
| ⚡ [`cold-email-outreach`](.claude/skills/cold-email-outreach/SKILL.md) | Send personalized 1:1 cold emails to a prospect list (Gmail) |
| ⚡ [`gmail-follow-up-sequencer`](.claude/skills/gmail-follow-up-sequencer/SKILL.md) | Find no-reply threads, send +3/+7/+14 day follow-ups (Gmail) |
| ⚡ [`twitter-social-selling`](.claude/skills/twitter-social-selling/SKILL.md) | Monitor signals, draft non-pitchy replies (Twitter / X) |
| ⚡ [`mailchimp-drip-campaign`](.claude/skills/mailchimp-drip-campaign/SKILL.md) | Build & launch segmented nurture sequences (Mailchimp) |

### Sales Execution

From discovery to close — prep, run, and log the meeting.

| Skill | What it produces |
|---|---|
| [`discovery-call-prep`](.claude/skills/discovery-call-prep/SKILL.md) | Account research + ranked pain hypotheses + question stack |
| [`sales-call-script`](.claude/skills/sales-call-script/SKILL.md) | Discovery/demo scripts with objection handling |
| [`meddic-qualification`](.claude/skills/meddic-qualification/SKILL.md) | 0–3 scored MEDDIC/MEDDPICC scorecard with gap actions |
| ⚡ [`calendar-meeting-booker`](.claude/skills/calendar-meeting-booker/SKILL.md) | Find availability, propose slots, send invites (Google Calendar) |
| ⚡ [`zoom-meeting-summarizer`](.claude/skills/zoom-meeting-summarizer/SKILL.md) | Turn recordings into MEDDIC-tagged CRM notes (Zoom) |

### CRM & Pipeline Ops

Keep the system of record honest. Report on it without lying to yourself.

| Skill | What it produces |
|---|---|
| ⚡ [`salesforce-pipeline-update`](.claude/skills/salesforce-pipeline-update/SKILL.md) | Bulk-update opportunities — stage, close date, amount (Salesforce) |
| ⚡ [`notion-sales-pipeline`](.claude/skills/notion-sales-pipeline/SKILL.md) | Lightweight deal pipeline in a Notion DB (Notion) |
| ⚡ [`sheets-crm-sync`](.claude/skills/sheets-crm-sync/SKILL.md) | Two-way sync between Google Sheets and HubSpot/Salesforce |
| [`sales-pipeline-analysis`](.claude/skills/sales-pipeline-analysis/SKILL.md) | Coverage, stuck deals, slip risk, and the 3 moves that matter |

### Revenue & Customer Ops

What's actually happening post-signature — expansion, churn, support signal.

| Skill | What it produces |
|---|---|
| ⚡ [`stripe-revenue-report`](.claude/skills/stripe-revenue-report/SKILL.md) | MRR movement — new, expansion, contraction, churn, NRR (Stripe) |
| ⚡ [`intercom-support-triage`](.claude/skills/intercom-support-triage/SKILL.md) | Classify & route conversations; flag expansion + churn (Intercom) |
| ⚡ [`slack-deal-alerts`](.claude/skills/slack-deal-alerts/SKILL.md) | Rich GTM alerts (new deals, churn risk, digests) (Slack) |

### Launch & Strategy

Taking something new to market.

| Skill | What it produces |
|---|---|
| [`gtm-launch-plan`](.claude/skills/gtm-launch-plan/SKILL.md) | Tiered launch plan — narrative, channels, sequencing, kill criteria |

## How it works

Each skill is a directory under `.claude/skills/<name>/` containing a `SKILL.md` with YAML frontmatter:

```yaml
---
name: skill-name
description: When Claude should invoke this skill and what it does.
allowed-tools: [Bash, Read, Write, AskUserQuestion]
---

# Skill body — workflow, templates, guardrails.
```

Claude auto-invokes a skill when the user's request matches its `description`, or when the user types `/skill-name` directly.

## Recommended combos

- **Outbound campaign:** `icp-definition` → `apollo-lead-gen` → `linkedin-prospect-research` → `cold-email-copywriter` → `cold-email-outreach` → `gmail-follow-up-sequencer`
- **Deal you care about:** `discovery-call-prep` → `sales-call-script` → `meddic-qualification` → `battlecard-creator` → `zoom-meeting-summarizer`
- **Revenue ops:** `stripe-revenue-report` → `sales-pipeline-analysis` → `slack-deal-alerts`
- **Product launch:** `messaging-positioning` → `gtm-launch-plan` → `mailchimp-drip-campaign` → `twitter-social-selling`

## Contributing

New skills welcome. Keep each one:

1. Single-purpose — one workflow per skill.
2. Opinionated — include guardrails and anti-patterns, not just steps.
3. Composable — reference other skills by name when they fit together.

## License

MIT.
