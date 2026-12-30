# Case study: CRM setup for an international betting launch

A simulated 12-week CRM Lifecycle setup for a greenfield sportsbook and casino launch. **All results below are hypothetical and marked as simulated. No real player data, no real campaigns, nothing was sent.**

## Scenario
- Brand: BetTF (fictional). Role: CRM Manager, reporting to the CMO.
- International market under Curaçao and Anjouan licenses. Brazil is out of scope.
- 12 weeks, Go-Live on week 7, first live month in weeks 8 to 11, portfolio case in week 12.

## What I decided and built
- **Ownership.** CRM is the intelligence layer in the middle of the journey. Licensing, allowed countries and VPN handling sit with Legal, Product and Security. CRM consumes suppression lists and picks countries per campaign.
- **Bonus economics.** Bonus is always measured on GGR, never NGR, with a hard cap. The monthly schedule range is still **[TBD]**.
- **Segmentation.** Value classes by monthly GGR (mass, medium, high value, VIP, negative), three segmentation windows (registration or first deposit, 48 hours, 7 days) and an RFM engine that is 80% automatic and 20% manual.
- **Journeys.** 11 automations drafted in Customer.io (welcome in three parts, in-life, win-back after 60 days of inactivity, loyalty in three parts, VIP in two parts, RFM triggers). Drafts only, never published.
- **Measurement.** A 15% global holdout, with sample size calculated before launch, to read incrementality instead of raw conversion.
- **Launch.** UAT with a seed list, a rollback runbook and a go/no-go committee.
- **Cockpit.** A clickable Lifecycle Studio prototype with license selector, journey lane and executive view, using fictional data.

## Simulated first-month readout (hypothetical)
| Indicator | Value |
| --- | --- |
| Registrations | 42,000 |
| Registration to FTD | 27% |
| Month-1 retention | 41% |
| Holdout lift on 2nd deposit | +4.1 pp |
| Messages sent to suppressed countries | 0 |

## Stack
Customer.io (drafts), Notion, Jira, Amplitude (simulation mode), Figma, Miro.

Contact: vitor.saecheta@gmail.com · [LinkedIn](https://www.linkedin.com/in/vitorsaecheta)
