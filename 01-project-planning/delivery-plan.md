# Delivery plan – 12-week reconciliation workflow project

Illustrative portfolio example; no real client or employer data.

| Phase | Weeks | Lead | Deliverable / milestone | Dependency | Exit gate |
|---|---|---|---|---|---|
| Initiation | 1 | Project lead | Charter and sponsor approval | None | Scope and funding authorised |
| Discovery | 2–3 | Operations SME | Current-state map and baseline sampling | Charter | Operations agrees baseline |
| Design | 4–5 | Business analyst | Future-state process, controls, requirements | Discovery | Risk/control owner approval |
| Configuration | 6–7 | Technology lead | Configured workflow and test environment | Design | Technical smoke test passed |
| Test and UAT | 8–9 | Operations test lead | Test evidence and remediation log | Configuration | No critical defects; control approval |
| Pilot and training | 10 | Training lead | Pilot results; trained user roster | UAT | 100% assigned users trained |
| Go-live and hypercare | 11 | Operations owner | Go/no-go decision and live support | Pilot | Support and rollback plan agreed |
| Transition | 12 | Operations owner | BAU handover and closure | Hypercare | Acceptance and open-action ownership |
| Benefits review | 30 days after launch | Sponsor | KPI comparison | Go-live | Review and agreed follow-up |

## Milestone calendar

```mermaid
gantt
    title Illustrative 12-week delivery sequence
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Planning
    Initiation       :a, 2027-01-04, 7d
    Discovery        :b, after a, 14d
    Design           :c, after b, 14d
    section Delivery
    Configuration    :d, after c, 14d
    Test and UAT     :e, after d, 14d
    Pilot and training :f, after e, 7d
    Go-live and hypercare :g, after f, 7d
    Transition       :h, after g, 7d
```

Dates are illustrative calendar weeks, not a live schedule.

## Delivery controls

- Weekly plan review: confirm milestone evidence, forecast dates, dependencies and owner.
- Critical path runs through design, configuration, UAT, pilot and go-live; any delay triggers a revised forecast.
- Sponsor approval is required for baseline changes. Keep original baseline and approved revised baseline separate.
- Budget ceiling: €60,000, including €10,000 contingency. Contingency release requires sponsor approval.

## Reusable milestone tracker

| Milestone | Baseline date | Forecast date | Actual date | Owner | Status | Evidence / next action |
|---|---|---|---|---|---|---|
| [Name] | | | | | Not started | |
