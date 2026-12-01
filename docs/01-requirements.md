# 01 – Requirements

**Project:** Smart Service Cloud Case Management
**Status:** Draft v0.1 · **Owner:** Madhuri Nuthi

> Brightline Home Appliances is a fictional company. All figures are sample data for this portfolio project.

## Business problem

Brightline Home Appliances has 40 support agents handling about 2,000 cases a week by email, web and phone.

- Every case lands in one general queue, and someone triages it by hand.
- About 1 in 5 cases misses its first-response target.
- Escalations happen by email, so nothing is tracked.
- Managers learn about breaches only after a customer complains.

## Business requirements

| ID | Requirement |
|---|---|
| BR-1 | New cases go to the right team automatically, without manual triage. |
| BR-2 | Each case gets a response and resolution deadline based on its priority and the customer's support tier. |
| BR-3 | Agents and managers are warned *before* a case breaches, and breached cases escalate automatically. |
| BR-4 | An external customer-notification system is told when a case escalates or closes. |
| BR-5 | Managers can see every at-risk case in one place. |
| BR-6 | Admins can change routing and SLA rules without a code deployment. |

## Functional requirements (MVP)

| ID | Requirement | Traces to |
|---|---|---|
| FR-1 | On case creation, assign a queue based on product line and case type. | BR-1 |
| FR-2 | Calculate response and resolution due times from priority × customer tier, within business hours. | BR-2 |
| FR-3 | Recalculate due times when priority or tier changes. | BR-2 |
| FR-4 | Every 15 minutes, flag cases with less than 25% of their time left as "At Risk". | BR-3 |
| FR-5 | When a case breaches, raise its priority, reassign it to the escalation queue and notify the owner's manager. | BR-3 |
| FR-6 | Send escalation and closure events to the external system; retry failures up to 3 times. | BR-4 |
| FR-7 | Agent console (LWC): my team's cases with SLA countdown, search, filter, sort and pagination. | BR-5 |
| FR-8 | Selecting a case in the list shows its details and history in a side panel. | BR-5 |
| FR-9 | Routing and SLA rules are stored as configuration, editable in Setup. | BR-6 |
| FR-10 | Every error and failed callout is logged, and support can retry it from the console. | BR-4 |

## Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-1 | **Bulk-safe:** a Data Loader import of 10,000 cases completes with no governor-limit errors. No SOQL or DML inside loops. |
| NFR-2 | **Security:** Apex runs in user mode and respects CRUD, FLS and sharing. Access is granted through permission sets only, not profiles. |
| NFR-3 | **Testing:** at least 85% coverage with meaningful assertions and bulk tests of 200+ records. |
| NFR-4 | **Reliability:** logs are never lost, even when the failing transaction rolls back. |
| NFR-5 | **Performance:** the agent console loads 50 rows in under 2 seconds. |

## Out of scope (MVP)

- Omni-Channel routing
- Email-to-Case and Web-to-Case setup
- Experience Cloud customer portal
- Agentforce (planned as a later add-on)

## Open questions

- [ ] Which requirement above is weakest or riskiest as written? *(exercise)*
- [ ] What do standard Entitlements and Milestones already give us for FR-2 to FR-5, and what can't they do? *(input for ADR-001)*