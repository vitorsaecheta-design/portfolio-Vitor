# Case study: AI-native operation (Sportsbook and CRM)

**All data is hypothetical.** Meetings, squads, sprint results, vendor proposals and usage events are simulated. No real company, client or employer data is used. Simulated events carry `is_simulation: true`.

## The idea
A senior PM and a CRM manager run an end-to-end launch with AI operating the stack (Jira, Notion, Figma, Amplitude, Customer.io, GitHub). The human decides. The AI simulates the other teams, executes and keeps the record. Every statement is tagged: decided by me, inferred by the AI, simulated, or still undefined.

## Sportsbook launch (PM)
- Scope: a proprietary sportsbook, 24 weeks to launch plus 4 weeks live, in five deliveries (core platform, settlement and cash out, feed and fallback, integrated testing, home/loyalty/VIP/tracking).
- Key decision: hybrid odds. Tier 1 football priced in-house with the vendor feed as automatic fallback; Tier 2 from a vendor feed. Vendor comparison by a weighted scorecard and a term sheet.
- Artifacts: PRD, sprint plan, tracking plan, RFP, decision record, risk log.
- Simulated go-live: 28 days of fictional events in Amplitude's HTTP API format.
- Clickable app: [prototypes/sportsbook-clickable](../prototypes/sportsbook-clickable/index.html) (fictional data, source visible). Live version: https://claude.ai/artifact/9G9EuWdaiH1r1dES4enZLw

## CRM lifecycle
- International market (Curaçao and Anjouan licences), platforms studied: Optimove, Smartico, GR8, Customer.io.
- Prototype for building journeys and schedules: [prototypes/crm-lifecycle-studio](../prototypes/crm-lifecycle-studio/index.html).
- Automations were only drafted, never published.

## What it shows
- A clear line between human decisions and AI work.
- A traceable record of decisions, assumptions and risks.
- A Claude vs Gemini comparison on the same scope (prototyping, automation, tool access).

## Limits
No real business results are claimed. Open items stay marked as [TBD]:
- Design fixes in Figma (blocked by the Starter plan limit).
- Shadow-mode and load-test targets.
- Vendor sports coverage beyond Tier 1 football.
- CRM bonus schedule (28 to 32% or 22 to 32% of GGR).
- Target countries per licence.
