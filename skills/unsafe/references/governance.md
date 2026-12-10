# Governance, risk, and compliance

Governance goes stale when the control mechanism is mistaken for the control objective. Regulations and frameworks (SOX, SOC 2, ISO 27001, PCI DSS, HIPAA and similar) state objectives. They rarely prescribe meetings, tickets, or screenshots; those are an organization's own historical implementation.

The usual objectives behind change and access controls:

- Changes are authorized and reviewed by someone other than the author.
- Changes are tested before they reach production.
- Every production change is traceable to who made it, who approved it, and why.
- Access follows least privilege and is logged.
- Evidence of all of the above exists and can be produced.

An automated pipeline with branch protection, required review, required checks, and immutable logs meets every one of these more reliably than a manual process, and produces the evidence as a by-product. When advising someone in a regulated environment, start from the objective, show the automated control that satisfies it, and suggest involving the auditor or compliance team early. They generally prefer a control that cannot be bypassed to one that relies on people remembering.

For CABs and change windows, see [change-and-release.md](change-and-release.md).

## Contents

- Segregation of duties by org chart
- Screenshot evidence and audit scrambles
- Hand-filled change tickets
- Security as an end-stage gate
- Architecture review boards
- Tool and technology approval committees
- Ticketed or standing production access
- Phase-gate project governance
- Policy by PDF
- Mandatory document templates

## Segregation of duties by org chart

- **Looks like:** developers may not deploy; a separate operations or release team pushes the button; "the person who wrote it cannot touch production".
- **Why it's outdated:** the objective is that no single person can put unreviewed change into production. Handing the deploy to someone who does not understand the change adds delay and a handoff, not assurance.
- **Instead:** enforce the separation in the pipeline. Branch protection and mandatory review by a second person, required automated checks, deploys performed only by the pipeline, no direct production write access, signed artifacts, and an immutable audit log. The author can trigger the deploy; the system guarantees it was reviewed.
- **First step:** walk the auditor through the pipeline controls for one service and ask whether they satisfy the control as written.

## Screenshot evidence and audit scrambles

- **Looks like:** weeks of evidence gathering before each audit; screenshots of settings pasted into documents; control spreadsheets updated by hand; compliance as an annual event.
- **Why it's outdated:** point-in-time evidence proves the control worked on the day of the screenshot. It is expensive and says little about the other 364 days.
- **Instead:** continuous compliance. Policy as code evaluated in pipelines and against live infrastructure, evidence collected automatically from system APIs, drift detected and alerted on, controls tested continuously.
- **First step:** pick the control with the most manual evidence effort and automate its collection.

## Hand-filled change tickets

- **Looks like:** every deploy needs a change ticket typed out by hand; "every commit must reference a ticket" enforced by hook; tickets written after the fact to satisfy the record.
- **Why it's outdated:** the record is a manual copy of information the tooling already holds, and manual copies are late and wrong.
- **Instead:** generate the change record from the pipeline: commits, pull request, reviewers, test results, artifact, deploy time, and outcome, linked automatically. Traceability comes from the system of record itself.
- **Still legitimate:** linking work to its reason is valuable. Make it automatic and lightweight rather than a gate.

## Security as an end-stage gate

- **Looks like:** security review scheduled just before release; an annual penetration test as the main assurance; a security team that approves or blocks via a ticket queue; findings delivered as a PDF.
- **Why it's outdated:** problems are found when they are most expensive to fix, and the security team becomes a bottleneck that teams route around.
- **Instead:** security built into the flow. Threat modeling at design time for significant changes; static analysis, dependency and secret scanning, and infrastructure-as-code checks in CI; automated dependency updates; secure defaults in shared platforms and templates ("paved roads"); security engineers enabling teams rather than gating them. Supply-chain measures such as SBOMs and build provenance.
- **Still legitimate:** penetration tests and independent assessments as a complement, and focused human review of high-risk designs (authentication, cryptography, payment flows).
- **First step:** add dependency and secret scanning to CI in report-only mode, then start failing builds on new high-severity findings.

## Architecture review boards

- **Looks like:** designs submitted to a committee for approval before work starts; architects who do not work in the code; long waits for a slot; standards documents nobody consulted the teams about.
- **Why it's outdated:** it centralizes decisions away from the people with the most context, and delays work for a review that cannot go deep.
- **Instead:** decisions made by the team that owns the outcome after seeking advice from those affected and those with expertise (the "advice process"); architecture decision records; lightweight written RFCs with asynchronous comment; architects embedded with or enabling teams; automated fitness functions that check architectural rules in CI.
- **Still legitimate:** decisions that are expensive to reverse and cross many teams deserve broad review. Keep that set small.
- **First step:** start recording decisions as short ADRs in the repo. It builds the habit and the visibility an ARB was meant to provide.

## Tool and technology approval committees

- **Looks like:** months to get a library, SaaS tool, or language approved; a mandated standard stack with no exceptions; shadow IT as the result.
- **Why it's outdated:** it trades all local productivity for central control, and the control is illusory once people work around it.
- **Instead:** paved roads: make the supported choice the easiest one, with a well-maintained platform and templates. Allow departures when a team accepts ownership of the cost. Automate the checks that mattered (licence scanning, vulnerability scanning, data-handling review by risk tier). Publish a technology radar rather than a whitelist.
- **First step:** define a fast lane for low-risk tools (no customer data, permissive licence) with a same-week answer.

## Ticketed or standing production access

- **Looks like:** a ticket to another team for every production query or config change; or, at the other extreme, engineers holding permanent admin rights.
- **Why it's outdated:** the first is slow enough to prolong incidents; the second fails least privilege.
- **Instead:** just-in-time, time-boxed, audited access; break-glass procedures for emergencies; self-service operational actions exposed through tooling so raw access is rarely needed.

## Phase-gate project governance

- **Looks like:** stage gates with required deliverables; steering committee go/no-go decisions; business cases with multi-year benefit projections; PMO templates.
- **Why it's outdated:** gates check documents, not reality, and commit funds on forecasts made when least is known.
- **Instead:** fund teams and outcomes rather than projects; make small bets, review real results frequently, and stop or extend funding accordingly (lean portfolio approaches, *Beyond Budgeting*-style rolling review).
- **First step:** add "what have we learned from what shipped?" to the next steering review, ahead of the plan-conformance slides.

## Policy by PDF

- **Looks like:** engineering policies as long documents on a wiki; annual attestation that everyone has read them; compliance relying on people remembering.
- **Why it's outdated:** unread policy controls nothing.
- **Instead:** encode policy in tooling: templates, defaults, pipeline checks, policy-as-code, guardrails in the platform. Keep the written policy short and point to the control that enforces it.

## Mandatory document templates

- **Looks like:** a required business requirements document, functional spec, and forty-page design document before any code; documents written to pass a gate and never read again.
- **Why it's outdated:** it front-loads decisions and mistakes the document for understanding.
- **Instead:** just enough writing to think clearly and align: a one-page brief, a short RFC, an ADR. Documentation kept next to the code and updated with it. Prototypes where a prototype answers the question faster than prose.
- **Still legitimate:** regulated design-control documentation (medical devices, aviation). Generate as much of it as possible from the engineering system of record.
