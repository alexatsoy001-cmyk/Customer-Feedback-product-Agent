# Paysend Customer Feedback Management System

Scheme, Q3 implementation plan, and organisational structure

Date: 21 June 2026

## Scope

Feedback sources:

- Zendesk chat.
- Zendesk email.
- KYC auto-tickets.
- FinCrime tickets.
- Trustpilot.
- Google Play.
- Apple App Store.

Timeline:

- Q3 2026, 13 weeks.

Goal:

- Convert roughly 75,000 monthly feedback signals into product outcomes, efficiency gains, and customer satisfaction improvement.

## Part 1: Feedback Digestion Scheme

### Current Flow

Today, Zendesk feedback is handled mostly through manual review and CS action, without a structured Product output.

Current Zendesk flow:

```text
Zendesk chat, 33-36k/month
Zendesk email, 10-13k/month
KYC auto-tickets, 23-25k/month
FinCrime tickets, 8k/month
        |
        v
Manual review
        |
        v
CS action
        |
        v
No structured Product output
```

Current external-review flow:

```text
Trustpilot
Google Play
Apple App Store
        |
        v
Ad-hoc monitoring
        |
        v
No structured cadence
        |
        v
No routing
```

### Structural Gaps

1. App store and Trustpilot reviews have no ingestion, tagging, or routing process.
2. Zendesk ticket themes reach Product ad-hoc, not systematically.
3. There is no impact scoring, so volume alone drives attention instead of business impact.

### Target System

The target system has five layers.

#### Layer 1: Collection

All signals land in one unified ingestion pipeline.

Sources:

- Zendesk chat.
- Zendesk email.
- KYC tickets.
- Trustpilot API.
- Google Play API.
- Apple Store RSS.

#### Layer 2: Triage and Tagging

Zendesk Auto QA screens 100% of tickets.

Claude classifier tags:

- Intent.
- Sentiment.
- Domain.
- Severity.
- Churn risk.
- Country.

App store and Trustpilot reviews are collected weekly and converted into tagged theme digests.

#### Layer 3: Impact Scoring

Each issue receives a weekly impact score.

Formula:

```text
Impact score = Volume x Frequency x Revenue Impact x Strategic Importance
```

Output:

- Ranked weekly issue list.

Owner:

- Feedback Intelligence Lead.

#### Layer 4: Routing

Routing rules:

- P0: Engineering on-call, same day.
- P1: Product sprint, next sprint.
- P2: Product backlog, this quarter.
- P3: Backlog or review.

Cadence:

- Weekly digest to Product leads across all domains.
- Monthly review with CPO and Engineering leads.

#### Layer 5: Closed Loop

After a fix ships:

- Monitoring dashboard tracks impact.
- Ticket volume delta is measured against baseline.
- Result feeds into next week's scoring.
- Monthly summary shows what was fixed and what changed.

## Weekly Operating Rhythm

| Cadence | What happens | Owner |
| --- | --- | --- |
| Daily | Zendesk Auto QA flags sentiment spikes and churn signals | System to CS leads |
| Monday | App store and Trustpilot reviews collected; Claude digest generated | Feedback Intelligence Lead |
| Tuesday | Zendesk ticket volume by sub-tag reviewed; impact scores updated | CS Ops and Product |
| Wednesday | Top 5 issues presented; P0/P1 escalations confirmed | CS, Product, Engineering |
| Thursday | Jira tickets created or updated for confirmed P1+ issues | Product Managers |
| Monthly | Impact achieved, new roadmap proposals, sentiment trend reviewed | CPO, CS Head, Engineering |

## Part 2: Q3 Implementation Plan

## Month 1: Foundation, Weeks 1-4

Goal:

- Establish the pipeline, baselines, and tagging taxonomy.

### Week 1: Baseline and Audit

#### Task 1.1: Zendesk Sub-Tag Audit

Action:

- Review all active KYC, CS, and FinCrime Zendesk tags.
- Identify the top 10 sub-tags by volume.
- Find mislabelled categories, such as FinCrime issues tagged as KYC.

Output:

- Approved tag taxonomy document.

Owner:

- CS Ops Lead.

Time:

- 3 days.

#### Task 1.2: Establish Volume Baselines

Action:

- Pull 90-day Zendesk data.
- Count volume by domain and sub-tag.

Domains:

- CS.
- KYC.
- FinCrime.

Output:

- Q2 baseline table showing volume per sub-tag per month.

Owner:

- CS Analytics or QA Lead.

Time:

- 2 days.

#### Task 1.3: App Store and Trustpilot Audit

Action:

- Manually review the last 90 days of Google Play, Apple Store, and Trustpilot reviews.
- Tag reviews by theme.

Themes:

- KYC.
- Transfer.
- Refund.
- App performance.
- Registration.
- Fraud.
- Support.

Output:

- Theme frequency table.
- Top 5 themes per channel.

Owner:

- Feedback Intelligence Lead.

Time:

- 3 days.

#### Task 1.4: Impact Score Model Setup

Action:

- Build scoring spreadsheet using volume, frequency, revenue impact, and strategic importance.
- Calibrate weights with Product lead and CS Head.

Output:

- Working impact score model.
- First scored issue list.

Owner:

- Product Manager for KYC or Payments domain.

Time:

- 2 days.

### Week 2: Tagging and Triage Upgrade

#### Task 2.1: Zendesk Auto QA Configuration Review

Action:

- Audit current Auto QA rules.
- Confirm sentiment, churn risk, and intent flags are active.
- Add missing keyword rules.

New rules:

- KYC versus FinCrime split.
- Verification already approved pattern.
- Expired document pattern.

Output:

- Updated Auto QA ruleset.
- Rules tested in staging.

Owner:

- CS Ops Lead and Zendesk admin.

Time:

- 3 days.

#### Task 2.2: Claude Classifier Setup for Zendesk

Action:

- Build Claude API call that reads Zendesk ticket transcripts.
- Output intent tag, sentiment, domain, severity, and country.
- Test on 50 historical tickets.
- Validate accuracy against human tags.

Output:

- Working Claude tagger.
- Accuracy of at least 90% on test set.

Owner:

- Engineering, 1 developer for 3 days.
- QA Lead for validation.

Time:

- 4 days.

#### Task 2.3: App Store Ingestion Setup

Action:

- Connect Google Play Developer API.
- Connect Apple Store RSS feed.
- Create weekly pull script.

Output:

- Automated weekly review collection.
- Data lands in shared sheet or Notion.

Owner:

- Engineering, 1 developer.

Time:

- 2 days.

#### Task 2.4: Trustpilot Ingestion Setup

Action:

- Connect Trustpilot API.
- Use manual export if API access is not confirmed.
- Create weekly pull script.

Output:

- Trustpilot reviews available weekly in the same format as app store data.

Owner:

- Engineering, 1 developer.

Time:

- 1 day.

### Week 3: Routing and Digest

#### Task 3.1: Weekly Digest Template

Action:

- Design Claude prompt that reads tagged weekly ticket data and app store themes.
- Output top 5 issues by impact score, P0 flags, and trend changes versus prior week.
- Test on 2 prior weeks of real data.

Output:

- Working weekly digest prompt.
- First real digest produced.

Owner:

- Feedback Intelligence Lead and Product Manager.

Time:

- 3 days.

#### Task 3.2: Jira Routing Protocol

Action:

- Define Jira Epic, Feature, and Story structure for feedback-originated issues.
- Create Jira template for a feedback-originated issue ticket type.

Mandatory Jira fields:

- Source.
- Impact score.
- Evidence tickets.
- Baseline metric.
- Success metric.

Output:

- Jira template live.
- First 5 issues created from baseline data.

Owner:

- Product Manager.

Time:

- 2 days.

#### Task 3.3: P0 Escalation Protocol

Action:

- Define what triggers a P0 page.
- Wire Auto QA sentiment spike to Slack alert for CS Lead and Product on-call.

P0 examples:

- Volume spike greater than 50% in 24 hours.
- New issue type with revenue impact.
- Outage-level pattern.

Output:

- Documented P0 protocol.
- Alert tested.

Owner:

- CS Ops Lead and Engineering.

Time:

- 2 days.

### Week 4: First Full Cycle Run

#### Task 4.1: Run First Complete Weekly Cycle

Monday:

- Collect app store and Trustpilot reviews.

Tuesday:

- Run Auto QA and Claude tagger on Monday-Sunday ticket sample.

Wednesday:

- Hold first structured weekly review meeting.

Thursday:

- Create or update Jira issues.

Output:

- First weekly digest delivered to Product.
- Issues routed.
- Gaps identified.

Owner:

- Feedback Intelligence Lead.

Time:

- Full week.

#### Task 4.2: Weekly Review Meeting Agenda

Total time:

- 40 minutes.

Agenda:

1. Volume summary: tickets by domain versus prior week, 5 minutes.
2. Impact score top 5: new issues or rank changes, 10 minutes.
3. P0/P1 confirmations: any new critical issues, 5 minutes.
4. App store and Trustpilot themes: new signals, 5 minutes.
5. Routing decisions: who owns what this sprint, 10 minutes.
6. Prior week fixes: any ticket delta to report, 5 minutes.

#### Task 4.3: Calibration Check

Action:

- Compare Claude tagger output against human review on 20 tickets.
- Adjust prompts where accuracy is below 90%.

Output:

- Calibration log.
- Updated Claude prompt version.

Owner:

- QA Lead.

Time:

- 2 days.

## Month 2: Intelligence Layer, Weeks 5-8

Goal:

- Add scoring depth, domain-specific analysis, and Claude QA rollout for KYC.

### Weeks 5-6: Domain-Specific Dashboards

#### Task 5.1: Product Health Dashboard by Domain

Build per-domain dashboard for:

- KYC.
- Payments.
- FinCrime.
- CS.

Dashboard fields:

- Ticket volume by sub-tag, weekly trend.
- Impact score movement.
- App store and Trustpilot mentions of the domain.
- Open Jira issues from feedback.

Tool:

- Zendesk Explore plus Notion or Google Sheets.
- No new tooling required for Q3.

Owner:

- CS Analytics and Product Manager per domain.

Time:

- 1 week.

#### Task 5.2: Claude QA Rollout for KYC Domain

Action:

- Develop KYC-specific QA prompt.
- Include regulatory language check, procedural accuracy, and document guidance quality.
- Run 2-week calibration with KYC specialists.
- Compare AI scores against human scores on 30 tickets.

Output:

- KYC Claude QA prompt v1.
- Calibration report.

Owner:

- QA Lead and KYC Specialist.

Time:

- 2 weeks, running in parallel with weeks 5-6.

#### Task 5.3: Zendesk Macro Library for Top Feedback Patterns

Build or update macros for the top 5 KYC contact patterns confirmed in ticket analysis:

- `POST_APPROVAL_TRANSFER_PAUSED`, verified text from ticket #4458111.
- `WRONG_DOC_TYPE_[COUNTRY]`, country-specific versions.
- `EXPIRED_DOCUMENT_ALERT`.
- `KYC_STATUS_CHECK`.
- `KYC_TO_FINCRIME_REROUTE`.

Owner:

- CS Ops Lead.

Time:

- 3 days.

### Weeks 7-8: Formalise Feedback-to-Product Pipeline

#### Task 7.1: Monthly Product Review Format

Define monthly review output:

- Top 10 customer problems with evidence.
- Root cause analysis per problem.
- Fixes released this month plus impact delta.
- New roadmap proposals from feedback.
- Customer sentiment trend from app stores and Trustpilot score movement.
- Fraud and compliance trend.
- One-page executive summary.

Run first full monthly review.

Owner:

- Feedback Intelligence Lead compiles.
- CPO chairs.

Time:

- 1 week to compile.
- 90-minute review meeting.

#### Task 7.2: Confluence Knowledge Base Update

Action:

- Update CS SOPs using feedback patterns identified in months 1-2.

Priority sections:

- KYC post-approval handling.
- FinCrime versus KYC triage.
- Expired document response.
- Multilingual routing.

Owner:

- CS Ops Lead.
- Use 20% of freed QA resource per QA strategy.

Time:

- Ongoing through Q3.

#### Task 7.3: Claude QA KYC Full Deployment

Action:

- Deploy Claude agent for KYC ticket evaluation.
- Use two-layer model: Auto QA screening plus Claude evaluation.
- Launch QA Specialist review UI.
- Deliver structured feedback to KYC agents.

Output:

- KYC IQS tracking started.
- First coaching reports generated.

Owner:

- QA Lead and Engineering.

Time:

- End of week 8.

## Month 3: Scale and Optimise, Weeks 9-13

Goal:

- Run the full system, measure impact, and prepare Q4 roadmap.

### Weeks 9-10: Measurement and Validation

#### Task 9.1: 60-Day Impact Measurement

Action:

- Compare ticket volumes by sub-tag against Q2 baselines.

Check against Q3 targets:

- KYC total tickets: -25%.
- Post-approval confusion: -60%.
- Wrong document type: -50%.
- App store and Trustpilot rating: flat or improving.

Output:

- Impact report.
- Gaps identified.

Owner:

- Feedback Intelligence Lead and CS Analytics.

Time:

- 1 week.

#### Task 9.2: Digest Quality Review

Action:

- Review 8 weeks of weekly digests.
- Check whether the top 5 issues were actionable.
- Check whether routing reached the right team.
- Check whether P0 alerts were accurate.
- Adjust Claude digest prompt based on findings.

Output:

- Prompt v2.
- Updated routing rules.

Owner:

- Feedback Intelligence Lead.

Time:

- 3 days.

### Weeks 11-12: FinCrime Domain Extension

#### Task 11.1: Claude QA Rollout for FinCrime Domain

Action:

- Apply the same two-layer QA model to FinCrime tickets.
- Run KYC/FinCrime cross-domain calibration.
- Ensure triage split accuracy is above 95%.

Owner:

- QA Lead and FinCrime Specialist.

Time:

- 2 weeks.

#### Task 11.2: FinCrime Feedback Digest Integration

Action:

- Add FinCrime-specific signals to weekly digest.

Signals:

- Escalation volume.
- Repeat contacts.
- False positive rate.

Owner:

- Feedback Intelligence Lead.

Time:

- 2 days.

### Week 13: Q3 Close and Q4 Plan

#### Task 13.1: Final Q3 Monthly Review

Action:

- Produce full operating model monthly review output.
- Deliver executive summary to CPO.
- Create Q4 roadmap proposals from 3 months of feedback data.

Owner:

- Feedback Intelligence Lead and Product leads.

Time:

- 1 week to compile.

#### Task 13.2: System Documentation

Action:

- Document the full feedback system in Confluence.
- Cover collection, tagging, scoring, routing, and measurement.
- Create onboarding guide for new team members.

Owner:

- CS Ops Lead.

Time:

- 3 days.

## Part 3: Organisational Structure

### Current Structural Problem

Feedback is currently owned by no single person end-to-end:

- CS owns Zendesk.
- Product receives ad-hoc signals.
- QA reviews quality.
- Nobody owns the pipeline from signal to Jira ticket.

The result is roughly 75,000 monthly signals fragmented into silos, with no reliable conversion to product outcomes.

### Target Structure

```text
CPO
 |
 +-- Head of Customer Service
 |    |
 |    +-- CS Ops Lead
 |    |     owns: Zendesk taxonomy, macros, SOPs, triage rules
 |    |
 |    +-- QA Lead
 |    |     owns: Auto QA, Claude QA, IQS, coaching
 |    |
 |    +-- Feedback Intelligence Lead [new]
 |          owns: digestion pipeline, weekly digest, app store and
 |          Trustpilot monitoring, impact scoring, monthly review,
 |          routing to Product
 |
 +-- Product Manager, KYC / Onboarding
 |     owns: KYC feedback to roadmap; BRD v3.1 execution
 |
 +-- Product Manager, Payments / Transfers
 |     owns: payment feedback to roadmap
 |
 +-- Product Manager, FinCrime / AF
 |     owns: FinCrime feedback to roadmap
 |
 +-- Engineering on-call rotation
       owns: P0 response; API builds such as KYC Details API
```

### Role: Feedback Intelligence Lead

This is the single most important structural change. Without this role, the system degrades back to ad-hoc.

Responsibilities:

- Run weekly ingestion cycle from Monday collection to Tuesday triage to Wednesday review.
- Maintain and improve the Claude digest prompt.
- Own the impact scoring model and update scores weekly.
- Produce and present the monthly product review.
- Manage app store and Trustpilot monitoring.
- Track feedback-originated Jira issues from creation to resolution.
- Report ticket volume deltas against baselines monthly.

Profile:

- Strong analytical background.
- Comfortable with Zendesk, basic API data, and Claude prompting.
- Ideally from CS analytics or product operations.
- Can be an internal promotion from QA or CS Ops.

Time allocation:

- Full-time in months 1-2 during system build.
- 60% ongoing from month 3.

### Role: CS Ops Lead

Expanded responsibilities:

- Own Zendesk tag taxonomy and update quarterly.
- Own macro library for feedback-originated CS patterns.
- Own Confluence SOP updates driven by feedback signals.
- Attend weekly review as voting member on P0/P1 routing decisions.

### Role: QA Lead

Expanded responsibilities:

- Own Claude QA rollout for KYC in month 2 and FinCrime in month 3.
- Run monthly calibration of Claude scores versus specialist scores on 10 tickets per domain.
- Track IQS by domain: CS, KYC, FinCrime.
- Feed QA-identified product gaps directly to Feedback Intelligence Lead, not only to agents.

### Role: Product Managers

Expanded responsibilities:

- Attend weekly feedback review every Wednesday for 40 minutes.
- Own their domain's impact score list in Jira.
- Report monthly on feedback-originated issues resolved and impact achieved.
- Include at least one feedback-originated P1 issue in sprint planning when one exists.

### Role: Engineering On-Call

Expanded responsibilities:

- Treat P0 feedback signals as engineering alerts.
- Join ad-hoc P0 call within 2 hours of alert.
- Assign named engineers to Q3 commitments such as KYC Details API and Sumsub webhook builds.

### What This Structure Does Not Need

- No new headcount beyond the Feedback Intelligence Lead, with internal appointment preferred.
- No new tools for Q3.
- No material new budget beyond Claude API usage cost.

## Part 4: Q3 Targets and Success Criteria

| Metric | Baseline | Q3 Target | Measurement |
| --- | --- | --- | --- |
| Ticket volume reduction, KYC | About 24k/month | -25% | Zendesk by sub-tag |
| Ticket volume reduction, Payments | About 46k/month CS total | -15% chat | Zendesk by intent |
| Post-approval confusion contacts | Dominant June cluster | -60% | Verification already approved tag |
| App Store rating, iOS | 4.8 | Maintain or +0.1 | App Store Connect |
| App Store rating, Android | 4.8 | Maintain or +0.1 | Google Play Console |
| Trustpilot score | Current | Stable or improving | Trustpilot dashboard |
| Weekly digest delivery | 0, not running | 100% on time by week 5 | Internal tracking |
| Feedback to Jira routing time | Ad-hoc | Less than 48h from signal to Jira | Jira creation timestamp |
| Claude QA, KYC IQS | Not measured | At least 96% from month 2 | QA dashboard |
| P0 escalation response time | Not defined | Less than 2h from alert | Incident log |

## Monday Morning Start

Do these first:

1. Appoint the Feedback Intelligence Lead, internal or external.
2. Pull 90-day Zendesk data by sub-tag and establish baselines.
3. Fix the Zendesk tag taxonomy, especially the KYC versus FinCrime split.
4. Connect Google Play and Apple Store APIs.
5. Run the first weekly review in week 3, even if imperfect.

The system does not require a big bang. It requires discipline, one owner, and a weekly meeting that produces Jira tickets.

## Implementation Checklist

### Week 1

- [ ] Feedback Intelligence Lead appointed.
- [ ] Zendesk sub-tag audit completed.
- [ ] Q2 volume baseline created.
- [ ] App store and Trustpilot 90-day audit completed.
- [ ] Impact score model drafted.

### Week 2

- [ ] Auto QA rules reviewed and updated.
- [ ] Claude Zendesk classifier tested on 50 tickets.
- [ ] Google Play ingestion connected.
- [ ] Apple Store RSS ingestion connected.
- [ ] Trustpilot ingestion approach confirmed.

### Week 3

- [ ] Weekly digest prompt created.
- [ ] Jira feedback-originated issue template created.
- [ ] P0 escalation protocol documented and tested.

### Week 4

- [ ] First complete weekly cycle run.
- [ ] First weekly review held.
- [ ] First feedback-originated Jira issues created.
- [ ] Claude tagger calibration completed.

### Weeks 5-8

- [ ] Product health dashboards built.
- [ ] KYC Claude QA prompt calibrated.
- [ ] KYC macro library launched.
- [ ] Monthly review format approved.
- [ ] Confluence SOP updates started.
- [ ] KYC Claude QA deployed.

### Weeks 9-13

- [ ] 60-day impact measurement completed.
- [ ] Weekly digest quality reviewed.
- [ ] FinCrime Claude QA rollout started.
- [ ] FinCrime signals added to weekly digest.
- [ ] Q3 final review completed.
- [ ] Q4 roadmap proposals created.
- [ ] Feedback system documented in Confluence.
