# Scope and operational control design

**Illustrative current state:** reconciliation exceptions are recorded across spreadsheets and emails. Manual handoffs make ownership, escalation and evidence inconsistent.

## Future-state workflow

```mermaid
flowchart TD
 A[Receive exception] --> B[Log unique ID and classify]
 B --> C[Assign owner and SLA]
 C --> D[Investigate and attach evidence]
 D --> E{Independent approval required?}
 E -->|Yes| F[Checker reviews proposed resolution]
 F -->|Rejected| D
 F -->|Approved| G[Close with audit record]
 E -->|No under approved control rules| G
 C --> H[Escalate overdue exception]
 H --> D
 G --> I[Report trends and review quality]
```

## Control requirements

| ID | Control | Evidence | Owner |
|---|---|---|---|
| C01 | Unique exception ID and mandatory fields | Record validation test | Operations |
| C02 | Role-based access and segregated approvals | Access matrix and negative tests | Technology / Control owner |
| C03 | SLA assignment and overdue escalation | Timestamped escalation test | Operations |
| C04 | Closure reason and supporting evidence retained under policy | Sample record review | Control owner |
| C05 | Daily queue completeness check against source totals | Reconciliation log | Operations |
| C06 | Approved change and rollback procedure | Release approval and dry-run | Technology |

## Change request template

| Field | Entry |
|---|---|
| Request ID / date | |
| Requested change and rationale | |
| Business benefit and alternatives | |
| Scope, schedule and cost impact | |
| Control, security and training impact | |
| Decision (approve / reject / defer) | |
| Sponsor and risk owner approval | |
| Updated plan and communication owner | |

No material scope or control change enters the delivery baseline without approval.
