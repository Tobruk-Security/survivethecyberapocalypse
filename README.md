# Survive the Cyber-apocalypse — Survival Toolkit

Companion resources for *Survive the Cyber-apocalypse: A practical guide for Australian organisations to survive and thrive in 2027* by Dr. Duncan Unwin, PhD, published by Tobruk Security.

**Version 0.2 — 30 December 2026.** These editable Word and Excel templates support the revised manuscript. All worked examples are fictional. Use them proportionately to your organisation’s risks, capacity and existing arrangements.

## Start here

Download the individual workbook or document you need. Microsoft Word and Excel formats allow readers to use them without an account or specialised governance platform. Save your own copies. In workbooks, pale yellow cells are working inputs; blue-grey cells are guidance, fictional examples or calculated outputs. Rows labelled EXAMPLE are illustrative: exclude them when reporting real work. Use the blank rows, add rows to the tables as needed, and extend formula cells and dropdown validation when adding records. The worksheets are intended mainly for editing on screen; use Word forms for printable working copies and select the necessary rows/columns for printouts of wide registers.

If you already keep a risk register, incident plan or asset inventory, use it rather than duplicating it. The companion resources are organising tools, not a requirement to maintain ten separate administrative processes. Start with the readiness check and the action plan, progressively develop the supporting records, and keep the evidence in its authoritative location. Do not wait for all the paperwork to be completed before addressing a serious exposure.

| Download | Chapters | When to use it |
|---|---|---|
| [Readiness check and one-page strategy](T01-readiness-and-strategy.docx) | 1, 4 | Initial management discussion; three essential activities, seven readiness questions and commitments. |
| [Business risk register](T02-business-risk-register.xlsx) | 5 | Assess seven asset classes and five threat classes; separate severity from tolerance; document treatment and evidence. |
| [Systems and supplier inventory](T03-systems-and-supplier-inventory.xlsx) | 5 | Trace risks to systems, data, owners, managers, agreements and suppliers. Initial supplier-dependence review. |
| [Protection and supplier assurance](T04-protection-and-supplier-assurance.xlsx) | 6, 11 | Ten protection areas including all Essential Eight controls; three-horizon plan, vulnerability work list, risk-based supplier review and customer assurance pack. |
| [Payment and identity verification](T05-payment-and-identity-verification.docx) | 3, 6 | Hold, verify, check destination, approve, record and reconcile; exercise absent approver and altered request. |
| [Detection and reporting](T06-detection-and-reporting.xlsx) | 7 | Agree whole-estate, risk-specific and business monitoring, service responsibilities, escalation, handoff and testing. |
| [Cyber incident management plan](T07-incident-management-plan.docx) | 8 | First hour, activation/authority, offline contact card, incident and notification logs, exercise and scorecard. |
| [Business continuity and recovery](T08-continuity-and-recovery.xlsx) | 9 | Define minimum service, calculate RTO/RPO, design/test workaround, request eradication evidence and authorise safe return. |
| [Adaptation review and AI evaluation](T09-adaptation-review-and-AI-evaluation.xlsx) | 10 | Continuous improvement, AI evaluation and full cost comparison, review agenda and OODA exercise. |
| [90-day plan and governance dashboard](T10-90-day-plan-and-governance-dashboard.xlsx) | 12 | Coordinate a single action list, management checkpoints, capacity, dashboard and decisions. Complete initials or names, dates, test evidence and remaining risk in your working copy. |

## How the tools connect

Use stable references. The examples below are fictional; create your own identifiers.

| Example | Business risk and dependencies (T02–T03) | Parent action (T04, T10) | Follow through |
|---|---|---|---|
| R1 | Loss of production scheduling: D1 planning, D2 equipment and controls, D3 email/identity if shared | P1: verify protected copies, safe alternative scheduling and restoration | T06 monitoring and provider handoff; T07 response authority; T08 minimum scheduling in one working day and recovery tests; T09 improvements. |
| R2 | Supplier-payment diversion: D3 email/identity, D4 accounting and supplier records, D5 banking/payment service | P2: independent verification and alternate approver | T05 held and verified payments; T06 business and security monitoring; T07 exercise CEO absent; T08 approved alternate payment capability and reconciliation; T09 corrective actions. |

Keep one **action ID** for each commitment across the records. Use P1/P2 directly for the same commitments, or e.g. P1.1 for a distinct work package; cross-reference its parent and do not double-count effort or cost. Example rows are labelled EXAMPLE; use your own IDs in the blank working rows. Put the actual evidence reference, accountable owner and review date in T10. Risk severity is distinct from the management decision about tolerance; a completed task or installed control is not proof it works.

Start now/first week; review by days 30, 60 and 90. Agree realistic local targets and track what was actually achieved, unknowns, important exceptions, decisions and the next funded backlog. Do not postpone urgent measures until a checkpoint.

Use the supplier inventory or protection assurance register as your main supplier record, not both as duplicate master lists. Make one the source and reference it in the other. For larger technical issues, use the vulnerability work list and summarise only material risk-linked actions in the 90-day plan. Reconcile at reviews; these resources deliberately do not use external workbook links or macros.

## Important operating notes

- Horizons 1, 2 and 3 represent priorities, not successive month-long phases. Start urgent work now and act on credible incident signals immediately. Deferred work needs an owner, reason, interim treatment if necessary and a review date. Material risks outside tolerance need management escalation.
- The 90-day capacity sheet requires explicit available, committed and reserve values; blank inputs produce no calculated remaining balance. The fictional 12-person firm has 52 staff hours (44 committed, 8 reserved) and 24 provider hours (20 committed, 4 reserved), conditional on the provider quotation. The manufacturer example has 52 IT coordination hours plus 26 operations/finance review hours combined, excluding additional specialist work and reserves to be agreed. These are alternative whole-period examples, not monthly allocations. A negative balance indicates a resource gap. Use local quotes, staff availability and estimates, exclude the example rows, and reconcile commitments by period against the action list. Reserve capacity for unexpected urgent work.
- The recovery calculator expresses time in the stated hours basis. Its planning example uses eight operating hours per working day, with minimum service target of 8 hours, normal system RTO of 40 hours and RPO of 4 hours. Test the inputs and actual recovery; choose stricter targets where necessary. For D4 accounting the example RTO is 40 operating hours (48 hours workaround less 8 transition) and RPO 8 operating hours based on one working day of reconstructable records. D3 has a 2-hour trusted-access allocation where a 4-hour order-service target leaves 2 hours for validation and mobilisation; set a separate message/data RPO. D5 is a payment capability target, not a promise of bank restoration. For OT configurations, use the last approved, tested configuration and specialist safety requirements instead of forcing a transaction-rate formula. Cloud hosting alone is not a separate immutable backup service; confirm scope and demonstrate restore.
- The AI trial example is fictional: baseline total $1,250, AI-assisted total $1,300. A tool is not approved merely because it saves time. Confirm critical cases, false leads, human verification, scope, safety, privileges and data/supplier conditions.
- Protect populated business copies, contact cards, evidence and risk records against unauthorised access. Do not commit your organisation's completed files, account details, credentials, vulnerabilities or confidential information to a public repository. Keep a secure offline copy of emergency arrangements.
- These are proposed practical worksheets, not certifications, guarantees or substitutes for qualified advice or applicable obligations. Obtain appropriate cyber, legal and safety review. Only perform authorised technical testing; do not make unsafe changes to plant or clinical equipment.

## Further Australian guidance

- [ASD small business cyber security handbook](https://www.cyber.gov.au/publication/small-business-cyber-security-handbook)
- [ASD frontier AI cyber threat considerations for boards of directors](https://www.cyber.gov.au/publication/frontier-ai-cyber-threat-considerations-for-boards-of-directors)
- [ASD incident reporting and support](https://www.cyber.gov.au/report-a-cyber-security-incident) (ASD hotline 1300 292 371)
- [ASD incident response planning](https://www.cyber.gov.au/publication/cyber-security-incident-response-planning-practitioner-guidance)

## Licence

Copyright © 2026 Tobruk Security Pty Ltd.

The original companion templates and README in this release are licensed under the GNU General Public License, version 3 (GPL-3.0-only). See the full [LICENCE text](LICENSE). The book itself is not released under this licence. Links to external guidance are references, not a grant of rights over third-party materials. The templates are provided without warranty; review and adapt them to your own circumstances.

Repository: https://github.com/Tobruk-Security/survivethecyberapocalypse

Publisher: Tobruk Security · Brisbane, Australia · info@tobruksecurity.com
