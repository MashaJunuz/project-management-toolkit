# Risk register and escalation framework

Worked example as at the end of week 7. Scores are illustrative, not empirical probabilities.

Likelihood (L) and impact (I): 1 low to 5 high. Score = L × I. High: 15–25; medium: 6–14; low: 1–5. Critical compliance or security concerns escalate immediately regardless of score.

| ID | Risk | L | I | Score | Response and trigger | Owner | Review |
|---|---|---:|---:|---:|---|---|---|
| R01 | UAT delayed by limited SME capacity | 4 | 4 | 16 | Reserve backup testers; escalate if coverage unconfirmed before W8 | Ops test lead | W8 |
| R02 | Approval segregation fails | 3 | 5 | 15 | Negative access tests; block release for critical control failure | Control owner | W9 |
| R03 | Workflow platform configuration overruns | 3 | 4 | 12 | Freeze agreed requirements; reforecast if milestone slips >5 working days | Technology lead | Weekly |
| R04 | Staff revert to spreadsheets | 3 | 3 | 9 | Role-based training and pilot feedback; intervene if adoption <90% | Training lead | W10 |
| R05 | Queue completeness is unreliable | 2 | 5 | 10 | Daily source-to-queue checks; stop pilot if unexplained variance | Ops owner | W10 |
| R06 | Contingency depleted before launch | 2 | 4 | 8 | Review commitments and forecast weekly; escalate projected cost >€60k | Project lead | Weekly |

## Management approach

For each review, confirm the owner, mitigation action and due date; reassess residual likelihood and impact after evidence of mitigation. An actual occurrence becomes an issue with an action owner and deadline. Material risks are reviewed at steering meetings.

## Blank risk register

| ID | Event / cause / impact | L | I | Score | Mitigation | Residual score | Owner | Due | Status |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | Open |
